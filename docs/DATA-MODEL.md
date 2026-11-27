# NXTENGAGE data model

NXTENGAGE stores its data in **PostgreSQL 17** through **Prisma 7**: 84 models in one schema, grouped below by area. The diagrams show the main entities, their key fields and how they relate. Columns that hold secrets (password hashes, encrypted keys, tokens) are left out on purpose, as are internal bookkeeping tables.

**Areas:** [tenancy and access](#1-tenancy-and-access) · [the data pipeline and people](#2-the-data-pipeline-and-people) · [engage and channels](#3-engage-and-channels) · [billing](#4-billing) · [support](#5-support)

## Conventions

- **Every business row carries `workspaceId`** (and usually `organizationId`). Queries are always scoped to the caller's active workspace.
- **IDs** are UUIDs. People also get a short, human-friendly `nxtId`.
- **Money** is `Decimal` with an explicit `currency`; NXT credits are `Decimal` too. Neither is ever a float.
- **Idempotency keys** are unique columns (`Message.sendKey`, `UsageEvent.idempotencyKey`, `NxtLedgerEntry.idempotencyKey`), so the database itself refuses a duplicate.
- **History isn't rewritten.** Prices are effective-dated versions, ledgers are append-only, and identity decisions keep the evidence they were made on.
- **Migrations** are reviewed before they're written and kept additive.

## 1. Tenancy and access

```mermaid
erDiagram
  Organization ||--o{ Workspace : has
  Organization ||--o{ OrganizationMember : has
  User ||--o{ OrganizationMember : "belongs through"
  OrganizationMember ||--o{ WorkspaceMember : "works in"
  Workspace ||--o{ WorkspaceMember : has
  Organization ||--o{ PermissionSet : defines
  PermissionSet ||--o{ PermissionSetPermission : grants
  OrganizationMember }o--o{ PermissionSet : "assigned"
  OrganizationMember ||--o{ OrganizationMemberPermissionOverride : "allow / deny"
  Workspace ||--o| WorkspaceLicense : "runs on"

  Organization {
    uuid id
    string name
    string slug
    int maxWorkspaces
    int maxTeamAccounts
    string billingCurrency
  }
  Workspace {
    uuid id
    uuid organizationId
    string name
  }
  User {
    uuid id
    string email
    enum userType "INTERNAL | CUSTOMER"
    enum internalRole "staff only"
    enum status
  }
  OrganizationMember {
    uuid id
    enum role "OWNER | ADMIN | MEMBER | VIEWER"
  }
  PermissionSet {
    uuid id
    string name
    enum scope "CUSTOMER | TEAM | ADMINISTRATOR"
  }
  OrganizationMemberPermissionOverride {
    string permissionKey
    enum effect "ALLOW | DENY"
  }
```

A person's effective permissions are their role's defaults, plus every permission set assigned to them, adjusted by their own allow and deny overrides. Permission checks can be logged for audit. Staff accounts use a separate set of platform permissions.

## 2. The data pipeline and people

```mermaid
erDiagram
  Workspace ||--o{ DataMesh : has
  DataMesh ||--o{ IngestionPipeline : "fed by"
  IngestionPipeline ||--o| Strand : writes
  IngestionPipeline }o--o| MeshSchema : "validated by"
  IngestionPipeline ||--o{ PipelineCredentialAccess : "allows"
  IngestionApiCredential ||--o{ PipelineCredentialAccess : "can write to"
  Strand ||--o{ IngestionRecord : "one per key"
  ImportJob ||--o{ IngestionRecord : "bulk rows"
  DataMesh ||--o| DataFabric : "fabricated into"
  IngestionPipeline ||--o| FabricationMapping : "mapped by"
  IngestionRecord ||--o| FabricRecord : becomes
  FabricRecord }o--o| Person : "resolves to"
  FabricRecord ||--o{ IdentityConflict : "may raise"
  Person ||--o{ PersonIdentity : has
  Person ||--o{ PersonFieldValue : has
  PersonFieldDefinition ||--o{ PersonFieldValue : types
  Person ||--o{ PersonFieldObservation : "evidence per source"
  Person ||--o{ PersonFieldReviewFlag : "needs a decision"
  Person |o--o{ Person : "merged into (canonical)"
  Workspace ||--o{ WorkspaceMatchingRule : configures
  WorkspaceMatchingRule ||--o{ MatchingRuleVersion : versions

  IngestionPipeline {
    uuid id
    string name
    enum deliveryMode "STREAMING | BATCH"
  }
  IngestionRecord {
    uuid id
    string recordKey "primary key per Strand"
    json rawPayload
    json normalizedPayload
    enum status
    enum outcome "CREATED | UPDATED | LINKED_IDENTITY | SKIPPED_DUPLICATE | CONFLICT | ..."
    int attempts
  }
  ImportJob {
    uuid id
    enum status "OPEN | PENDING | PROCESSING | COMPLETED | FAILED | ABORTED ..."
    int totalRecords
    int skippedRecords
    int replacedRecords
    int failedRecords
  }
  FabricRecord {
    uuid id
    json canonicalPayload
    enum pushStatus
    enum pushOutcome "CREATED | UPDATED | LINKED_IDENTITY | CONFLICT | ..."
  }
  Person {
    uuid id
    string nxtId
    enum status "ANONYMOUS | IDENTIFIED"
    uuid canonicalPersonId "set when merged away"
    string firstName
    string lastName
    string email
    string phone
    string dialCode
    string country
    enum ingestionSource
    datetime deletedAt "recycle bin"
  }
  PersonIdentity {
    enum type "CUSTOMER_INGESTED_ID | EMAIL | PHONE | ANONYMOUS_ID"
    string normalizedValue
    bool isPrimary
    bool isVerified
  }
  PersonFieldDefinition {
    string key
    string label
    enum dataType "STRING | NUMBER | BOOLEAN | DATE"
  }
  IdentityConflict {
    json identities
    json conflictingPersonIds
    enum status "OPEN | RESOLVED | IGNORED"
    enum resolutionAction "ASSIGN | MERGE | NEW_PERSON | DISCARD | DELETE_PERSON"
  }
```

## 3. Engage and channels

```mermaid
erDiagram
  Workspace ||--o{ Campaign : runs
  Campaign ||--o{ Audience : "targets (who)"
  Campaign ||--o{ Journey : "runs (what)"
  Journey ||--o{ JourneyEnrollment : "people in it"
  Person ||--o{ JourneyEnrollment : "is in"
  JourneyEnrollment ||--o{ Message : sends
  Person ||--o{ Message : receives
  Message ||--o{ MessageEvent : "delivery, clicks, replies"
  Message |o--o| UsageEvent : "billed as"
  Workspace ||--o{ ChannelOptOut : "never contact"
  Workspace ||--o| ProviderConnection : "RCS / WhatsApp / SMS account"
  Workspace ||--o{ WebPushSite : "websites"
  WebPushSite ||--o{ WebPushSubscription : "browsers"
  Person |o--o{ WebPushSubscription : "identified as"
  Workspace ||--o| EmailSettings : "sender"
  EmailSettings }o--o| EmailDomain : "own domain"
  Workspace ||--o{ EmailTemplate : "templates"

  Campaign {
    uuid id
    string name
    enum status "DRAFT | ACTIVE | PAUSED | COMPLETED | ARCHIVED"
    datetime startsAt
    datetime endsAt
  }
  Audience {
    uuid id
    string name
    json definition "conditions over fixed + custom fields"
  }
  Journey {
    uuid id
    string name
    string apiName
    enum status
    json definition "nodes + edges"
  }
  JourneyEnrollment {
    enum status "ACTIVE | WAITING | COMPLETED | EXITED | FAILED"
    string currentNodeId
    datetime nextRunAt
    string lastError
  }
  Message {
    uuid id
    enum channel "RCS | WEB_PUSH | EMAIL | WHATSAPP | SMS"
    string to
    string templateName
    json content
    enum status "QUEUED | SENDING | SENT | DELIVERED | READ | UNDELIVERED | FAILED"
    string sendKey "unique: run + step + channel + recipient"
    int attempts
    bool isTest
  }
  MessageEvent {
    enum type "DELIVERED | READ | CLICKED | USER_ACTION | USER_MESSAGE | DISMISSED | UNDELIVERED | COMPLAINED | UNSUBSCRIBED"
    string text
    datetime receivedAt
  }
  ChannelOptOut {
    enum channel
    string address
    string source "STOP_REPLY | UNSUBSCRIBE | BOUNCE | COMPLAINT | MANUAL"
  }
  WebPushSite {
    string origin
    string siteKey "public"
    string vapidPublicKey
    json promptSettings
  }
  EmailDomain {
    string domain
    enum status "PENDING | VERIFIED | FAILED"
    json records "CNAMEs the customer adds"
  }
  EmailTemplate {
    string name
    string subject
    enum editor "BLOCKS | CODE"
    string html
  }
```

## 4. Billing

```mermaid
erDiagram
  LicensePlan ||--o{ LicenseRateVersion : "priced by (effective-dated)"
  LicensePlan ||--o{ WorkspaceLicense : "sold as"
  Organization ||--o{ WorkspaceLicense : owns
  WorkspaceLicense ||--o{ LicenseRenewalCharge : renews
  Organization ||--o| NxtWallet : has
  NxtWallet ||--o{ NxtLedgerEntry : "append-only"
  CreditPackage ||--o{ CreditPurchase : "bought as"
  ChannelRateCard ||--o{ ChannelRateVersion : "priced by (effective-dated)"
  ChannelRateVersion ||--o{ UsageEvent : "locked in at"
  UsageEvent |o--o| NxtLedgerEntry : debits
  Organization ||--o{ Payment : makes
  Payment ||--o{ Refund : may
  Organization ||--o{ Invoice : receives
  Invoice ||--o{ InvoiceLineItem : lists

  WorkspaceLicense {
    enum status "AVAILABLE | ACTIVE | SUSPENDED | CANCELLED"
    decimal lockedPriceAmount
    string currency
    datetime currentPeriodEnd
    bool autoRenew
  }
  NxtLedgerEntry {
    enum type "PURCHASE | CONSUMPTION | REFUND | ADJUSTMENT_CREDIT | ADJUSTMENT_DEBIT"
    decimal amount
    decimal balanceAfter
    string idempotencyKey "unique"
  }
  UsageEvent {
    decimal quantity
    decimal nxtDebited "computed once, stored"
    string idempotencyKey "unique"
    enum status "COMPLETED | FAILED_INSUFFICIENT_BALANCE"
  }
  ChannelRateCard {
    string channelKey "RCS | WEB_PUSH | EMAIL | ..."
    string unit "MESSAGE | MINUTE | EVENT"
  }
  Payment {
    enum purpose "CREDIT_PURCHASE | LICENSE_PURCHASE | LICENSE_RENEWAL"
    decimal amount
    enum status
    bool signatureVerified
  }
  Invoice {
    string invoiceNumber
    enum type "LICENSE | CREDIT_PURCHASE"
    decimal subtotal
    decimal taxAmount
    decimal totalAmount
    enum status
  }
```

## 5. Support

```mermaid
erDiagram
  Organization ||--o{ Case : raises
  Case ||--o{ CaseMessage : "conversation"
  CaseMessage ||--o{ CaseAttachment : "files (private storage)"
  Case ||--o{ CaseAssignee : "handled by"
  Case ||--o{ CaseReadState : "read by"

  Case {
    int number
    string subject
    int severity
    enum status
    datetime firstResponseDueAt "response-time target"
    datetime firstResponseAt
    int rating
  }
  CaseMessage {
    enum kind "REPLY | INTERNAL_NOTE | SYSTEM"
    string body
  }
```

## Model count by area

| Area | Models |
|---|---:|
| Tenancy, accounts, access control and sign-in history | 14 |
| Data pipeline, identity and people | 25 |
| Engage and channels | 14 |
| Billing and payments | 19 |
| Support | 6 |
| Internal staff tools | 5 |
| Notifications | 1 |
| **Total** | **84** |

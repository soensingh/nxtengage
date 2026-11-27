# NXTENGAGE architecture

How NXTENGAGE is built: the apps, the API, the workers, the data pipeline, the journey engine, the channels, billing, security and operations.

This is a description, not source code. Hostnames, network addresses, credentials and customer data are deliberately left out. The diagrams use [Mermaid](https://mermaid.js.org), which GitHub draws for you.

**Contents**

1. [System context](#1-system-context)
2. [Applications and services](#2-applications-and-services)
3. [How a request is handled](#3-how-a-request-is-handled)
4. [The data pipeline](#4-the-data-pipeline)
5. [Engage: campaigns, audiences and journeys](#5-engage-campaigns-audiences-and-journeys)
6. [Channels](#6-channels)
7. [Billing: licenses and NXT credits](#7-billing-licenses-and-nxt-credits)
8. [Realtime, notifications and support](#8-realtime-notifications-and-support)
9. [Security model](#9-security-model)
10. [Infrastructure and operations](#10-infrastructure-and-operations)
11. [Design principles](#11-design-principles)
12. [What's next](#12-whats-next)

---

## 1. System context

```mermaid
flowchart LR
  subgraph Outside["Outside NXTENGAGE"]
    Team["Customer's team<br/>(browser)"]
    Sites["Customer's websites<br/>(Web SDK)"]
    Servers["Customer's servers<br/>(Ingestion API)"]
    People["Their customers<br/>(phones, browsers, inboxes)"]
  end

  subgraph Platform["NXTENGAGE"]
    Apps["Next.js apps"]
    API["NestJS API<br/>REST + WebSockets"]
    Workers["Workers<br/>journey engine · ingestion · jobs"]
    Stores[("PostgreSQL · Redis<br/>object storage")]
  end

  subgraph Partners["Partners"]
    RCS["RCS / WhatsApp / SMS<br/>provider (Telinfy)"]
    Push["Browser push services"]
    Mail["Email delivery"]
    Pay["Razorpay"]
  end

  Team --> Apps --> API
  Sites --> API
  Servers --> API
  API <--> Stores
  Workers <--> Stores
  Workers --> RCS & Push & Mail
  RCS & Push & Mail --> People
  RCS -. delivery reports, replies .-> API
  Mail -. delivery, bounces, opens .-> API
  People -. push clicks & receipts .-> API
  Apps --> Pay
  Pay -. payment webhooks .-> API
```

Three ideas shape everything else:

- **One API.** Every app, the Web SDK and the public Ingestion API talk to the same NestJS service. Business rules live in one place.
- **Workers do the slow work.** Journeys, ingestion and scheduled jobs run outside the request path, on a separate machine, so a large import never slows down the app.
- **Everything is a workspace.** A company (organization) has one or more workspaces. People, pipelines, campaigns, templates and channel connections all belong to exactly one workspace, and every query is scoped to the caller's active workspace.

## 2. Applications and services

| Part | Built with | Who uses it | What it does |
|---|---|---|---|
| **Customer app** | Next.js 16, React 19 | Customers' teams | Data (People, Ingestion, Data Mesh, Data Fabric), Engage (Audiences, Journeys, Campaigns, Content Manager, Channel Manager), Analytics, Workspaces, Team, Licenses & Credits, Help & Support |
| **Sign-in** | Next.js | Everyone | Sign-in, password reset and change, and the redirect to the right app for the person's role |
| **Admin console** | Next.js | NXTENGAGE staff | Accounts, organizations, permission sets, billing rates and overrides, channel switches and monitoring, audit logs |
| **Support desk** | Next.js | NXTENGAGE support | Customer cases, live chat, macros, response-time targets |
| **Documentation** | Next.js | Public and internal | Public product and API guides; a separate internal engineering handbook |
| **Website** | Next.js | Public | Marketing site |
| **API** | NestJS 11 | All of the above, the Web SDK, customers' servers, partner webhooks | 289 endpoints in 27 modules, OpenAPI described, plus WebSockets for realtime |
| **Workers** | NestJS | Internal | Journey engine, ingestion consumer, scheduled jobs |
| **Web SDK** | Plain JavaScript + a service worker | Customers' websites | Push subscription, permission prompt, signed identify, delivery and click receipts |
| **Shared UI package** | React | All web apps | Brand theme (light and dark), app shell, session handling, notifications menu, toasts |

**Main API modules:** accounts, audiences, audit-log, auth, billing, campaigns, cases (support), channels, email, ingestion, journey-engine, journeys, login-activity, mail, notifications, organizations, people, permissions, profile, realtime, storage and web-push, plus a few internal modules for staff tools and health checks.

## 3. How a request is handled

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser (customer app)
  participant E as Cloudflare + reverse proxy
  participant A as API (NestJS)
  participant R as Redis
  participant P as PostgreSQL

  B->>E: HTTPS request with session cookie
  E->>A: Forward, with the real client IP
  A->>R: Rate-limit bucket for this client IP
  A->>A: Session guard: who is this?
  A->>A: Workspace guard: active workspace, write allowed?
  A->>A: Permission check (role + permission sets + overrides)
  A->>A: Validate the body against its DTO
  A->>P: Query scoped to the workspace (Prisma)
  P-->>A: Rows
  A-->>B: JSON (or a typed error with a readable message)
```

- **Sessions** are HTTP-only cookies shared across the NXTENGAGE apps, so signing in once works everywhere. Each app checks the session on load and sends people to sign-in, or to a password change if one is required.
- **Validation** happens on every write: request bodies are classes with validation rules, and anything unexpected is rejected with a readable message.
- **Errors** come back as `{ message, statusCode }`. The apps show the message as is, so it's written for people.
- **Realtime** uses Socket.IO on the same API. A Redis adapter means an event raised on the worker machine (say, a journey finishing) reaches a browser connected to any API instance.

## 4. The data pipeline

Records travel through five stages. Each stage keeps its own copy, so you can always see what arrived, what it was turned into and why a profile looks the way it does.

```mermaid
flowchart LR
  S["Sources<br/>Ingestion API · CSV · Web SDK"] --> IP["Ingestion pipeline<br/>schema check · primary key"]
  IP --> DM["Data Mesh<br/>raw records in Strands"]
  DM --> DF["Data Fabric<br/>field mappings → canonical records"]
  DF --> IR{"Identity resolution<br/>match + merge rules"}
  IR -->|clear match| M["Merge into an existing person"]
  IR -->|no match| N["Create a new person"]
  IR -->|unclear| Q["Review queue"]
  M & N --> PE[("People")]
  Q -. decided by a person .-> PE
```

### Ingestion

- **Pipelines** belong to a Data Mesh and say how records arrive: **streaming** (batches of records per API call) or **bulk** (create a job, upload CSV, close it to start processing).
- **Schemas.** A pipeline can be bound to an OpenAPI schema you upload once and reuse. Records that don't fit are rejected with the reason, and a synchronous validate endpoint lets you test records without storing them.
- **One record per key.** Each Strand (one source's stream of records) keeps exactly one record per primary key. A new key is **stored**, the same key with changed data **replaces** the old record, an identical repeat is **skipped as a duplicate**, and a record that breaks the schema is **rejected**. Every outcome is counted per pipeline.
- **Bulk jobs** move through `OPEN → UploadComplete → processing → complete / failed`, or `aborted`, and report rows processed, skipped, replaced and failed.
- **Credentials.** Servers authenticate with OAuth 2.0 client credentials. Each credential is limited to the pipelines it's allowed to write to, and secrets are shown once.
- **Tested at scale** with a five-million-row bulk import.

### Data Mesh and Data Fabric

- **Data Mesh** keeps records exactly as each source sent them, so a mapping mistake never loses data. Everything downstream can be rebuilt from here.
- **Data Fabric** maps each mesh's fields onto canonical fields (first name, email, phone with country code, custom fields, and so on) with a visual field matcher. Fabrication runs as a background job.

### Identity resolution (Push to People)

```mermaid
flowchart TD
  R["Canonical record"] --> MR["Match rules (versioned)<br/>e.g. same email · same phone + country"]
  MR -->|one candidate| MP["Merge policy per field<br/>source authority ranking"]
  MR -->|none| NEW["New person, new NXT ID"]
  MR -->|several / conflicting| CF["Identity conflict → review queue"]
  MP --> OBS["Field observations kept per source"]
  OBS --> P[("Person: fixed fields + custom field values + identities")]
  MP -->|values disagree beyond policy| FR["Field review flag → review queue"]
```

- **Match rules** are versioned per workspace, so you can always tell which rule merged two records.
- **Merge policies** decide field by field which value wins (most recent, most trusted source, and so on), using a source authority ranking.
- **Field observations** keep every value each source claimed, so a profile's history can be explained.
- **The review queue** has two tabs: identity conflicts (are these the same person?) and field reviews (which value is right?).
- **Merged-away profiles** keep a pointer to the profile they were merged into and are never messaged again.
- **People** have an NXT ID, fixed fields, custom fields you define (text, number, yes/no, date), every identity (email, phone, browser) and a recycle bin with timed purge.

## 5. Engage: campaigns, audiences and journeys

### Campaigns

A campaign is the container for everything you run: **audiences** (who) and **journeys** (what happens to them).

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> ACTIVE: Launch (checklist passes)
  ACTIVE --> PAUSED: Pause
  PAUSED --> ACTIVE: Resume
  ACTIVE --> COMPLETED: Complete (everyone exits)
  PAUSED --> COMPLETED
  COMPLETED --> ARCHIVED
```

- **The launch checklist** blocks launch on errors (no audience, an empty journey, a send step without a template, a channel that's switched off or not set up) and shows warnings that don't block (an audience with no people yet, a journey that never sends).
- **Reports** show people by status, messages sent, delivered, engaged and failed per journey and per channel, button clicks, a daily chart and the top errors.

### Audiences

Audiences are live segments: a list of conditions over fixed and custom fields. Counts and member lists are worked out when you ask, never cached, so they're always current.

### Journeys

A journey is a graph drawn on a canvas, with a script view too.

| Step | What it does |
|---|---|
| **Entry** | Everyone in an audience (enrolled on launch, plus newcomers every 15 minutes) |
| **Send** | One message on RCS, Web Push or Email (WhatsApp and SMS next), with `{{field}}` personalisation |
| **Wait** | A fixed time: minutes, hours or days |
| **A/B split** | Half the people go down each branch |
| **Exit** | The person's run ends |

### The journey engine

```mermaid
sequenceDiagram
  autonumber
  participant T as Engine tick (every 15 s)
  participant DB as PostgreSQL
  participant S as Send step
  participant B as NXT credit wallet
  participant C as Channel provider

  T->>DB: Claim enrollments that are due
  loop each enrollment
    T->>T: Walk the graph: entry → wait / split / send …
    T->>S: Send step reached
    S->>DB: Claim the message for (run, step, channel, recipient)
    alt already sent
      S-->>T: Skip (never send twice)
    else new, or an earlier try failed
      S->>B: Debit NXT credits (idempotency key per try)
      S->>DB: Status SENDING
      S->>C: Hand the message over
      alt accepted
        S->>DB: Status SENT
      else refused
        S->>B: Refund
        S->>DB: Status FAILED, with the reason
      else no answer (timeout)
        S->>DB: Stay SENDING; settled by delivery reports or retried later
      end
    end
    T->>DB: Save progress straight away (next step or wait until)
  end
```

- **Exactly one message per run and step.** Each logical send has a unique send key and one message row. A retry finds that row and decides from its status: already sent means skip, refused means try again (at most three paid tries), and outcome unknown means wait for the delivery report.
- **Progress is saved immediately after each send,** so a crash can't send the same step twice.
- **Retryable versus final.** Temporary problems (no credits yet, a provider timeout, a busy provider, a switched-off channel) retry later. Final ones (no email address, unsubscribed, a missing field) record the reason and move the person on.
- **Live stats per step:** people here, waiting, finished and stopped; messages sent, delivered, engaged and failed; and button clicks.

## 6. Channels

```mermaid
flowchart LR
  E["Journey engine / test send"] --> G{"Channel switched on?<br/>(platform setting)"}
  G -->|no| X["Refused: retry later"]
  G -->|yes| RCS["RCS<br/>customer's Telinfy account"]
  G -->|yes| WP["Web Push<br/>per-site VAPID keys"]
  G -->|yes| EM["Email<br/>test sender or own domain"]
  RCS --> L[("Message log + events")]
  WP --> L
  EM --> L
  L --> REP["Campaign report · journey stats · analytics"]
```

Every channel shares the same message log (one row per message, with its status) and event log (delivered, read or opened, clicked, replied, dismissed, bounced, complained, unsubscribed). NXTENGAGE staff can switch any channel on or off for the whole platform from the admin console, and every send path checks that switch.

### RCS

- The customer connects **their own Telinfy account** with an API key. The key is checked with Telinfy before it's saved, stored encrypted, and only its last four characters are ever shown.
- Templates come from the customer's Telinfy account, with one input per placeholder, filled from person fields.
- **Delivery status** arrives two ways: webhooks to an unguessable per-workspace URL, and a report sync every two minutes. Whichever is newer wins. A send with no outcome after two hours is treated as undelivered and refunded.
- Button taps and replies are recorded, and a `STOP` reply opts the number out.

### Web Push

- NXTENGAGE runs its **own Web SDK** and service worker, served from a CDN host with short cache lifetimes so fixes reach websites within minutes.
- Each website gets a public **site key** and its own **VAPID key pair**; the private key is stored encrypted. The SDK only works on the website address it was created for.
- **Signed identify:** linking a browser to a person needs an HMAC signature that the customer's server computes with a per-site secret. A visitor can't attach their browser to someone else's profile and receive their notifications.
- Receipts from the service worker record shown, clicked and dismissed notifications. Browsers the push service reports as gone are marked expired.

### Email

- **Two ways to send:** a shared NXTENGAGE test address with a daily cap per workspace for trying things out, or the customer's **own domain**.
- **Own domain:** the customer adds a few CNAME records that point at NXTENGAGE, and NXTENGAGE manages everything behind them. They never need an account anywhere else. Verification is checked on demand and every ten minutes in the background.
- **Every email** carries an unsubscribe link and one-click unsubscribe headers (RFC 8058). If a template has no link of its own, a footer with the company address is added.
- **Suppression:** unsubscribes, hard bounces and spam complaints are recorded per workspace, and those addresses are never emailed again.
- **Automatic pause:** if a workspace's bounce or complaint rate climbs over the last seven days, its sending pauses with a plain explanation. This protects every other customer's deliverability.
- **Idempotent retries:** each try carries an idempotency key, so a retry after a timeout can't send a second copy.
- Templates are built in the Content Manager with drag and drop or HTML, rendered as table-based, inline-styled HTML that email apps understand, with a plain-text part.

### WhatsApp and SMS

The template managers are built: Meta's template flow for WhatsApp (category, languages, header, body, footer, buttons, carousel and limited-time offers), and India's DLT registration for SMS (principal entity ID, headers, template IDs, variables and SMS-part counting). Sending through the customer's Telinfy account comes next.

## 7. Billing: licenses and NXT credits

```mermaid
flowchart LR
  subgraph License["Workspace licenses"]
    LP["License plans<br/>(effective-dated prices)"] --> WL["Workspace license<br/>AVAILABLE → ACTIVE → SUSPENDED / CANCELLED"]
    WL --> RC["Renewal charges"]
  end
  subgraph Credits["NXT credits"]
    CP["Credit packages"] --> PUR["Purchase"]
    PUR --> W[("NXT wallet<br/>append-only ledger")]
    RATE["Channel rate cards<br/>(effective-dated)"] --> UE["Usage event<br/>per message, idempotent"]
    UE -->|debit| W
    REF["Refund for refused sends"] -->|credit| W
  end
  PUR & RC --> PAY["Razorpay order"]
  PAY -. verified webhook .-> FUL["Fulfil once (idempotent)"]
  FUL --> INV["Invoice (PDF, GST)"]
```

- **Ledger, not a balance column.** Every purchase, debit, refund and adjustment is a ledger entry that records the balance after it. Nothing is edited in place.
- **Locked-in prices.** A usage event records the exact rate version it was charged at, so changing a price never rewrites history.
- **Idempotency everywhere.** Usage events, refunds and payment fulfilment each have an idempotency key, so a retried request or a repeated webhook can't charge or credit twice.
- **Payments** go through Razorpay. Webhooks are verified before anything is fulfilled, and invoices are generated as PDFs.
- **An audit log** records every manual billing action staff take, with who did it and why.

## 8. Realtime, notifications and support

- **Notifications** go through one dispatch engine (in-app bell today, email channel built), so every feature notifies people the same way.
- **Realtime** pushes notifications, unread counts and live chat over Socket.IO. A Redis adapter fans events out across processes.
- **Help & Support:** customers raise cases with attachments and chat live with support. Cases have response-time targets by priority, are never closed automatically, and escalate to an active admin when they go unanswered. Attachments and invoices live in **private** object-storage buckets and are served through short-lived links.

## 9. Security model

| Area | What's in place |
|---|---|
| **Passwords** | Argon2 hashing; forced change on first sign-in for staff-created accounts; rate-limited reset |
| **Sessions** | HTTP-only cookies; sign out of this device, all devices or everywhere; recent sign-in history |
| **Authorization** | Organization roles (owner, admin, member, viewer), permission sets with per-person allow and deny overrides, a separate set of platform permissions for staff, and an auditable log of permission checks |
| **Tenancy** | Every query is scoped to the caller's active workspace; there are no cross-workspace reads |
| **Secrets at rest** | Provider API keys and push private keys are encrypted with AES-256-GCM using a server-only key, and never returned |
| **Signatures** | HMAC-signed Web SDK identify; verified payment and provider webhooks; HMAC-signed unsubscribe links |
| **Rate limiting** | Per real client IP, stored in Redis, with stricter limits on sign-in, password reset, identify and test sends |
| **Network** | Cloudflare in front; databases are never exposed to the internet; staff access to infrastructure goes through a VPN with deny-by-default rules and audited, time-limited access |
| **Browser** | Security headers on every app, including a content security policy that blocks framing, plugins and cross-origin form posts |
| **People's choices** | Opt-outs, unsubscribes, bounces and complaints stop future sends per workspace and channel |

## 10. Infrastructure and operations

```mermaid
flowchart TB
  CF["Cloudflare<br/>DNS · TLS · caching"] --> RP["Reverse proxy VM<br/>TLS termination, routing"]
  RP --> APP["App server VM<br/>Next.js apps + public API (pm2)"]
  APP <--> RD[("Cache VM<br/>Redis")]
  APP <--> DB[("Database VM<br/>PostgreSQL 17")]
  WK["Worker VM<br/>scheduled jobs · journey engine · ingestion consumer"] <--> DB
  WK <--> RD
  APP & WK --> OS[("Object storage<br/>MinIO, private buckets")]
  MON["Monitoring VM<br/>Prometheus · Loki · Grafana"] -. scrapes / collects .-> APP & WK & DB & RD
  DB -. continuous backups .-> BK[("Off-host backup store")]
```

- **Self-hosted** on virtualized infrastructure, one virtual machine per role. Data stores run in Docker; apps run under pm2.
- **Scheduled jobs run on exactly one machine** (the worker), set by an environment flag, so cron work never runs twice. The public API serves requests only.
- **Deploys** build from a specific Git commit and refuse to continue if database migrations are pending or the commit doesn't include what's already running; then migrations are applied and the services restarted.
- **Migrations** are reviewed before they're written and kept additive wherever possible (new tables, new columns, new enum values), so a deploy never needs downtime to reshape data.
- **Backups:** continuous PostgreSQL backups (weekly full, nightly differential, WAL archiving every few minutes), nightly logical dumps, copies kept off the database host, and weekly snapshots of the application machines.
- **Observability:** Prometheus metrics and exporters on every machine, structured JSON logs collected by Loki, and Grafana dashboards.
- **Secrets** live only on the servers (and in the operator's OS keychain), never in Git, and are never copied from a developer machine.

## 11. Design principles

1. **Never guess with customer data.** Raw records are kept, merges are explainable, and anything unclear goes to a person.
2. **Never send twice, never charge twice.** Idempotency keys on sends, charges, refunds and payment fulfilment.
3. **Readable errors.** Every refusal says what's wrong and what to do about it, because the apps show the message as is.
4. **One way to do each thing.** One API, one message log for every channel, one notification engine, one wallet.
5. **White-label where the customer expects it.** Customers set channels up entirely inside NXTENGAGE.
6. **Tested before it ships.** Unit tests on the API, type checks and lint on every app, and headless-browser checks of new screens. See the [test report](TESTING.md).

## 12. What's next

- WhatsApp and SMS sending through the existing template managers.
- Daily roll-ups so the Analytics pages show live numbers.
- Event tracking, so journeys can start on, and wait for, customer events.
- Household profiles and consent management.
- Condition splits and attribute waits in journeys.

# NXTENGAGE API overview

A sanitized overview of the NXTENGAGE API: how it's called, how it behaves, and the endpoints behind the main features. The public Ingestion API is documented in full, with examples, at **[docs.nxtengage.com](https://docs.nxtengage.com)**.

Staff-only, internal and infrastructure endpoints are deliberately left out.

## At a glance

| | |
|---|---|
| **Style** | JSON over HTTPS (REST), plus WebSockets (Socket.IO) for realtime updates |
| **Size** | 289 endpoints in 27 modules, described with OpenAPI |
| **Public base URL** | `https://api.nxtengage.com` |
| **App authentication** | HTTP-only session cookie, scoped to the person's active workspace |
| **Server authentication** | OAuth 2.0 client credentials → short-lived Bearer token (Ingestion API) |
| **Web SDK authentication** | Public site key, accepted only from the website's own origin; identify calls need an HMAC signature from the customer's server |
| **Webhooks in** | Channel providers and payments post to unguessable or signed URLs; signatures are verified before anything changes |

## Conventions

- **Workspace scope.** Every app endpoint acts on the caller's active workspace. There is no way to read or write another workspace's data.
- **Validation.** Request bodies are validated field by field. Unknown or invalid fields are rejected with a readable message.
- **Errors.** Errors are JSON, `{ "statusCode": 400, "message": "…" }`, and `message` is written to be shown to people as is. `401` means not signed in, `403` means not allowed, `404` means not found (or not in your workspace), `409` means it conflicts with existing data, and `429` means slow down.
- **Pagination.** Large lists are cursor-paginated: `?limit=` and `?cursor=`, returning `{ items, nextCursor }`.
- **Rate limits.** Limits apply per real client IP and are stored in Redis, with tighter limits on sign-in, password reset, Web SDK identify, domain checks and test sends.
- **Idempotency.** Sends, credit charges, refunds and payment fulfilment are idempotent. Repeating a request, or receiving the same webhook twice, never sends or charges twice.
- **Money.** Amounts are decimal strings with an explicit currency. NXT credits are decimal strings too.

## Endpoints by feature

### Ingestion API (public)

Documented in full at [docs.nxtengage.com](https://docs.nxtengage.com). Authenticate with a Bearer token from `/oauth/token`.

| Method | Path | What it does |
|---|---|---|
| `POST` | `/oauth/token` | OAuth 2.0 client-credentials grant: exchange a client ID and secret for a short-lived Bearer token. |
| `POST` | `/api/v1/ingest/:sourceName/people` | Stream a batch of records (`{ "data": [...] }`). Accepted at once and processed in the background. |
| `POST` | `/api/v1/ingest/:sourceName/people/validate` | Check records against the pipeline's schema and get per-record errors back, without storing anything. |
| `POST` | `/api/v1/ingest/:sourceName/people/jobs` | Create a bulk job (state `OPEN`). |
| `PUT` | `/api/v1/ingest/:sourceName/people/jobs/:jobId/batches` | Upload CSV data to an open bulk job (`text/csv`). |
| `PATCH` | `/api/v1/ingest/:sourceName/people/jobs/:jobId` | Close the job to start processing (`UploadComplete`), or abort it. |
| `GET` | `/api/v1/ingest/:sourceName/people/jobs` | Bulk jobs for this source, newest first, cursor-paginated. |
| `GET` | `/api/v1/ingest/:sourceName/people/jobs/:jobId` | One bulk job with its counts: processed, skipped, replaced, failed. |
| `DELETE` | `/api/v1/ingest/:sourceName/people/jobs/:jobId` | Delete a finished job and its staged records. |

### Web SDK (public, called from customers' websites)

| Method | Path | What it does |
|---|---|---|
| `GET` | `/sites/:siteKey` | The site's public settings for the SDK: VAPID public key and permission-prompt settings. Only answers the site's own origin. |
| `POST` | `/sites/:siteKey/subscriptions` | Save a browser's push subscription (endpoint + keys), with browser and OS. |
| `POST` | `/sites/:siteKey/unsubscribe` | Mark a browser as unsubscribed. |
| `POST` | `/sites/:siteKey/identify` | Link a browser to a person. Needs an HMAC-SHA256 `userHash` computed by the customer's server; unsigned or wrong calls get 403. |

### Campaigns

| Method | Path | What it does |
|---|---|---|
| `GET` | `/campaigns` | Every campaign in the caller's active workspace, with audience/journey counts. |
| `POST` | `/campaigns` | Create a campaign (DRAFT status). |
| `GET` | `/campaigns/:id` | A campaign with its audiences (live member counts), journeys, unique reach and launch checklist. |
| `GET` | `/campaigns/:id/report` | What the campaign's journeys did: people by status; messages sent / delivered / clicked-read / dismissed / failed overall, per journey, per channel an… |
| `PATCH` | `/campaigns/:id` | Update a campaign's name/description/planning window. |
| `POST` | `/campaigns/:id/actions` | Move a campaign through its lifecycle: LAUNCH / PAUSE / RESUME / COMPLETE / ARCHIVE / RESTORE. Its journeys follow. LAUNCH and RESUME require every re… |
| `DELETE` | `/campaigns/:id` | Delete a campaign and its audiences and journeys. Not allowed while it is active. |

### Audiences

| Method | Path | What it does |
|---|---|---|
| `GET` | `/audiences` | Audiences in the caller's active workspace — optionally just one campaign's (?campaignId=). |
| `POST` | `/audiences` | Create an audience inside a campaign, from a flat AND-only condition list. |
| `GET` | `/audiences/:id` | A single audience. |
| `GET` | `/audiences/:id/count` | The audience's live member count — re-evaluated on every call, not cached. |
| `GET` | `/audiences/:id/members` | A page of the audience's live members (?limit= up to 100, ?cursor=). |
| `PATCH` | `/audiences/:id` | Update an audience's name/description/definition. |
| `DELETE` | `/audiences/:id` | Delete an audience. |

### Journeys

| Method | Path | What it does |
|---|---|---|
| `GET` | `/journeys/:id/stats` | People in the journey by status, per step (here / waiting / stopped / sent / delivered / clicked-read / failed), and the top reasons people stopped. |
| `GET` | `/journeys` | Journeys in the caller's workspace — optionally just one campaign's (?campaignId=). |
| `POST` | `/journeys` | Create a journey (empty canvas, DRAFT status). |
| `GET` | `/journeys/:id` | A single journey, including its full canvas/script definition. |
| `PUT` | `/journeys/:id` | Update a journey's name/status. |
| `PUT` | `/journeys/:id/definition` | Save the canvas+script graph — the builder's Save button. |
| `DELETE` | `/journeys/:id` | Delete a journey. |

### Channels

| Method | Path | What it does |
|---|---|---|
| `GET` | `/channels/enabled` | Channels NXTENGAGE has switched on for the whole platform — the journey builder only offers these. |
| `GET` | `/channels/telinfy` | Telinfy connection for the active workspace (key last 4, status, webhook URL, live RCS wallet). |
| `POST` | `/channels/telinfy` | Connect Telinfy (or replace its API key). The key is verified with Telinfy before it is saved. |
| `POST` | `/channels/telinfy/check` | Re-test the saved Telinfy key. |
| `DELETE` | `/channels/telinfy` | Disconnect Telinfy (deletes the stored key; the message log is kept). |
| `GET` | `/channels/telinfy/rcs/templates` | RCS templates on the Telinfy account, with their [PLACEHOLDER] names. |
| `POST` | `/channels/telinfy/rcs/test` | Send one real RCS message now (debits NXT credits; refunded if Telinfy refuses it). |
| `POST` | `/channels/telinfy/rcs/sync` | Pull delivery status (delivered / read / undelivered) from Telinfy’s reports now. Also runs every 2 minutes. |
| `GET` | `/channels/messages` | The message log, newest first, with each message’s webhook events. Optional filters: campaignId, journeyId, channel (RCS \| SMS \| WHATSAPP \| WEB_PUS… |
| `GET` | `/channels/messages/unmatched-events` | Webhooks that could not be tied to a message (e.g. a reply out of the blue). |

### Web Push setup

| Method | Path | What it does |
|---|---|---|
| `GET` | `/channels/web-push/sites` | Websites set up for Web Push, with subscriber counts and install snippets. |
| `POST` | `/channels/web-push/sites` | Add a website. Generates its site key and its own VAPID key pair. |
| `GET` | `/channels/web-push/sites/:id` | One website: snippet, service worker file, prompt settings, connection status. |
| `PATCH` | `/channels/web-push/sites/:id` | Rename, change the default icon or permission prompt, or disable a website. |
| `POST` | `/channels/web-push/sites/:id/identity-secret` | The secret this website's server signs SDK identify calls with (userHash). |
| `POST` | `/channels/web-push/sites/:id/identity-secret/rotate` | Replace the identity secret; identify calls signed with the old one stop linking at once. |
| `DELETE` | `/channels/web-push/sites/:id` | Remove a website and all its subscribers (the message log is kept). |
| `GET` | `/channels/web-push/sites/:id/subscribers` | Browsers that allowed notifications (status=ACTIVE by default, or EXPIRED/UNSUBSCRIBED/ALL). |
| `POST` | `/channels/web-push/test` | Send a real push now to a person (all their browsers) or one subscriber. Debits NXT credits per browser. |

### Email

| Method | Path | What it does |
|---|---|---|
| `GET` | `/channels/email` | Email setup for the workspace: sender settings, domain and its DNS records, readiness, the test sender's daily allowance, and bounce and complaint health. |
| `PUT` | `/channels/email/settings` | Choose the sender (`TEST_SENDER` or `OWN_DOMAIN`), the From name and address, reply-to and footer address. |
| `POST` | `/channels/email/domain` | Add a sending (sub)domain. Returns the CNAME records to add, all pointing at NXTENGAGE. |
| `POST` | `/channels/email/domain/check` | Check the domain's DNS records now and refresh its verification status. |
| `DELETE` | `/channels/email/domain` | Remove the sending domain. |
| `POST` | `/channels/email/test` | Send one test email now, billed like any send. |
| `GET` | `/channels/email/templates` | Email templates, newest first. |
| `GET` | `/channels/email/templates/:id` | One template. |
| `POST` | `/channels/email/templates` | Create a template (drag-and-drop design or HTML). |
| `PUT` | `/channels/email/templates/:id` | Update a template. |
| `PUT` | `/channels/email/templates/:id/status` | Archive or restore a template. Archived templates are hidden from journey pickers. |
| `DELETE` | `/channels/email/templates/:id` | Delete a template. |

## Other areas

These areas are also served by the API but aren't listed endpoint by endpoint here:

| Area | Endpoints | Covers |
|---|---:|---|
| People, Data Mesh, Data Fabric and identity resolution | 74 | People directory and profiles, custom fields, recycle bin, pipelines and schemas, import history, Data Mesh explorer, fabrication mappings, Push to People, match and merge rules, the review queue |
| Billing | 37 | Licenses, renewals, the NXT credit wallet and ledger, credit packages, Razorpay checkout, invoices and refunds |
| Help & Support | 19 | Cases, messages, attachments, read states, ratings, macros |
| Accounts, organizations and permissions | 38 | Organizations, workspaces, team members and invitations, permission sets and overrides |
| Auth and profile | 13 | Sign-in, sessions, password reset and change, switching workspace, avatar |
| Notifications | 4 | Unread count, list, mark read |

## Realtime

The apps hold one Socket.IO connection to the API. Every socket joins a room for its person, and a room for each support case it opens once access is checked; internal notes go only to a staff-only room. Events cover new notifications and unread counts, live support chat and case status changes. A Redis adapter delivers events raised on any process, including the worker machine, to every connected browser.

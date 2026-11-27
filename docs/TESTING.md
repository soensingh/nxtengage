# Test report

How NXTENGAGE is tested, and the results of the latest full run.

## Latest API run

| | |
|---|---|
| **Date** | 27 November 2026 |
| **Runner** | Jest 30 on Node.js 20.20.2 |
| **Test suites** | **72 of 72 passed** |
| **Tests** | **1,294 of 1,294 passed**, 0 failed |
| **Wall time** | about 10 seconds |

### By area

| Area | Suites | Tests | Result |
|---|---:|---:|---|
| People, data pipeline & identity resolution | 12 | 282 | ✅ all passed |
| Billing, licenses & NXT credits | 11 | 166 | ✅ all passed |
| Help & Support cases | 2 | 143 | ✅ all passed |
| Internal staff tools | 3 | 133 | ✅ all passed |
| Authentication & sessions | 3 | 80 | ✅ all passed |
| Organizations & workspaces | 1 | 48 | ✅ all passed |
| Notifications | 6 | 43 | ✅ all passed |
| Channels (RCS, message log, webhooks) | 1 | 42 | ✅ all passed |
| Shared guards, filters & helpers | 5 | 39 | ✅ all passed |
| Permissions (RBAC) | 2 | 38 | ✅ all passed |
| Account management | 1 | 30 | ✅ all passed |
| Web Push | 1 | 28 | ✅ all passed |
| Realtime (Socket.IO) | 2 | 27 | ✅ all passed |
| Private object storage | 1 | 22 | ✅ all passed |
| Email | 1 | 19 | ✅ all passed |
| Campaigns & reports | 2 | 18 | ✅ all passed |
| Ingestion API | 3 | 18 | ✅ all passed |
| Journey engine | 1 | 17 | ✅ all passed |
| Journeys | 1 | 17 | ✅ all passed |
| Audiences | 1 | 15 | ✅ all passed |
| Observability | 2 | 15 | ✅ all passed |
| Audit log | 2 | 10 | ✅ all passed |
| Configuration | 2 | 9 | ✅ all passed |
| Mail delivery | 1 | 8 | ✅ all passed |
| Profile | 1 | 8 | ✅ all passed |
| Sign-in history | 1 | 6 | ✅ all passed |
| Metrics | 1 | 6 | ✅ all passed |
| Staff tools: server status | 1 | 5 | ✅ all passed |
| Database | 1 | 2 | ✅ all passed |
| **Total** | **72** | **1,294** | **✅ all passed** |

### What the tests cover

A few examples of the rules the suites pin down:

- **Never send twice.** A retried journey step reuses its message and its charge, a send that timed out waits for its delivery report instead of going again, and email retries carry the same idempotency key.
- **Never charge twice.** Usage events, refunds and payment fulfilment are idempotent, and refunds for refused sends land exactly once.
- **Identity resolution.** Match rules, merge policies, source authority, conflict detection and the review queue, including merged-away profiles never being messaged.
- **One record per primary key.** New, changed, duplicate and rejected records in streaming and bulk ingestion.
- **Security.** Session and workspace guards, permission sets and overrides, rate-limit keys based on the real client IP, signed Web SDK identify, webhook signature checks, unsubscribe-link signatures, and encrypted provider secrets that are never returned.
- **Email.** DNS records that point only at NXTENGAGE, rollback when DNS setup fails, sender readiness, suppression of unsubscribed, bounced and complaining addresses, automatic pausing on high bounce rates, and refusal of free-mailbox and NXTENGAGE domains.
- **Launch checklist.** Campaigns can't launch with a missing template, an empty journey or a channel that isn't set up.

## Type checks and builds

- Every app and the API are written in **TypeScript in strict mode**.
- Each change is type-checked (`tsc --noEmit`) and built for production (`next build` for the web apps, `nest build` for the API) before it's deployed.

## Browser checks

New screens are tested in **headless Chrome with Playwright** before they ship, against a fake API, so the checks never touch production data. A typical run covers:

- every status a screen can show (for example *Not set up*, *Waiting for DNS*, *Live*, *Paused*, *Off on NXTENGAGE*);
- form validation, save, discard and reload;
- filters and channel switches sending the right API request;
- keyboard and hover readouts on charts, plus table views;
- no horizontal scrolling at a 390-pixel phone width;
- light and dark themes;
- no errors in the browser console.

Recent examples: 50 checks on the Channel Manager, more than 40 on the email setup and the journey Email step, and 19 on the Analytics pages.

## How the screenshots in this repository were made

The screenshots are the real NXTENGAGE app running locally, with its API calls answered by a script that returns invented data for **Northwind Retail**, a made-up brand. Nothing in them comes from a customer, and no production system was used.

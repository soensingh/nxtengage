<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="NXTENGAGE icon: the letter N and a three-bar E on an indigo-to-fuchsia gradient">

# NXTENGAGE

**Customer data, journeys and every channel, in one engagement platform.**

Bring in customer records from anywhere, resolve them into one profile per person,<br>
and reach those people with automated journeys over RCS, Web Push and Email, all billed from one credit wallet.

[![Web app](https://img.shields.io/badge/Web-app-4F46E5)](https://nxtengage.com)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-111111)](#built-with)
[![NestJS 11](https://img.shields.io/badge/NestJS-11-E0234E)](#built-with)
[![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-336791)](#built-with)
[![Tests: 1,294 passing](https://img.shields.io/badge/API%20tests-1%2C294%20passing-2EA44F)](docs/TESTING.md)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-555555)](LICENSE)

[Website](https://nxtengage.com) ·
[Documentation](https://docs.nxtengage.com) ·
[Architecture](docs/ARCHITECTURE.md) ·
[Screens](docs/SCREENS.md) ·
[Report a bug](https://github.com/soensingh/nxtengage/issues/new/choose) ·
[Discussions](https://github.com/soensingh/nxtengage/discussions)

<br>

<img src="assets/hero.png" width="100%" alt="Three NXTENGAGE screens in dark mode: the Channel Manager, a journey that sends an email, waits two days and A/B tests RCS against Web Push with live counts on every step, and the Engagement Analytics dashboard">

</div>

> [!NOTE]
> Every screenshot in this repository shows **Northwind Retail**, a made-up brand. The people, numbers and messages are invented, and no customer data appears anywhere here.

## What it does

Most teams keep customer data in one tool, campaigns in another and each messaging channel in a third. NXTENGAGE puts the whole path in one place: from a raw record arriving over an API to a message that lands, with the delivery report coming back to the same profile.

### Data: one profile per person

- **Ingestion pipelines.** Stream records over a REST API or upload bulk CSV jobs. Every pipeline is checked against your own OpenAPI schema, and each record is stored once per primary key: exact repeats are skipped and changes replace the old version.
- **Data Mesh.** Raw records stay exactly as each source sent them, grouped into Strands, so nothing is lost before you decide how to use it.
- **Data Fabric.** Point-and-click field mappings turn every source into the same canonical shape.
- **Identity resolution.** Match rules and merge rules decide when two records are the same person. Source authority settles which value wins, and anything unclear goes to a **review queue** instead of being guessed.
- **People.** One profile per person with an NXT ID, fixed fields, your own custom fields, and every identity and source that fed it.

### Engage: journeys that send for you

- **Campaigns.** A campaign holds who you're targeting (audiences) and what happens to them (journeys). A launch checklist blocks anything that would fail, such as a send step without a template or a channel that isn't set up.
- **Audiences.** Live segments over fixed and custom fields, counted on demand.
- **Journeys.** A visual canvas with entry, waits, A/B splits, sends and exits. A background engine walks every person through it, and live counts show where people are and what each step sent, delivered and got clicked.
- **Safe by design.** Each journey step sends at most one message per person, even when a send is retried after a timeout, and bounced, unsubscribed or opted-out addresses are never contacted again.

### Channels and content

| Channel | Status | How it works |
|---|---|---|
| **RCS** | Live | Rich cards and buttons in Google Messages, through the customer's Telinfy account. Delivery reports, button taps and replies come back to the message log. |
| **Web Push** | Live | NXTENGAGE's own web SDK and service worker, with a separate key pair for each website and a signed identify call so a visitor can't claim someone else's profile. |
| **Email** | Rolling out | Send from a shared test address straight away, or from your own domain after adding a few DNS records, all set up inside NXTENGAGE. Unsubscribes, bounces and spam complaints are handled automatically. |
| **WhatsApp** | Templates ready | Meta's template flow (categories, languages, header, body, footer and buttons). Sending comes next. |
| **SMS** | Templates ready | India's DLT registration flow: entity ID, headers and template IDs, with a live SMS-part count. Sending comes next. |

- **Content Manager.** Template managers for every channel, including an email builder with drag and drop *or* hand-written HTML, a live desktop and mobile preview, and person fields like `{{firstName}}`.
- **Channel Manager.** Connect and configure every channel in one place, with test sends and a message log you can filter by channel, campaign and journey.

### Analytics, billing and the rest of the platform

- **Analytics.** Data and engagement dashboards: ingestion health, identity resolution, profile quality, and campaign, journey and channel performance. Today they run on clearly labelled sample data while the reporting backend is built.
- **Licenses & NXT credits.** Each workspace runs on a monthly license. Messages are paid from a prepaid **NXT credit** wallet with a full ledger, refunds for failed sends, GST invoices as PDF, and Razorpay checkout.
- **Organizations, workspaces and roles.** Several workspaces per company, and permission sets with per-person overrides.
- **Help & Support.** Customers raise cases and chat live with the support team, with response-time targets, attachments and notifications.

## Screens

<p align="center">
  <img src="assets/screenshots.png" width="100%" alt="Six NXTENGAGE screens: the People directory, the journey builder, a campaign report, the Channel Manager, the drag-and-drop email builder, and Engagement Analytics">
</p>

All 19 screens, in light and dark mode, are in **[docs/SCREENS.md](docs/SCREENS.md)**.

## How it fits together

<p align="center">
  <img src="assets/data-flow.png" width="100%" alt="Data flow: sources, ingestion pipelines, Data Mesh, Data Fabric and identity resolution lead to People; then audiences, campaigns, the journey engine and channels lead to the message log, reports and analytics">
</p>

<p align="center">
  <img src="assets/architecture.png" width="100%" alt="Architecture: sources, edge (Cloudflare, reverse proxy, private network), applications (Next.js apps and the NestJS API with realtime), workers and data stores, and channels and partners, with observability, reliability and security underneath">
</p>

One NestJS API serves a family of Next.js apps (the customer app, sign-in, an internal admin console, a support desk, documentation and the website). Background workers run the journey engine, the ingestion pipeline and scheduled jobs. Everything is self-hosted on virtualized infrastructure behind Cloudflare.

The full write-up, with diagrams for every flow, is in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**:

- [System context](docs/ARCHITECTURE.md#1-system-context) and [applications](docs/ARCHITECTURE.md#2-applications-and-services)
- [The data pipeline and identity resolution](docs/ARCHITECTURE.md#4-the-data-pipeline)
- [The journey engine and idempotent sending](docs/ARCHITECTURE.md#5-engage-campaigns-audiences-and-journeys)
- [Channels](docs/ARCHITECTURE.md#6-channels) and [billing](docs/ARCHITECTURE.md#7-billing-licenses-and-nxt-credits)
- [Security model](docs/ARCHITECTURE.md#9-security-model) and [infrastructure](docs/ARCHITECTURE.md#10-infrastructure-and-operations)

Also: the [data model](docs/DATA-MODEL.md), an [API overview](docs/API.md) and the [test report](docs/TESTING.md).

## Built with

| Layer | Technology |
|---|---|
| **Web apps** | Next.js 16, React 19, Tailwind CSS 4, React Flow (journey canvas), one shared UI package |
| **API** | NestJS 11 (REST + WebSockets), OpenAPI, class-validator, pino structured logs |
| **Data** | PostgreSQL 17 with Prisma 7 (84 models), Redis 8, MinIO object storage |
| **Realtime** | Socket.IO with a Redis adapter |
| **Channels** | Telinfy (RCS, with WhatsApp and SMS to follow), Web Push (VAPID) with NXTENGAGE's own SDK, email sending |
| **Payments** | Razorpay, with PDF invoices generated in-house |
| **Security** | Argon2 password hashing, HTTP-only sessions, AES-256-GCM for stored provider secrets, HMAC signatures |
| **Operations** | Self-hosted virtual machines, Cloudflare, a reverse proxy with TLS, pm2, Docker for data stores, Prometheus, Loki and Grafana, continuous PostgreSQL backups |
| **Quality** | Jest (1,294 API tests across 72 suites), TypeScript strict mode, ESLint, headless-Chrome checks with Playwright |

## Security and privacy

- **Passwords** are hashed with Argon2. Sign-in uses HTTP-only session cookies, with "sign out of every device" and a record of recent sign-ins.
- **Access control.** Organization roles plus permission sets with per-person allow and deny overrides, down to actions like `campaigns.send`, `journeys.publish` and `billing.manage`. Every permission check can be audited.
- **Secrets at rest.** Customers' provider API keys and each website's push keys are encrypted with AES-256-GCM and never shown again after they're saved; only their last four characters are.
- **Signed data.** Web SDK identify calls must carry an HMAC signature from the customer's server, and provider and payment webhooks are verified before they're trusted.
- **Abuse limits.** Per-client-IP rate limits on the API and stricter limits on sign-in and identify.
- **Private network.** Databases are never exposed to the internet, and staff access to infrastructure goes through a VPN with audited, time-limited access.
- **People's choices.** Unsubscribes, opt-outs, hard bounces and spam complaints are recorded per workspace and stop all future sends to that address.

More in the [security model](docs/ARCHITECTURE.md#9-security-model). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Who is NXTENGAGE for?</b></summary>

Marketing and growth teams who want one place for their customer data and their messaging, and data teams who need records from many systems turned into clean, deduplicated profiles. Agencies can run several brands as separate workspaces under one company.
</details>

<details>
<summary><b>How does data get in?</b></summary>

Through the Ingestion API: stream batches of records, check records against the schema without storing them, or create bulk jobs and upload CSV. API access uses OAuth 2.0 client credentials. Websites can also add the Web SDK. The full guide is at [docs.nxtengage.com](https://docs.nxtengage.com).
</details>

<details>
<summary><b>What happens when the same customer arrives from two systems?</b></summary>

Identity resolution compares them using your match rules (for example the same email, or the same phone with the same country code). Clear matches merge into one profile; unclear ones go to the review queue for a person to decide. Where sources disagree on a field, your merge rules and source ranking pick the winner.
</details>

<details>
<summary><b>How is sending paid for?</b></summary>

Each workspace has a monthly license. Every message is paid from a prepaid NXT credit wallet at a per-channel rate, and sends a provider refuses are refunded to the wallet automatically. Licenses, credits and invoices live under **Licenses & Credits**.
</details>

<details>
<summary><b>Can a retried send reach someone twice?</b></summary>

No. Each journey step creates exactly one message per person. A retry after a timeout reuses that message and its charge, and email retries carry an idempotency key so the provider drops a repeat.
</details>

<details>
<summary><b>Are the analytics dashboards real yet?</b></summary>

Not yet. The pages are built and every chart works, but they show labelled sample data until the reporting backend is finished. Campaign reports and per-step journey counts already use real data.
</details>

## Feedback

This repo is the public home of NXTENGAGE's community.

- **Found a bug?** [Open an issue](https://github.com/soensingh/nxtengage/issues/new/choose). The template asks for the details that help most.
- **Have an idea or a question?** Start a thread in [Discussions](https://github.com/soensingh/nxtengage/discussions).
- **Problem with your account, billing or data?** Raise a case under **Help & Support** in the app. Please don't post customer data, API keys or invoice details publicly.
- **Security issue?** See [SECURITY.md](SECURITY.md) and report it privately.

## Why isn't the source code here?

NXTENGAGE is a commercial, closed-source product. This repository is its public home: what it does, how it's built, screenshots, the changelog, bug reports and discussions. The code lives in a private repository, so there's nothing here to build, fork into a product or send code changes to.

If NXTENGAGE looks useful to you, starring this repo helps other people find it.

## License

Copyright (c) 2026 LogicXcel. All rights reserved.

NXTENGAGE is proprietary software. The text, diagrams, screenshots and artwork in this repository may not be copied, modified or redistributed. See [LICENSE](LICENSE) for details.

The Code of Conduct is adapted from the Contributor Covenant 2.1 (CC BY 4.0).

# Changelog

Notable changes to NXTENGAGE are listed here. NXTENGAGE is a hosted platform, so every customer gets each change on the date shown.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- **Email channel.** Send from the NXTENGAGE test sender straight away, or from your own domain after adding a few DNS records, all set up inside NXTENGAGE. Every email carries an unsubscribe link and one-click unsubscribe; bounced, unsubscribed and complaining addresses are never emailed again; and sending pauses by itself if bounces climb.
- **Email step in journeys,** with a template picker, a preview and a test send.
- **Email templates saved to your account,** with a one-time move for templates saved in the browser.

## 2026-11-17

### Added

- **Channel Manager** under Engage: an overview of every channel's status, a page for each of RCS, Web Push, Email, WhatsApp and SMS, and the message log. It replaces Workspaces → Integrations; old links redirect.
- The message log can be filtered by channel.

## 2026-11-16

### Added

- **Content Manager** template managers for Email (drag and drop or HTML, with live desktop and mobile previews), WhatsApp (Meta's template flow) and SMS (India's DLT registration), alongside RCS.
- **Analytics:** Data Analytics (ingestion, identity resolution, profile quality) and Engagement Analytics (campaigns, journeys, channels). The pages currently preview with clearly labelled sample data.

## 2026-11-13

### Changed

- **One record per primary key.** Each source keeps exactly one record per key: exact repeats are skipped and changed records replace the old version, with the outcome counted per pipeline.

## 2026-11-10

### Added

- **Signed identify** for the Web SDK. Linking a browser to a person now needs an HMAC signature from the customer's server, so a visitor can't attach their browser to someone else's profile.
- **Continuous database backups,** with copies kept off the database host.

### Changed

- **Sends are idempotent.** Each journey step sends at most one message per person, with up to three paid tries; a send with no outcome waits for its delivery report instead of going again, and undelivered RCS messages are refunded.
- Scheduled jobs and ingestion processing moved to a dedicated worker machine.

## 2026-11-05

### Added

- **Help & Support:** response-time targets by priority, escalation to an available admin, and in-app notifications for every case update.
- **Notifications bell** with realtime unread counts.

## 2026-11-03

### Added

- **Campaign reports:** people by status, messages sent, delivered, engaged and failed per journey and per channel, button clicks and a daily chart.
- Live counts on every journey step.

## 2026-11-02

### Added

- **Web Push** with NXTENGAGE's own web SDK and service worker, and a separate key pair for each website.
- **The journey engine:** journeys now run when a campaign launches, with entry, sends, waits, A/B splits and exits.
- Channel switches for the whole platform, with monitoring for NXTENGAGE staff.

## 2026-10-21

### Added

- **RCS** through the customer's Telinfy account: connect with an API key, use approved templates, send billed test messages, and get delivery reports, button taps and replies in the message log.
- **Campaigns as containers:** every campaign holds its audiences and journeys, with a launch checklist.

## 2026-08-27

### Added

- **Permission sets** with per-person allow and deny overrides.
- **Licenses & NXT credits:** workspace licenses, a prepaid NXT credit wallet with a full ledger, Razorpay checkout, invoices and refunds.

## 2026-07-29

### Added

- **Sign-in and sessions** shared across every NXTENGAGE app, with roles sending each person to the right place.

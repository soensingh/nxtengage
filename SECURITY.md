# Security policy

## Supported versions

NXTENGAGE is a hosted web platform, so everyone always runs the latest version. Fixes are deployed for everyone at once.

## Reporting a vulnerability

**Please don't report security problems in public issues or discussions.**

Report them privately, either:

- through GitHub's **Report a vulnerability** button on this repository's [Security tab](https://github.com/soensingh/nxtengage/security), or
- by email to **soensingh@gmail.com** with "Security" in the subject.

Helpful details:

- which part of NXTENGAGE is affected (the app, the Ingestion API, the Web SDK, a website snippet, sign-in);
- what you found and what an attacker could do with it;
- steps to reproduce, or a proof of concept;
- whether you've told anyone else.

Please use only accounts and workspaces you own while testing. Don't access, change or delete other people's data, don't send messages to people who haven't agreed to receive them, and don't run load or denial-of-service tests.

## What happens next

- You'll get a reply within a few days confirming the report was received.
- We'll keep you posted while we look into it and work on a fix.
- Once a fix ships, we're happy to credit you in the changelog, if you'd like.

Please give us a reasonable amount of time to fix the issue before you disclose it publicly.

## Scope

In scope: the NXTENGAGE web app and sign-in, the public API (including the Ingestion API and OAuth token endpoint), the Web SDK and its service worker, unsubscribe pages, and the website at https://nxtengage.com.

Out of scope: spam, social engineering, denial-of-service attacks, automated scanner output without a working impact, and problems in third-party services we don't control (such as Cloudflare, Razorpay or messaging providers).

There's no paid bug bounty at the moment.

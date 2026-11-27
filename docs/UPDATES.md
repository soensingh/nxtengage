# Announcing an update

These are the maintainer's steps for recording a product update here once it's live. Commands assume the repo is `soensingh/nxtengage` and that you run them from this repository's folder with the GitHub CLI (`gh`) logged in.

> [!IMPORTANT]
> This repository is public. Never commit source code, builds, database dumps, `.env` files, API keys, webhook URLs, internal hostnames or network addresses, or screenshots that show real customer data. Screenshots must use the demo workspace (Northwind Retail) and invented data.

## 1. Before you start

- [ ] The change is live for every customer.
- [ ] Any new screenshot was taken with demo data only.

## 2. Update the changelog

In `CHANGELOG.md`, rename `## [Unreleased]` to today's date (`## 2026-12-01`), add a fresh empty `## [Unreleased]` above it, and describe each change for the people who use NXTENGAGE, not for engineers.

```sh
git add CHANGELOG.md
git commit -m "Changelog: 2026-12-01"
git push
```

## 3. Refresh screenshots (when screens changed)

Replace the matching files in `assets/screens/` (1680 px wide, framed like the others). If the change affects the hero, collage or diagrams, update `assets/hero.png`, `assets/screenshots.png`, `assets/architecture.png` or `assets/data-flow.png` too.

## 4. Update the write-ups

If the change touches how things work, update `docs/ARCHITECTURE.md`, `docs/DATA-MODEL.md` or `docs/API.md`. After a full test run, refresh the numbers in `docs/TESTING.md` and the tests badge in the README.

## 5. Check before pushing

```sh
grep -rniE "192\.168|10\.[0-9]+\.[0-9]+\.[0-9]+|password|secret=|api[_-]?key=|\.internal\." --include=*.md . || echo "clean"
```

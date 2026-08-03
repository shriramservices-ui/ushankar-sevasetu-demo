# Ushankar SevaSetu — Concept Prototype

A single-file, self-contained clickable prototype (website + separate mobile app shell + client presentation mode) for **Ushankar Charitable & Educational Trust**.

**Live demo:** set after `gh` deploy — see repo Pages settings.

## What this is
- A concept sales prototype, not the Trust's production platform.
- Every donation, receipt, campaign figure, membership record and beneficiary case is **fictional Demo Data**.
- No real payment gateway, bank account, or government filing system is connected.
- No real donor, beneficiary, or financial data is used anywhere.
- `<meta name="robots" content="noindex, nofollow">` is set — this page is not intended to be indexed by search engines.

## Structure
- `index.html` — the entire prototype (website + mobile app + presentation mode), vanilla HTML/CSS/JS, no build step, no dependencies.

## Local preview
Open `index.html` directly in a browser, or serve it with any static file server:
```
npx serve .
```

## How to take this demo down
This is a static GitHub Pages site with no backend, database, or secrets.
- **Quick:** repo Settings → Pages → set Source to "None" (site stops serving immediately, repo stays).
- **Full removal:** delete the repository from GitHub Settings → General → Danger Zone.

## Confirmation
No production data, no real donor/beneficiary/financial information, no payment gateway credentials, and no API keys or secrets of any kind are present in this repository.

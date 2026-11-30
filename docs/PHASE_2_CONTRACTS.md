# Phase 2 — Contracts

Status: built, approved and **live** on houserepair.abacusai.app (deployed 2026-11-29).

## Features
- Homeowner contract workspace: /dashboard/projects/[id]/contract (subscribers only; non-subscribers see an upsell)
  - Start from the clause-pack template or upload your own document
  - Versioned drafts with word-level redline diff, change requests, lock, signing, change orders, print/PDF
- Contractor contract workspace: /cc/[key] (no login; banner on /c/[token] links to it)
- E-signature: SignNow provider with mock mode; 5 included per year, extra e-sign purchase via /api/checkout/esign (Stripe metadata product `esign_extra`, handled in the webhook)
- E-sign counter on subscriber dashboard
- Materials page /m/[key]: list, single download, download-all .zip, expiry
- Account: close flow (/dashboard/account/close) with reasons, records export, 6-month pause, immediate-delete option, email code confirmation; resume from pause; /reactivate
- SA dashboard: Deletion Requests tab (export first, then delete)
- Daily cron (/api/cron/daily) now also runs materials-expiry and account (pause/deletion) jobs

## Owner inputs needed
- SIGNNOW_CLIENT_ID, SIGNNOW_CLIENT_SECRET, SIGNNOW_USERNAME, SIGNNOW_PASSWORD (mock mode until set) — enter in SA Settings → Integrations & Keys → SignNow
- Confirm extra e-sign price ($2.99) and 5 included per year

## Dependencies added
- diff 4.0.4, jszip 3.10.2

## Verification
- Type-check, production build and automated smoke test passed. Deployed to live 2026-11-29.

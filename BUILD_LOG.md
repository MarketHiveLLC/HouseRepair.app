# BUILD_LOG.md — The House Repair App

Living tracker for the build. The spec is [`BUILD_SPEC.md`](BUILD_SPEC.md); owner decisions that change the spec go in [`CHANGELOG.md`](CHANGELOG.md). Phase write-ups are indexed in [`docs/README.md`](docs/README.md).

**Rule:** build phase by phase. No phase starts until the owner gives explicit approval.

_Last updated: 2026-11-29_

---

## 1. Phase status

| Phase | Scope (see BUILD_SPEC §18) | Status | Preview | Live (houserepair.abacusai.app) | Owner approval |
|---|---|---|---|---|---|
| 0 — Foundation | Auth, brand config, Website settings, email, storage, audit log, SA shell | ✅ Done | ✅ | ✅ Deployed | ✅ Approved |
| 1 — Core quoting | Services, request/quote forms, invites, contractor page, AI simplifier, scheduling, comparison, PDFs, Go Ad Free + Stripe, reminders, ads, SA stats + GA | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |
| 2 — Contracts | Contract module, clause packs, change requests, SignNow, materials, cancel/delete | ✅ Done (see `docs/PHASE_2_CONTRACTS.md`) | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |
| SA Integrations & Keys | SA-editable Stripe, SignNow, AdSense, GA4 and daily-job keys (see `docs/SA_INTEGRATIONS.md`) | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Requested by owner |
| 3 — SA communications | Inbox, tags, AI auto-tagging, campaigns, segments, infocards (see `docs/PHASE_3_COMMUNICATIONS.md`) | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |
| 4 — CMS and templates | Full CMS, Theme Editor, email template editor, Template AI agent, 50 clause packs, ad spots (see `docs/PHASE_4_CMS_TEMPLATES.md`) | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |
| 5 — Knowledge | Knowledge Base and Library (see `docs/PHASE_5_KNOWLEDGE.md`) | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |
| 6 — Growth | Contractor Pro, license verification, branded version, business version, lifetime option (see `docs/PHASE_6_GROWTH.md`) | ✅ Done | ✅ | ✅ Deployed 2026-11-29 | ✅ Approved |

Legend: ✅ done · 🟡 in progress / in review · ⏳ waiting · ⛔ blocked / not yet · ⬜ not started

---

**All phases (0–6) are built and live** at https://houserepair.abacusai.app (deployed 2026-11-29). Next step: owner attaches houserepair.app and enters the keys in SA Settings → Integrations & Keys (Stripe, SignNow, AdSense, GA4, daily job secret, optional license-verification vendor).

## 2. Phase 1 — Core quoting

### Delivered (live)
- Home page "What needs fixing?" service grid (26 service tiles); tiles open `/start` with the service preselected.
- Start project with email, state-specific request form, share with contractors (5 free / 10 subscriber, limit shown up front).
- Contractor magic-link page `/c/[token]` (no account): quote form, upload own quote, AI simplifier (contractor approves before homeowner sees it), one-tap decline, license fields.
- Scheduling (3 slots, contractor picks or proposes) with `.ics` files.
- Deterministic side-by-side quote comparison (no AI verdicts).
- Go Ad Free pop-up on the 6th shared project; Stripe Checkout with Stripe Tax; renewal reminders 30/7/1/0 days, 14-day grace, refunds.
- Ads (labeled "Advertisements") only on home, `/start`, `/pricing` and the free-plan dashboard; GA4 only on public marketing pages.
- Basic SA stats.

### Owner inputs still needed (features run in safe/mock mode until set)
All keys are entered by the SA in **SA Dashboard → Settings → Integrations & Keys** (no code or server changes needed).

| Item | Where it goes | Status |
|---|---|---|
| Stripe secret key | SA Settings → Integrations & Keys → Stripe | ⏳ |
| Stripe webhook → `/api/webhooks/stripe`, event `checkout.session.completed` (signing secret) | Stripe dashboard + SA Settings → Stripe | ⏳ |
| SignNow client ID / secret / username / password (Phase 2 e-sign) | SA Settings → SignNow | ⏳ |
| GA4 Measurement ID | SA Settings → Google Analytics | ⏳ |
| AdSense Publisher ID + ad unit slot ID (`/ads.txt` is generated automatically) | SA Settings → Google AdSense | ⏳ |
| Daily job secret + daily scheduled job calling `/api/cron/daily` | SA Settings → Scheduled jobs + scheduler | ⏳ |
| Hourly job calling `/api/cron/sends` (scheduled emails, Phase 3) | Scheduler | ⏳ |
| Inbound email secret (Phase 3) | SA Settings → Integrations & Keys | ⏳ |
| License-verification vendor URL + key (optional, Phase 6) | SA Settings → Integrations & Keys | ⏳ |
| Owner review and approval of Phases 1–6 | — | ✅ |
| Deploy Phases 1–6 to live | houserepair.abacusai.app | ✅ 2026-11-29 |
| Attach custom domain houserepair.app | Owner (GoDaddy DNS) | ⏳ |

### Acceptance criteria (BUILD_SPEC §19) — owner sign-off
- [ ] Project starts with only an email; state form; share with 5 (blocked at 6 free, 10 subscriber)
- [ ] Contractor quotes with no account or declines in one tap; homeowner notified
- [ ] AI simplifier output hidden until contractor approves
- [ ] 6th shared project triggers Go Ad Free; existing projects stay viewable
- [ ] Stripe payment sets 1-year subscription with tax; no auto-renew; reminders 30/7/1/0; 14-day grace then free
- [ ] No ads on contractor, contract, private, email-linked pages, pop-ups or subscriber views

---

## 3. Phase 0 — Foundation (done)
- Brand config in one DB source (SiteSettings / WebsiteSettings); no hardcoded brand strings.
- SA right sidebar → **Website**: front logo + slogan, backend logo + slogan, favicon (each slogan only under its own logo).
- Draft → Preview → Publish with version history and audit log.
- Magic-link auth, password fallback, SA email-code 2FA.
- Roles: HOMEOWNER (default), CONTRACTOR, SUBSCRIBER, SA.
- Uploads to private cloud storage.

---

## 4. Repository workflow
- `main` holds approved work only. Nothing is merged without the owner's review.
- This repo holds documentation only; app source and version history live on Abacus.AI.
- One branch + pull request per documentation change; merged branches are deleted.
- Update this log in the same PR as each phase.
- Never commit secrets. All owner keys are entered in SA Settings → Integrations & Keys.

---

## 5. Decisions log
| Date | Decision | Source |
|---|---|---|
| 2026-11-29 | Name, domain, slogan, colors, logo (Concept 4), address and pricing finalized (spec v1.1) | Owner |
| 2026-11-29 | Build tracked in GitHub repo MarketHiveLLC/HouseRepair.app with BUILD_SPEC, BUILD_LOG and CHANGELOG | Owner |
| 2026-11-29 | Phase 3 (SA communications) approved to build ("begin") | Owner |
| 2026-11-29 | Phases 4, 5 and 6 approved to build ("proceed"); Phase 6 approved after review | Owner |
| 2026-11-29 | Pro defaults: "The House Repair App Pro", $99/year; lifetime option built but off by default ($79) — all SA-editable | Agent default, owner may change |
| 2026-11-29 | SA must control all details: every owner-supplied key/code (Stripe, SignNow, AdSense, GA4, daily job secret) is entered in SA Settings, stored encrypted, masked on display, audit-logged | Owner |
| 2026-11-29 | Phases 1–6 deployed to houserepair.abacusai.app | Owner |

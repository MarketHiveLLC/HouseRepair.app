# BUILD_SPEC.md — The House Repair App

**Document type:** Build specification for an AI app builder (not the README)
**Operator:** MarketHive, LLC
**Status:** APPROVED FOR PLANNING ONLY. Do not build until the owner gives an explicit "build" instruction. Name, domain, logo, colors, slogan, address and pricing are now decided (Section 1).
**Version:** 1.1 (2026-11-29: branding decisions filled in; Website settings for logos and slogans added in Section 1.4)

---

## 0. How to Use This Document

This file tells an AI builder what to build and the recommended way to build it. It is self-contained. Read it in full before writing any code.

Rules for the builder:

1. Build phase by phase (Section 18). Do not start a phase until the owner approves the previous one.
2. Brand values are filled in (Section 1). Remaining placeholders are secrets in Section 20, configured through the platform secret store.
3. When this spec and a later instruction from the owner conflict, the owner's instruction wins. Record the change in `CHANGELOG.md`.
4. Never let AI make a final decision on behalf of a user. AI drafts, explains, tags, and suggests. A human confirms.
5. Keep the UI clean and professional. Emails must look polished and match the theme.

---

## 1. App Name, Domain and Brand (DECIDED)

The values below are final. They are stored in one config source (database `SiteSettings` row, seeded from env) and used everywhere: code, copy, emails, legal pages, env vars and metadata.

| Key | Value |
|---|---|
| App name | **The House Repair App** |
| Primary domain | **houserepair.app** (registered at GoDaddy; connected to Abacus.AI hosting via Manage Domains after the build) |
| Slogan | **Compare. Connect. Contract.** |
| Operator / company | MarketHive LLC |
| Mailing address (CAN-SPAM footer) | MarketHive LLC, 2108 N St Ste N, Sacramento, CA 95816 |
| Owner / first Super Admin email | info.markethiveapp@gmail.com (`SEED_SUPER_ADMIN_EMAIL`; not shown publicly) |
| Public support email | support@houserepair.app (default; owner may change in settings) |
| Pro product name / domain (Phase 6) | TBD (e.g. "The House Repair App Pro") |

### 1.1 Domain notes

- The domain is registered at GoDaddy by the owner. **The builder must not register or transfer domains.**
- After deploy, the owner adds `houserepair.app` in Manage Domains (non-www only; www is served automatically) and verifies it via Entri or manual A records at GoDaddy.
- Mail records (SPF, DKIM, DMARC, MX) are added at GoDaddy during Phase 0 (Section 12.6).
- Any secondary domains added later redirect (301) to houserepair.app.

### 1.2 Implementation requirement

All brand strings (name, slogans, logos, support email, address) must come from one config source. Changing any of them later must not require code edits.

### 1.3 Logo and colors

- **Chosen logo:** Concept 4, "Compare Quotes House": a navy house outline with a chimney, two side-by-side quote cards (one orange, one navy) and an orange checkmark badge. The concept image is a raster draft; before launch it gets a cleanup pass into a 512×512 square mark, a 1200×300 horizontal logo, simplified 32×32 and 180×180 favicons, and an SVG version.
- **Brand colors (from the logo):** Orange **#D25E11** (primary / accent), Navy **#112344** (secondary / text / headers). Supporting neutrals and the font are chosen in the Theme Editor (Section 13.3) and must pass the WCAG AA contrast check.
- The slogan is **not** part of the logo image. It is rendered as live text under the logo (Section 1.4).

### 1.4 Website settings: logos and slogans (SA-editable)

The Super Admin can change the logos and slogans at any time without code edits.

**Location:** SA dashboard (backend) → **right sidebar** → **"Website"** settings. These fields appear only on the Website settings page, not on other settings pages or tabs.

**Fields on the Website settings page:**

| Field | Purpose | Default | Notes |
|---|---|---|---|
| Front page logo | Top-left logo in the public site header | Concept 4 horizontal logo | Upload PNG or SVG. Guidance shown: horizontal 1200×300, square 512×512 |
| Front page slogan | Text shown directly under the top-left front page logo | Compare. Connect. Contract. | Text box, max ~60 characters, live preview. Leave blank to hide |
| Backend logo (small) | Smaller logo at the top of the SA dashboard | Concept 4 square mark | Upload PNG or SVG. Guidance shown: square 512×512 (rendered small) |
| Backend slogan | Text shown directly under the backend logo | Compare. Connect. Contract. | Separate text box from the front page slogan, max ~60 characters, live preview. Leave blank to hide |
| Favicon | Browser tab icon and Apple touch icon | From Concept 4 mark | Guidance shown: 32×32 and 180×180 |

**Display rules:**

- Front page slogan renders under the top-left logo in the public site header only. It does not appear on contractor pages, private documents or emails unless the SA later chooses to add it to the email template.
- Backend slogan renders under the backend logo in the SA dashboard only.
- The two slogans are independent: editing one does not change the other.
- Each logo slot has a "Restore default" action.
- Changes follow the CMS workflow (Draft → Preview → Publish), with version history and an audit log entry (Sections 13.3 and 13.8).
- Logo uploads are stored in private storage and served via the app; image alt text defaults to "The House Repair App".

---

## 2. Product Summary

The House Repair App helps homeowners get clear, comparable quotes from contractors, then move to a contract and signature, all from one place.

The homeowner picks a service (for example, roofing). A state-specific request form loads with their details. They review it, share it with up to 5 contractors (10 for subscribers), and each contractor gets one email with one button. The contractor fills a matching quote form or uploads their own quote. The homeowner compares quotes side by side, schedules visits, and (as a subscriber) moves into a contract, requests changes, and signs.

### 2.1 Core promise to contractors

Contractors should feel *relieved* when a homeowner uses The House Repair App:

- Clear, complete requests.
- No account, no fees, no app download. Every invite email states: **"No account or fees required."**
- One button per email.
- They can use their own quote and contract forms.
- Highlight-to-request changes instead of long email threads.
- One-tap decline.
- Free AI proposal simplifier.
- Free signed copies and a 30-day download page.

### 2.2 Design principles

1. Authoritative, maintained data (templates, state clause packs with "last reviewed" dates).
2. Deterministic verification. Comparisons and statuses come from data, not AI opinion.
3. Persistent state. Every project, version, and status change is saved.
4. Traceability. Audit logs for sends, exports, edits, and admin access.
5. No AI verdicts without human confirmation.

---

## 3. Recommended Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js (App Router), TypeScript | Server components + route handlers |
| Database | PostgreSQL via Prisma | Own database. Do not share with any other app. |
| Hosting | Abacus.AI platform hosting | Use platform preview and deploy |
| Payments | Stripe Checkout + Stripe Tax (automatic tax) | One-time annual payment, no auto-renew |
| E-signature | SignNow API (existing provider, ~$1 per signature) | Behind a swappable `SignatureProvider` adapter |
| Email (send and receive) | Abacus.AI platform email, same pattern as the owner's other Abacus.AI app | Needs domain mail records and inbound routing (Section 12.6) |
| LLM | Abacus.AI LLM APIs | No separate LLM key needed |
| File storage | Abacus.AI hosted cloud storage | Private bucket, signed URLs |
| PDF generation | Server-side HTML → PDF (platform PDF API / Playwright) | Read-only finals |
| Analytics | Google Analytics 4, public pages only | Data pulled into SA dashboard |
| Ads | Google AdSense first, then SA-managed ad spots | Public/free surfaces only |
| License verification | Later phase: third-party API (e.g., TradesAPI, LicenseLayer, VerifiedFast, PermitIntel) | Behind `LicenseVerifier` adapter |

### 3.1 Adapters (swappable providers)

Build provider-neutral interfaces so vendors can be changed without touching business logic:

- `SignatureProvider` — `createEnvelope`, `getStatus`, `downloadSigned`, `cancel`, webhook handler. First implementation: SignNow.
- `EmailProvider` — `sendTransactional`, `sendMarketing`, `receiveInbound`, tracking events.
- `LicenseVerifier` — `verify(state, licenseNumber, name)`. Stub in Phase 1.
- `AdProvider` — `adsense` or `custom`, chosen by SA toggle.

---

## 4. User Roles

### 4.1 Homeowner

- One property per account. One email per account. No co-owners (a later business version adds those).
- **Free users:** access by emailed magic link.
- **Dashboard login:** email + password is available as a fallback for anyone who sets a password.
- Free tool use: up to **5 projects shared** per email (counted when a project is shared with contractors).
- **Subscribers:** unlimited projects, contract module, e-sign allowance, ad-free.

### 4.2 Contractor

- **No account and no payment, ever.** Access is by magic link only.
- The app remembers contractor details by email and pre-fills them next time.
- Receives transactional emails only unless they opt in to marketing.

### 4.3 Super Admin (SA)

- The owner is the first SA at launch (seeded from env `SEED_SUPER_ADMIN_EMAIL`).
- SAs can add other SAs through an invite form: name, email, a password generator button, and a "Send invite email" button.
- 2FA: a one-time code sent by email at every login.
- By default, SAs **cannot** view users' private documents (Section 13.7).

---

## 5. Services and Template Library

### 5.1 Services

- 25+ of the most common home services, grouped into categories, available in all 50 states.
- The SA AI agent proposes the starting list. The SA approves it.
- Suggested starting categories (SA can edit): Exterior (roofing, siding, gutters, windows, doors, painting–exterior, fencing, decks), Interior (painting–interior, flooring, drywall, cabinets/countertops, kitchen remodel, bathroom remodel), Systems (HVAC, plumbing, electrical, water heater, insulation), Outdoor (landscaping, tree service, concrete/driveway, pest control), General (handyman, general contractor/additions).

### 5.2 Template structure

| Template type | Count | Scope |
|---|---|---|
| Request form | 1 per service (25+) | Nationwide |
| Quote form | 1 per request form, generated to match | Nationwide |
| Contract body | 1 per service (25+) | Nationwide |
| State clause pack | 50 (one per state) | Merges automatically into the contract body |

- Each state clause pack shows a **"Last reviewed" date**.
- Contract = contract body for the service + clause pack for the property's state, merged at generation time.

### 5.3 Template workflow

1. The SA AI agent drafts templates from public state law references and common industry quote/contract structures.
2. Drafts are saved with status **Ready**.
3. The SA reviews and **bulk-publishes with one click**.
4. Settings (both default **OFF**, SA can turn ON):
   - "SA approval required before publish"
   - "Show 'starting template' disclaimer"
5. No attorney review is required by the system. Contractors may replace templates with their own forms, and either party may request changes.

Template statuses: `Draft` → `Ready` → `Published` → `Archived`. Each publish creates a version.

---

## 6. Homeowner Flow

1. Landing page → choose a service tile (or search).
2. Enter email (and state/ZIP and property address). A project can start with email only. If the user subscribes right away, they create a password.
3. The state-specific request form loads, pre-filled with their info.
4. The homeowner reviews and edits the form online (forms are filled online only).
5. Click **"Share with Contractors"**. Enter contractor emails. The limit is shown up front: **"Up to 5 contractors (10 with Go Ad Free)."**
6. Send. Each contractor gets an invite email.
7. Track status per contractor: Invited, Viewed, Declined, Quote submitted, Visit scheduled.
8. Compare quotes in a side-by-side table.
9. Subscribers: start a contract with a chosen contractor (Section 8).
10. Finished items become read-only PDFs for download and print.

### 6.1 Limits

| Item | Free | Subscriber |
|---|---|---|
| Projects shared | 5 per email (lifetime of free plan) | Unlimited |
| Contractors per project | 5 | 10 |
| Contract module | No | Yes |
| E-signatures included | 0 | 5 per year (SA-settable), more purchasable |
| Ads | Yes (public/free dashboard only) | No |

On the **6th** project attempt, show the "Go Ad Free" pop-up (Section 10). Existing projects stay viewable.

### 6.2 Quote comparison

- Deterministic side-by-side table built from contractor-confirmed fields only: total price, deposit, payment schedule, start date, duration, warranty, materials/brand, permits included, insurance, license on file, cleanup, notes.
- Uploaded quotes the AI has simplified appear only after the contractor approved the simplified fields.
- No "best quote" verdict from AI. The table may highlight lowest price and longest warranty as plain data facts.

### 6.3 Scheduling

- The homeowner offers **3 time slots**.
- The contractor picks one or proposes another time.
- On confirmation, both receive an `.ics` calendar file by email.

---

## 7. Contractor Flow

1. Receives an invite email with one button: **"View Request"** and the line **"No account or fees required."**
2. Lands on the review page (magic link). Sees the full request.
3. Options:
   - **Submit quote** using the matching quote form, or
   - **Upload own quote** (PDF, Word, JPG, PNG, HEIC; max 25 MB per file, max 10 files), and optionally run the **AI simplifier**, or
   - **Decline** with one tap and an optional reason. The homeowner is notified.
4. Required contractor fields: name, business name, email, phone.
5. License: license number plus license image upload, or check **"Can't upload license image"**. (Later phase: API verification and a "Verified" badge.)
6. Pick a visit slot or propose one.

### 7.1 AI proposal simplifier

- Free for contractors. Up to **3 uses per project**.
- Reads the uploaded quote and fills the structured quote fields.
- The contractor reviews, edits, and **approves** before anything is shown to the homeowner.
- The original upload is always kept and viewable.


---

## 8. Contract Module (Subscribers)

### 8.1 Starting a contract

- Only the **homeowner** can start a contract, and only with a contractor on that project.
- Source options:
  1. **Upload the contractor's own agreement.** This is the default option, controlled by an SA on/off toggle (`contract.allowOwnAgreement`, default ON).
  2. Generate from the template library (service contract body + state clause pack, pre-filled from project and quote data).

### 8.2 Change requests

- Either party can **highlight text** and open a pop-up to request a change (with comment and suggested wording).
- Change request statuses: `Requested`, `Accepted and incorporated`, `Declined`, `Under discussion`.
- AI explains each change request in plain language (subscribers). The explanation is labeled "AI explanation" and is informational only.

### 8.3 Versions and locking

- Every edit creates a new version. Versions can be compared (diff view).
- When both parties mark ready, the final version is **locked**.
- Any change after locking **cancels the pending signature** and creates a new version.
- Signed **change orders** are supported after signing, using the same flow.

### 8.4 Signing options

Either party can choose or request a method. The other party confirms.

| Method | Flow | Statuses |
|---|---|---|
| Electronic | SignNow envelope via `SignatureProvider` | Sent, Viewed, Partially signed, Completed, Canceled, Declined |
| In person | Print → sign on paper → upload scan/photo | Ready, Marked signed in person, Signed copy uploaded |
| Handle outside the app | No signing in app | Marked handled outside |

The app **never claims to verify** in-person signatures.

### 8.5 E-sign allowance

- Default: **5 e-signature envelopes per subscriber per year** (SA setting `esign.includedPerYear`).
- Extra signatures can be purchased via Stripe (SA sets price, `esign.extraPrice`).
- Usage counter shown on the homeowner dashboard.

---

## 9. Materials Package

After a contract is accepted (signed or marked handled):

- Each party gets **their own link**, valid **30 calendar days** from acceptance.
- Reminder email before expiry (default 5 days before, SA-settable).
- A signed copy added later gives a fresh 30-day window.
- Items download individually and with **"Download all"** (ZIP).
- Free for both parties. Includes: request, quote(s), contract final PDF, signed copy, change orders, schedule, uploaded files.

---

## 10. Monetization

### 10.1 Subscription ("Go Ad Free")

| Setting | Default | Editable by SA |
|---|---|---|
| Price | $19.95 per year | Yes |
| Billing | One-time annual payment via Stripe Checkout, Stripe Tax on | — |
| Auto-renew | **None** | — |
| Renewal reminders | 30, 7, 1 days before, and on expiry day | Yes |
| Grace period | 14 days, then revert to free | Yes |
| Refund window | 14 days, only if no contract was sent | Yes |
| Trial | None | — |
| One-time (lifetime) purchase option | **Not at launch.** Launch with the one-time annual payment only; revisit in Phase 6 | — |

### 10.2 "Go Ad Free" button and pop-up

Visible in header (for free users) and triggered on the 6th project. Pop-up shows: fee, what's included (unlimited projects, 10 contractors per project, contract module, 5 e-signatures/year, AI change explanations, no ads), refund summary, terms link, **"Join Now"** → Stripe Checkout, and **"Maybe later"**.

### 10.3 Ads

- Phase 1: **Google AdSense**. SA toggle later switches to **custom SA-managed ad spots** (image, link, schedule, placement).
- Allowed: public pages, knowledge base, free homeowner dashboard.
- **Never:** emails, pop-ups, contractor pages, contract pages, any private document page, subscriber views.
- Every ad unit labeled **"Advertisements"**. No placement next to buttons or form fields.
- Privacy policy must disclose ads and cookies. Show a cookie/consent banner where required.

---

## 11. Account Cancel, Delete, and Reactivate

- Subscription ends immediately on account deletion (no refund unless inside refund rules).
- **"We're sorry to see you go!"** page includes:
  - Exit reason form: Too expensive / Project done / Hard to use / Found another option / Other, plus comments.
  - **"Download my records"** (ZIP).
  - **"Pause instead"** (no reminders or marketing for 6 months).
  - Checkbox: **"Delete my data immediately."**
- Confirmation email with a reactivation link. Reactivation is available for **90 days** on request.
- Records are kept **1 year** after unsubscribing, then flagged for the SA to delete manually.
- SA **Deletion Request Queue** shows immediate-deletion requests and flagged records, with "Delete" and "Export first" actions. All deletions logged.
- Contractor info is kept for marketing until they unsubscribe or request deletion.

---

## 12. Email System

### 12.1 Email link rules

- **One action button per email.** The button opens a review page. Clicking a link never finalizes anything by itself.
- Links are tokenized, revocable, expire (default 30 days; SA-settable), contain **no PII in the URL**, and the pages are `noindex`.
- Sensitive actions (sign, accept contract, delete account, download records) require a 6-digit email code.
- An expired link shows a **"Send me a new link"** button.
- No third-party ads on any page reached from an email link.

### 12.2 Transactional email catalog

| # | Email | Trigger | Recipient | Key merge fields | Button |
|---|---|---|---|---|---|
| T1 | Magic link | Login / start project | Homeowner or contractor | name, link expiry | Open The House Repair App |
| T2 | Login code (2FA / sensitive action) | Login, sensitive action | Any | code, expiry | — (code only) |
| T3 | Contractor invite | Project shared | Contractor | homeowner first name, service, city/state, due date, "No account or fees required." | View Request |
| T4 | Contractor viewed | First view | Homeowner | contractor business | View Project |
| T5 | Contractor declined | Decline | Homeowner | contractor business, reason | View Project |
| T6 | Quote submitted | Quote submitted | Homeowner | contractor, total | Compare Quotes |
| T7 | Quote reminder | X days no response (SA setting) | Contractor | service, due date | View Request |
| T8 | Visit slots offered | Homeowner offers slots | Contractor | 3 slots | Pick a Time |
| T9 | Visit confirmed | Slot picked | Both | date/time, address (homeowner-approved), .ics attached | View Details |
| T10 | New time proposed | Contractor proposes | Homeowner | proposed time | Review Time |
| T11 | Contract started | Homeowner starts | Contractor | service, homeowner | Review Contract |
| T12 | Change requested | New change request | Other party | clause excerpt | Review Change |
| T13 | Change status updated | Status change | Requester | new status | Review Change |
| T14 | Contract ready to sign | Locked | Both | method | Review & Sign |
| T15 | Signature canceled | Post-lock change | Both | reason | Review Contract |
| T16 | Contract completed | All signed / marked | Both | — | Open Materials |
| T17 | Materials expiring | N days before expiry | Each party | expiry date | Download Materials |
| T18 | Subscription receipt | Stripe payment | Homeowner | amount, expiry date | View Account |
| T19 | Renewal reminder | 30/7/1/0 days | Homeowner | expiry date, price | Renew |
| T20 | Grace period / reverted | Grace start / end | Homeowner | grace end date | Renew |
| T21 | Account deleted / paused | Exit flow | Homeowner | reactivation deadline | Reactivate |
| T22 | Refund processed | Refund | Homeowner | amount | View Account |
| T23 | SA invite | SA invites SA | New SA | inviter | Set Up Account |
| T24 | Support access request | User grants access | SA | user, scope, expiry | View (logged) |
| T25 | Upsell at 6th project | Limit reached | Homeowner | price | Go Ad Free |

All transactional emails use the global email template (Section 13.4) and include sender identity, support contact, and the mailing address.

### 12.3 Gmail-style inbox (SA)

A real inbox so the SA can run business through the app.

- **Three panes:** folder/label list | message list | reading pane.
- **Folders:** Inbox, Sent, Drafts, Scheduled, Templates, Trash.
- **Labels/tags like Gmail:** colored, multi-label per thread, filter by label.
- **AI auto-tagging:** applies **State** and **Service** tags. Source order: (1) the sender's record in the app, (2) the email content. AI tags are marked "auto" and the SA can remove or change them. SA can create custom tags.
- **Compose:** rich text, merge fields, attachments, from-address picker, schedule send, test send.
- **Stats:** delivered, opened, clicked, bounced, unsubscribed per message/campaign.
- **Unsubscribe and suppression list** honored automatically.

### 12.4 Marketing and segments

- **Segments** = saved filters on role, state, service, plan, tags, infocard groups, consent status.
- Marketing sends go only to opted-in contacts. Transactional and marketing streams are kept separate (separate sender addresses and suppression logic).
- CAN-SPAM footer: The House Repair App, MarketHive, LLC, `2108 N St Ste N, Sacramento, CA 95816`, unsubscribe link.
- Signup includes a marketing opt-in checkbox, **unchecked by default**.

### 12.5 Sender settings

SA settings form: one text box per sender with a fixed **"@houserepair.app"** suffix. Defaults: `notifications@`, `support@`, `news@`, `billing@`, `noreply@`. Each has a display name.

### 12.6 Email infrastructure requirements

- Send and receive through the Abacus.AI platform email, configured the same way as the owner's other Abacus.AI app.
- Domain mail records required on `houserepair.app`: SPF, DKIM, DMARC, and MX/inbound routing for the real inbox.
- Inbound messages are stored as threads linked to known users by email address.
- Bounce and complaint events update the suppression list.


---

## 13. Super Admin Console

### 13.1 Dashboard (stats)

Date filters (today, 7d, 30d, 90d, YTD, custom). Metrics:

- Homeowners, contractors, subscribers (new and total), revenue (subscriptions, extra e-signs, refunds).
- Emails sent by type, delivery/open rates.
- Projects by service category and by state (table + map).
- Contracts accepted; e-sign vs in-person vs outside-app.
- Conversion rates: free → paid, invite → quote, quote → contract.
- Google Analytics 4 data (sessions, users, top pages, sources) pulled in via GA Data API.

### 13.2 Infocards and groups ("chunking")

- Each homeowner and contractor shown as a rounded-corner, business-card / v-card style **Infocard**: name, email, phone, state, service(s), plan, status, tags, notes.
- The SA can **drag Infocards into custom groups** for marketing. Groups are usable as segments.
- Search and filter across Infocards.

### 13.3 CMS and Theme Editor

Everything public-facing is editable without code:

- Front page sections, category tiles, service forms, contract templates, pop-up text, legal pages (Terms, Privacy, Refund, Cookie), footer, navigation, SEO (titles, descriptions, OG images), and UI labels.
- **Theme Editor:** colors, fonts, buttons, corner radius, with an automatic **contrast check** (WCAG AA warning). The theme also applies to emails. Logos, favicon and slogans are managed on the **Website** settings page (Section 1.4). Default brand colors: orange #D25E11, navy #112344.
- Workflow for all CMS content: **Draft → Preview → Publish**, with version history, rollback, and audit log.

### 13.4 Global email templates (SA only)

- Header/footer layout and each transactional email body are editable.
- Merge fields picker, live preview, test send, version restore.
- **Locked required elements** that cannot be removed: unsubscribe link (marketing), mailing address, sender identity, the single action button on transactional emails.

### 13.5 Template AI agent

- Drafts request forms, quote forms, contract bodies, and state clause packs (Section 5.3).
- Proposes the service list.
- All output saved as `Ready` for SA review and bulk publish.

### 13.6 Users and SAs

- Search users, view status, resend links, revoke links, mark spam.
- Add SA form: name, email, password generator, "Send invite email".
- Email list: searchable, CSV export, shows consent status and source.
- Deletion Request Queue (Section 11).

### 13.7 Privacy and support access

- SAs cannot open private documents (requests, quotes, contracts, uploads) by default.
- A user can grant **support access** (scope + expiry, default 72 hours) from their account. All SA views during access are logged and visible to the user.

### 13.8 Audit log

Logs: email sends, exports, CMS/template edits and publishes, settings changes, SA logins, support access views, deletions, refunds. Filterable and exportable.

### 13.9 Settings list (SA-editable)

| Key | Default |
|---|---|
| `plan.price` | 19.95 USD/year |
| `plan.reminderDays` | 30, 7, 1, 0 |
| `plan.graceDays` | 14 |
| `plan.refundDays` | 14 (only if no contract sent) |
| `free.projectLimit` | 5 |
| `free.contractorsPerProject` | 5 |
| `paid.contractorsPerProject` | 10 |
| `esign.includedPerYear` | 5 |
| `esign.extraPrice` | TBD by SA |
| `contract.allowOwnAgreement` | ON |
| `templates.requireApproval` | OFF |
| `templates.showDisclaimer` | OFF |
| `ai.simplifierUsesPerProject` | 3 |
| `links.expiryDays` | 30 |
| `materials.windowDays` | 30 |
| `materials.reminderDaysBefore` | 5 |
| `quote.reminderDays` | 3 |
| `ads.provider` | adsense |
| `ads.enabled` | ON |
| `account.reactivationDays` | 90 |
| `account.retentionDays` | 365 |
| `account.pauseMonths` | 6 |
| `support.accessHours` | 72 |
| `uploads.maxFileMB` / `uploads.maxFiles` | 25 / 10 |
| Sender addresses | notifications@, support@, news@, billing@, noreply@ |
| `website.frontLogo` | Concept 4 horizontal logo |
| `website.frontSlogan` | Compare. Connect. Contract. |
| `website.backendLogo` | Concept 4 square mark |
| `website.backendSlogan` | Compare. Connect. Contract. |
| `website.favicon` | From Concept 4 mark |

---

## 14. Data Model (entities and key statuses)

Prisma models (names indicative; builder may refine):

| Entity | Key fields | Statuses / notes |
|---|---|---|
| `User` | id, email (unique), role (HOMEOWNER, SA), name, phone, passwordHash?, marketingOptIn, consentAt | ACTIVE, PAUSED, DELETED_PENDING, DELETED |
| `Property` | userId (1:1), address, city, state, zip | One per homeowner |
| `Subscription` | userId, startAt, expiresAt, graceEndsAt, stripePaymentId, amount, tax | ACTIVE, GRACE, EXPIRED, REFUNDED, CANCELED |
| `Contractor` | email (unique), name, business, phone, licenseNumber, licenseState, licenseImageId?, cantUploadLicense, verified (later), marketingOptIn | ACTIVE, UNSUBSCRIBED, DELETED |
| `ServiceCategory` / `Service` | name, slug, order, active | — |
| `Template` | type (REQUEST, QUOTE, CONTRACT_BODY, STATE_CLAUSE), serviceId?, state?, schema/body, version, lastReviewedAt | DRAFT, READY, PUBLISHED, ARCHIVED |
| `Project` | homeownerId, serviceId, state, requestData (JSON), requestTemplateVersion, sharedAt | DRAFT, SHARED, QUOTING, CONTRACTING, COMPLETED, ARCHIVED |
| `ProjectInvite` | projectId, contractorId, tokenId | INVITED, VIEWED, DECLINED (reason), QUOTED, SCHEDULED |
| `Quote` | inviteId, fields (JSON), uploads[], aiSimplifiedFields, contractorApprovedAt | DRAFT, SUBMITTED, WITHDRAWN |
| `AppointmentOffer` | projectId, inviteId, slots[3], chosenSlot, proposedSlot | OFFERED, CONFIRMED, COUNTER_PROPOSED, CANCELED |
| `Contract` | projectId, contractorId, source (UPLOAD, TEMPLATE), currentVersionId, lockedAt, signingMethod | DRAFTING, LOCKED, SIGNING, SIGNED, HANDLED_OUTSIDE, CANCELED |
| `ContractVersion` | contractId, number, body/fileId, createdBy | — |
| `ChangeRequest` | contractVersionId, anchor (text range), comment, suggestedText, aiExplanation, requestedBy | REQUESTED, ACCEPTED_INCORPORATED, DECLINED, UNDER_DISCUSSION |
| `SignatureEnvelope` | contractId, provider, providerId | SENT, VIEWED, PARTIAL, COMPLETED, CANCELED, DECLINED |
| `InPersonSignature` | contractId, uploadId | READY, MARKED_SIGNED, COPY_UPLOADED |
| `ChangeOrder` | contractId, body, signing fields | same as contract signing |
| `EsignLedger` | userId, year, used, purchased | — |
| `MaterialsPackage` | contractId, party, tokenId, expiresAt | ACTIVE, EXPIRED |
| `File` | ownerType, ownerId, storageKey, mime, sizeBytes, sha256 | — |
| `AccessToken` (magic links) | hash, subjectType, subjectId, purpose, expiresAt, revokedAt, usedAt | — |
| `EmailCode` | email, codeHash, purpose, expiresAt | — |
| `EmailMessage` / `EmailThread` | direction, from, to, subject, body, folder, scheduledAt, stream (TRANSACTIONAL/MARKETING) | QUEUED, SENT, DELIVERED, OPENED, BOUNCED, FAILED |
| `Tag` / `ThreadTag` | name, color, type (STATE, SERVICE, CUSTOM), auto (bool) | — |
| `Segment` | name, filter (JSON) | — |
| `InfocardGroup` / `InfocardGroupMember` | name, order | — |
| `Suppression` | email, reason | — |
| `ExitSurvey` | userId, reason, comments | — |
| `DeletionRequest` | userId, requestedAt, immediate | PENDING, EXPORTED, DONE |
| `SupportAccessGrant` | userId, scope, expiresAt | ACTIVE, EXPIRED, REVOKED |
| `CmsPage` / `CmsVersion` | key, content, status | DRAFT, PUBLISHED |
| `Theme` / `ThemeVersion` | tokens (JSON), logoFileId, faviconFileId | DRAFT, PUBLISHED |
| `EmailTemplate` / `EmailTemplateVersion` | key, subject, body, lockedBlocks | DRAFT, PUBLISHED |
| `AdSpot` | placement, image, url, startAt, endAt | ACTIVE, PAUSED |
| `Setting` | key, value (JSON) | — |
| `AuditLog` | actorId, action, entity, entityId, meta, ip, at | — |

Counting rule: `free.projectLimit` counts projects with `sharedAt` not null, per homeowner email.

---

## 15. Screen Inventory

### 15.1 Public

Home (hero, service tiles, how it works, for contractors section), Service landing pages (SEO), Pricing / Go Ad Free, For Contractors, Knowledge Base (later), Terms, Privacy, Refund Policy, Cookie Policy, Contact, Login (magic link / password).

### 15.2 Homeowner

Start project (email + service + address), Request form editor, Share with Contractors, Project dashboard (contractor status list), Quote comparison table, Scheduling (offer 3 slots), Contract workspace (versions, highlights, change requests, AI explanations), Signing method chooser, Materials page, Account (plan, e-sign counter, password, marketing consent, support access, download records), Go Ad Free pop-up, Cancel/delete flow ("We're sorry to see you go!"), Reactivation page.

### 15.3 Contractor (magic link, no account)

Request review, Quote form, Upload own quote + AI simplifier review, Decline (one tap + optional reason), Pick/propose visit time, Contract review + change requests, Signing, Materials page, Expired link page, Email preferences.

### 15.4 Super Admin

Login + email code, Dashboard, Infocards board, Users, Contractors, Email list, Inbox (three-pane), Compose/Campaigns, Segments, Tags, Templates library (Ready queue + bulk publish), Template AI agent, State clause packs, CMS pages, **Website settings (logos + slogans, in the right sidebar)**, Theme Editor, Email Templates, Ads (AdSense / custom spots), Settings, Sender settings, Deletion queue, Support access log, Audit log, SA management.

---

## 16. Permissions Matrix

| Action | Homeowner (free) | Homeowner (subscriber) | Contractor | Super Admin |
|---|---|---|---|---|
| Create/share project | Yes (5 limit) | Yes | No | No |
| Invite contractors | Up to 5 | Up to 10 | No | No |
| Submit/decline quote | No | No | Own invites | No |
| Use AI simplifier | No | No | Yes (3/project) | No |
| Start contract | No | Yes | No | No |
| Request changes / sign | No | Yes | Yes (on contracts started with them) | No |
| AI change explanations | No | Yes | View only | No |
| View materials | Own | Own | Own | No (unless support access) |
| See ads | Yes (dashboard/public) | No | No | No |
| View private documents | Own | Own | Own | Only with user-granted support access (logged) |
| Edit CMS/theme/templates/settings | No | No | No | Yes |
| Send marketing | No | No | No | Yes |
| Delete records | Request own | Request own | Request own | Yes (queue, logged) |

---

## 17. Security, Privacy, and Compliance

- Magic-link tokens: random 32+ bytes, stored hashed, single-purpose, revocable, expiring.
- Email codes: 6 digits, 10-minute expiry, rate limited.
- No PII in URLs. Private pages `noindex, nofollow`. No GA or ad scripts on private pages.
- Files in private storage, served via short-lived signed URLs. Virus/malware scanning on upload if available. HEIC converted to JPG for preview.
- Rate limiting on invites, logins, and uploads. Basic bot protection on public forms.
- CAN-SPAM compliance for marketing; honor unsubscribes within the app immediately.
- Privacy policy discloses: data collected, ads/AdSense cookies, GA, e-sign provider, retention (1 year), deletion rights.
- The app is not a party to contracts and gives no legal advice. Templates are starting points. (Disclaimer display is controlled by `templates.showDisclaimer`.)
- Accessibility target: WCAG 2.1 AA.

---

## 18. Build Phases

Build in order. Each phase ends with a demo and owner approval.

| Phase | Scope |
|---|---|
| **0 — Foundation** | Project setup, Postgres + Prisma, auth (magic link, password fallback, SA email-code 2FA), roles, settings table, theme tokens, Website settings (front page logo + slogan, backend logo + slogan, favicon), global email template, email send/receive infrastructure, file storage, audit log, brand config from placeholders |
| **1 — Core quoting** | Service library (seeded, AI-proposed list, SA approve), request/quote templates, projects, contractor invites, contractor page (quote, upload, decline, license), AI simplifier, scheduling + .ics, deterministic comparison table, read-only PDFs, Go Ad Free pop-up + Stripe Checkout + Stripe Tax, renewal reminders and grace, refunds, AdSense placements, basic SA stats + GA |
| **2 — Contracts** | Contract module (upload own / template), state clause pack merge, highlight change requests, AI explanations, versions + locking, SignNow adapter, in-person and outside-app methods, change orders, e-sign allowance + extra purchase, materials package, cancel/delete/pause/reactivate, deletion queue |
| **3 — SA communications** | Gmail-style inbox, labels/tags, AI State/Service auto-tagging, compose/schedule/test send, stats, suppression, segments, infocards + drag groups, email list + CSV, sender settings, marketing streams |
| **4 — CMS and templates** | Full CMS (Draft/Preview/Publish, versions, rollback), Theme Editor + contrast check, email template editor with locked blocks, Template AI agent, 50 state clause packs with "last reviewed", bulk publish, custom ad spots toggle |
| **5 — Knowledge** | Knowledge Base with search, Knowledge Library articles |
| **6 — Growth (later)** | Contractor B2B "Pro" (name and domain TBD): dashboard, saved profile/license, quote templates, pipeline, Verified badge; license verification API; contractor-offered branded homeowner version; business version for flippers (multiple properties, co-owners); revisit a one-time (lifetime) purchase option |

---

## 19. Acceptance Criteria (by phase)

**Phase 0**
- Changing the app name or domain in settings updates header, emails, legal pages, and metadata with no code edits.
- From the SA dashboard right sidebar → Website, the SA can replace the front page logo and backend logo and edit the two slogans; the front page slogan shows under the top-left public logo and the backend slogan shows under the backend logo, each only in its own place.
- Magic links expire, can be revoked, and contain no PII. SA login requires an email code.
- A test email sends from `notifications@houserepair.app` and an inbound reply lands in the database.

**Phase 1**
- A homeowner can start a project with only an email, fill the state-specific form, and share it with 5 contractors (blocked at 6 for free, 10 for subscribers, limit shown up front).
- A contractor completes a quote with no account, or declines in one tap, and the homeowner is notified.
- The AI simplifier output is hidden from the homeowner until the contractor approves it.
- The 6th shared project triggers the Go Ad Free pop-up; existing projects stay viewable.
- Stripe payment sets a 1-year subscription with tax; no auto-renew; reminders fire at 30/7/1/0 days; grace of 14 days then reversion to free.
- Ads never appear on contractor, contract, private, email-linked pages, pop-ups, or subscriber views.

**Phase 2**
- Only the homeowner can start a contract. Highlight → change request works with all 4 statuses.
- Any edit after lock cancels the pending SignNow envelope.
- E-sign counter decrements; at 0, user is offered to buy more.
- Each party's materials link works for 30 days and offers "Download all".
- Deleting an account ends the subscription immediately, sends a reactivation link valid 90 days, and creates a queue entry if immediate deletion is checked.

**Phase 3**
- Inbound emails from known users are auto-tagged with State and Service from their record; unknown senders tagged from content and marked "auto".
- Marketing sends exclude non-opted-in and suppressed contacts and include the CAN-SPAM footer.
- Infocards can be dragged into groups and used as a segment.

**Phase 4**
- Any public page, form, template, pop-up, or email can be edited, previewed, published, and rolled back. Locked email blocks cannot be removed.
- Theme changes apply to the site and emails; low-contrast colors show a warning.
- AI-drafted templates appear as "Ready" and publish in one bulk action.

---

## 20. Environment Variables and Secrets (placeholders only)

Never commit real values. Configure through the platform's secret store.

```
APP_NAME=The House Repair App
APP_DOMAIN=houserepair.app
APP_SLOGAN=Compare. Connect. Contract.
SEED_SUPER_ADMIN_EMAIL=info.markethiveapp@gmail.com
DATABASE_URL=<provisioned by platform>
STRIPE_SECRET_KEY=<placeholder>
STRIPE_PUBLISHABLE_KEY=<placeholder>
STRIPE_WEBHOOK_SECRET=<placeholder>
SIGNNOW_CLIENT_ID=<placeholder>
SIGNNOW_CLIENT_SECRET=<placeholder>
SIGNNOW_USERNAME=<placeholder>
SIGNNOW_PASSWORD=<placeholder>
SIGNNOW_WEBHOOK_SECRET=<placeholder>
ADSENSE_CLIENT_ID=<placeholder>
GA4_MEASUREMENT_ID=<placeholder>
GA4_PROPERTY_ID=<placeholder>
GA4_SERVICE_ACCOUNT_JSON=<placeholder>
LLM=<Abacus.AI platform APIs, no key needed>
EMAIL=<Abacus.AI platform email, configured per domain>
STORAGE=<Abacus.AI hosted storage>
LICENSE_VERIFIER_API_KEY=<later phase>
```

---

## 21. Non-Goals (do not build)

- No contractor accounts or contractor payments (until the later Pro phase).
- No co-owners or multiple properties per homeowner (later business version).
- No auto-renewing subscriptions. No free trial.
- No AI verdicts ("best contractor", "this contract is fair"). AI drafts, explains, tags, and simplifies only.
- No legal advice. No attorney review workflow.
- No ads in emails, pop-ups, or private/contractor/contract pages.
- No in-app payment between homeowner and contractor.
- No native mobile app (responsive web only).
- No sharing of the database with any other app.

---

## 22. Open Items

| # | Item | Status |
|---|---|---|
| 1 | Final app name and primary domain | **Decided:** The House Repair App, houserepair.app |
| 2 | Mailing address for email footer | **Decided:** 2108 N St Ste N, Sacramento, CA 95816 |
| 3 | Logo and theme colors | **Decided:** Concept 4; orange #D25E11, navy #112344 (logo cleanup to final files pending) |
| 4 | One-time purchase option | **Decided:** not at launch; annual one-time payment only; revisit in Phase 6 |
| 5 | Slogan | **Decided:** Compare. Connect. Contract. (SA-editable, Section 1.4) |
| 6 | Public support email | Default support@houserepair.app; owner may change |
| 7 | Extra e-signature price | SA to set |
| 8 | License verification vendor | Later phase |
| 9 | Pro product name and domain | Phase 6 |

---

*End of BUILD_SPEC.md. Do not start building until the owner approves.*

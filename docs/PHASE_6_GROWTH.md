# Phase 6 — Growth

Status: built and tested in preview; **not deployed** to live. Approved by owner ("proceed").

## What was built
### Contractor Pro portal (`/pro`)
- Passwordless sign-in by emailed link.
- **All contractors:** pipeline board (New → Estimating → Quoted → Negotiating → Won / Lost) with notes; saved business profile and license details; "verify my license" request.
- **Pro only:** quote templates (load and save inside the quote form on `/c/[token]`), and a branded public page `/p/[slug]` (color, tagline, service area, "Start my free request" button).
- Pro is bought through Stripe Checkout (product `pro_annual`).

### License verification
- "✓ Verified license" badge on the homeowner comparison table.
- Pluggable vendor: enter the API URL and key in **SA Settings → Integrations & Keys**. Until a vendor is set, requests go to manual SA review.

### Branded homeowner flow
- Projects started from a contractor's branded page remember that contractor; the project page reminds the homeowner to invite them.

### Business accounts (flippers)
- Switch to a business account on the Account page.
- `/dashboard/properties`: multiple properties, linked projects, co-owners. Co-owners see a read-only "Shared with you" list.

### Lifetime purchase
- Built and **off by default**. When enabled in SA Settings, a "Prefer to pay once?" card appears on Pricing (Stripe product `lifetime`).

### SA tab: Pro & Verification
- Review queue: verify / reject / reset, view the uploaded license file, add or remove a year of Pro. All actions audit-logged.

## Defaults (editable in SA Settings)
| Setting | Default |
|---|---|
| Pro name | The House Repair App Pro |
| Pro price | $99 / year |
| Lifetime option | Off |
| Lifetime price | $79 |

## Known limitations
- Co-owners can see shared projects but cannot open or edit them.
- A branded-page referral does not invite the contractor automatically.

## Not tested by hand
A real Pro purchase, the emailed sign-in link, and the templates, Properties and SA review screens with real data.

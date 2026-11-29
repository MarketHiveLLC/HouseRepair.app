# CHANGELOG

Records owner instructions that change or extend `BUILD_SPEC.md` (BUILD_SPEC §0, rule 3), plus notable releases. Newest first.

## 2026-11-29
- **SA Integrations & Keys (owner instruction: "SA must be in control of all details"):** new section in SA Dashboard → Settings for Stripe (secret key, webhook secret), SignNow (client ID, secret, username, password, API base), Google AdSense (publisher ID, ad slot ID), GA4 Measurement ID and the daily job secret. Values encrypted, secrets masked, format-checked, audit-logged; `/ads.txt` generated from the publisher ID. Built and tested in preview; not yet deployed. See `docs/SA_INTEGRATIONS.md`.
- **Phase 2 (Contracts):** built and tested in preview; not yet deployed to live. Awaiting owner review. See `docs/PHASE_2_CONTRACTS.md` (PR #3).
- **Docs:** Added `BUILD_SPEC.md` (v1.1), `BUILD_LOG.md` and this changelog to the repository.
- **Phase 1 (Core quoting):** built and tested in preview; not yet deployed to live. Awaiting owner review.
- **Spec v1.1:** branding decisions filled in (The House Repair App, houserepair.app, "Compare. Connect. Contract.", orange #D25E11 / navy #112344, Concept 4 logo, Sacramento mailing address); Website settings for logos and slogans added (§1.4).
- **Phase 0 (Foundation):** deployed to houserepair.abacusai.app.

# CHANGELOG

Records owner instructions that change or extend `BUILD_SPEC.md` (BUILD_SPEC §0, rule 3), plus notable releases. Newest first.

## 2026-11-29
- **Release:** Phases 1–6 (plus SA Integrations & Keys) deployed to https://houserepair.abacusai.app. Repository reorganized as documentation only, with all phase write-ups under `docs/`.
- **Phase 6 (Growth):** Contractor Pro portal `/pro` (pipeline, profile, quote templates, branded page `/p/[slug]`, Stripe `pro_annual`), license verification with "Verified license" badge and SA review queue, branded homeowner referral flow, business accounts with multiple properties and co-owners, lifetime purchase option (off by default). Built and tested; deployed 2026-11-29. See `docs/PHASE_6_GROWTH.md`.
- **Phase 5 (Knowledge):** public Knowledge Base and Knowledge Library with search and categories, SA article editor with AI drafts (draft only). Built and tested; deployed 2026-11-29. See `docs/PHASE_5_KNOWLEDGE.md`.
- **Phase 4 (CMS and templates):** full CMS with draft/preview/publish/rollback, Theme Editor, email template editor, Ad Spots, Template AI agent, 50 state clause packs. Built and tested; deployed 2026-11-29. See `docs/PHASE_4_CMS_TEMPLATES.md`.
- **Phase 3 (SA communications):** Gmail-style SA inbox with folders and colored labels, AI auto-tagging of State/Service (record first, then content; marked "auto", editable), compose with merge fields/attachments/scheduling/test send, campaigns with per-message and per-campaign stats, segments, draggable infocards with groups usable as segments, email list with CSV export, suppression list, sender settings (@houserepair.app), signup marketing opt-in (unchecked by default), CAN-SPAM footer, inbound threads and bounce/complaint suppression. Built and tested; deployed 2026-11-29. See `docs/PHASE_3_COMMUNICATIONS.md`.
- **SA Integrations & Keys (owner instruction: "SA must be in control of all details"):** new section in SA Dashboard → Settings for Stripe (secret key, webhook secret), SignNow (client ID, secret, username, password, API base), Google AdSense (publisher ID, ad slot ID), GA4 Measurement ID and the daily job secret. Values encrypted, secrets masked, format-checked, audit-logged; `/ads.txt` generated from the publisher ID. Built and tested; deployed 2026-11-29. See `docs/SA_INTEGRATIONS.md`.
- **Phase 2 (Contracts):** built, approved and deployed 2026-11-29. See `docs/PHASE_2_CONTRACTS.md`.
- **Docs:** Added `BUILD_SPEC.md` (v1.1), `BUILD_LOG.md` and this changelog to the repository.
- **Phase 1 (Core quoting):** built, approved and deployed 2026-11-29.
- **Spec v1.1:** branding decisions filled in (The House Repair App, houserepair.app, "Compare. Connect. Contract.", orange #D25E11 / navy #112344, Concept 4 logo, Sacramento mailing address); Website settings for logos and slogans added (§1.4).
- **Phase 0 (Foundation):** deployed to houserepair.abacusai.app.

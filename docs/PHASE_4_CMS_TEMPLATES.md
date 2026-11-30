# Phase 4 — CMS and templates

Status: built and tested in preview; **not deployed** to live. Approved by owner ("proceed").

## What was built
- **Full CMS** for public pages, site-wide text (nav, footer), legal pages, pop-ups, the email layout and email templates T1–T25. Every entry has Draft → Preview → Publish, version history and one-click rollback; all changes are audit-logged.
- **Preview mode:** the SA can view drafts on the real site before publishing.
- **Theme Editor:** brand colors, fonts and radius, applied to the website and to emails.
- **Email template editor:** edit subject and body per template with merge fields; test send.
- **Ad Spots:** choose AdSense or custom ads; custom ad spots with placement, link, image, start/end dates, pause/resume and impression/click counts. Ads still appear only on allowed pages.
- **Template AI agent:** drafts state clause packs, contract templates, service request/quote forms. Drafts are saved as READY and never go live until the SA publishes them (single or bulk).
- **50 state clause packs** grid with "Last reviewed" tracking.

## Where it lives (SA Dashboard)
Sidebar tabs: CMS, Theme, Email Templates, Ad Spots, Templates. Each feature renders only on its own tab.

## Not tested by hand
Real ad delivery and every email template sent to a real inbox.

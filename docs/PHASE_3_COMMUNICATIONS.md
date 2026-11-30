# Phase 3 — SA Communications

Status: built, approved and **live** on houserepair.abacusai.app (deployed 2026-11-29).

## What was built (SA Dashboard sidebar)
| Tab | Contents |
|---|---|
| Email | Gmail-style 3-pane inbox: folders (Inbox, Sent, Scheduled, Drafts, Archived, Trash), colored multi-label tags, thread view, reply/forward, manage tags |
| Campaigns | List, editor (audience builder, merge fields, sender), detail with test send, send now, schedule/cancel, delete, per-campaign and per-recipient stats (delivered, opened, clicked, bounced, complained, unsubscribed) |
| Segments | Saved audience filters (role, state, service, tags, groups, opt-in) with live counts |
| Infocards | One card per contact; drag cards into colored groups; "Use as segment" turns a group into a segment; notes and tags per card |
| Email list | Filterable contact list with CSV export; suppression list add/remove |
| Senders | One text box per sender with a fixed `@houserepair.app` suffix, display name, stream (transactional / marketing) |

## AI auto-tagging
- State and Service tags are taken from the sender's own record first (projects, profile).
- Unknown senders are tagged from the message content by the AI model.
- Every auto tag is marked **auto** and can be edited or removed by the SA.

## Compliance
- Marketing goes only to contacts who opted in and are not suppressed; everyone else is excluded and counted.
- Signup page has a marketing opt-in checkbox, **unchecked by default**.
- Separate transactional and marketing senders.
- CAN-SPAM footer added automatically to marketing: mailing address and one-click unsubscribe.
- Unsubscribes, hard bounces and complaints add the address to the suppression list.

## Acceptance criteria (verified by script against the real database and AI model)
- [x] Known sender auto-tagged from their record; unknown sender tagged from content; both marked auto
- [x] Marketing excludes non-opted-in and suppressed contacts and includes the CAN-SPAM footer
- [x] Infocards dragged into a group; the group used as a segment resolves the same audience
- [ ] Owner click-through review on the live site

## Owner setup still needed (email sending/inbound run once these are set)
| Item | Where |
|---|---|
| SPF, DKIM, DMARC DNS records for houserepair.app | Domain DNS (GoDaddy) |
| Inbound email routing → `/api/email/inbound` with the inbound secret | Email provider + SA Settings → Integrations & Keys |
| Hourly scheduled job → `/api/cron/sends` with `Authorization: Bearer <daily job secret>` | Scheduler |

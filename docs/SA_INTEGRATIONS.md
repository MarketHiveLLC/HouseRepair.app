# SA Integrations & Keys

All owner-supplied keys and codes are entered by the Super Admin in
**SA Dashboard → Settings → Integrations & Keys**. Nothing needs to be edited in code or server config.

## Fields
| Service | Fields |
|---|---|
| Stripe | Secret key, Webhook signing secret (endpoint: `/api/webhooks/stripe`) |
| SignNow (e-sign) | Client ID, Client secret, Username, Password, API base URL |
| Google AdSense | Publisher ID (`ca-pub-…`), Ad unit slot ID |
| Google Analytics | GA4 Measurement ID (`G-…`) |
| Scheduled jobs | Daily job secret (with Generate button) for `/api/cron/daily` |

## Behavior
- Values are stored encrypted (AES-256-GCM) in the `IntegrationKey` table; secrets are masked (•••• + last 4) when displayed.
- Each group has its own Save and Clear; saving an empty value clears it.
- Formats are validated before saving (e.g. `sk_`, `whsec_`, `ca-pub-`, `G-`).
- Every change is written to the audit log (`integrations.update`).
- Status badge per field: **Set**, **Set (server default)** (falls back to an environment value), or **Not set**.
- `/ads.txt` is generated automatically from the AdSense Publisher ID.
- Ads still obey the existing **Ads enabled** setting; public ad config is served from `/api/public-config`.

## Developer notes
- Field definitions: `lib/integrations.ts` → `INTEGRATION_FIELDS`. Add any new owner key there.
- Always read values with `getIntegration(key)`; never read `process.env` directly for these keys.
- API: `GET/PUT /api/sa/integrations` (SA only).
- Not required from the owner: email notifications, file storage and AI are platform-managed.

# The House Repair App

**Compare. Connect. Contract.** — houserepair.app, operated by MarketHive LLC.

Homeowners describe a repair once, invite contractors, compare quotes side by side, and contract with one.

## Status
All build phases (0–6) are complete and **live** at https://houserepair.abacusai.app (custom domain houserepair.app to be attached).

The app is built and hosted on Abacus.AI, which keeps the source and version history. **This repository holds the project documentation only** — the spec, the build log, the changelog and one write-up per phase.

## Repository map
| File | Purpose |
|---|---|
| [`BUILD_SPEC.md`](BUILD_SPEC.md) | The product specification (v1.1) |
| [`BUILD_LOG.md`](BUILD_LOG.md) | Phase status, owner inputs still needed, decisions log |
| [`CHANGELOG.md`](CHANGELOG.md) | Owner instructions that changed the spec, plus releases (newest first) |
| [`docs/`](docs/README.md) | One write-up per phase and the SA Integrations & Keys guide |

## Working rules
- Build phase by phase; no phase starts without the owner's explicit approval.
- `main` holds reviewed work only; changes arrive by pull request and the owner merges.
- Never commit secrets. All owner keys are entered in **SA Dashboard → Settings → Integrations & Keys**.

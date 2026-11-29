# The House Repair App

**Compare. Connect. Contract.** — houserepair.app, operated by MarketHive LLC.

Homeowners describe a repair once, invite contractors, compare quotes side by side, and contract with one.

## Status
Snapshot of the build through **Phase 1 (core quoting)**. The live app is built and hosted on Abacus.AI; this repository is a one-way export of its source.

## Local setup
1. `cp .env.example .env` and fill in values.
2. `yarn install`
3. `yarn prisma db push` then `yarn prisma db seed`
4. `yarn dev`

Secrets are never committed — see `.env.example` for every variable the app reads.

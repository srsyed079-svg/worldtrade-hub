# WORLDTRADE HUB

**Connect. Trade. Grow.** A global B2B marketplace concept for buyer–supplier discovery and international trade workflows.

## Current repository contents

- `index.html` — the existing single-file web experience. It is intentionally preserved unchanged in this improvement branch.
- `README.md` — project overview and release guidance.
- `docs/` — implementation status, production roadmap, and manual QA checklist.
- `SECURITY.md` — responsible security-reporting guidance.
- `.gitignore` — prevents common local secrets and generated files from being committed.

## Preview

The project owner currently shares this public preview:
https://muse.ai/s/international-trade-website-bxp6xtxgxbuxbxdhxd/iBgf-8gvv46u1lcfrfxsD72S-bwMOzcCgtxyeakw6gMaM

## Important implementation note

The repository currently contains a single HTML file and this README. A repository-level inspection does not show a backend, database schema/migrations, API server, authentication provider, payment integration, real-time messaging/video service, or automated test suite. Some controls in the HTML may be local demonstrations; they must not be represented as secure, multi-user production services until their server-side integrations are implemented and tested.

See [the implementation status](docs/PROJECT_STATUS.md), [production roadmap](docs/PRODUCTION_ROADMAP.md), and [QA checklist](docs/QA_CHECKLIST.md).

## Safe development workflow

1. Keep `main` as the protected original/release line.
2. Make changes on feature branches.
3. Run the QA checklist and review the diff before merging.
4. Never commit API keys, passwords, private customer data, or payment credentials.
5. Use licensed payment/escrow providers for regulated payment handling; do not hold customer funds directly without the required authorization.

## Next engineering milestone

Recover and version the complete original source project (including any original backend, assets, configuration, and dependency manifests) before implementing production integrations. Do not replace the existing UI with a rewrite.

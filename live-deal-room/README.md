# WORLDTRADE HUB — Live Deal Room

## What is included in this branch

This folder contains a standalone, responsive browser prototype for the Live Deal Room:

- Deal setup: product/deal reference, host company, currency, meeting mode and bid visibility.
- Personal Meeting mode with a two-company participant limit in the demo UI.
- Live Meeting mode for multiple demo participants.
- Bid and counter-offer entry with company, amount, note and timestamp.
- Auction close action and highest recorded offer summary.
- Chronological event log for room creation, setup, bids, counter-offers, participant additions, notes and auction closure.
- Local browser persistence using localStorage.
- JSON export for the full demo record, CSV export for bids, and browser print / Save as PDF.

## Run locally

Open `index.html` in a modern browser. No build step or third-party JavaScript dependency is required for this prototype.

## Critical limitations

This is a single-browser prototype, not a production multi-company system. It does not currently provide:

- Authentication, company verification, server-side roles or private invitation tokens.
- Real-time synchronization between different browsers or companies.
- WebRTC video/audio, screen sharing, signaling, SFU or TURN infrastructure.
- A server database, backups, immutable/tamper-evident audit log or trusted timestamps.
- Secure sealed-bid enforcement. The visibility selector is a UI demonstration only.
- Anti-collusion controls, auction reserve rules, bid increments, withdrawal rules, dispute handling or legally binding signatures.
- Automatic speech transcription or meeting audio recording.

Do not use it for real tenders, confidential negotiations, binding offers, or real payments.

## Required production architecture

1. **Identity and authorization:** authenticated users, verified company memberships, roles (host, buyer, supplier, observer) and server-enforced room access.
2. **Room service:** private Personal Meeting rooms restricted to two authorized companies; Live Meeting rooms with host-controlled admission and configurable capacity (initial target 20).
3. **Real-time media:** WebRTC clients, authenticated signaling, SFU for group calls, and TURN relay for restrictive networks. Media recording must be off by default and require explicit consent if introduced.
4. **Auction service:** server-authoritative bid validation, monotonic sequence numbers, server timestamps, currency/quantity validation, auction state machine, concurrency-safe bid acceptance, sealed-bid isolation, host controls and append-only event history.
5. **Deal event ledger:** persist meeting notes, bids, counter-offers, participant events, decisions and approvals with actor, company, event type, timestamp, related deal ID and integrity metadata. Corrections must append a superseding event rather than silently overwrite history.
6. **Deal File and documents:** link the ledger to RFQ, quote, product, shipment and payment records; generate PDF/CSV exports from server-held records; capture participant approvals and e-signatures through an appropriate provider when required.
7. **Safety and operations:** rate limiting, abuse reporting, audit access controls, encryption, retention/deletion policy, monitoring, backups, recovery drills, load tests and security review.

## Suggested API surface (to implement on a backend)

- `POST /api/rooms` — create a room after authorization.
- `POST /api/rooms/:roomId/invitations` — issue scoped, expiring invitations.
- `POST /api/rooms/:roomId/join` — verify company membership and room mode.
- `POST /api/deals/:dealId/bids` — submit bid/counter-offer with idempotency key.
- `POST /api/deals/:dealId/auction/close` — host-authorized close.
- `POST /api/deals/:dealId/events` — append a meeting note/decision event.
- `GET /api/deals/:dealId/ledger` — fetch authorized chronological records.
- `GET /api/deals/:dealId/exports/:format` — generate authorized server-side exports.

All endpoints must enforce access on the server. Client-side UI checks are never security controls.

## Preservation

This feature branch adds a separate folder and does not modify the existing `index.html`. It is based on the existing production-readiness branch; merge only after reviewing the complete diff and recovering any original source that may exist outside this repository.

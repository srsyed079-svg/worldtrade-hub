# Manual QA checklist

Run this checklist against a staging deployment with test accounts and test data. Do not use real customer documents, payment details, or funds.

## Basic interface

- [ ] Page loads without console errors.
- [ ] Layout works on narrow mobile, tablet, and desktop screens.
- [ ] Navigation opens the intended section and browser back behavior is sensible.
- [ ] Keyboard focus is visible and controls have accessible labels.
- [ ] Empty, loading, success, and error states are understandable.

## Accounts and company records

- [ ] Registration validates required fields and rejects invalid input.
- [ ] Login, logout, password reset, and session expiry work.
- [ ] Buyer and supplier permissions are enforced by the server.
- [ ] One company cannot read or modify another company's private records.
- [ ] Verification decisions record evidence, reviewer, timestamp, and appeal status.

## Trade workflow

- [ ] Product listings persist after refresh and are visible only according to permissions.
- [ ] Search filters and pagination return correct results.
- [ ] RFQs preserve quantity, unit, currency, grade, packaging, Incoterms, and destination.
- [ ] Quotes and counter-offers have immutable history and clear status transitions.
- [ ] Deal File links the correct RFQ, quote, documents, messages, and shipment milestones.
- [ ] Repeat orders copy only approved fields and require confirmation.

## Communications and external services

- [ ] Messages are stored and delivered between separate test accounts.
- [ ] Translation does not silently alter amounts, currencies, units, dates, or legal terms.
- [ ] Video calls connect two separate users through a real provider.
- [ ] Uploads enforce file type, size, access, and malware scanning.
- [ ] Tracking and inspection statuses come from authorized providers or verified staff.

## Money, trust, and audit

- [ ] Payment actions are sandboxed with a licensed provider.
- [ ] Milestones cannot be released by an unauthorized user.
- [ ] Trust scores use documented, evidence-based criteria and support appeals.
- [ ] Electronic signatures meet applicable legal requirements.
- [ ] Sensitive actions create tamper-evident audit records.
- [ ] No secret or personal data appears in browser source, logs, or public repository.

## Release

- [ ] Backup and restore have been tested.
- [ ] Monitoring and error alerts are active.
- [ ] Security review and privacy review are complete.
- [ ] Terms, privacy notice, and support/dispute process are published.
- [ ] Pilot acceptance criteria are met.

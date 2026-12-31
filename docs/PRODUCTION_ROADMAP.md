# Production roadmap

This roadmap is an engineering plan, not a statement that the listed services are already live.

## Phase 0 — Source recovery and baseline

- Export the complete original project from its actual builder/hosting environment.
- Include frontend source, backend source, assets, configuration, dependency manifests, database migrations, and deployment instructions.
- Identify the source of truth for each of the owner-reported working features.
- Record current screenshots and repeatable behavior tests.
- Keep the current single-file interface intact as a baseline.

## Phase 1 — Application foundation

- Split the frontend into maintainable components without changing the visual design.
- Select a supported backend and database architecture.
- Add environment-specific configuration and secret management.
- Implement server-side authentication, company roles, authorization, and audit logging.
- Add automated unit, integration, and end-to-end tests.
- Add CI checks and a staging deployment before production.

## Phase 2 — Core B2B workflows

- Company onboarding and verification with clear evidence and review/appeal processes.
- Product catalog, search, and supplier profiles.
- RFQ, quote comparison, counter-offers, and deal records.
- Secure messaging and translation with safeguards for quantities, prices, dates, and contract terms.
- Notifications and repeat-order workflows.

## Phase 3 — High-risk integrations

- Video meetings through a real conferencing provider.
- Samples, inspections, and shipment tracking through verified partners.
- Electronic signatures through a legally appropriate provider for the relevant jurisdictions.
- Payment milestones through a licensed bank/payment/escrow partner.
- Auctions only after anti-fraud, collusion prevention, dispute rules, and audit trails are designed.

## Phase 4 — Trust, compliance, and launch

- Privacy notices, data retention, deletion/export processes, and access controls.
- Terms for buyers, suppliers, ads, disputes, and platform liability.
- Country-by-country legal review for trade, sanctions, customs, tax, consumer/business data, and payments.
- Load, accessibility, mobile, security, and recovery testing.
- Limited pilot with invited companies; expand only after issues are resolved.

## Release gates

Do not describe the platform as production-ready until critical workflows have server-side enforcement, data persistence, monitoring, backups, recovery procedures, and successful end-to-end tests.

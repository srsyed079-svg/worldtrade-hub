# Security Policy

## Reporting a vulnerability

Please do not publish exploitable details, credentials, customer information, or proof-of-concept attacks in public issues. Report security concerns privately to the repository owner through GitHub's private vulnerability reporting feature, if enabled, or another private channel agreed with the owner.

## Security requirements before production

- Enforce server-side authentication and authorization on every protected operation.
- Store passwords only using a modern password-hashing algorithm; never store plaintext passwords.
- Keep secrets in environment variables or a managed secrets store, never in HTML, JavaScript, Git history, or client-side bundles.
- Validate and authorize uploads; scan files and restrict file types and sizes.
- Apply rate limits, CSRF protection where applicable, secure session cookies, input validation, and output encoding.
- Encrypt sensitive data in transit and at rest; minimize collection and retention of personal/business documents.
- Keep audit logs for sensitive account, deal, and payment actions without logging secrets.
- Use a licensed payment/escrow partner for regulated fund custody and milestone releases.
- Complete an independent security and privacy review before onboarding real companies or processing real transactions.

This file is guidance, not a claim that these controls are already implemented.

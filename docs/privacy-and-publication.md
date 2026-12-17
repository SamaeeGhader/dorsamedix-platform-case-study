# Privacy and Public Publication Checklist

Dorsamedix is a healthcare-related project. Public documentation must be reviewed with particular care.

## Never publish
- Patient names, phone numbers, addresses, identifiers, or medical histories
- Real appointment data or doctor/patient private communications
- Production database dumps, SQL exports, or backups
- `.env` files, credentials, API tokens, signing keys, or certificates
- Internal URLs, server addresses, access instructions, or security-sensitive configuration
- Logs containing personal or health information

## Before sharing screenshots
- Replace names and contact details with synthetic values.
- Remove browser tabs, URLs, notifications, and account identifiers.
- Inspect every visible table, modal, tooltip, and sidebar.
- Check image metadata where relevant.
- Use only authorized screenshots.

## Before documenting technical controls
Do not claim encryption, role-based access control, audit logging, regulatory compliance, backups, or security certifications unless verified in the source and deployment configuration.

## Publication boundary
This repository is documentation-only. The Dorsamedix application source remains in a private repository.
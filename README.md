# Dorsamedix

> **Dorsamedix: Health is the most precious pearl of life; caring for this gem is our most valuable commitment.**


<!-- DORSAMEDIX-BRAND-INTRO-START -->
> **Dorsamedix: Health is the most precious pearl of life; caring for it is a commitment worth keeping.**
>
> [Live website](https://ariadr.ir/)
>
> The name begins with Dorsa, inspired by the Persian word Dorr (دُر), meaning a precious pearl or gem. Dorsamedix is the new brand identity of the product previously presented as Ariadr. The existing public website remains available at [ariadr.ir](https://ariadr.ir/).
<!-- DORSAMEDIX-BRAND-INTRO-END -->

### Healthcare Practice Management Platform

**Dorsamedix** is a healthcare software project focused on bringing essential medical-practice workflows together in one digital platform.

This repository is a **public, documentation-only portfolio case study**. The application source code is maintained separately in a private repository and is not included here.

## Product Overview

The project brief describes four main product areas:

- **Patient Records Management** — organizing patient information and medical-record workflows.
- **Appointment Scheduling** — managing appointment bookings and doctor availability.
- **Doctor Discovery** — presenting doctor profiles, specialties, and professional information.
- **Clinic Management** — supporting day-to-day clinic and administrative workflows.

> **Implementation-status note:** These are the project scope areas supplied for the portfolio. Individual screens, workflows, integrations, and implementation status will be documented only after reviewing the source code and product screenshots.

## Conceptual Workflow

This is a conceptual product map, not a verified software architecture or database design.

```mermaid
flowchart LR
    P[Patient / Visitor] --> D[Doctor Discovery]
    P --> A[Appointment Scheduling]
    D --> A
    A --> C[Clinic Operations]
    C --> R[Patient Records]
    DR[Doctor] --> A
    DR --> C
```

## Engineering Case Study

The technical case study will be expanded after a source-code review. The following details are intentionally not asserted yet:

- Programming languages, frameworks, and exact versions
- Application architecture and module boundaries
- Database schema and data relationships
- API endpoints and third-party integrations
- Authentication, authorization, and audit controls
- Automated tests, deployment, and infrastructure
- Performance, scalability, and production metrics

## Privacy and Security

Healthcare software can process highly sensitive information. This public repository therefore contains documentation only.

- No patient records, personal health information, or production database exports belong here.
- No `.env` files, passwords, API keys, private certificates, or production credentials belong here.
- Screenshots must be sanitized before publication.
- Demo data must be synthetic or irreversibly anonymized.
- The private application source and confidential implementation details remain private.

## Project Status

| Area | Status |
|---|---|
| Public product overview | Published |
| Persian documentation | Published |
| Product scope | Based on supplied project brief |
| Technical architecture | Pending source review |
| Verified technology stack | Pending source review |
| Sanitized product screenshots | Pending |
| Detailed engineering case study | Pending source review |

## Portfolio

**Project:** Dorsamedix  
**Category:** Healthcare Technology · Practice Management · Digital Health  
**Source code:** Private  
**Public documentation:** This repository

---

*This case study presents the product scope without claiming unverified implementation details.*
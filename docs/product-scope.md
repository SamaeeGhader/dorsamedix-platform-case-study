# Product Scope — Dorsamedix

This document records the product areas supplied for the portfolio. It is not proof that every item is implemented in the current codebase.

## 1. Patient Records Management
Scope description: organizing patient information and medical-record workflows.

Verification required:
- Patient profile fields and relationships
- Record creation, update, and history
- Access controls and audit trail
- Attachments and document handling
- Data retention and deletion behavior

## 2. Appointment Scheduling
Scope description: managing appointment bookings and doctor availability.

Verification required:
- Doctor schedules and availability rules
- Booking, rescheduling, and cancellation
- Conflict prevention and time-zone handling
- Notifications and reminders
- Calendar views and operational reports

## 3. Doctor Discovery
Scope description: presenting doctor profiles, specialties, and professional information.

Verification required:
- Doctor profile fields
- Specialty taxonomy and search/filter behavior
- Public/private profile visibility
- Credential verification workflow, if any

## 4. Clinic Management
Scope description: supporting day-to-day clinic and administrative workflows.

Verification required:
- Clinic/staff roles and permissions
- Branch or room management, if any
- Operational workflows and reporting
- Billing or payment functionality, if any

## Evidence policy

For every capability added to the final case study, capture:
1. Source-code evidence (module, route, model, or component)
2. A sanitized screenshot or test result where appropriate
3. A concise explanation of the user workflow
4. Any limitations or unfinished areas

Never publish real patient information or production credentials.
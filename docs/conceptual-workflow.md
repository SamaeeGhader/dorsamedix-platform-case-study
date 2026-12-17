# Conceptual Product Workflow

The diagram below is a high-level product-domain map based on the supplied project brief. It is not a verified implementation architecture.

```mermaid
flowchart TD
    Patient[Patient / Visitor]
    Doctor[Doctor]
    Directory[Doctor Directory]
    Booking[Appointment Scheduling]
    Clinic[Clinic Operations]
    Records[Patient Records]

    Patient --> Directory
    Patient --> Booking
    Doctor --> Booking
    Directory --> Booking
    Booking --> Clinic
    Doctor --> Clinic
    Clinic --> Records
```

The actual data flow, service boundaries, persistence model, and integrations must be derived from source-code review.
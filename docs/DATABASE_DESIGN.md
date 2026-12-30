# Database Design

## Baseline

Use PostgreSQL. Flyway is the source of schema changes. Entity identifiers are UUIDs. Do not rely on automatic Hibernate schema creation in production. This document does not create or specify migrations.

## Known data concepts and constraints

Concepts include users/roles and student registration status; books and physical copies; borrowing requests and loans; reservations/waiting lists; and broader-scope inventory, notifications, reading progress, reviews/ratings, gamification, social reading/challenges, clubs, suggestions, reports, and audit logs.

- Each copy has a unique accession number and belongs to a Book; a Book may have zero copies.
- A physical copy cannot have two active loans simultaneously.
- `PENDING`, `REJECTED`, and `SUSPENDED` student accounts cannot access protected library services.
- Preserve historical records; prefer deactivation/archive over deleting important records.
- Use transactions where appropriate.

## Decisions needed before schema implementation

Table/column names and attributes; nullability; indexes; foreign-key strategy; accession uniqueness scope/format; barcode representation; enum storage; deletion/archive policy per entity; audit retention; timestamps and time zones; exact loan/reservation constraints; migration naming conventions: `TO BE DECIDED`.

# Architecture Decisions

This register records explicit decisions from the root `AGENTS.md` and supplied project context only.

## Accepted

- **Architecture:** modular monolith, not microservices; frontend/backend separated; backend organized by business feature.
- **Stack:** React/TypeScript/Tailwind/shadcn/ui; Java/Spring Boot/Spring Security/Spring Data JPA-Hibernate/Maven/Flyway/SpringDoc OpenAPI; PostgreSQL; Docker/Compose; GitHub Actions; specified testing stack. Explain and obtain approval before adding major technologies.
- **API/persistence:** REST `/api/v1/`, DTOs, service business logic, repositories, dependency injection, transactions where appropriate, UUID identifiers, Flyway migrations, and no reliance on automatic Hibernate schema creation in production.
- **Books/copies:** distinct concepts; a book may have zero copies. Each copy is a separately editable record with unique accession number and Code 128 barcode; bulk registration creates separate records.
- **Accounts/security:** one MVP role per user (`ADMIN`, `LIBRARIAN`, `STUDENT`); student registration begins pending and requires administrator approval/rejection. Pending, rejected, and suspended accounts cannot access protected services. Enforce backend authorization/ownership.
- **Metadata:** lookup optional; manual creation always possible; retrieved/AI metadata requires human review and confirmation.
- **Circulation:** online requests and physical transactions; request approval does not start loan; physical handover starts it. One active loan per copy maximum. Record handover/return handlers; overdue derives from due date and return timestamp; damaged/lost/unavailable copies cannot be borrowed.
- **Reservations:** separate from loans; waiting lists supported; respect priority when copies become available.
- **Safety/history:** no private student messaging in MVP; protect private information and moderate student-generated content; preserve history and prefer deactivation/archive to deleting important records.
- **MVP order:** foundation/CI, database/domain, authentication, student approval, books, copies/barcodes, catalog, borrowing/return, reservations, notifications/basic reports. Advanced reading/social features later.

## Open decisions

Detailed role permissions; approved account state/lifecycle; registration fields/workflow; staff lifecycle; domain fields and state machines; copy/loan policies; reservation eligibility/expiry/tie-breaking; search rules; metadata provider; barcode implementation/representation; notification events/channels; report definitions; API contracts/errors; physical database design; deployment; CI checks; acceptance criteria. Mark each `TO BE DECIDED` until agreed.

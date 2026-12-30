# Requirements and User Stories

This baseline contains only supplied project context and root `AGENTS.md` instructions. Unspecified behavior is `TO BE DECIDED`.

## Functional requirements

### Accounts, roles, privacy
- Support one MVP role per user: `ADMIN`, `LIBRARIAN`, or `STUDENT`.
- New student registrations are `PENDING`; administrators approve or reject them. `PENDING`, `REJECTED`, and `SUSPENDED` users cannot access protected library services.
- Enforce authorization and resource ownership on the backend. Students can access only their own private information and resources; student private information is not public.
- Add appropriate authorization and moderation to student-generated content. No private messaging between students in MVP.
- Support staff and role management. Exact workflows/permissions: `TO BE DECIDED`.

### Books and copies
- Keep bibliographic `Book` separate from physical `BookCopy`; a book may have no copies.
- Each physical copy has a unique accession number and Code 128 barcode. Bulk registration creates separate records; copies can be edited individually.
- Manual book creation is always possible. Optional external/AI metadata must be reviewed and confirmed by a user before saving.

### Circulation and reservations
- Support online borrowing requests and physical library transactions. Approving a request does not start a loan; physical handover does.
- A physical copy cannot have two active loans simultaneously. Record who handles handover and return.
- Derive overdue status from due date and return timestamp. Damaged, lost, and unavailable copies cannot be borrowed.
- Reservations are distinct from loans. Support waiting lists for unavailable books and respect priority as copies become available.

### Quality and technical requirements
- Use the stack recorded in [Project Overview](PROJECT_OVERVIEW.md); do not introduce another major technology without explanation and approval.
- Use a modular monolith, separate frontend/backend, feature-oriented backend modules, REST under `/api/v1/`, DTOs, service-layer business logic, repositories, dependency injection, and transactions where appropriate.
- Use UUID identifiers. Flyway is the schema-change source; do not rely on automatic Hibernate schema creation in production.
- Use Spring Security and JWT; BCrypt password hashing. Explicit CORS, frontend/backend input validation, backend authorization and ownership checks. Do not trust client-supplied roles, user IDs, or ownership claims.
- Use environment variables for configuration/secrets; never expose secrets or plaintext passwords. Preserve historical records; prefer deactivation/archive over deleting important records.
- Test important business rules, success/failure, authorization, ownership, database constraints, and transaction behavior. Do not weaken tests to pass a build.

## MVP sequence

See [Roadmap](ROADMAP.md). Advanced reading and social capabilities follow the MVP.

## User stories

- As a student, I want to register with pending status so an administrator can review my account before protected access.
- As an administrator, I want to approve or reject student registrations so account access follows review.
- As a student, I want access only to my own private information and resources.
- As an administrator, I want to manage staff and roles. Detailed permissions and lifecycle: `TO BE DECIDED`.
- As a librarian, I want to create books without requiring physical copies and register multiple copies as separate, individually editable records with unique accession numbers and Code 128 barcodes.
- As a librarian, I want optional metadata lookup with manual correction and confirmation before saving.
- As a student, I want to search/filter the catalog. Search fields and filter rules: `TO BE DECIDED`.
- As a student, I want to submit an online borrowing request. Eligibility, limits, and request lifecycle: `TO BE DECIDED`.
- As a librarian, I want to record handover and return, including the staff handlers, so loans reflect physical transactions.
- As a librarian, I want copy availability and active-loan rules enforced.
- As a student, I want to reserve an unavailable book and join a prioritized waiting list. Queue tie-breaking and expiry: `TO BE DECIDED`.
- As a librarian, I want inventory tools, notifications, and basic reports. Detailed workflows, events, channels, and report definitions: `TO BE DECIDED`.

Reading progress, reviews/ratings, gamification, social reading/challenges, clubs, and suggestions are later scope. Their acceptance criteria and moderation details: `TO BE DECIDED`.

## Open requirements

Exact data fields and validation limits; approved account status/lifecycle; staff permissions; loan duration/limits/renewal/fines; reservation eligibility/expiry/tie-breaks; search behavior; notification delivery; report definitions; API error and pagination contracts: `TO BE DECIDED`.

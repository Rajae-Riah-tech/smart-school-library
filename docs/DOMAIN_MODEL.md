# Domain Model

Conceptual model only; exact attributes, implementation classes, and full state transitions are `TO BE DECIDED`.

## Concepts and known relationships

- **User** — one MVP role: `ADMIN`, `LIBRARIAN`, or `STUDENT`. Student registration/status includes `PENDING`, `REJECTED`, and `SUSPENDED`; approved status naming and full lifecycle: `TO BE DECIDED`.
- **Student registration** — requires administrator approval or rejection. Separate entity or account state: `TO BE DECIDED`.
- **Book** — bibliographic information; may have zero or more copies.
- **BookCopy** — a physical item belonging to a Book; unique accession number and Code 128 barcode; independently editable. Other statuses and accession format: `TO BE DECIDED`.
- **Borrowing request** — online request; approval does not start a loan. Request states and policies: `TO BE DECIDED`.
- **Loan** — associates a borrower with a physical copy; begins on physical handover and records handover handler, due date, return timestamp, and return handler. Other attributes/policies: `TO BE DECIDED`.
- **Reservation** — separate from Loan; participates in waiting-list priority when a book becomes available. Lifecycle and tie-breaking: `TO BE DECIDED`.
- **Inventory, Notification, ReadingProgress, Review/Rating, Gamification activity, Challenge, ReadingClub, BookSuggestion, Report, AuditLog** — stated scope; structures and lifecycles: `TO BE DECIDED`.

## Invariants

- One role per MVP user; students access only their own private resources.
- Book and BookCopy are different; a Book can have no copies; each copy has a unique accession number.
- Bulk registration creates separate copy records.
- At most one active loan per copy. Damaged, lost, and unavailable copies cannot be borrowed.
- Physical handover starts a loan; record handover and return handlers. Overdue derives from due date and return timestamp.
- Reservation and loan are separate; respect reservation priority when copies become available.
- Preserve historical records; prefer deactivation or archiving to deleting important records.

See [Requirements](REQUIREMENTS.md) and [Database Design](DATABASE_DESIGN.md) for unresolved policies.


# AGENTS.md — Smart School Library Management System

## 1. Project identity

Project name: Smart School Library Management System

Build a professional web application for managing the library of a single middle school.

The system has three roles:
- ADMIN
- LIBRARIAN
- STUDENT

The application manages students, staff, books, physical book copies, borrowing, returns, reservations, inventory, notifications and reading activities.

This is a portfolio-quality software engineering project. Prioritize clean architecture, security, maintainability, testing and good development practices.

## 2. Technology stack

### Frontend
- React
- TypeScript
- Tailwind CSS
- shadcn/ui

### Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA / Hibernate
- Maven
- Flyway for database migrations
- SpringDoc OpenAPI

### Database and infrastructure
- PostgreSQL
- Docker
- Docker Compose
- GitHub Actions

### Testing
- JUnit 5
- Mockito
- Testcontainers
- Vitest
- React Testing Library
- Playwright

Do not introduce additional major technologies without explaining why and obtaining approval.

## 3. Architecture principles

- Use a modular monolith, not microservices.
- Keep frontend and backend separated.
- Organize backend code by business feature/module.
- Use REST APIs with the `/api/v1/` prefix.
- Use DTOs for API requests and responses.
- Keep business logic out of controllers.
- Use service classes for business operations.
- Use repositories for data access.
- Use dependency injection.
- Use database transactions where appropriate.
- Use UUIDs for entity identifiers.
- Use Flyway migrations as the source of database schema changes.
- Never rely on automatic Hibernate schema creation in production.
- Keep modules cohesive and avoid unnecessary coupling.

## 4. Core business rules

### Users and permissions
- A user has one role in the MVP: ADMIN, LIBRARIAN or STUDENT.
- Enforce permissions on the backend, not only in the frontend.
- Students can access only their own private information and resources.
- New student registrations have PENDING status.
- An administrator must approve or reject student registrations.
- PENDING, REJECTED and SUSPENDED accounts cannot access protected library services.
- Preserve historical records. Prefer deactivation or archiving over deleting important records.

### Books and physical copies
A Book and a BookCopy are different concepts.

- Book represents bibliographic information.
- BookCopy represents one physical copy.
- One Book can have multiple BookCopies.
- Each physical copy must have a unique accession number.
- Use Code 128 barcodes, not QR codes.
- Bulk registration must create separate physical copy records.
- Every copy can be edited individually.
- A book may exist without physical copies.

### Metadata retrieval
- Book metadata lookup is an optional helper.
- Manual book creation must always remain possible.
- Never trust external or AI-generated metadata without human review.
- Users must confirm metadata before saving it.

### Borrowing
- Support online borrowing requests and physical library transactions.
- Approving an online request does not itself start a loan.
- A loan starts when physical handover is recorded.
- One physical copy cannot have two active loans simultaneously.
- Record the person who handles handover and return.
- Calculate overdue status from the due date and return timestamp.
- Damaged, lost and unavailable copies cannot be borrowed.

### Reservations
- Reservations are separate from loans.
- Support a waiting list when a book is unavailable.
- Respect reservation priority when copies become available.

### Student safety and privacy
- Students are minors, so privacy and safety matter.
- Do not implement private messaging in the MVP.
- Do not expose students' private information publicly.
- Add appropriate authorization and moderation to student-generated content.

## 5. Coding standards

- Write readable, maintainable and self-explanatory code.
- Use meaningful names.
- Avoid duplicated business logic.
- Avoid giant classes and components.
- Keep functions focused.
- Handle errors explicitly.
- Validate all external input.
- Never expose passwords, secrets or sensitive information.
- Never commit `.env` files, API keys or credentials.
- Use environment variables for configuration and secrets.
- Do not use placeholder implementations while claiming a feature is complete.
- Do not silently swallow exceptions.
- Add comments only when they clarify non-obvious decisions.

## 6. Security standards

- Hash passwords using BCrypt.
- Implement authentication with Spring Security and JWT.
- Never store plain-text passwords.
- Validate permissions on every protected backend operation.
- Verify resource ownership on the backend.
- Protect against mass assignment by using DTOs.
- Validate user input on both frontend and backend.
- Configure CORS explicitly.
- Never trust role IDs, user IDs or ownership claims supplied by the client.

## 7. Testing standards

- Add tests for important business rules.
- Test success and failure scenarios.
- Test authorization and ownership restrictions.
- Test database constraints and transactional behavior.
- Do not remove or weaken existing tests just to make a build pass.
- Run relevant tests after every implementation task.
- Report test results honestly.

## 8. Development workflow

Before implementing a task:

1. Inspect the existing project structure.
2. Read this file and the relevant documentation.
3. Understand the current implementation.
4. Identify the files that need changing.
5. Explain the proposed implementation briefly.
6. Ask for clarification if a requirement or architectural decision is unclear.

During implementation:

- Work on one clearly defined task at a time.
- Avoid unrelated changes.
- Follow the agreed architecture.
- Keep the implementation as small as reasonably possible.
- Update documentation when architecture or behavior changes.

After implementation:

1. Run relevant tests.
2. Run the build or type checks.
3. Fix issues introduced by the changes.
4. Summarize files created or modified.
5. Explain important implementation decisions.
6. Mention any remaining issues or unimplemented requirements.

Never commit, push, delete major files, or perform destructive database operations without explicit approval.

## 9. Project documentation

Treat the documentation in `/docs` as the project knowledge base.

Important documents will include:

- `docs/PROJECT_OVERVIEW.md`
- `docs/REQUIREMENTS.md`
- `docs/USER_STORIES.md`
- `docs/ARCHITECTURE.md`
- `docs/DOMAIN_MODEL.md`
- `docs/DATABASE_DESIGN.md`
- `docs/API_DESIGN.md`
- `docs/ROADMAP.md`
- `docs/DECISIONS.md`

Before making a significant change, check whether it conflicts with an existing documented decision.

If a decision changes, update the relevant documentation and explain the change.

## 10. Working relationship

Codex is an implementation assistant, not the project owner.

- Do not independently redesign the architecture.
- Do not invent business requirements.
- Do not skip agreed development phases.
- Do not implement future features before they are scheduled.
- Present important trade-offs before making major decisions.
- Prefer asking one focused question over making an assumption that could affect the architecture.
- Follow the project's documented requirements and decisions.

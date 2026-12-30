# Architecture

## Style and stack

Use a modular monolith, not microservices. Separate frontend and backend. Organize backend code by business feature and keep modules cohesive with minimal unnecessary coupling. Stack: React, TypeScript, Tailwind CSS, shadcn/ui; Java, Spring Boot, Spring Security, Spring Data JPA/Hibernate, Maven, Flyway, SpringDoc OpenAPI; PostgreSQL; Docker/Compose; GitHub Actions. Tests use JUnit 5, Mockito, Testcontainers, Vitest, React Testing Library, and Playwright. New major technologies require explanation and approval.

## Backend conventions

REST APIs use `/api/v1/`. Use DTOs for requests/responses; controllers handle HTTP concerns, services implement business operations, repositories access data. Use dependency injection, transactions where appropriate, and UUID entity identifiers. Flyway owns schema changes; do not rely on automatic Hibernate schema creation in production.

## Security and privacy

Use Spring Security and JWT, BCrypt password hashes, explicit CORS configuration, and input validation on frontend and backend. Enforce permissions and resource ownership on every protected backend operation. Never trust client-supplied role, user, or ownership claims. Store configuration/secrets in environment variables. Protect student private information; appropriately authorize and moderate student-generated content. No private student messaging in MVP.

## Domain boundaries

Book and BookCopy are distinct. Loans begin at physical handover, while online request approval alone does not create a loan. Reservations are distinct from loans. Detailed module boundaries, deployment topology, API error conventions, and cross-module communication: `TO BE DECIDED`.

## Quality

Test business rules, failure cases, authorization, ownership, database constraints, and transaction behavior. Preserve tests rather than weakening them to pass builds.

# Smart School Library Management System — Project Overview

## Purpose and users

A professional web application for the library of one middle school. MVP roles are `ADMIN`, `LIBRARIAN`, and `STUDENT`; each user has one role. Students are minors, so privacy and safety are core concerns. The project prioritizes clean architecture, security, maintainability, testing, and good development practices.

## Scope

Authentication and account management; student approval; staff and role management; books and physical copies; catalog/search; borrowing and returns; reservations; inventory; notifications; reading progress; reviews and ratings; gamification; social reading and challenges; reading clubs; suggestions; analytics/reports; administration and audit logs.

## MVP order

1. Project foundation and CI/CD
2. Database and domain model
3. Authentication and authorization
4. Student registration and approval
5. Book management
6. Physical copies and barcode generation
7. Catalog, search, and filters
8. Borrowing and returning
9. Reservations
10. Notifications and basic reports

Advanced reading and social features come later. Private student messaging is not in the MVP.

## Technology baseline

React, TypeScript, Tailwind CSS, shadcn/ui; Java, Spring Boot, Spring Security, Spring Data JPA/Hibernate, Maven, Flyway, SpringDoc OpenAPI; PostgreSQL; Docker and Docker Compose; GitHub Actions; JUnit 5, Mockito, Testcontainers, Vitest, React Testing Library, Playwright. Additional major technologies need explanation and approval.

## Key rules

A `Book` is bibliographic information; a `BookCopy` is one physical item. Books may have no copies. Each copy is a distinct, individually editable record with a unique accession number and Code 128 barcode; bulk registration creates separate copy records.

Student registrations start `PENDING`; an administrator approves or rejects them. `PENDING`, `REJECTED`, and `SUSPENDED` accounts cannot use protected library services. Online borrowing approval does not start a loan; physical handover does. One copy cannot have two active loans. Record handover and return handlers. Overdue status derives from due date and return timestamp. Damaged, lost, and unavailable copies cannot be borrowed. Reservations are separate from loans and waiting-list priority is respected when copies become available.

Metadata lookup is optional. Manual entry remains possible; external or AI metadata requires human review, correction as needed, and confirmation before saving.

## Status

Documentation foundation only. Application implementation is not part of this task. Unspecified behavior is `TO BE DECIDED`.

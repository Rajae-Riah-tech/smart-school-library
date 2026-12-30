# API Design

## Baseline

Expose REST APIs under `/api/v1/`. Use request/response DTOs. Keep business logic in services, validate external input, and enforce authorization and resource ownership on the backend.

Authentication uses Spring Security and JWT; hash passwords using BCrypt. Do not trust client-supplied role IDs, user IDs, or ownership claims. Configure CORS explicitly. Exact authentication/token lifecycle: `TO BE DECIDED`.

## Planned capability areas

MVP: authentication/account management; student registration/approval; staff/role management; books; physical copies/barcodes; catalog/search; borrowing/return; reservations; inventory; notifications; basic reports. Advanced reading/social capabilities come later. This list is not an endpoint contract.

## Contract decisions needed

Endpoint paths/methods beyond the version prefix; DTO fields; pagination, sorting, and filters; validation and error response shape; idempotency/concurrency handling; barcode representation; token refresh/logout behavior; OpenAPI conventions: `TO BE DECIDED`. Define contracts as each feature is approved for implementation.

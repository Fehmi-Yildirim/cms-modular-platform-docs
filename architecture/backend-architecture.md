# Backend Architecture

## 1. Purpose

This document defines the backend architecture of CMS-Modular Platform.

It describes the backend application structure, module boundaries, API design, service responsibilities, authentication, authorization, data access, and integration mechanisms.

The backend must provide a secure, modular, and extensible foundation for all platform functionality.

## 2. Technology Direction

The backend technology stack is selected according to the requirements of CMS-Modular Platform.

The initial technology direction includes:

- Node.js
- NestJS
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT authentication
- Argon2 password hashing
- Swagger / OpenAPI
- Jest

These technologies provide the foundation for a maintainable and extensible backend. Their versions and configuration must be validated against the platform's technical requirements.

## 3. Architectural Approach

The backend will initially follow a modular monolith architecture using NestJS modules.

Each subsystem must have:

- A clearly defined responsibility.
- Its own controllers where applicable.
- Its own application services.
- Explicit interfaces for external dependencies.
- Defined data ownership.
- Independent test coverage.

Modules may share infrastructure but must not depend directly on one another's internal implementation.

## 4. Proposed Backend Structure

The following structure is the initial target architecture:

```text
src/
├── main.ts
├── app.module.ts
│
├── core/
│   ├── auth/
│   ├── authorization/
│   ├── organizations/
│   ├── users/
│   ├── memberships/
│   ├── roles/
│   ├── permissions/
│   ├── configuration/
│   └── audit/
│
├── infrastructure/
│   ├── database/
│   ├── storage/
│   ├── logging/
│   ├── events/
│   ├── cache/
│   └── messaging/
│
├── modules/
│   ├── static-cms/
│   ├── dynamic-cms/
│   ├── websites/
│   ├── applications/
│   └── module-management/
│
├── common/
│   ├── decorators/
│   ├── guards/
│   ├── interceptors/
│   ├── filters/
│   ├── pipes/
│   ├── dto/
│   └── utilities/
│
└── config/
```

This structure is a target proposal. It must be validated against the platform's requirements before implementation.

## 5. Platform Core

The Platform Core contains functionality required by all platform components.

### 5.1 Authentication

Responsibilities:

- User authentication.
- Login and logout.
- Password hashing and verification.
- Token or session management.
- Password recovery.
- Authentication validation.
- Authentication-related security controls.

Authentication must be independent of application-specific user roles.

### 5.2 User Management

Responsibilities:

- User creation and management.
- User profile management.
- Account activation and deactivation.
- Password management.
- User identity information.

### 5.3 Organization Management

Responsibilities:

- Organization creation and management.
- Organization configuration.
- Organization status.
- Organization-specific settings.

### 5.4 Membership Management

Responsibilities:

- Linking users to organizations.
- Managing membership status.
- Assigning organization-specific roles.
- Managing invitations where supported.

A user may belong to multiple organizations and have different roles in each organization.

### 5.5 Roles and Permissions

Responsibilities:

- Role definitions.
- Permission definitions.
- Role-permission assignments.
- Membership-role assignments.
- Permission evaluation.
- Authorization enforcement.

The backend is the authoritative source for all authorization decisions.

## 6. Static CMS Module

The Static CMS module manages pages and structured content.

Responsibilities:

- Page creation and management.
- Content persistence.
- Structured rich-text documents.
- Content blocks.
- Page hierarchies.
- Slug management.
- Translations.
- Draft and publishing states.
- SEO metadata.
- Content revision history.

Content operations must respect organization ownership and authorization policies.

The content model and implementation must be designed according to the platform's own content management and rendering requirements.

## 7. Dynamic CMS Module

The Dynamic CMS module manages configurable data structures and records.

Responsibilities:

- Data model definitions.
- Collection management.
- Field definitions.
- Field validation.
- Relationship definitions.
- Record management.
- Filtering and sorting.
- Pagination.
- Dynamic API access.

Dynamic model changes must be controlled and validated.

The implementation must prevent dynamic data access from bypassing authorization or organization isolation.

## 8. Module Management

The Module Management subsystem controls registered platform modules.

Responsibilities:

- Module registration.
- Module metadata.
- Module version information.
- Module activation and deactivation.
- Organization-specific activation.
- Module configuration.
- Module dependencies.
- Required permissions.

Modules must use documented platform interfaces.

The initial implementation will support trusted modules developed for the platform. Arbitrary external code execution is excluded.

## 9. Business Module Integration

Business modules contain domain-specific functionality.

Examples:

- CRM.
- HR Management.
- Asset Management.
- Booking and Scheduling.
- E-commerce.

Each business module must maintain ownership of its domain logic and data.

Business modules may use shared Platform Core services through defined interfaces.

They must not directly modify or bypass core authentication, authorization, or tenant isolation.

## 10. API Architecture

The backend will expose REST APIs initially.

API conventions must include:

- Consistent URL structures.
- Versioned API endpoints.
- Request validation.
- Standardized response formats.
- Consistent error responses.
- Pagination conventions.
- Filtering and sorting conventions.
- Authentication and authorization.
- API documentation.

The initial API versioning strategy should use a version prefix such as `/api/v1`.

Swagger / OpenAPI should be used to document available endpoints.

## 11. Controllers and Services

Controllers are responsible for handling HTTP requests.

They should:

- Validate incoming request structures.
- Apply appropriate guards and decorators.
- Call application services.
- Return consistent responses.

Services contain application and business logic.

They should:

- Enforce business rules.
- Coordinate repository and infrastructure operations.
- Apply authorization requirements where appropriate.
- Maintain data integrity.
- Avoid depending on HTTP-specific implementation details.

Controllers must not contain substantial business logic.

## 12. Data Access Architecture

Prisma is the selected ORM for the initial platform backend architecture.

Database access must follow clear ownership boundaries.

Requirements:

- Each subsystem owns its data operations.
- Database access must be organization-aware where applicable.
- Database transactions must protect related operations.
- Data validation must occur before persistence.
- Database migrations must be version-controlled.
- Cross-module access must use defined services rather than bypassing ownership boundaries.

The repository and data access strategy must be validated during technical implementation.

## 13. Multi-Tenancy and Data Isolation

Multi-tenancy must be enforced throughout the backend.

The implementation must:

- Resolve the active organization context.
- Validate organization membership.
- Apply organization-aware authorization.
- Restrict database queries to authorized organization data.
- Prevent cross-organization resource access.
- Validate organization ownership during updates and deletions.

Tenant isolation must never rely exclusively on frontend checks.

Automated tests must verify that users cannot access data belonging to unauthorized organizations.

## 14. Authentication and Authorization Guards

NestJS guards should be used to protect backend endpoints.

The authorization architecture should distinguish between:

### Authentication Guards

Verify the identity of the requesting user.

### Organization Context Validation

Verify that the user has access to the requested organization.

### Permission Guards

Verify that the user has the required permissions.

### Resource-Level Authorization

Verify that the user can access or modify a specific resource.

Decorators may be used to declare required permissions consistently.

The exact guard composition must be established during implementation.

## 15. Validation and Error Handling

The backend must provide consistent validation and error handling.

Requirements:

- Validate incoming DTOs.
- Reject invalid data.
- Sanitize input where appropriate.
- Use consistent HTTP status codes.
- Avoid exposing internal implementation details.
- Return useful error messages.
- Log unexpected errors securely.

Sensitive information must never be included in API error responses.

## 16. Internal Event Architecture

The platform should support controlled internal events.

Potential use cases:

- User created.
- Organization created.
- Membership changed.
- Content published.
- Module activated.
- Application configuration updated.

Initially, an in-process event mechanism may be sufficient.

A distributed messaging system should only be introduced when justified by actual requirements.

## 17. File and Media Storage

The backend must provide a shared storage abstraction.

Responsibilities:

- File uploads.
- File metadata.
- File validation.
- Access control.
- Media references.
- File deletion.
- Storage provider abstraction.

The storage implementation must allow future use of external object storage without changing business logic.

## 18. Security Requirements

The backend must implement:

- Secure password hashing.
- Authentication and authorization.
- Organization-level isolation.
- Input validation.
- Rate limiting where appropriate.
- Secure configuration management.
- Protection against common API vulnerabilities.
- Controlled file uploads.
- Audit logging for security-relevant operations.

Security-sensitive functionality must be implemented and enforced on the backend.

## 19. Testing Strategy

Testing must cover individual modules and their interactions.

### Unit Tests

Test services, business rules, validators, and utilities.

### Integration Tests

Test database access, service interactions, and module boundaries.

### API Tests

Test HTTP endpoints, request validation, and response behavior.

### Security Tests

Test authentication, authorization, and tenant isolation.

### End-to-End Tests

Test complete workflows across multiple backend modules.

Critical security and business rules must have automated test coverage.

## 20. Logging and Monitoring

The backend must support:

- Structured application logging.
- Error logging.
- Request correlation.
- Relevant audit events.
- Health checks.
- Operational monitoring.

Logs must avoid exposing passwords, tokens, or other sensitive information.

## 21. Configuration Management

Configuration must be centralized and environment-aware.

Supported environments should include:

- Development.
- Testing.
- Staging.
- Production.

Secrets must be provided through secure environment configuration or an appropriate secrets management solution.

Secrets must never be committed to source control.

## 22. Architectural Constraints

The following rules must be maintained:

- Platform Core must not depend on business modules.
- Business modules must not bypass Platform Core security.
- Controllers must remain thin.
- Services must own application logic.
- Database access must respect subsystem boundaries.
- Organization isolation must be enforced centrally and at resource access points.
- Modules must communicate through defined interfaces.
- Infrastructure concerns must remain separate from business logic.

## 23. Open Technical Decisions

The following decisions require validation:

- Final NestJS module structure.
- Authentication and session strategy.
- Prisma schema organization.
- Tenant isolation implementation.
- Repository and service patterns.
- API response conventions.
- Internal event mechanism.
- File storage provider.
- Logging implementation.
- Module registration mechanism.

## 24. Guiding Principle

The backend must provide a secure and consistent foundation for all platform functionality.

Its architecture must allow new capabilities to be introduced without compromising platform security, data isolation, maintainability, or module independence.
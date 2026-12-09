# System Architecture

## 1. Purpose

This document describes the high-level system architecture of CMS-Modular Platform.

It defines the main architectural components, their responsibilities, interactions, and boundaries.

The architecture is intended to provide a maintainable foundation that supports future platform expansion without introducing unnecessary complexity during the initial development phases.

## 2. Architectural Strategy

### 2.1 Modular Monolith

The initial platform will be implemented as a modular monolith.

This means:

- The platform initially runs as one deployable application.
- Each major subsystem has clearly defined responsibilities.
- Internal communication uses explicit interfaces.
- Modules maintain ownership of their business logic and data.
- Shared functionality is provided through controlled platform services.
- Components should not directly access the internal implementation of other components.

A modular monolith is the preferred starting point because it reduces operational complexity while preserving architectural separation.

### 2.2 Future Scalability

The architecture must allow individual components to evolve independently.

If future requirements justify it, selected components may be extracted into separate services.

However, microservices are not part of the initial implementation scope.

## 3. High-Level System Structure

The platform consists of six major architectural areas.

1. Platform Core
2. Static CMS
3. Dynamic CMS
4. Website & Portal Builder
5. Application Builder
6. Module System

These areas share infrastructure services but maintain clearly defined responsibilities.

## 4. Platform Core

The Platform Core provides the central infrastructure used by all platform components.

### Responsibilities

- Organization and tenant management.
- User management.
- Organization memberships.
- Authentication.
- Authorization.
- Roles and permissions.
- Platform configuration.
- Organization-specific settings.
- Module registration.
- Shared API infrastructure.
- Audit logging.
- Subscription and feature management foundations.

### Architectural Rules

- Platform Core must not contain application-specific business logic.
- Authentication and authorization must be centrally managed.
- Organization context must be available to authorized platform operations.
- Access to organization-owned resources must be tenant-aware.
- Platform services must expose explicit interfaces to other components.

## 5. Static CMS

The Static CMS manages structured website content and publishing.

### Responsibilities

- Page management.
- Rich-text content.
- Content blocks.
- Page hierarchies.
- Navigation.
- Media references.
- Translations.
- SEO metadata.
- Draft and publishing states.
- Content revisions.

### Architectural Rules

- Content management must remain independent of application-specific business logic.
- Content must support organization ownership.
- Publishing operations must enforce authorization.
- Content structures must be reusable by websites and portals.
- The CMS must support multiple presentation layers.

## 6. Dynamic CMS

The Dynamic CMS manages configurable data structures and records.

### Responsibilities

- Data model definitions.
- Collections.
- Fields and field types.
- Data validation.
- Relationships.
- Record management.
- Dynamic APIs.
- Filtering and pagination.
- Data access policies.

### Architectural Rules

- Dynamic data models must be managed independently of static pages.
- Organization ownership must be enforced.
- Data access must follow centralized authorization policies.
- Data model changes must be handled through controlled operations.
- Dynamic APIs must not bypass platform security.

## 7. Website & Portal Builder

The Website & Portal Builder provides the presentation layer for platform content and functionality.

### Responsibilities

- Website configuration.
- Portal configuration.
- Page layouts.
- Navigation configuration.
- Templates.
- Branding.
- Content presentation.
- Responsive rendering.

### Architectural Rules

- Presentation logic must be separated from content storage.
- Websites and portals must consume CMS functionality through defined interfaces.
- Organization-specific configuration must be supported.
- Public and authenticated experiences must use appropriate access policies.

## 8. Application Builder

The Application Builder provides the foundation for assembling configurable business applications.

### Responsibilities

- Application definitions.
- Application configuration.
- Application navigation.
- Reusable interface components.
- Integration with platform services.
- Integration with registered modules.
- Application-level permissions.

### Architectural Rules

- Applications must use authorized platform services.
- Application configuration must be separated from business logic.
- Reusable components should be shared where appropriate.
- Custom application functionality must not bypass platform authorization.

Visual no-code application building is a long-term capability and will be introduced incrementally.

## 9. Module System

The Module System enables the platform to be extended with independent functional capabilities.

Examples include:

- CRM.
- HR Management.
- Asset Management.
- Booking and Scheduling.
- E-commerce.
- Project Management.

### Responsibilities

- Module registration.
- Module metadata.
- Module version management.
- Module activation and deactivation.
- Organization-specific module configuration.
- Module permissions.
- Module dependencies.
- Module integration interfaces.

### Module Architecture

Each module must define:

- Unique module identifier.
- Display name and description.
- Version.
- Required permissions.
- Dependencies.
- Configuration requirements.
- Integration interfaces.

### Execution Model

The initial implementation will use controlled, trusted modules developed specifically for the platform.

Modules may execute within the modular monolith, but must follow defined architectural boundaries.

Arbitrary execution of untrusted external code is explicitly excluded from the initial implementation.

## 10. Multi-Tenancy Architecture

Multi-tenancy is a foundational architectural requirement.

The platform must support multiple organizations while ensuring that their data and operations remain isolated.

### Core Concepts

- Platform: the overall software environment.
- Organization: an independently managed customer or organizational entity.
- User: a platform identity.
- Membership: the relationship between a user and an organization.
- Role: a set of permissions assigned within an organization.
- Resource: a platform or organization-owned object.

### Tenant Isolation

- Every organization-owned resource must have an identifiable organization context.
- Database queries must enforce organization boundaries.
- API operations must validate the current organization context.
- Authorization must be evaluated within the correct organization.
- Users may have different roles in different organizations.
- Cross-organization access must never be assumed or implicitly granted.

The initial database isolation strategy will be selected after reviewing the database architecture and expected data requirements.

## 11. Shared Infrastructure

The following capabilities are shared across platform components:

### Authentication and Authorization

Centralized identity verification and permission enforcement.

### Database Infrastructure

Shared database connectivity, transaction management, and migration infrastructure.

### API Infrastructure

Consistent API conventions, validation, error handling, and documentation.

### File and Media Storage

Shared infrastructure for storing and retrieving uploaded files and media.

### Logging and Auditing

Centralized application logging and security-relevant audit events.

### Event Infrastructure

A controlled internal event mechanism for communication between components.

## 12. Component Communication

Components should communicate through explicit interfaces.

The initial communication strategy consists of:

- Direct internal service interfaces for synchronous operations.
- Internal domain events for asynchronous or decoupled reactions.
- REST APIs for external application integration.
- Shared authorization services for access control.

Components must not depend on another component's private implementation details.

## 13. Data Ownership

Each subsystem is responsible for its own business data.

| Component | Primary data ownership |
|---|---|
| Platform Core | Organizations, users, memberships, roles, permissions |
| Static CMS | Pages, content, translations, publishing metadata |
| Dynamic CMS | Data models, collections, records, relationships |
| Website & Portal Builder | Websites, portals, layouts, templates |
| Application Builder | Application definitions and configuration |
| Module System | Module registrations, versions, activation, configuration |

Shared database infrastructure does not imply shared ownership of business data.

Direct database access across subsystem boundaries should be avoided. Data should be accessed through defined services and interfaces.

## 14. Security Architecture

Security must be implemented as a platform-wide responsibility.

The architecture must provide:

- Centralized authentication.
- Backend-enforced authorization.
- Organization-aware access control.
- Secure session or token handling.
- Input validation.
- Protection against unauthorized data access.
- Secure file handling.
- Audit logging for relevant operations.
- Secure management of secrets and configuration.

Frontend permissions are for user experience only. They must never replace backend authorization checks.

## 15. Deployment Architecture

The initial deployment will prioritize simplicity.

Expected deployment components include:

- Frontend application.
- Backend application.
- Relational database.
- File or object storage.
- Configuration and secret management.
- Logging and monitoring infrastructure.

The exact infrastructure and deployment technology will be determined during technical design.

## 16. Testing Strategy

Each subsystem must be independently testable within the modular monolith.

Testing should include:

- Unit tests for business logic.
- Integration tests for subsystem interactions.
- API tests for external interfaces.
- Authorization tests.
- Multi-tenancy isolation tests.
- End-to-end tests for critical user workflows.

Architectural boundaries should be validated through automated tests where practical.

## 17. Evolution Strategy

The architecture will evolve in controlled stages.

### Initial Stage

Establish the modular monolith and Platform Core.

### Functional Expansion

Introduce Static CMS, Dynamic CMS, and the Module System.

### Application Integration

Introduce the Application Builder and develop business modules as independent extensions of the platform.

### Future Expansion

Evaluate advanced application building, additional modules, external integrations, and possible service extraction.

Architectural complexity should only be introduced when supported by concrete requirements.

## 18. Open Architectural Decisions

The following decisions require further investigation before implementation:

- Final frontend and backend technology structure.
- Database schema and tenant isolation strategy.
- Authentication and session architecture.
- Module loading and registration mechanisms.
- Internal event infrastructure.
- File and media storage strategy.
- API versioning conventions.
- Application configuration format.
- Module dependency management.

These decisions must be documented in the architecture decision records.

## 19. Guiding Principle

CMS-Modular Platform must remain a coherent platform rather than becoming a collection of tightly coupled applications.

Every subsystem must have a clear responsibility, explicit interfaces, controlled data ownership, and consistent security enforcement.

The goal is to make the platform easy to extend without making its core increasingly complex.
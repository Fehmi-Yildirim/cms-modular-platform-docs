# Database Architecture

## 1. Purpose

This document defines the database architecture of CMS-Modular Platform.

It describes the database strategy, core entities, relationships, data ownership, tenant isolation, and migration principles.

The database must provide a consistent and secure foundation for the platform while supporting future extensions through independent modules.

## 2. Database Strategy

The initial database architecture will use a relational database.

PostgreSQL is the preferred candidate because it is already used by MatchIT and supports the relational data structures required by the platform.

Prisma ORM is the preferred candidate for database access and schema management.

Both choices must be validated during the technical audit before final implementation.

### Initial Principles

- Relational data modeling.
- Explicit entity relationships.
- Referential integrity.
- Controlled database migrations.
- Organization-aware data access.
- Clear data ownership.
- Transactional consistency.
- Extensibility without unnecessary schema complexity.

## 3. Database Architecture Approach

The initial implementation will use a shared database with logically separated platform subsystems.

Each subsystem owns its data and is responsible for its data access operations.

The database may be physically shared, but business ownership and access boundaries must remain explicit.

Initial subsystems include:

- Platform Core.
- Static CMS.
- Dynamic CMS.
- Website and Portal Builder.
- Application Builder.
- Module Management.
- Business Modules.

Separate databases or schemas may be introduced in the future if justified by operational or security requirements.

## 4. Core Entity Model

The Platform Core will initially require the following entities:

| Entity | Responsibility |
|---|---|
| User | Global user identity |
| Organization | Organization or tenant |
| Membership | Relationship between a user and an organization |
| Role | Organization-specific role definition |
| Permission | Individual access permission |
| RolePermission | Relationship between roles and permissions |
| MembershipRole | Roles assigned to an organization membership |
| Invitation | Invitation to join an organization |
| AuditLog | Security and administrative activity |

## 5. User Management

### User

Represents a global platform identity.

Proposed attributes:

- id
- email
- passwordHash
- firstName
- lastName
- status
- emailVerifiedAt
- createdAt
- updatedAt

### Requirements

- A user has one global identity.
- A user may belong to multiple organizations.
- A user must not receive organization permissions simply by existing in the platform.
- User authentication must remain independent of organization-specific roles.
- User status must be considered during authentication and authorization.

Email uniqueness rules must be defined consistently across the platform.

## 6. Organization Management

### Organization

Represents an independently managed tenant.

Proposed attributes:

- id
- name
- slug
- status
- settings
- createdAt
- updatedAt

### Requirements

- Each organization must have a unique identifier.
- Organizations must have independent configuration.
- Organization status must control access where applicable.
- Organization-specific data must be isolated.
- Organization deletion and retention policies must be defined.

## 7. Membership Management

### Membership

Connects a user to an organization.

Proposed attributes:

- id
- userId
- organizationId
- status
- createdAt
- updatedAt

### Requirements

- A user may have multiple memberships.
- Each membership belongs to exactly one user and one organization.
- A user may have different permissions in different organizations.
- Membership status must be checked during authorization.
- Duplicate active memberships must be prevented.

A unique constraint should exist on the combination of userId and organizationId.

## 8. Roles and Permissions

Authorization must be based on permissions rather than application-specific hardcoded roles.

### Role

Represents a named collection of permissions.

Proposed attributes:

- id
- organizationId
- name
- description
- isSystem
- createdAt
- updatedAt

### Permission

Represents an individual access capability.

Proposed attributes:

- id
- key
- description
- createdAt

Example permission keys:

- users.read
- users.create
- users.update
- users.delete
- content.read
- content.create
- content.publish
- modules.manage
- organizations.settings.manage

### RolePermission

Connects roles to permissions.

Proposed attributes:

- roleId
- permissionId

### MembershipRole

Connects memberships to roles.

Proposed attributes:

- membershipId
- roleId

### Requirements

- Permissions must be centrally defined.
- Roles may be organization-specific.
- A membership may have multiple roles.
- Different organizations may define different roles.
- System-defined roles must be distinguishable from custom roles.
- Authorization must evaluate permissions within the active organization context.

## 9. Invitation Management

### Invitation

Represents an invitation to join an organization.

Proposed attributes:

- id
- organizationId
- email
- tokenHash
- status
- expiresAt
- invitedByMembershipId
- acceptedAt
- createdAt

### Requirements

- Invitations must be organization-specific.
- Invitation tokens must be securely generated and stored as hashes.
- Invitations must expire.
- Invitations must be usable only according to their defined status.
- Invitation acceptance must create or activate the appropriate membership.

## 10. Audit Logging

### AuditLog

Records relevant security and administrative events.

Proposed attributes:

- id
- organizationId
- actorUserId
- action
- resourceType
- resourceId
- metadata
- createdAt

Examples:

- User invited.
- Membership activated.
- Role changed.
- Permission updated.
- Module activated.
- Content published.

Audit records must not expose passwords, tokens, or other sensitive values.

Audit retention and immutability requirements must be defined before production implementation.

## 11. Static CMS Data Model

The Static CMS will initially require the following entities:

| Entity | Responsibility |
|---|---|
| ContentPage | Page metadata and content ownership |
| ContentTranslation | Language-specific page content |
| ContentRevision | Historical content versions |
| MediaAsset | Uploaded file metadata |
| Navigation | Navigation configuration |
| NavigationItem | Individual navigation entries |

### ContentPage

Proposed attributes:

- id
- organizationId
- slug
- status
- parentId
- createdByUserId
- createdAt
- updatedAt

### ContentTranslation

Proposed attributes:

- id
- contentPageId
- locale
- title
- content
- metaTitle
- metaDescription
- createdAt
- updatedAt

### Requirements

- Content must belong to an organization.
- Pages may have multiple translations.
- Each translation must identify its locale.
- Page slugs must follow defined uniqueness rules.
- Content publishing status must be explicit.
- Historical revisions must be distinguishable from current content.

The exact content representation must be validated against the existing MatchIT implementation.

## 12. Dynamic CMS Data Model

The Dynamic CMS requires configurable metadata entities.

Initial conceptual entities:

| Entity | Responsibility |
|---|---|
| DataModel | Definition of a configurable data model |
| DataField | Field definitions |
| DataRelationship | Relationships between data models |
| Collection | Managed collection configuration |
| DynamicRecord | Configurable data records |

The physical storage strategy is an open architectural decision.

Possible approaches include:

- Relational tables generated from configurable models.
- Shared record tables with structured JSON data.
- A hybrid model combining relational metadata and JSONB records.

The final approach must consider:

- Data integrity.
- Query performance.
- Relationship support.
- Schema evolution.
- Validation.
- Tenant isolation.
- API generation.
- Reporting requirements.

No storage approach should be finalized before a technical evaluation.

## 13. Module Management Data Model

The Module System will initially require:

### ModuleDefinition

Represents a registered platform module.

Proposed attributes:

- id
- key
- name
- description
- version
- status
- manifest
- createdAt
- updatedAt

### OrganizationModule

Represents activation of a module for an organization.

Proposed attributes:

- id
- organizationId
- moduleDefinitionId
- status
- configuration
- activatedAt
- updatedAt

### Requirements

- Module identifiers must be unique.
- Module versions must be tracked.
- Activation must be organization-specific.
- Module configuration must be isolated per organization.
- Dependencies must be validated before activation.
- Module permissions must be integrated with centralized authorization.

## 14. Website and Application Data Model

Potential initial entities include:

| Entity | Responsibility |
|---|---|
| Website | Website configuration |
| WebsitePage | Page assignment and presentation configuration |
| Template | Reusable presentation template |
| Application | Application definition |
| ApplicationConfiguration | Application-specific settings |
| ApplicationNavigation | Application navigation structure |

These models must remain separate from content storage and business module data.

Their exact structures will be defined when the corresponding subsystems are designed.

## 15. Tenant Isolation Strategy

Tenant isolation is a foundational database requirement.

The initial preferred direction is a shared relational database with organization ownership represented explicitly.

### Requirements

- Organization-owned records must identify their organization.
- Queries must enforce organization context.
- Relationships must not allow cross-organization references without explicit authorization.
- Database constraints should reinforce ownership boundaries where practical.
- Organization identifiers must never be trusted solely because they are supplied by the frontend.
- Tenant isolation must be tested automatically.

PostgreSQL Row-Level Security may be evaluated as an additional security layer.

Application-level authorization and data access controls remain mandatory regardless of the selected database strategy.

## 16. Data Integrity and Constraints

The database should enforce integrity through:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Required fields.
- Appropriate indexes.
- Check constraints where useful.
- Transactional operations.

Important constraints include:

- Unique user and organization membership combinations.
- Unique organization slugs.
- Unique permission keys.
- Unique role-permission combinations.
- Unique membership-role combinations.
- Unique module identifiers.
- Unique organization-module combinations.

Organization-aware uniqueness rules must be applied consistently.

## 17. Indexing Strategy

Indexes should be introduced based on query patterns.

Potential indexing candidates include:

- User email.
- Organization slug.
- Membership userId and organizationId.
- Role organizationId.
- Permission key.
- Content organizationId and slug.
- Content status.
- Module key.
- OrganizationModule organizationId and moduleDefinitionId.

Composite indexes should be evaluated for frequently used tenant-scoped queries.

Indexes must be justified by actual access patterns rather than added indiscriminately.

## 18. Database Migrations

All database schema changes must be version-controlled.

Requirements:

- Migrations must be reproducible.
- Migrations must be reviewed.
- Existing data must be protected.
- Destructive migrations require special care.
- Production migrations must follow a controlled deployment process.
- Rollback or recovery procedures must be documented.

The existing MatchIT database must not be modified as part of the platform development without a reviewed migration plan.

## 19. Data Ownership and Boundaries

Each subsystem is responsible for its own data.

| Subsystem | Data ownership |
|---|---|
| Platform Core | Users, organizations, memberships, roles, permissions |
| Static CMS | Pages, translations, revisions, media references |
| Dynamic CMS | Data models, fields, relationships, records |
| Website Builder | Websites, templates, presentation configuration |
| Application Builder | Applications and application configuration |
| Module System | Module definitions and organization activation |
| Business Modules | Domain-specific business data |

Shared database infrastructure must not become an excuse for unrestricted cross-module database access.

## 20. Backup and Recovery

The database strategy must include:

- Regular backups.
- Defined backup retention.
- Recovery procedures.
- Periodic restore testing.
- Migration recovery planning.
- Protection of backup credentials and storage.

Recovery objectives must be established before production deployment.

## 21. Open Database Decisions

The following decisions require further investigation:

- Final PostgreSQL version.
- Prisma version and configuration.
- Schema organization.
- Tenant isolation implementation.
- Dynamic CMS record storage strategy.
- JSONB usage.
- Audit log retention.
- Media metadata strategy.
- Database backup infrastructure.
- Migration and deployment procedures.

## 22. Guiding Principle

The database must support a modular platform without creating uncontrolled dependencies between subsystems.

Data ownership, tenant isolation, referential integrity, and controlled schema evolution must remain central principles throughout development.
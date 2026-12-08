# Module Architecture

## 1. Purpose

This document defines the architecture of the Module System within CMS-Modular Platform.

The Module System provides a controlled mechanism for extending the platform with independent functional capabilities.

Modules must integrate with the platform through standardized interfaces while maintaining ownership of their business logic, data, and user-facing functionality.

## 2. Architectural Vision

The platform must support an extensible ecosystem of modules.

Organizations should be able to activate and configure the functionality they require without needing separate platform installations.

Examples of potential modules:

- CRM
- HR Management
- Asset Management
- Booking and Scheduling
- Project Management
- E-commerce
- MatchIT

The Module System must make these capabilities available through a consistent platform experience.

## 3. Core Principles

The Module System follows these principles:

- **Modularity:** Each module has a clearly defined responsibility.
- **Isolation:** Modules own their business logic and data.
- **Reusability:** Modules can be used by multiple organizations.
- **Configurability:** Module settings can differ per organization.
- **Security:** Module access is controlled through platform authorization.
- **Versioning:** Module versions and compatibility must be tracked.
- **Extensibility:** New modules can be introduced through documented interfaces.
- **Maintainability:** Modules must not create unnecessary dependencies on one another.

## 4. Module Types

The architecture distinguishes between three conceptual module types.

### 4.1 Platform Modules

Platform modules provide shared functionality that is part of the central platform.

Examples:

- Static CMS
- Dynamic CMS
- Website Builder
- Application Builder
- Module Management

These components are maintained as part of the platform itself.

### 4.2 First-Party Business Modules

First-party business modules provide specific business functionality.

Examples:

- CRM
- HR Management
- Asset Management
- Booking
- MatchIT

They are developed and maintained as trusted platform extensions.

### 4.3 Future External Modules

External modules may eventually be developed by third-party developers.

This requires a controlled extension model, including:

- Module validation.
- Compatibility checks.
- Permission declarations.
- Version management.
- Installation controls.
- Security review.

External executable modules are outside the initial implementation scope.

## 5. Module Structure

Each module should follow a standardized logical structure.

Example:

```text
modules/
└── crm/
    ├── module.manifest.json
    ├── backend/
    │   ├── controllers/
    │   ├── services/
    │   ├── entities/
    │   └── crm.module.ts
    │
    ├── frontend/
    │   ├── components/
    │   ├── pages/
    │   ├── routes/
    │   └── index.ts
    │
    ├── migrations/
    ├── permissions/
    ├── events/
    ├── tests/
    └── README.md
```

This structure is a logical reference.

The actual physical structure may differ between frontend and backend repositories.

## 6. Module Manifest

Every module must provide metadata describing its identity and integration requirements.

Example:

```json
{
  "key": "crm",
  "name": "CRM",
  "description": "Customer relationship management",
  "version": "1.0.0",
  "type": "business",
  "platformVersion": "1.x",
  "dependencies": [],
  "permissions": [
    "crm.contacts.read",
    "crm.contacts.create",
    "crm.contacts.update",
    "crm.contacts.delete"
  ],
  "navigation": [
    {
      "label": "Contacts",
      "path": "/apps/crm/contacts",
      "permission": "crm.contacts.read"
    }
  ]
}
```

The manifest is declarative metadata. It must not be treated as trusted executable code.

## 7. Module Registration

The platform must maintain a registry of available modules.

Registration must include:

- Unique module identifier.
- Display name.
- Description.
- Version.
- Module type.
- Platform compatibility.
- Dependencies.
- Required permissions.
- Configuration metadata.
- Available integration points.

A module must be validated before it becomes available for activation.

## 8. Module Lifecycle

The Module System must support a controlled lifecycle.

### 8.1 Registered

The module is known to the platform but is not yet active.

### 8.2 Validated

The module metadata, compatibility, dependencies, and permissions have been checked.

### 8.3 Available

The module can be activated by an authorized platform or organization administrator.

### 8.4 Active

The module is enabled for an organization.

### 8.5 Disabled

The module is registered but unavailable to the organization.

### 8.6 Upgrade Pending

A newer compatible module version is available and requires a controlled upgrade.

### 8.7 Deprecated

The module is no longer recommended for new installations.

### 8.8 Removed

The module is no longer available for activation.

Removal must not automatically delete organization data.

## 9. Organization-Specific Activation

Modules must be activated independently for each organization.

The platform must support:

- Organization-specific activation.
- Organization-specific configuration.
- Activation permissions.
- Dependency validation.
- Module status management.
- Controlled deactivation.

A module being installed in the platform does not mean it is automatically active for every organization.

## 10. Module Permissions

Each module must declare its required permissions.

Example:

```text
crm.contacts.read
crm.contacts.create
crm.contacts.update
crm.contacts.delete

crm.companies.read
crm.companies.create
crm.companies.update
crm.companies.delete
```

The platform authorization system is responsible for evaluating these permissions.

Modules must not implement independent authentication systems or bypass centralized authorization.

## 11. Module Configuration

Modules may define configuration options.

Examples:

- Feature settings.
- Default values.
- Integration settings.
- Workflow configuration.
- Display preferences.

Configuration must be organization-specific where applicable.

Sensitive values must be stored securely and must never be exposed through unrestricted API responses.

## 12. Backend Integration

Backend modules must integrate through explicit NestJS interfaces.

The initial implementation should support:

- Module registration.
- Service interfaces.
- Controlled dependency injection.
- Permission declarations.
- Module-specific database operations.
- Internal event subscriptions.

Modules must not directly access the private services of unrelated modules.

Shared functionality must be exposed through documented platform services.

## 13. Frontend Integration

Frontend modules must integrate through controlled registration.

A module may provide:

- Navigation entries.
- Route definitions.
- Page components.
- Dashboard widgets.
- Module settings screens.
- Required permissions.

The Platform Shell is responsible for presenting authorized module functionality.

The initial implementation will use trusted modules bundled with the frontend application.

Arbitrary remote frontend code execution is excluded from the initial implementation.

## 14. Module Dependencies

Modules may depend on other modules or platform capabilities.

Dependencies must define:

- Required module identifier.
- Minimum compatible version.
- Optional maximum compatible version.
- Whether the dependency is mandatory.

The platform must validate dependencies before activation or upgrade.

Circular dependencies should be rejected.

## 15. Module Versioning

Every module must have a version.

Semantic Versioning is the preferred versioning convention.

The platform must track:

- Installed version.
- Available version.
- Compatibility requirements.
- Migration requirements.
- Upgrade status.

Breaking changes must be handled through controlled upgrades.

## 16. Module Database Ownership

Each module owns its domain-specific data.

For example:

| Module | Example data |
|---|---|
| CRM | Contacts, companies, interactions |
| HR | Employees, departments, contracts |
| Asset Management | Assets, locations, maintenance |
| Booking | Reservations, availability, resources |
| MatchIT | Candidates, recruiters, jobs, applications |

Platform Core owns shared identity, organization, membership, and authorization data.

Modules must access shared platform functionality through defined services.

## 17. Module Events

The platform should provide an internal event mechanism.

Examples:

- ModuleActivated
- ModuleDeactivated
- OrganizationCreated
- UserCreated
- ContentPublished

Modules may subscribe to authorized events.

Event contracts must be explicit and versioned where necessary.

Event handlers should be designed to handle retries and duplicate delivery where applicable.

## 18. Module Security

The Module System must ensure:

- Modules cannot bypass platform authentication.
- Permissions are centrally enforced.
- Organization data remains isolated.
- Configuration secrets are protected.
- Module dependencies are validated.
- Untrusted executable code is not loaded.
- Module operations are logged where appropriate.

Module metadata and configuration must be validated before use.

## 19. Installation and Upgrade Strategy

The initial Module System will use controlled deployment of trusted modules.

The first implementation should support:

1. Registering a module.
2. Validating its manifest.
3. Checking platform compatibility.
4. Registering permissions.
5. Activating it for an organization.
6. Applying required configuration.
7. Exposing authorized frontend functionality.

Database migrations must be managed through reviewed deployment procedures.

Module activation must not automatically execute arbitrary installation scripts.

## 20. MatchIT as the First Business Module

MatchIT will serve as the first major business module integration.

The integration process must:

- Preserve existing MatchIT functionality.
- Identify reusable platform capabilities.
- Separate recruitment-specific business logic.
- Replace application-specific authentication dependencies where appropriate.
- Integrate with centralized organizations and permissions.
- Define MatchIT module routes and navigation.
- Establish module-specific data ownership.

The existing MatchIT repositories must remain intact throughout the migration and integration process.

## 21. Future Module Marketplace

A future module marketplace may support:

- Module discovery.
- Module documentation.
- Module installation.
- Version management.
- Developer publishing.
- Compatibility information.
- Security verification.

This capability is outside the initial release scope.

## 22. Open Architectural Decisions

The following decisions require further technical investigation:

- Final manifest schema.
- Module registration mechanism.
- Backend dependency injection strategy.
- Frontend route registration.
- Module version compatibility rules.
- Dependency resolution.
- Module configuration storage.
- Module migration strategy.
- Event contract conventions.
- Future external module security model.

## 23. Guiding Principle

The Module System must make the platform extensible without compromising the integrity of its core architecture.

Every module must have explicit boundaries, controlled integration points, independent data ownership, and consistent security enforcement.
# Phase 2 — Platform Core

## 1. Objective

The objective of Phase 2 is to implement the foundational services of the CMS-Modular Platform.

Platform Core provides the shared infrastructure required by all platform features and business modules.

It establishes how users authenticate, how organizations are managed, how users become members of organizations, and how permissions are enforced.

The architecture must support multiple organizations from the beginning, with strict tenant isolation and centralized backend authorization.

## 2. Scope

This phase includes:

- User management.
- Organization management.
- Organization memberships.
- Role management.
- Permission management.
- Authentication.
- Authorization.
- Tenant context.
- Tenant isolation.
- Platform configuration.
- Audit logging foundations.
- Basic administrative interfaces.

This phase does not include the complete CMS, Dynamic CMS, website builder, or business module implementations.

## 3. Core Domain Model

The initial Platform Core domain consists of the following entities.

### 3.1 User

Represents an individual account on the platform.

Responsibilities:

- Store account information.
- Support authentication.
- Manage account status.
- Maintain user preferences where appropriate.
- Connect users to organizations through memberships.

Tasks:

- [ ] Define the User entity.
- [ ] Define required and optional user fields.
- [ ] Implement user creation.
- [ ] Implement user retrieval and updates.
- [ ] Implement account activation and deactivation.
- [ ] Define account uniqueness constraints.
- [ ] Implement secure password handling where password authentication is used.
- [ ] Add automated tests.

### 3.2 Organization

Represents an independent organization using the platform.

Responsibilities:

- Own organization-specific platform data.
- Manage organization settings.
- Control access to organization resources through memberships and permissions.

Tasks:

- [ ] Define the Organization entity.
- [ ] Define organization identification and naming.
- [ ] Implement organization creation.
- [ ] Implement organization updates.
- [ ] Implement organization status management.
- [ ] Define organization-level configuration.
- [ ] Establish ownership rules.
- [ ] Add automated tests.

### 3.3 Membership

Represents the relationship between a user and an organization.

A user may belong to multiple organizations. Each membership defines the user's access within a specific organization.

Tasks:

- [ ] Define the Membership entity.
- [ ] Connect memberships to users.
- [ ] Connect memberships to organizations.
- [ ] Define membership status.
- [ ] Implement membership creation.
- [ ] Implement membership updates.
- [ ] Implement membership activation and deactivation.
- [ ] Prevent invalid or duplicate memberships.
- [ ] Define membership-level role assignments.
- [ ] Add automated tests.

### 3.4 Role

Represents a named collection of permissions.

Roles should be assignable within an organization rather than being treated as universal business-specific user types.

Tasks:

- [ ] Define the Role entity.
- [ ] Define system-level and organization-level role requirements.
- [ ] Implement role creation and management.
- [ ] Implement role assignment to memberships.
- [ ] Define role uniqueness rules.
- [ ] Define role modification permissions.
- [ ] Add automated tests.

Initial platform roles may include:

- Organization Owner.
- Organization Administrator.
- Organization Editor.
- Organization Member.

These are initial role concepts, not immutable system requirements. Their final permissions must be explicitly defined.

### 3.5 Permission

Represents an individual authorization capability.

Permissions should describe actions on resources rather than encode application-specific user types.

Examples:

- `organization.read`
- `organization.update`
- `members.read`
- `members.invite`
- `members.manage`
- `roles.read`
- `roles.manage`
- `content.read`
- `content.create`
- `content.update`
- `content.publish`

Tasks:

- [ ] Define the Permission model or registry.
- [ ] Define permission naming conventions.
- [ ] Implement role-to-permission assignments.
- [ ] Implement permission evaluation.
- [ ] Define protected administrative actions.
- [ ] Ensure permission checks are enforced by the backend.
- [ ] Add automated tests.

## 4. Authentication

### 4.1 Authentication Architecture

Authentication establishes the identity of the user.

Authorization determines what that authenticated user is allowed to do.

These responsibilities must remain separate.

Tasks:

- [ ] Review reusable authentication infrastructure from MatchIT.
- [ ] Define the platform authentication flow.
- [ ] Implement login.
- [ ] Implement logout and session invalidation where applicable.
- [ ] Implement secure credential verification.
- [ ] Define token or session lifecycle.
- [ ] Define refresh and expiration behavior.
- [ ] Protect authentication endpoints.
- [ ] Implement account status checks.
- [ ] Add automated tests.

### 4.2 Security Requirements

- [ ] Hash passwords using an appropriate secure password hashing algorithm.
- [ ] Never store plaintext passwords.
- [ ] Validate authentication input.
- [ ] Apply appropriate rate limiting to sensitive authentication endpoints.
- [ ] Avoid exposing sensitive account information.
- [ ] Protect token and session handling.
- [ ] Avoid logging credentials or authentication secrets.
- [ ] Document authentication security assumptions.

The final token and session strategy must be validated against the application requirements and deployment environment.

## 5. Authorization

### 5.1 Centralized Authorization

All protected backend operations must enforce authorization.

Frontend route protection and hidden UI elements are usability measures, not security boundaries.

Tasks:

- [ ] Define authorization interfaces.
- [ ] Implement backend authorization guards or equivalent mechanisms.
- [ ] Implement permission evaluation services.
- [ ] Integrate authorization with organization memberships.
- [ ] Integrate authorization with roles.
- [ ] Integrate authorization with permissions.
- [ ] Define behavior for inactive memberships.
- [ ] Define behavior for inactive users.
- [ ] Add tests for unauthorized access.

### 5.2 Authorization Rules

- A user must be authenticated before accessing protected functionality.
- A user must have an active membership to access organization resources.
- A membership must have the required permissions.
- Access to organization resources must be restricted to the active organization context.
- The backend must not trust organization identifiers supplied by the frontend without validating membership and authorization.
- Administrative actions must require explicit permissions.

### 5.3 Platform-Level Access

Some operations may be platform-wide rather than organization-specific.

Tasks:

- [ ] Identify platform-level operations.
- [ ] Define platform administration requirements.
- [ ] Separate platform administration from organization administration.
- [ ] Define platform-level authorization rules.
- [ ] Prevent organization-level permissions from automatically granting platform-wide access.

## 6. Multi-Tenancy

### 6.1 Tenant Context

The organization is the initial tenant boundary.

Tasks:

- [ ] Define how the active organization is selected.
- [ ] Define how tenant context is established for requests.
- [ ] Validate that users belong to the selected organization.
- [ ] Make tenant context available to protected backend operations.
- [ ] Define behavior when no organization context is present.
- [ ] Define behavior for users with multiple memberships.

### 6.2 Data Isolation

Tasks:

- [ ] Identify all organization-owned resources.
- [ ] Establish organization ownership conventions.
- [ ] Define tenant-aware database access patterns.
- [ ] Ensure queries are scoped to the authorized organization.
- [ ] Review relationships between organization-owned entities.
- [ ] Prevent cross-tenant record access.
- [ ] Test cross-tenant access attempts.
- [ ] Document exceptions for genuinely platform-wide data.

### 6.3 Security Validation

- [ ] Test access to resources belonging to another organization.
- [ ] Test access using inactive memberships.
- [ ] Test access after membership removal.
- [ ] Test role changes.
- [ ] Test permission changes.
- [ ] Verify that direct API requests cannot bypass tenant isolation.

Tenant isolation must be enforced on the backend, not merely through frontend filtering.

## 7. Organization Management

### 7.1 Organization Administration

Tasks:

- [ ] Implement organization listing for authorized users.
- [ ] Implement organization details.
- [ ] Implement organization updates.
- [ ] Implement organization status management.
- [ ] Implement organization settings.
- [ ] Define organization creation permissions.
- [ ] Define ownership transfer requirements.

### 7.2 Membership Administration

Tasks:

- [ ] Implement organization member listing.
- [ ] Implement member invitations or onboarding.
- [ ] Implement membership activation.
- [ ] Implement membership deactivation.
- [ ] Implement role assignment.
- [ ] Implement membership removal.
- [ ] Prevent unauthorized membership administration.
- [ ] Define behavior for the last organization owner.

The invitation mechanism may be implemented in stages. Its security and authorization requirements must nevertheless be defined in this phase.

## 8. Frontend Implementation

### 8.1 Authentication Interface

- [ ] Implement login interface.
- [ ] Implement logout functionality.
- [ ] Implement authentication state handling.
- [ ] Implement protected routes.
- [ ] Implement appropriate loading and error states.
- [ ] Handle expired or invalid sessions.

### 8.2 Organization Interface

- [ ] Implement organization selection.
- [ ] Implement active organization context.
- [ ] Implement organization overview.
- [ ] Implement organization settings interface.
- [ ] Handle users without an organization membership.
- [ ] Handle users belonging to multiple organizations.

### 8.3 Membership and Role Interface

- [ ] Implement member listing.
- [ ] Implement member details.
- [ ] Implement membership status management.
- [ ] Implement role assignment interface.
- [ ] Display available actions based on permissions.
- [ ] Handle authorization errors consistently.

### 8.4 Shared Platform Components

- [ ] Implement shared authenticated application layout.
- [ ] Implement user account menu.
- [ ] Implement organization switcher.
- [ ] Implement permission-aware navigation.
- [ ] Establish reusable access-denied and error states.

## 9. API Design

Define consistent API conventions for Platform Core.

Initial API resource areas:

| Resource | Responsibility |
|---|---|
| Authentication | Login, logout, session management |
| Users | User account management |
| Organizations | Organization management |
| Memberships | Organization membership management |
| Roles | Role management |
| Permissions | Permission definitions and assignments |

Tasks:

- [ ] Define endpoint naming conventions.
- [ ] Define request and response structures.
- [ ] Define pagination conventions where needed.
- [ ] Define validation rules.
- [ ] Define error response conventions.
- [ ] Document protected endpoints.
- [ ] Document required permissions.
- [ ] Generate or maintain API documentation.

Exact endpoint paths should be finalized during implementation.

## 10. Database Implementation

Tasks:

- [ ] Implement User model.
- [ ] Implement Organization model.
- [ ] Implement Membership model.
- [ ] Implement Role model.
- [ ] Implement Permission model or registry.
- [ ] Implement role-permission relationships.
- [ ] Implement membership-role relationships.
- [ ] Define indexes and uniqueness constraints.
- [ ] Define foreign key behavior.
- [ ] Create and review database migrations.
- [ ] Verify migration behavior against existing data.
- [ ] Add database-level integrity constraints where appropriate.

The final schema must support users belonging to multiple organizations and having different roles in each organization.

## 11. Audit Logging

Establish the initial foundation for recording important platform operations.

Tasks:

- [ ] Identify security-relevant operations.
- [ ] Define the audit event structure.
- [ ] Record relevant organization and user references.
- [ ] Record membership and role changes.
- [ ] Record important administrative operations.
- [ ] Prevent sensitive credentials from entering audit logs.
- [ ] Define access rules for audit records.

A complete audit management interface is not required in this phase.

## 12. Testing Requirements

### Unit Tests

- [ ] User services.
- [ ] Organization services.
- [ ] Membership services.
- [ ] Role services.
- [ ] Permission evaluation.
- [ ] Authentication services.
- [ ] Tenant-context handling.

### Integration Tests

- [ ] User and organization relationships.
- [ ] Membership management.
- [ ] Role and permission assignments.
- [ ] Authentication endpoints.
- [ ] Organization-scoped API access.
- [ ] Database constraints.

### Security Tests

- [ ] Unauthenticated requests.
- [ ] Unauthorized requests.
- [ ] Inactive users.
- [ ] Inactive memberships.
- [ ] Cross-organization access attempts.
- [ ] Privilege escalation attempts.
- [ ] Unauthorized role changes.
- [ ] Unauthorized organization administration.

## 13. Deliverables

The expected deliverables are:

- Platform Core database schema.
- User management services.
- Organization management services.
- Membership management services.
- Role and permission infrastructure.
- Authentication infrastructure.
- Centralized backend authorization.
- Tenant-context infrastructure.
- Tenant isolation mechanisms.
- Basic Platform Core frontend interfaces.
- API documentation.
- Automated tests.
- Security and authorization documentation.

## 14. Phase Completion Criteria

Phase 2 is considered complete when:

- [ ] Users can authenticate securely.
- [ ] Organizations can be created and managed.
- [ ] Users can belong to multiple organizations.
- [ ] Memberships can be managed.
- [ ] Roles can be assigned within organizations.
- [ ] Permissions can be evaluated consistently.
- [ ] Backend authorization is enforced.
- [ ] Tenant context is established and validated.
- [ ] Cross-tenant access is prevented.
- [ ] Platform-level and organization-level permissions are separated.
- [ ] Basic administrative interfaces are operational.
- [ ] Automated tests cover the essential security boundaries.
- [ ] API and architecture documentation are updated.

## 15. Constraints and Risks

| Risk | Mitigation |
|---|---|
| Incorrect tenant isolation | Test tenant boundaries at service, API, and database levels |
| Global roles become business-specific | Keep platform permissions separate from MatchIT roles |
| Frontend becomes the only authorization boundary | Enforce all protected operations in the backend |
| Users have inconsistent memberships | Define membership lifecycle and integrity constraints |
| Privilege escalation | Restrict role and permission administration |
| Authentication migration introduces incompatibility | Validate existing MatchIT authentication requirements |
| Excessive complexity in the initial role system | Start with a clear and manageable role-permission model |

## 16. Expected Outcome

At the end of Phase 2, the CMS-Modular Platform should have a secure, organization-aware foundation.

All subsequent platform capabilities and business modules must be able to rely on Platform Core for user identity, organization context, memberships, roles, permissions, and authorization.

The next development phase is **Phase 3 — Static CMS**.
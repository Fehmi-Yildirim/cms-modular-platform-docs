# Phase 1 — Controlled Migration

## 1. Objective

The objective of Phase 1 is to prepare the existing MatchIT applications for the CMS-Modular Platform architecture.

This phase focuses on establishing reusable foundations, defining clear boundaries, and preparing the frontend and backend for independent platform development.

Migration must be incremental and controlled. The existing MatchIT applications must remain operational while the new platform foundations are being established.

[The findings from Phase 0 — Technical Audit must guide all migration decisions](https://github.com/Fehmi-Yildirim/cms-modular-platform-docs/blob/main/tickets/phase-0-audit.md).

## 2. Scope

This phase covers:

- Repository and project structure preparation.
- Frontend foundation preparation.
- Backend foundation preparation.
- Shared infrastructure identification.
- Separation of platform and MatchIT responsibilities.
- Development tooling and conventions.
- Baseline testing and build processes.
- Migration documentation.

This phase does not include implementing the complete Platform Core, Static CMS, Dynamic CMS, or Module System.

## 3. Migration Principles

The following principles must be followed:

- Preserve the original MatchIT repositories.
- Avoid unnecessary rewrites.
- Reuse existing code only after technical evaluation.
- Prefer small, reviewable migration steps.
- Keep platform infrastructure independent of MatchIT business logic.
- Avoid introducing premature abstractions.
- Maintain working build and test processes.
- Document changes and architectural decisions.
- Do not introduce breaking changes without a clear migration strategy.

## 4. Repository Preparation

### 4.1 Repository Structure

- [ ] Confirm the target platform repositories.
- [ ] Establish the frontend project structure.
- [ ] Establish the backend project structure.
- [ ] Establish the documentation structure.
- [ ] Define naming conventions.
- [ ] Define branch and commit conventions.
- [ ] Establish project-level configuration files.
- [ ] Document local development setup.

### 4.2 Existing MatchIT Repositories

- [ ] Confirm the original MatchIT repositories remain intact.
- [ ] Identify the source files required for migration.
- [ ] Record the original file locations.
- [ ] Identify dependencies between reusable components.
- [ ] Identify code that must remain MatchIT-specific.
- [ ] Define a migration sequence based on audit findings.

## 5. Frontend Foundation

### 5.1 Project Setup

- [ ] Establish the frontend application entry point.
- [ ] Configure TypeScript.
- [ ] Configure the build system.
- [ ] Configure application routing.
- [ ] Establish the initial application shell.
- [ ] Establish global styling conventions.
- [ ] Define environment configuration.
- [ ] Establish error handling conventions.

### 5.2 Shared Frontend Infrastructure

Evaluate and prepare reusable infrastructure for:

- [ ] API communication.
- [ ] Authentication state.
- [ ] User context.
- [ ] Organization context.
- [ ] Protected routes.
- [ ] Shared layouts.
- [ ] Reusable UI components.
- [ ] Form handling and validation.
- [ ] Internationalization.
- [ ] Logging and error reporting.

These foundations should support future platform features without depending on MatchIT-specific business logic.

### 5.3 Component Migration

- [ ] Identify reusable components from MatchIT.
- [ ] Classify components according to the Phase 0 audit.
- [ ] Migrate approved shared components.
- [ ] Refactor components with unnecessary business dependencies.
- [ ] Keep MatchIT-specific components separate.
- [ ] Add or adapt tests for migrated components.
- [ ] Document component ownership and responsibilities.

### 5.4 Rich-Text Editor Preparation

- [ ] Review the existing TipTap implementations.
- [ ] Compare HTML-based and JSON-based content handling.
- [ ] Identify duplicated editor functionality.
- [ ] Define a shared editor integration approach.
- [ ] Establish a consistent content representation.
- [ ] Preserve compatibility requirements identified during the audit.

The preferred direction is to use a structured content representation such as TipTap JSON where appropriate. The final implementation must be validated against existing content and rendering requirements.

## 6. Backend Foundation

### 6.1 Project Setup

- [ ] Establish the NestJS application structure.
- [ ] Configure TypeScript.
- [ ] Configure environment variables.
- [ ] Establish application configuration.
- [ ] Configure database connectivity.
- [ ] Establish API conventions.
- [ ] Configure Swagger documentation.
- [ ] Establish global validation.
- [ ] Establish exception handling.
- [ ] Establish logging conventions.

### 6.2 Shared Backend Infrastructure

Evaluate and prepare reusable infrastructure for:

- [ ] Database access.
- [ ] Authentication integration.
- [ ] Authorization integration.
- [ ] Request validation.
- [ ] Error handling.
- [ ] Logging.
- [ ] File and media storage integration.
- [ ] API documentation.
- [ ] Testing utilities.

### 6.3 Module Boundaries

- [ ] Define the initial Platform Core boundary.
- [ ] Identify shared infrastructure modules.
- [ ] Identify existing CMS functionality.
- [ ] Identify MatchIT-specific backend modules.
- [ ] Remove unnecessary cross-module dependencies where appropriate.
- [ ] Define communication conventions between modules.
- [ ] Document ownership of shared services.

No business module should bypass platform security or access another module's internal implementation without an explicit interface.

## 7. Database Preparation

### 7.1 Existing Database Assessment

- [ ] Confirm the existing database configuration.
- [ ] Review the current Prisma schema.
- [ ] Identify reusable database models.
- [ ] Identify MatchIT-specific models.
- [ ] Identify models requiring future organization ownership.
- [ ] Review migration history.
- [ ] Identify data compatibility requirements.

### 7.2 Database Foundation

- [ ] Establish the target database configuration.
- [ ] Establish migration conventions.
- [ ] Define database naming conventions.
- [ ] Establish development database setup.
- [ ] Define backup requirements.
- [ ] Document data ownership boundaries.
- [ ] Avoid introducing unvalidated schema changes.

The introduction of organization and tenant relationships will be implemented as part of Phase 2, based on the validated Platform Core design.

## 8. Authentication and Authorization Preparation

- [ ] Document existing authentication behavior.
- [ ] Identify reusable authentication primitives.
- [ ] Identify MatchIT-specific authorization assumptions.
- [ ] Separate authentication from business-specific role handling where appropriate.
- [ ] Define the integration requirements for Platform Core.
- [ ] Identify required frontend changes.
- [ ] Identify required backend changes.
- [ ] Document migration risks.

Existing roles such as `CANDIDATE`, `RECRUITER`, and `ADMIN` must remain associated with MatchIT until a deliberate integration strategy is implemented.

They must not be copied directly into the generic platform authorization model.

## 9. Development Standards

### 9.1 Code Quality

- [ ] Define formatting conventions.
- [ ] Define linting conventions.
- [ ] Define TypeScript conventions.
- [ ] Establish consistent naming conventions.
- [ ] Establish import and dependency conventions.
- [ ] Define expectations for code documentation.

### 9.2 Testing

- [ ] Establish frontend test configuration.
- [ ] Establish backend test configuration.
- [ ] Define unit testing conventions.
- [ ] Define integration testing conventions.
- [ ] Define API testing conventions.
- [ ] Establish baseline build verification.
- [ ] Ensure migrated components have appropriate tests.

### 9.3 Development Workflow

- [ ] Document how to start the frontend locally.
- [ ] Document how to start the backend locally.
- [ ] Document database setup.
- [ ] Document environment configuration.
- [ ] Define a consistent development workflow.
- [ ] Document common troubleshooting steps.

## 10. Migration Tracking

Every migration task must record:

- Source repository.
- Original file or module.
- Target location.
- Migration classification.
- Required changes.
- Dependencies.
- Tests performed.
- Migration status.

Use the following statuses:

- **NOT STARTED** — migration has not begun.
- **IN PROGRESS** — migration is being implemented.
- **BLOCKED** — migration depends on unresolved work.
- **COMPLETED** — migration has been implemented and verified.
- **REJECTED** — migration was evaluated and should not be performed.

## 11. Deliverables

The expected deliverables are:

- Initial platform frontend foundation.
- Initial platform backend foundation.
- Initial platform project structure.
- Shared infrastructure inventory.
- Approved reusable frontend components.
- Approved reusable backend components.
- Defined platform and MatchIT boundaries.
- Database preparation documentation.
- Authentication and authorization integration requirements.
- Development and testing conventions.
- Migration tracking documentation.

## 12. Phase Completion Criteria

Phase 1 is considered complete when:

- [ ] Target project structures are established.
- [ ] Frontend and backend development environments work.
- [ ] Shared infrastructure has been identified and prepared.
- [ ] Approved reusable components have been migrated or prepared.
- [ ] Platform and MatchIT responsibilities are clearly separated.
- [ ] Database migration requirements are documented.
- [ ] Authentication integration requirements are documented.
- [ ] Build and test processes are operational.
- [ ] Development setup instructions are available.
- [ ] Migration decisions are documented.
- [ ] No unnecessary disruption has been introduced into the original MatchIT applications.

## 13. Constraints and Risks

| Risk | Mitigation |
|---|---|
| Migrating too much code too early | Migrate only audited and approved components |
| Breaking existing MatchIT functionality | Preserve original repositories and validate changes |
| Platform code retaining MatchIT dependencies | Define and review module boundaries |
| Duplicate infrastructure | Inventory existing implementations before creating new ones |
| Premature architectural abstractions | Implement only what current platform requirements justify |
| Inconsistent frontend and backend conventions | Establish shared development standards |
| Database incompatibility | Validate migration requirements before schema changes |

## 14. Expected Outcome

At the end of Phase 1, the project should have a stable technical foundation for developing the CMS-Modular Platform.

The frontend and backend should be prepared for independent platform development, while existing MatchIT functionality remains protected and available for controlled integration in a later phase.

The next development phase is **Phase 2 — Platform Core**.

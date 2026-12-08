# Architecture Decisions

## 1. Purpose

This document records the architectural decisions that guide the development of the CMS-Modular Platform.

It provides a central reference for:

- Confirmed architectural decisions.
- Provisional architectural decisions.
- Open technical decisions.
- Decisions requiring validation through the existing MatchIT codebase.
- The reasoning behind important architectural choices.

The purpose is to maintain architectural consistency while avoiding premature technical commitments.

## 2. Decision Status

Every architectural decision must have one of the following statuses:

| Status | Description |
|---|---|
| Proposed | A possible direction that has not been evaluated |
| Accepted | A decision that has been approved |
| Provisional | A direction that can be used temporarily but requires validation |
| Under Review | A decision currently being evaluated |
| Rejected | An option that has been evaluated and rejected |
| Superseded | A previous decision replaced by a newer decision |

Decisions should only be marked as Accepted when their implications have been sufficiently evaluated.

## 3. Confirmed Architectural Decisions

### ADR-001: Modular Monolith Architecture

**Status:** Accepted

**Decision**

The CMS-Modular Platform will initially be developed as a modular monolith.

The application will have clearly separated subsystems and module boundaries while operating within a unified application architecture.

**Reasoning**

- Reduces initial infrastructure complexity.
- Makes local development easier.
- Simplifies deployment and maintenance.
- Allows shared infrastructure without unnecessary network communication.
- Provides a migration path towards independently deployed services if future requirements justify it.

**Consequences**

- Module boundaries must be explicit.
- Internal dependencies must be controlled.
- Business logic must remain separated.
- Modules must not directly depend on unrelated internal implementations.
- Microservices are not part of the initial implementation.

### ADR-002: Multi-Tenancy From the Beginning

**Status:** Accepted

**Decision**

Multi-tenancy is a foundational requirement and must be considered in the initial Platform Core architecture.

Organizations are first-class platform entities.

**Reasoning**

The platform must support multiple organizations with independent users, permissions, configurations, content, and business data.

**Consequences**

- Organization context must be available where required.
- Tenant ownership must be explicit.
- Data access must enforce tenant boundaries.
- Organization membership must be modeled independently from user identity.
- Cross-organization access must be explicitly authorized.
- Tenant isolation must be tested.

Not every entity necessarily belongs to one organization. Ownership and visibility must be defined according to the relevant domain.

### ADR-003: Centralized Authentication and Authorization

**Status:** Accepted

**Decision**

Authentication and authorization will be provided through Platform Core.

Business modules must integrate with the shared identity and permission infrastructure.

**Reasoning**

Independent authentication and authorization implementations would create inconsistent security behavior and unnecessary duplication.

**Consequences**

- Platform Core manages users and authentication.
- Organization membership determines organizational access.
- Roles and permissions are organization-aware.
- Business modules declare their own permissions.
- Backend authorization remains mandatory.
- Frontend visibility is not considered a security boundary.

### ADR-004: Trusted First-Party Modules Initially

**Status:** Accepted

**Decision**

The initial Module System will support trusted first-party modules.

Arbitrary third-party executable code will not be supported in the initial implementation.

**Reasoning**

Executing external code introduces security, compatibility, deployment, and maintenance risks.

**Consequences**

- Modules follow platform-defined conventions.
- Module metadata is validated.
- Module permissions are centrally managed.
- Module registration does not automatically imply permission to execute arbitrary code.
- A public marketplace is a future capability.

### ADR-005: MatchIT as the First Business Module

**Status:** Accepted

**Decision**

MatchIT will become the first fully integrated business module of the CMS-Modular Platform.

Existing MatchIT repositories and functionality must be preserved during the migration.

**Reasoning**

MatchIT provides an existing application and business domain that can validate the platform architecture in practice.

**Consequences**

- Existing code must be audited before migration.
- Existing domain logic should be reused where appropriate.
- MatchIT-specific roles must not become generic platform roles.
- Platform infrastructure should be separated from MatchIT business functionality.
- Integration should be incremental and testable.

### ADR-006: Explicit Subsystem Boundaries

**Status:** Accepted

**Decision**

Platform Core, Static CMS, Dynamic CMS, builders, and business modules must have clearly defined responsibilities and boundaries.

**Reasoning**

A modular platform must remain maintainable as functionality and the number of modules increase.

**Consequences**

- Every subsystem has defined ownership.
- Shared functionality must have explicit interfaces.
- Modules should not directly manipulate another subsystem's internal data.
- Cross-module dependencies must be documented.
- Architecture changes must preserve subsystem boundaries.

## 4. Provisional Technical Decisions

### ADR-007: Backend Technology

**Status:** Provisional

**Proposed Direction**

Continue evaluating NestJS and TypeScript as the primary backend technology.

**Reasoning**

The existing MatchIT backend already uses NestJS and TypeScript.

Reusing this technology may reduce migration effort and preserve existing infrastructure and knowledge.

**Validation Required**

- Review the existing backend architecture.
- Evaluate module boundaries.
- Review dependency injection.
- Review authentication and authorization.
- Review Prisma integration.
- Evaluate long-term maintainability.
- Identify any technical limitations.

**Final Decision:** Pending Phase 0 audit.

### ADR-008: Frontend Technology

**Status:** Provisional

**Proposed Direction**

Continue evaluating React and TypeScript for the platform frontend.

**Reasoning**

The existing MatchIT frontend already uses React and TypeScript.

Reusing the existing technology may simplify integration and component reuse.

**Validation Required**

- Review the current frontend structure.
- Evaluate routing architecture.
- Review state management.
- Review component reuse.
- Evaluate application shell integration.
- Review build and development tooling.
- Evaluate long-term maintainability.

**Final Decision:** Pending Phase 0 audit.

### ADR-009: Database Technology

**Status:** Provisional

**Proposed Direction**

Use PostgreSQL as the primary relational database and continue evaluating Prisma as the ORM and schema management tool.

**Reasoning**

The existing MatchIT application already uses PostgreSQL and Prisma.

These technologies are candidates for the shared platform infrastructure.

**Validation Required**

- Review existing database models.
- Evaluate tenant isolation.
- Review migration requirements.
- Evaluate relational data modeling.
- Review Prisma compatibility.
- Evaluate migration and deployment workflows.

**Final Decision:** Pending Phase 0 audit.

### ADR-010: Rich Text Storage

**Status:** Provisional

**Proposed Direction**

Use TipTap JSON as the preferred structured rich-text representation where appropriate.

**Reasoning**

Structured content provides a more predictable representation for editing, validation, transformation, and rendering.

**Validation Required**

- Audit existing MatchIT editor implementations.
- Identify differences between HTML and JSON workflows.
- Review existing stored content.
- Define rendering and sanitization requirements.
- Evaluate compatibility with Static CMS.

**Final Decision:** Pending Phase 0 audit and content migration analysis.

## 5. Open Architectural Decisions

The following decisions must be evaluated before their respective implementations become final.

### ADR-011: Dynamic CMS Data Storage

**Status:** Under Review

**Options**

1. Relational tables generated or managed per collection.
2. JSONB-based record storage.
3. Hybrid storage combining relational metadata and JSONB records.

**Evaluation Criteria**

- Query performance.
- Data validation.
- Relationship handling.
- Indexing.
- Schema evolution.
- API generation.
- Reporting requirements.
- Migration complexity.
- Operational maintainability.

**Decision Timing:** Before finalizing Phase 4 implementation.

### ADR-012: Module Registration and Discovery

**Status:** Proposed

**Open Questions**

- Should modules be registered through static application configuration, database records, or a combination?
- Which module metadata must be persisted?
- How should platform-level availability be controlled?
- How should module compatibility be validated?
- How should module dependencies be resolved?

**Decision Timing:** During Phase 5 design.

### ADR-013: Module Lifecycle Management

**Status:** Proposed

**Open Questions**

- Which lifecycle states are required?
- Should installation be separate from activation?
- How should module upgrades be handled?
- What happens when a module dependency becomes unavailable?
- Should uninstallation be supported initially?
- How should module data be preserved?

**Decision Timing:** During Phase 5 design.

### ADR-014: Module-to-Module Communication

**Status:** Proposed

**Proposed Direction**

Use explicit service contracts and, where useful, in-process events within the modular monolith.

**Open Questions**

- Which communication patterns are required?
- Which events need to be persisted?
- Is asynchronous processing required?
- How should failures be handled?
- How should circular dependencies be prevented?

**Decision Timing:** During Phase 5 design and implementation.

### ADR-015: Dynamic API Strategy

**Status:** Proposed

**Open Questions**

- How should collection APIs be generated?
- Which filtering and sorting capabilities are required?
- How should relationships be exposed?
- How should dynamic validation be enforced?
- How should API permissions be evaluated?
- How should API versioning work?

**Decision Timing:** During Phase 4 design.

### ADR-016: Frontend State Management

**Status:** Proposed

**Open Questions**

- Which state belongs in the application shell?
- Which state belongs to individual features?
- Which state should be managed through server-state tooling?
- Which shared state requires a central solution?
- How should organization and module context be propagated?

**Decision Timing:** During Phase 0 and Phase 1.

### ADR-017: File and Media Storage

**Status:** Proposed

**Open Questions**

- Should media be stored locally during development?
- Which object storage solution should be used in production?
- How should uploads be validated?
- How should access permissions work?
- How should tenant-specific media access be enforced?
- How should file references be managed?

**Decision Timing:** Before implementing the production-ready Static CMS media functionality.

### ADR-018: Background Processing

**Status:** Proposed

**Open Questions**

- Which tasks require background processing?
- Are scheduled tasks required?
- Is a queue system necessary?
- How should failed jobs be retried?
- How should job status be monitored?

**Decision Timing:** When concrete application requirements justify background processing.

## 6. Architecture Principles

The following principles apply to all architectural decisions and implementations.

### Maintainability

Prefer understandable, explicit architecture over unnecessary abstraction.

### Modularity

Subsystems and business modules must have clear responsibilities and integration boundaries.

### Security

Authorization must be enforced by trusted backend services.

### Tenant Isolation

Organization-owned data must be protected against unauthorized cross-tenant access.

### Reusability

Shared functionality should be implemented once when it genuinely belongs to the platform.

### Incremental Migration

Existing MatchIT functionality should be migrated in controlled steps.

### Avoid Premature Complexity

Do not introduce microservices, distributed infrastructure, plugin execution environments, or other complex systems without a demonstrated requirement.

### Technology Validation

Technical choices should be supported by repository audits, implementation requirements, and practical evaluation.

## 7. Decision-Making Process

New architectural decisions should follow this process:

1. Identify the architectural question.
2. Document the relevant context.
3. Identify realistic options.
4. Evaluate advantages and disadvantages.
5. Consider security and tenant isolation.
6. Evaluate migration and compatibility implications.
7. Select an approach.
8. Document the reasoning.
9. Define consequences and limitations.
10. Update this document when the decision changes.

Major decisions should receive an individual ADR identifier.

## 8. Decision Record Template

Use the following template when adding a new architectural decision.

### ADR-XXX: Decision Title

**Status:** Proposed / Accepted / Provisional / Under Review / Rejected / Superseded

**Context**

Describe the architectural problem or requirement.

**Decision**

Describe the selected approach.

**Options Considered**

List the relevant alternatives.

**Reasoning**

Explain why the selected approach is appropriate.

**Consequences**

Describe technical, operational, and architectural implications.

**Validation Required**

List any assumptions that still require verification.

**Related Documents**

Reference relevant architecture documents or development tickets.

## 9. Review and Maintenance

This document must be maintained throughout the project.

Tasks:

- [ ] Review decisions after Phase 0 audit.
- [ ] Update provisional technology decisions.
- [ ] Resolve decisions required by Phase 1.
- [ ] Resolve Dynamic CMS storage strategy before implementation is finalized.
- [ ] Finalize Module System decisions during Phase 5.
- [ ] Review MatchIT integration decisions during Phase 6.
- [ ] Record new architectural decisions when required.
- [ ] Mark outdated decisions as superseded.
- [ ] Keep related architecture documents consistent.

## 10. Current Architectural Direction

The current direction is:

- Modular monolith.
- Multi-tenant architecture.
- Centralized Platform Core.
- Shared authentication and authorization.
- Static CMS and Dynamic CMS as separate platform capabilities.
- Organization-level module activation.
- Trusted first-party business modules.
- PostgreSQL and Prisma as provisional database choices.
- React and TypeScript as provisional frontend choices.
- NestJS and TypeScript as provisional backend choices.
- MatchIT as the first integrated business module.
- Incremental migration based on a technical audit.

This direction provides a foundation for implementation while preserving flexibility where technical validation is still required.
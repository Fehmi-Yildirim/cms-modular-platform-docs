# Phase 6 — MatchIT Integration

## 1. Objective

The objective of Phase 6 is to integrate MatchIT into the CMS-Modular Platform as its first fully integrated business module.

MatchIT is an existing application with its own business domain, frontend, backend, and database structures.

The integration must preserve existing MatchIT functionality while gradually adapting its architecture to the platform's shared services and module conventions.

The goal is not to rebuild MatchIT from scratch.

The goal is to establish a controlled migration from an independent application into a platform-managed business module.

## 2. Scope

This phase includes:

- MatchIT architecture review.
- MatchIT domain isolation.
- Integration with Platform Core.
- Integration with the Module System.
- Authentication and authorization integration.
- Organization and tenant integration.
- Backend integration.
- Frontend integration.
- Database integration.
- API integration.
- Content management integration where appropriate.
- Migration of existing MatchIT data.
- Regression testing.
- Deployment and operational validation.

The existing MatchIT repositories must remain intact during the migration.

## 3. Existing MatchIT Application

The existing application contains reusable functionality and established business logic.

### 3.1 Frontend

The existing frontend uses:

- React.
- TypeScript.
- Vite.
- React Router.
- TipTap.
- DOMPurify.

Existing application areas include:

- Application shell.
- Components.
- Features.
- Pages.
- Services.
- Internationalization.
- Validation.

Tasks:

- [ ] Review the existing frontend architecture.
- [ ] Identify reusable components.
- [ ] Identify MatchIT-specific components.
- [ ] Review routing and layouts.
- [ ] Review authentication handling.
- [ ] Review API integration.
- [ ] Review state management.
- [ ] Review editor implementations.
- [ ] Identify required frontend migration work.

### 3.2 Backend

The existing backend uses:

- NestJS.
- TypeScript.
- Prisma.
- PostgreSQL.
- JWT authentication.
- Argon2.
- Swagger.
- Jest and Supertest.

Existing backend modules include:

- Authentication.
- Content.
- Candidates.
- Companies.
- Applications.
- Dashboard.
- Database.
- Common infrastructure.

Tasks:

- [ ] Review existing backend modules.
- [ ] Identify reusable services.
- [ ] Identify MatchIT-specific domain logic.
- [ ] Review existing controllers and services.
- [ ] Review authentication and authorization.
- [ ] Review database access patterns.
- [ ] Review API contracts.
- [ ] Identify required backend migration work.

## 4. MatchIT Domain Isolation

MatchIT must remain an independent business domain within the platform.

The following areas belong to MatchIT:

- Candidates.
- Recruiters.
- Companies.
- Jobs.
- Skills.
- Matching.
- Applications.

Tasks:

- [ ] Define MatchIT domain boundaries.
- [ ] Identify domain entities.
- [ ] Identify domain services.
- [ ] Identify business rules.
- [ ] Separate MatchIT logic from generic platform functionality.
- [ ] Define integration points with Platform Core.
- [ ] Prevent unnecessary dependencies on other business modules.
- [ ] Document the MatchIT domain model.

MatchIT-specific business roles and concepts must not become generic platform roles.

## 5. Platform Core Integration

### 5.1 Users and Organizations

MatchIT must use the platform's shared identity and organization infrastructure.

Tasks:

- [ ] Map existing MatchIT users to platform users.
- [ ] Define the relationship between MatchIT profiles and platform users.
- [ ] Integrate organization membership.
- [ ] Define MatchIT organization context.
- [ ] Define organization-level access rules.
- [ ] Preserve existing user information.
- [ ] Define account migration behavior.
- [ ] Handle duplicate or conflicting user identities.

### 5.2 Authentication

- [ ] Replace or adapt independent authentication where appropriate.
- [ ] Integrate with Platform Core authentication.
- [ ] Preserve secure password handling.
- [ ] Evaluate existing JWT behavior.
- [ ] Preserve session security.
- [ ] Define token and session migration behavior.
- [ ] Test login and logout.
- [ ] Test account recovery where supported.

Existing password hashes should only be reused if their format and verification process are compatible with the platform's authentication implementation.

### 5.3 Authorization

Existing MatchIT roles include:

- `CANDIDATE`
- `RECRUITER`
- `ADMIN`

These are MatchIT-specific business roles and must not be copied as generic platform roles.

Tasks:

- [ ] Map existing roles to the platform's organization-aware permission model.
- [ ] Define MatchIT permission namespaces.
- [ ] Define candidate-specific permissions.
- [ ] Define recruiter-specific permissions.
- [ ] Define MatchIT administrative permissions.
- [ ] Integrate backend authorization with Platform Core.
- [ ] Preserve business-specific authorization rules.
- [ ] Test cross-organization access.
- [ ] Test unauthorized access.

## 6. Module System Integration

MatchIT must be registered as a business module.

Tasks:

- [ ] Create the MatchIT module definition.
- [ ] Create the MatchIT module manifest.
- [ ] Register MatchIT with the Module Registry.
- [ ] Define platform compatibility.
- [ ] Define module dependencies.
- [ ] Declare MatchIT permissions.
- [ ] Define module configuration.
- [ ] Register backend functionality.
- [ ] Register frontend routes.
- [ ] Register navigation entries.
- [ ] Support organization-level activation.
- [ ] Ensure inactive MatchIT modules cannot expose protected functionality.

MatchIT should follow the conventions established in Phase 5.

## 7. Backend Integration

### 7.1 Backend Module Structure

Adapt the existing MatchIT backend to the platform's modular architecture.

Tasks:

- [ ] Define the MatchIT backend module structure.
- [ ] Migrate or adapt existing NestJS modules.
- [ ] Preserve domain service boundaries.
- [ ] Integrate Platform Core services through explicit interfaces.
- [ ] Integrate module permissions.
- [ ] Integrate organization context.
- [ ] Integrate centralized authorization.
- [ ] Review API endpoint conventions.
- [ ] Review exception and validation handling.
- [ ] Maintain API documentation.

### 7.2 Domain Services

Review and integrate:

- Candidate services.
- Recruiter services.
- Company services.
- Job services.
- Skill services.
- Matching services.
- Application services.

Tasks:

- [ ] Preserve existing business rules.
- [ ] Separate platform infrastructure from domain logic.
- [ ] Define service contracts.
- [ ] Identify shared functionality.
- [ ] Avoid unnecessary rewrites.
- [ ] Add regression tests.

### 7.3 API Integration

- [ ] Review existing API routes.
- [ ] Define platform API conventions.
- [ ] Preserve required API functionality.
- [ ] Update authentication requirements.
- [ ] Update authorization requirements.
- [ ] Enforce organization context.
- [ ] Document changed API contracts.
- [ ] Test frontend-backend integration.

## 8. Frontend Integration

### 8.1 Application Structure

Adapt the MatchIT frontend to the platform's application shell and module integration conventions.

Tasks:

- [ ] Review the existing frontend structure.
- [ ] Identify reusable components.
- [ ] Integrate the platform application shell.
- [ ] Integrate organization context.
- [ ] Integrate platform authentication.
- [ ] Integrate module navigation.
- [ ] Register MatchIT routes.
- [ ] Apply permission-aware route handling.
- [ ] Preserve existing MatchIT user experiences.

### 8.2 Shared UI Components

Review existing components for potential reuse.

Tasks:

- [ ] Identify reusable UI components.
- [ ] Identify MatchIT-specific UI components.
- [ ] Define shared component ownership.
- [ ] Avoid unnecessary duplication.
- [ ] Establish consistent design conventions.
- [ ] Migrate components selectively.

### 8.3 Rich Text Editor

The existing application contains two TipTap editor implementations:

- `RichTextEditor`, which works with HTML.
- `CmsRichTextEditor`, which works with TipTap JSON.

Tasks:

- [ ] Audit both implementations.
- [ ] Identify their functional differences.
- [ ] Define a shared editor architecture.
- [ ] Prefer TipTap JSON as the structured content representation where appropriate.
- [ ] Define HTML rendering and sanitization requirements.
- [ ] Preserve existing content.
- [ ] Test editor compatibility.

The consolidation should be based on actual functionality and content requirements rather than assuming both implementations can be replaced without migration work.

## 9. Database Integration

### 9.1 Database Architecture

The existing MatchIT backend uses PostgreSQL and Prisma.

Tasks:

- [ ] Review existing database models.
- [ ] Review existing Prisma configuration.
- [ ] Identify platform-level entities.
- [ ] Identify MatchIT-specific entities.
- [ ] Define database ownership.
- [ ] Define relationships with Platform Core.
- [ ] Review tenant isolation requirements.
- [ ] Define migration order.
- [ ] Preserve existing data integrity.

### 9.2 Data Migration

- [ ] Identify existing MatchIT data.
- [ ] Map existing users to platform users.
- [ ] Map organization-related data.
- [ ] Identify records requiring transformation.
- [ ] Define migration scripts.
- [ ] Define validation procedures.
- [ ] Define rollback procedures.
- [ ] Perform migration in a controlled environment.
- [ ] Verify record counts and relationships.
- [ ] Verify data integrity after migration.

### 9.3 Tenant Isolation

MatchIT data must respect the platform's organization boundaries.

Tasks:

- [ ] Identify organization-owned entities.
- [ ] Define ownership relationships.
- [ ] Apply organization context to data access.
- [ ] Review queries for missing tenant restrictions.
- [ ] Test cross-organization access.
- [ ] Verify authorization at service and API levels.

Not every MatchIT entity should automatically be assumed to belong to a single organization. Candidate profiles, company records, job listings, and applications may have different ownership and visibility requirements. These rules must be established through domain analysis.

## 10. Static CMS Integration

MatchIT already contains content management functionality.

Existing functionality includes:

- Content pages.
- Content translations.
- Draft and published statuses.
- Private and archived content.
- Slug generation.
- TipTap JSON validation.
- Multilingual content.

Tasks:

- [ ] Audit existing MatchIT content functionality.
- [ ] Identify functionality already provided by the platform Static CMS.
- [ ] Define which content should move to the shared Static CMS.
- [ ] Define which content remains MatchIT-specific.
- [ ] Map existing content models.
- [ ] Preserve translations.
- [ ] Preserve publication status.
- [ ] Preserve existing URLs where required.
- [ ] Define content migration.
- [ ] Test content rendering and editing.

Avoid duplicating generic CMS functionality inside MatchIT when the platform already provides an equivalent capability.

## 11. Internationalization

- [ ] Review existing translation architecture.
- [ ] Preserve supported languages.
- [ ] Integrate with platform internationalization conventions.
- [ ] Define ownership of shared translations.
- [ ] Preserve MatchIT-specific translations.
- [ ] Test language switching.
- [ ] Test translated content.

## 12. Security and Data Protection

- [ ] Preserve existing security controls.
- [ ] Integrate centralized authentication.
- [ ] Integrate centralized authorization.
- [ ] Validate organization context.
- [ ] Enforce tenant isolation.
- [ ] Review sensitive candidate information.
- [ ] Review company and recruiter data access.
- [ ] Review application visibility rules.
- [ ] Review file and media access.
- [ ] Review input validation and output sanitization.
- [ ] Review API security.
- [ ] Audit access to sensitive business data.

## 13. Testing Requirements

### Unit Tests

- [ ] MatchIT domain services.
- [ ] Business rules.
- [ ] Permission mapping.
- [ ] Organization context.
- [ ] Data transformation.
- [ ] Content migration logic.

### Integration Tests

- [ ] Platform authentication.
- [ ] Platform authorization.
- [ ] Organization membership.
- [ ] Module activation.
- [ ] MatchIT backend integration.
- [ ] MatchIT frontend integration.
- [ ] Database integration.
- [ ] Static CMS integration.
- [ ] API contracts.

### Regression Tests

- [ ] Candidate functionality.
- [ ] Recruiter functionality.
- [ ] Company functionality.
- [ ] Job management.
- [ ] Matching functionality.
- [ ] Application workflows.
- [ ] Dashboard functionality.
- [ ] Content management.
- [ ] Internationalization.

### Security Tests

- [ ] Cross-organization access.
- [ ] Unauthorized candidate data access.
- [ ] Unauthorized recruiter operations.
- [ ] Unauthorized company operations.
- [ ] Unauthorized application access.
- [ ] Inactive module access.
- [ ] Privilege escalation.
- [ ] Sensitive data exposure.

## 14. Deployment and Operational Readiness

- [ ] Define deployment configuration.
- [ ] Define environment variables.
- [ ] Define database migration execution.
- [ ] Define backup requirements.
- [ ] Define rollback procedures.
- [ ] Verify logging.
- [ ] Verify error monitoring.
- [ ] Verify health checks.
- [ ] Verify production configuration.
- [ ] Document operational requirements.

## 15. Deliverables

The expected deliverables are:

- Integrated MatchIT module.
- MatchIT module manifest.
- MatchIT backend integration.
- MatchIT frontend integration.
- Platform authentication integration.
- Platform authorization integration.
- Organization and tenant integration.
- MatchIT database integration.
- Existing data migration procedures.
- Static CMS integration.
- Preserved MatchIT business functionality.
- Automated tests.
- Updated technical documentation.
- Deployment and rollback documentation.

## 16. Phase Completion Criteria

Phase 6 is considered complete when:

- [ ] MatchIT is registered as a platform business module.
- [ ] MatchIT can be activated for supported organizations.
- [ ] MatchIT uses Platform Core authentication.
- [ ] MatchIT uses centralized authorization.
- [ ] MatchIT business permissions are correctly mapped.
- [ ] Organization context is consistently enforced.
- [ ] Tenant isolation is verified.
- [ ] Existing MatchIT business functionality is preserved.
- [ ] Frontend integration is complete.
- [ ] Backend integration is complete.
- [ ] Database migration is validated.
- [ ] Existing content is migrated or retained according to the agreed content strategy.
- [ ] Existing API integrations work as expected.
- [ ] Regression tests pass.
- [ ] Security tests pass.
- [ ] Deployment and rollback procedures are documented.

## 17. Constraints and Risks

| Risk | Mitigation |
|---|---|
| Existing functionality is lost during migration | Perform a detailed audit and regression testing |
| Authentication migration causes account problems | Define and test account migration procedures |
| Existing roles conflict with platform roles | Map business permissions explicitly |
| Tenant boundaries are unclear | Analyze ownership and visibility per domain entity |
| Database migration causes data loss | Use backups, validation, and rollback procedures |
| CMS functionality becomes duplicated | Reuse shared Static CMS capabilities |
| Integration requires excessive rewrites | Preserve existing domain logic and migrate incrementally |
| Frontend integration disrupts existing workflows | Use controlled migration and user-flow testing |

## 18. Expected Outcome

At the end of Phase 6, MatchIT should operate as the first fully integrated business module of the CMS-Modular Platform.

The platform should provide shared infrastructure for identity, organizations, permissions, module management, and CMS functionality, while MatchIT retains ownership of its recruitment and matching domain.

The integration should demonstrate that the platform architecture can support additional business modules without requiring each module to independently implement the same platform infrastructure.

This phase completes the initial platform implementation roadmap.
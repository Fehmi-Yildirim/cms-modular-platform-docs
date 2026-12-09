# Phase 0 – Technical Audit

**Project:** CMS-Modular Platform  
**Status:** Completed – Initial Assessment  
**Phase:** 0 – Technical Audit

## 1. Purpose

The purpose of this audit is to assess the existing MatchIT frontend and backend repositories and determine which parts can be reused, adapted, or isolated as modules within CMS-Modular Platform.

The audit focuses on the existing architecture, authentication and authorization, database structure, business domains, CMS functionality, reusable infrastructure, and technical risks.

The objective is to establish a controlled migration strategy rather than initiate a complete rewrite.

## 2. Repositories Reviewed

The following repositories were reviewed:

- [matchit-frontend](https://github.com/Fehmi-Yildirim/matchit-frontend)
- [matchit-backend](https://github.com/Fehmi-Yildirim/matchit-backend)

The existing repositories will be preserved. Migration and integration should take place incrementally.

## 3. Frontend Assessment

### 3.1 Technology Stack

The existing frontend uses:

- React 19
- TypeScript
- Vite 8
- React Router 7
- TipTap
- DOMPurify
- Vitest and React Testing Library

### 3.2 Architecture

The frontend uses a feature-oriented structure with areas such as:

- Authentication
- Candidates
- Recruiters
- Jobs
- Applications
- Matching
- Skills
- Administration

Routing is managed through React Router with separate route guards for authenticated users and MatchIT-specific roles.

The current structure provides a useful starting point. However, page components are partly centralized outside the feature folders. Further separation between shared platform components and module-specific functionality will be needed.

### 3.3 Authentication

Authentication is centralized through React Context.

The access token is stored in `localStorage` and attached to API requests through a shared API client.

The current route guards provide frontend navigation and user experience controls. They must not be considered security boundaries.

**Assessment:**

- Preserve and inspect reusable authentication infrastructure.
- Reconsider token storage and session management.
- Replace MatchIT-specific frontend role checks with platform permissions and organization context.
- Keep MatchIT profile and business-role logic within the MatchIT module.

## 4. Backend Assessment

### 4.1 Technology Stack

The backend uses:

- NestJS 11
- TypeScript
- Prisma 7
- PostgreSQL
- JWT
- Argon2
- class-validator
- Swagger
- Jest and Supertest

### 4.2 Architecture

The backend follows a modular monolith architecture.

The root application module registers separate modules for authentication, users, candidates, recruiters, companies, jobs, applications, matching, skills, content, and supporting infrastructure.

This architecture aligns with the initial architectural direction of CMS-Modular Platform.

The existing module structure should be preserved where practical, while introducing explicit platform and business-module boundaries.

### 4.3 API Infrastructure

The backend already provides:

- Versioned API prefix (`api/v1`)
- Global request validation
- DTO transformation and validation
- CORS configuration
- Swagger documentation
- Authentication guards
- Rate limiting

These are useful foundations for the platform backend.

## 5. Authentication and Authorization

The existing authentication system uses JWT and Argon2 password hashing.

The JWT strategy retrieves the current user from the database and verifies the user's active status. This avoids relying exclusively on role information stored in a token.

The current authorization model uses global MatchIT roles:

- `CANDIDATE`
- `RECRUITER`
- `ADMIN`

This model is specific to MatchIT and is not sufficient for a multi-tenant platform.

### Required Platform Model

The platform should introduce:

- User
- Organization
- Membership
- Role
- Permission

A user may belong to multiple organizations and have different permissions within each organization.

Authorization must be enforced centrally on the backend, including resource-level and organization-level access checks.

MatchIT-specific profiles and roles should remain within the MatchIT module.

## 6. Database and Domain Assessment

The existing Prisma schema contains both general user/authentication entities and MatchIT-specific business entities.

The current database includes:

- User
- Candidate
- Recruiter
- Company
- Job
- Skill
- CandidateSkill
- JobRequirement
- Match
- Application
- ContentPage
- ContentTranslation
- SystemSetting

The schema does not currently contain a generic organization, membership, role, or permission model.

### Domain Separation

The following entities belong to the MatchIT business domain:

- Candidate
- Recruiter
- Company
- Job
- Skill
- CandidateSkill
- JobRequirement
- Match
- Application

The platform must distinguish between an Organization and a MatchIT Company.

An Organization represents a platform tenant. A Company represents a business entity within the MatchIT domain.

These concepts must not be merged.

## 7. MatchIT Business Module Assessment

### 7.1 Candidates

Candidate profiles, skills, CV management, and candidate-specific functionality belong to the MatchIT module.

CV upload validation contains useful security measures, including MIME and file-signature checks.

The current file storage implementation uses the local filesystem.

A reusable storage abstraction should be introduced at platform level. MatchIT can then use this infrastructure for CV storage.

A potential cleanup issue was identified: some file deletion operations swallow filesystem errors, which can leave orphaned files.

### 7.2 Recruiters and Companies

Recruiter profiles are directly associated with users.

A recruiter can create and manage a company through the current MatchIT implementation.

The current model does not provide a generic organization membership system or a complete company membership workflow.

Recruiter and Company functionality should remain within MatchIT.

Platform organizations and memberships should be implemented independently.

### 7.3 Jobs

Job management includes creation, editing, publication, pausing, closing, and reopening.

Job access is restricted through recruiter and company relationships.

This functionality is MatchIT-specific.

### 7.4 Applications

Applications connect candidates and jobs.

The service enforces ownership checks for candidates and company-scoped access for recruiters.

CV access is restricted to the candidate or an authorized recruiter associated with the relevant company.

The existing resource-level authorization logic provides useful patterns, but must be integrated with the platform authorization model.

### 7.5 Skills

The Skills module currently provides a global MatchIT skill catalog.

It should remain within MatchIT during the initial migration.

Other platform modules may require their own taxonomies or catalogs. The existing skill catalog should not automatically become a universal platform taxonomy.

### 7.6 Matching

Matching calculates compatibility between candidates and jobs based on weighted requirements.

The implementation depends on Candidates, Jobs, Skills, and Company relationships.

Matching should remain a separate domain module within MatchIT.

Recalculation currently takes place synchronously. Background processing may be considered when workload and scale justify it.

## 8. Existing Static CMS Assessment

The existing Content module provides a useful foundation for the future Static CMS module.

Current functionality includes:

- Content pages
- Multiple language translations
- TipTap JSON content storage
- Automatic slug generation
- Draft and publication handling
- Public content retrieval
- Administrative content management
- Content status management

The database uses `ContentPage` and `ContentTranslation`.

Supported content statuses are:

- `DRAFT`
- `PUBLISHED`
- `PRIVATE`
- `ARCHIVED`

Supported locales are currently hardcoded to English and Dutch.

The backend includes a TipTap JSON validator that restricts supported nodes, marks, and link formats.

### Required Adaptations

The existing Content module must be adapted to support:

- Organization-level content ownership
- Organization-aware authorization
- Configurable supported locales
- Shared media and asset management
- A clearly defined publication workflow
- Future reusable content blocks and templates where required

The existing content records and translations should be preserved during migration.

**Recommendation:** Reuse the existing Content functionality selectively as the foundation for Static CMS instead of rebuilding it from scratch.

## 9. Reusable Components and Infrastructure

The following components are candidates for reuse:

| Component | Assessment |
|---|---|
| NestJS modular architecture | Reuse |
| Prisma and PostgreSQL | Reuse and extend |
| API infrastructure | Reuse |
| DTO validation | Reuse |
| JWT and Argon2 primitives | Selective reuse |
| Authentication context | Adapt |
| Frontend API client | Reuse |
| Shared UI components | Inspect and selectively reuse |
| TipTap content validation | Reuse and extend |
| Static CMS functionality | Selective reuse |
| CV validation | Reuse where appropriate |
| Local file storage | Replace with storage abstraction over time |

All reusable components must be reviewed for platform compatibility before integration.

## 10. Technical Risks

The audit identified the following architectural and technical risks.

### 10.1 Multi-Tenancy

The existing database does not provide organization-level tenant isolation.

This is a foundational requirement and must be addressed before integrating multiple organizations into the platform.

### 10.2 Authorization

Global MatchIT roles cannot provide the required platform-level permission model.

Backend authorization must support organization context, membership, permissions, and resource ownership.

### 10.3 Authentication and Token Storage

The current frontend stores access tokens in `localStorage`.

The platform should evaluate its session and token strategy, including the security implications of XSS and the alternative of HttpOnly cookies with appropriate CSRF protection.

### 10.4 File Storage

The current implementation uses local filesystem storage.

A storage abstraction is required to support future storage providers and reliable file lifecycle management.

### 10.5 Module Boundaries

Several MatchIT domains are closely connected.

The platform should establish explicit module interfaces and avoid uncontrolled dependencies between business modules.

### 10.6 Matching Scalability

Synchronous matching recalculation may become expensive as data volume increases.

Background processing can be introduced when justified by actual workload.

### 10.7 CMS Extensibility

The current CMS is relatively simple and tied to MatchIT's global administrator model.

Organization ownership, configurable languages, media management, and more flexible publication workflows are required for platform use.

## 11. Recommended Target Structure

The initial target architecture should distinguish between the following areas.

### Platform Core

- Users
- Organizations
- Memberships
- Roles
- Permissions
- Authentication
- Platform configuration

### Platform Modules

- Static CMS
- Dynamic CMS
- Website and Portal Builder
- Application Builder
- Module Management

### MatchIT Module

- Candidates
- Recruiters
- Companies
- Jobs
- Skills
- Matching
- Applications

### Shared Infrastructure

- Database infrastructure
- API infrastructure
- File storage
- Logging
- Background processing
- Validation

The exact module interfaces and dependencies will be defined during implementation planning.

## 12. Migration Strategy

A controlled migration is recommended.

The existing MatchIT repositories should remain available throughout the process.

The recommended high-level sequence is:

1. Establish the platform foundation and organization-aware data model.
2. Introduce platform authentication and authorization.
3. Establish shared infrastructure and module boundaries.
4. Implement or migrate Static CMS with preservation of existing content.
5. Introduce Dynamic CMS.
6. Establish the module management system.
7. Integrate MatchIT as the first business module.
8. Migrate and validate existing MatchIT functionality incrementally.

The exact migration order and data migration procedures should be finalized before implementation begins.

## 13. Open Technical Decisions

The following decisions require further design or validation:

- Authentication session and token strategy.
- Exact organization and membership model.
- Role and permission assignment model.
- Database ownership and module-level data boundaries.
- Dynamic CMS storage strategy.
- Configurable localization architecture.
- Media and file storage provider.
- Background job infrastructure.
- Application Builder scope and extension model.
- Module activation and dependency management.

These decisions should not be prematurely locked without sufficient requirements and technical validation.

## 14. Audit Conclusion

The existing MatchIT application provides a valuable technical and functional foundation for CMS-Modular Platform.

Its modular backend architecture, database infrastructure, authentication primitives, API infrastructure, and existing Static CMS functionality offer several opportunities for reuse.

However, MatchIT is currently a single business application with global roles and no generic tenant model.

The most important architectural changes are:

1. Introduce multi-tenancy.
2. Implement organization-aware authorization.
3. Separate Platform Core from MatchIT business functionality.
4. Establish explicit module boundaries.
5. Introduce shared infrastructure where appropriate.
6. Migrate existing functionality incrementally.

A complete rewrite is not recommended.

The preferred approach is to preserve the existing MatchIT repositories and selectively migrate their functionality into the new platform architecture.

**Phase 0 – Technical Audit is complete at the initial assessment level.**

The next phase is to define the migration approach in detail and prepare the first implementation steps.

# CMS-Modular Platform

## Modular Content & Business Application Platform

CMS-Modular Platform is a modular software foundation that enables organizations to build, manage, and extend websites, portals, dashboards, and business applications through a centralized platform.

The platform combines content management, application development, and extensible business functionality within a unified architecture.

## Project Objective

To develop a flexible, scalable, and extensible platform architecture in which functionality can be added, configured, and managed as independent modules.

The platform is designed to support both non-technical users and software developers.

## Core Components

| Component | Description |
|---|---|
| Platform Core | Centralized user, organization, authentication, and authorization management |
| Static CMS | Management of pages, content, media, and navigation |
| Dynamic CMS | Dynamic data models, collections, relationships, and APIs |
| Website & Portal Builder | Creation and management of websites and portals |
| Application Builder | Development of business applications |
| Module System | Extension through independent functional modules |

## Architecture Principles

- **Modularity:** Functionality is organized into clearly separated components.
- **Reusability:** Shared functionality is developed centrally.
- **Multi-tenancy:** Multiple organizations can use the platform independently.
- **Security:** Authentication, authorization, and access control are centrally managed.
- **Scalability:** The architecture supports future growth and expansion.
- **Maintainability:** Clear boundaries exist between the platform core and individual modules.
- **API-first:** Platform functionality is accessible through standardized interfaces.

## Development Approach

The initial implementation will follow a modular monolith architecture. This keeps the initial system manageable while maintaining clear internal boundaries between its components.

Existing functionality from MatchIT will be evaluated for reusability. The existing MatchIT application must remain intact and operational throughout the development process. Ultimately, MatchIT will be integrated as the first business application module.

## Development Phases

0. Technical audit of the existing MatchIT codebase.
1. Controlled migration of reusable functionality.
2. Development of the Platform Core.
3. Development of the Static CMS.
4. Development of the Dynamic CMS.
5. Development of the Module System.
6. Integration of MatchIT as the first application module.

## Repository Structure

- `vision/` – Project vision and product requirements.
- `architecture/` – Technical architecture documentation.
- `roadmap/` – Development roadmap.
- `tickets/` – Development tasks and implementation phases

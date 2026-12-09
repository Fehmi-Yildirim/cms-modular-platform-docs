# Frontend Architecture

## 1. Purpose and Status

This document describes the intended frontend architecture of CMS-Modular Platform. It is the architectural starting point for frontend development, not an immutable or final blueprint.

The architecture must be validated and refined as implementation progresses. Technical decisions may be reassessed when practical requirements, implementation experience, or better solutions justify a change. The documentation must be updated to reflect agreed decisions and the architecture that is actually implemented.

The frontend must provide a consistent platform experience while supporting platform administration, CMS capabilities, Website and Portal Builder, Application Builder, and independently developed business modules.

The frontend is a new implementation designed independently from the ground up. No code, components, styles, layouts, templates, or frontend architecture from MatchIT are to be reused. MatchIT may only be considered as an example of requirements or problems that the new platform should address differently.

## 2. Architectural Goals and Principles

The frontend architecture should support:

- Clear separation of platform functionality, features, business modules, and runtime experiences.
- A maintainable feature-oriented structure with explicit boundaries.
- Reusable design foundations and UI components.
- Flexible layouts and templates without duplicating feature functionality.
- Centralized styling, theming, validation, API communication, and cross-cutting behavior.
- Responsive experiences for desktop, tablet, and mobile.
- Accessibility and internationalization from the beginning.
- Type safety, testability, and predictable error handling.
- Extensibility without allowing modules to compromise platform functionality.
- Incremental implementation without creating unnecessary abstractions too early.

The architecture should favor clear responsibilities and composition over tightly coupled components or a single oversized shared layer.

## 3. Frontend Application Boundaries

The initial frontend can be delivered as one React application, while maintaining logical boundaries that allow areas to evolve independently.

### 3.1 Application Foundation

The application foundation is responsible for starting and configuring the frontend.

Responsibilities include:

- Application bootstrap.
- Global providers.
- Router setup.
- Environment-specific configuration.
- Global error boundaries.
- Application-wide initialization.

### 3.2 Platform Shell

The Platform Shell provides the common environment in which platform features and authorized modules are presented.

Responsibilities include:

- Global application frame.
- Main navigation and navigation composition.
- Organization context and organization selection.
- User profile and account actions.
- Global notifications.
- Theme selection and user interface preferences.
- Authentication state integration.
- Permission-aware navigation.
- Layout selection for platform areas.

The shell owns the overall platform experience. Individual features and modules may contribute navigation entries through defined interfaces, but must not directly replace or modify protected shell functionality.

### 3.3 Platform Core Services

Platform Core Services provide cross-cutting frontend capabilities used by multiple features.

Examples include:

- Authentication and session state.
- API communication.
- Permission and access-context handling.
- Organization context.
- Navigation registration.
- Notification delivery.
- Application configuration.

These services must remain independent of individual business modules.

### 3.4 Platform Features

Platform features provide user-facing platform functionality.

Examples include:

- Dashboard.
- User management.
- Organization management.
- Role and permission management.
- Platform settings.
- Module management.

Each feature should own its pages, feature-specific components, hooks, API services, types, and tests where appropriate.

### 3.5 CMS Features

CMS functionality includes:

- Static CMS.
- Dynamic CMS.
- Page and content management.
- Rich-text and structured content editing.
- Media library.
- Navigation management.
- Content translations.
- Publishing workflows.
- Collections and content types.

CMS features should use the shared design system and platform services without becoming dependent on unrelated business modules.

### 3.6 Builder Experiences

Website & Portal Builder and Application Builder are platform capabilities and must be designed as first-class parts of the platform.

Their frontend architecture should distinguish between:

1. **Builder Management UI** — interfaces used to configure, manage, and administer websites, portals, and applications.
2. **Builder Editing Experience** — visual editing interfaces, including component selection, configuration panels, canvas or preview areas, and editing controls.
3. **Preview Runtime** — the environment used to preview an unpublished or in-progress configuration.
4. **Published Runtime** — the environment that renders the configured website, portal, or application for its intended users.

These experiences may share design-system foundations and rendering primitives, but their responsibilities and runtime requirements must remain explicit. The published runtime should not depend unnecessarily on the administrative Platform Shell.

The detailed runtime architecture will be developed when the builder capabilities are designed.

### 3.7 Business Modules

Business modules provide domain-specific functionality, for example:

- CRM.
- HR Management.
- Asset Management.
- Booking.
- E-commerce.

A module owns its domain-specific pages, components, services, types, and routes. It integrates with the platform through documented extension points and must not introduce dependencies into Platform Core.

## 4. Layout, Template, Theme, and Component Architecture

These concepts have different responsibilities and must not be treated as interchangeable.

### 4.1 Layout System

A layout defines the structural arrangement of an interface.

Examples of layout elements include:

- Header.
- Sidebar.
- Main navigation.
- Secondary navigation.
- Footer.
- Content area.
- Toolbars.
- Panels.
- Responsive navigation behavior.

Layouts determine how interface regions are arranged and how they adapt to available screen space. They should not contain feature-specific business logic.

### 4.2 Layout Templates

A layout template defines a reusable, concrete composition of structural elements for a particular experience.

Possible template families include:

- Authentication.
- Dashboard.
- Platform Administration.
- CMS Workspace.
- Website Builder.
- Portal.
- Application.
- Module Workspace.

Templates combine layouts and shared components to establish a consistent page composition. A template may have multiple variants where different experiences require alternative arrangements.

### 4.3 Template Variants

Template variants provide alternative presentations of the same general composition without duplicating the underlying feature functionality.

For example, an administration template may support different navigation arrangements or content densities. Variants should be explicit and configurable rather than implemented as unrelated copies of the same template.

### 4.4 Style System and Design Tokens

The style system defines the visual foundations used throughout the frontend.

It should provide centralized design tokens for:

- Color palettes.
- Typography.
- Font sizes and weights.
- Spacing.
- Sizing.
- Borders and radii.
- Shadows.
- Elevation.
- Breakpoints.
- Motion and transitions.
- Focus and interaction states.

Components and templates should consume these foundations instead of introducing arbitrary, duplicated visual values.

### 4.5 Theme System

A theme defines the visual identity applied to the design system.

The architecture should allow for:

- Light and dark themes.
- Platform-level default themes.
- Organization-specific branding where required.
- Configurable brand colors and visual identity.
- Theme-aware components and templates.

Theme configuration must be separated from structural layout decisions. Changing a theme should not require rebuilding the layout or duplicating components.

### 4.6 Responsive System

Responsive behavior must be designed into layouts, templates, and components.

The system should account for:

- Desktop.
- Tablet.
- Mobile.
- Different content densities and available space.
- Navigation adaptation.
- Touch and keyboard interaction.

Breakpoints and responsive rules should be centralized and consistently applied.

### 4.7 Component System

The component system provides reusable functional UI elements.

Examples include:

- Buttons.
- Inputs.
- Selectors.
- Checkboxes and radio controls.
- Dialogs and drawers.
- Tables.
- Tabs.
- Menus.
- Tooltips.
- Notifications.
- Loading and empty states.
- Form controls.

Components should support documented variants, states, accessibility requirements, and theme tokens. They should not contain feature-specific business rules.

**Guiding distinction:** layouts define structure; templates define composition; themes define visual identity; design tokens define visual foundations; components provide reusable interface behavior.

## 5. Proposed Frontend Folder Structure

The following is a proposed starting structure. It should be validated during project setup and may be adjusted when implementation provides better evidence.

\`\`\`text
src/
├── app/
│   ├── bootstrap/
│   ├── providers/
│   ├── router/
│   └── config/
│
├── core/
│   ├── api/
│   ├── auth/
│   ├── permissions/
│   ├── organizations/
│   ├── navigation/
│   └── notifications/
│
├── design-system/
│   ├── tokens/
│   ├── foundations/
│   ├── components/
│   └── patterns/
│
├── layouts/
│   ├── authentication/
│   ├── platform/
│   ├── cms/
│   ├── builder/
│   └── module/
│
├── templates/
│   ├── dashboard/
│   ├── administration/
│   ├── cms-workspace/
│   ├── website-builder/
│   ├── portal/
│   └── application/
│
├── themes/
│   ├── definitions/
│   ├── providers/
│   └── utilities/
│
├── features/
│   ├── dashboard/
│   ├── users/
│   ├── organizations/
│   ├── roles/
│   ├── permissions/
│   ├── module-management/
│   ├── static-cms/
│   ├── dynamic-cms/
│   ├── website-builder/
│   ├── portal-builder/
│   └── application-builder/
│
├── modules/
│   └── [module-name]/
│       ├── components/
│       ├── pages/
│       ├── routes/
│       ├── services/
│       ├── types/
│       └── index.ts
│
├── validation/
│   ├── core/
│   ├── validators/
│   ├── schemas/
│   ├── messages/
│   └── adapters/
│
├── forms/
│   ├── components/
│   ├── hooks/
│   └── utilities/
│
├── shared/
│   ├── hooks/
│   ├── utilities/
│   ├── types/
│   └── constants/
│
├── runtimes/
│   ├── website/
│   ├── portal/
│   └── application/
│
├── assets/
├── styles/
└── main.tsx
\`\`\`

Folder responsibilities:

- \`app/\` contains application startup, global providers, routing configuration, and application configuration.
- \`core/\` contains platform-wide technical and contextual services. It must not contain feature-specific UI.
- \`design-system/\` contains visual foundations, reusable UI components, and higher-level interface patterns.
- \`layouts/\` contains structural layout implementations.
- \`templates/\` contains reusable page and workspace compositions.
- \`themes/\` contains theme definitions and theme application logic.
- \`features/\` contains platform-owned user-facing capabilities organized by domain.
- \`modules/\` contains independently organized business module frontend implementations.
- \`validation/\` contains reusable validation logic, rules, schemas, and message definitions.
- \`forms/\` contains reusable form integration and form-specific UI abstractions.
- \`shared/\` contains genuinely generic utilities and types that do not belong to a more specific area.
- \`runtimes/\` contains rendering environments for published or previewed websites, portals, and applications.

This structure does not require every directory to be created at the beginning. Directories should be introduced when their responsibilities are needed. Feature-specific code should remain close to the feature that owns it.

## 6. Routing Architecture

Routing must support platform features, builder experiences, runtime experiences, and registered business modules.

Example platform routes:

- \`/login\`
- \`/dashboard\`
- \`/organizations\`
- \`/users\`
- \`/settings\`
- \`/modules\`
- \`/cms/pages\`
- \`/cms/media\`
- \`/cms/collections\`
- \`/websites\`
- \`/portals\`
- \`/applications\`

Organization-specific functionality must use a clearly defined organization context. A possible route structure is:

\`/organizations/:organizationId/...\`

The final route structure must balance usability, navigation consistency, and access control.

Modules may register routes through a controlled extension interface. A module must not be able to override protected platform routes or bypass route-level access checks.

Published website, portal, and application routes may require separate routing and hosting strategies. These must be designed as part of the corresponding runtime architecture rather than assumed to be ordinary platform administration routes.

The routing library and route-registration mechanism remain technical decisions to validate.

## 7. Feature and Module Structure

Features and modules should follow consistent internal conventions where appropriate.

A feature may contain:

- \`pages/\`
- \`components/\`
- \`hooks/\`
- \`services/\`
- \`schemas/\`
- \`types/\`
- \`routes/\`
- \`tests/\`

Not every feature needs every directory.

Business modules should expose a documented integration contract, which may include:

- Module identifier and metadata.
- Navigation contributions.
- Route definitions.
- Required permissions.
- Module entry points.
- Module-specific services and UI.

The platform shell controls how authorized module functionality is registered and presented.

The initial implementation should use trusted modules bundled with the frontend application. Dynamic remote code loading and execution of third-party frontend plugins are outside the initial scope unless a later architectural decision explicitly introduces them.

## 8. Component and Design-System Boundaries

Components should be organized according to ownership and reuse.

### Design-System Components

Generic, domain-independent components used across multiple features. They should provide consistent behavior, accessibility, theme support, and documented variants.

### Feature Components

Components owned by a specific feature. They may use design-system components but should not be promoted into the design system merely because they are reused in a small number of related screens.

### Module Components

Components owned by a business module. They remain within that module unless a genuinely generic capability is identified and deliberately promoted.

Shared components must not become a place for unrelated business logic. Reuse should be based on stable responsibility and consistent behavior, not only visual similarity.

## 9. Central Validation Architecture

Validation must be designed as a centralized frontend capability so that fields and forms behave consistently throughout platform features, builders, and modules.

The architecture should distinguish between:

1. **Validation rules** — reusable checks such as required values, length limits, formats, ranges, and file constraints.
2. **Schema validation** — validation of complete objects, forms, nested data, and relationships between fields.
3. **Form integration** — connecting validation to form state, field state, submission, and accessible error presentation.
4. **Validation messages** — consistent, localizable messages with parameters.
5. **Asynchronous validation** — checks that require a backend request, such as checking whether a value is already in use.

The central validation capability should cover, as required:

- Required and optional values.
- Text length, patterns, and allowed characters.
- Email, URL, and phone formats.
- Integer, decimal, positive, and bounded numeric values.
- Valid dates, date ranges, and minimum or maximum dates.
- Password requirements and confirmation.
- File types, extensions, and file sizes.
- Required selections and allowed values.
- Identifiers and defined identifier formats.
- Cross-field and conditional validation.
- Nested objects and collections.
- Asynchronous validation.

Validation errors should have a predictable structure, preferably including a stable error code, field path, and optional parameters. User-facing text should be resolved through the internationalization system rather than hardcoded into individual components.

A schema validation library such as Zod and a form library such as React Hook Form are candidates for evaluation. The platform should avoid building a custom validation engine unless concrete requirements cannot be met by a well-supported library and a thin platform integration layer.

Features and modules may define domain-specific schemas and rules while using the shared validation conventions. They must not silently change the meaning of common validation rules.

Frontend validation improves usability but is not a security boundary. The backend must independently validate all submitted data and enforce business rules.

## 10. Forms Architecture

Forms should provide a consistent user experience across the platform.

The forms architecture should define reusable patterns for:

- Field labels and descriptions.
- Required and optional indicators.
- Help text.
- Validation messages.
- Field-level loading and disabled states.
- Form-level errors.
- Submission and pending states.
- Successful submission feedback.
- Accessible focus and error handling.
- Consistent spacing and responsive behavior.

Form controls should be built on the design system and connected to the central validation architecture through a consistent integration approach.

Feature-specific forms may compose reusable controls and define their own schemas. The forms layer should not own business-specific submission logic.

The final form and schema libraries remain open technical decisions until validated.

## 11. State Management

Frontend state should be separated according to its responsibility.

### Authentication State

Includes the current user, authentication status, and session-related information.

### Organization Context

Includes the selected organization and the context required for organization-specific operations.

### Permission Context

Includes effective permissions and information needed to present authorized navigation and actions. The backend remains authoritative for access enforcement.

### Feature State

Contains temporary and persistent UI state owned by individual features, such as editor state or builder configuration state.

### Server State

Data retrieved from backend APIs should use a consistent strategy for caching, invalidation, loading, retries, and error handling.

The architecture should distinguish server state from local UI state and avoid duplicating server data unnecessarily.

The state management libraries and patterns will be selected after technical validation.

## 12. API Integration

The frontend must communicate with the backend through a consistent API integration layer.

Responsibilities include:

- Environment-based base URL configuration.
- Authentication and session handling.
- Organization context propagation where required.
- Typed request and response contracts.
- Consistent error normalization.
- Request cancellation where appropriate.
- Predictable loading and failure behavior.
- Cache integration for server state.

Feature-specific API services should remain within their feature boundaries. Module-specific services should remain within their modules.

Unrelated UI components should not implement their own ad hoc API communication.

The API client and server-state libraries remain technical decisions to validate against the backend API conventions.

## 13. Authentication and Authorization

Authentication and authorization integration must be centralized.

The frontend must support:

- Login and logout.
- Authentication state restoration.
- Protected routes.
- Session expiration and renewal behavior as supported by the backend.
- Organization selection and context changes.
- Permission-aware navigation and action visibility.
- Consistent handling of unauthorized and forbidden responses.

Frontend permission checks are for user experience and navigation. They must never replace backend authorization. Every protected operation must be enforced by the backend.

## 14. Internationalization and Localization

The frontend must support multiple interface languages.

The architecture should provide:

- Centralized translation resources.
- A consistent translation-key convention.
- Language selection and persistence.
- Localized dates, times, numbers, and currencies where applicable.
- Translation support for validation and system messages.
- Separation between interface translations and user-managed CMS content translations.

English is the initial default interface language. Additional languages, including Dutch, should be supported through the same localization architecture.

The internationalization library remains an open technical decision.

## 15. Rich Text and Structured Content

CMS and builder experiences require a reusable content-editing architecture.

The editor should support structured content and, as required by the relevant feature:

- Headings and paragraphs.
- Ordered and unordered lists.
- Links.
- Images and media.
- Tables.
- Embeds or other content blocks.
- Extensible custom blocks.
- Appropriate editing and preview behavior.

TipTap is a candidate technology, not a final decision.

The platform should define a consistent structured content representation and migration/versioning approach before multiple features begin storing rich content. The editor UI, stored document format, and published rendering must be treated as related but separate concerns.

## 16. Error Handling and Notifications

The frontend must provide consistent handling for:

- API errors.
- Validation errors.
- Authentication failures.
- Permission failures.
- Network failures.
- Unexpected application errors.
- Builder preview and publishing errors.

Errors should be normalized into predictable application-level representations. User-facing messages must be understandable and localized where appropriate.

Technical details should be logged appropriately without exposing credentials, tokens, personal data, or other sensitive information.

Notifications should be actionable and consistent, and should not be used as a substitute for inline field validation or persistent page-level error states.

## 17. Accessibility and Responsive Behavior

Accessibility and responsiveness are architectural requirements, not final styling tasks.

The frontend should aim to provide:

- Semantic HTML.
- Keyboard navigation.
- Visible and predictable focus states.
- Accessible labels and descriptions.
- Screen-reader-compatible controls.
- Appropriate focus management in dialogs and navigation.
- Sufficient color contrast.
- Reduced-motion support where appropriate.
- Responsive layouts for desktop, tablet, and mobile.
- Usable touch targets and interaction patterns.

The design system and component review process should include accessibility requirements.

## 18. Testing Strategy

The frontend should use a layered testing strategy.

### Unit Tests

For utilities, validation rules, schemas, hooks, and isolated logic.

### Component Tests

For design-system components, form controls, and feature components.

### Integration Tests

For routing, providers, authentication flows, API integration, and feature workflows.

### End-to-End Tests

For critical user journeys, including authentication, organization selection, content editing, builder workflows, and publishing.

Tests should be introduced alongside the relevant implementation. The exact test runner and supporting libraries remain technical decisions to validate.

## 19. Development Tooling and Technology Baseline

The agreed initial frontend baseline is:

- React.
- TypeScript.
- Vite.

Additional libraries and tools must be selected deliberately based on the architecture and actual requirements.

Candidates for evaluation include:

- Routing.
- Server-state management and API integration.
- Local UI-state management.
- Form handling and schema validation.
- Internationalization.
- Rich-text editing.
- Icons and UI primitives.
- Unit, component, and end-to-end testing.
- Linting and formatting.

No candidate library should be treated as approved solely because it was used in another project. Dependencies should be selected for this platform's requirements, compatibility, maintainability, accessibility, and long-term support.

## 20. Architectural Constraints

The following constraints guide implementation:

- The frontend is designed independently from the MatchIT frontend; no MatchIT frontend code or architecture is to be reused.
- Platform Core must not depend on individual business modules.
- Modules must not directly modify or replace protected Platform Shell functionality.
- Shared design-system components must not contain feature-specific business logic.
- Layouts, templates, themes, and components must retain distinct responsibilities.
- Builder management interfaces must be distinguished from preview and published runtimes.
- Feature and module boundaries must be respected.
- Validation conventions and user-facing errors must be consistent.
- API access must follow centralized conventions.
- Backend authorization and validation remain authoritative.
- Module integration must use documented interfaces.
- Responsive behavior and accessibility must be considered from the beginning.

## 21. Open Technical Decisions

The following decisions require validation before or during implementation:

- Final folder structure and feature conventions.
- Routing library and route registration.
- State management strategy.
- API client and server-state strategy.
- Form handling and schema validation libraries.
- Validation error contract and localization approach.
- Internationalization library.
- Design-system implementation and styling strategy.
- Theme configuration and organization branding model.
- Layout and template composition mechanism.
- Rich-text editor and structured content format.
- Website, portal, and application runtime boundaries.
- Testing tools and coverage expectations.
- Module integration contract.

Decisions should be documented when agreed and revisited only when there is a concrete reason.

## 22. Implementation Approach

The frontend should be built incrementally.

The initial implementation should establish a clean and working foundation before introducing the full set of platform features.

A suggested order is:

1. Validate the frontend architecture and project conventions.
2. Establish the React, TypeScript, and Vite application foundation.
3. Configure development tooling, environment handling, and baseline testing.
4. Establish design tokens and the initial design-system foundations.
5. Implement the initial layout, template, theme, and responsive foundations.
6. Establish centralized API, error, validation, and form integration patterns.
7. Add routing and the initial Platform Shell.
8. Introduce platform features incrementally.
9. Add CMS and builder experiences as their requirements are implemented.
10. Introduce business modules through the documented module integration contract.

This sequence is a planning guide and may be refined as dependencies and implementation requirements become clearer.

## 23. Guiding Principle

CMS-Modular Platform must provide a unified and coherent frontend without creating unnecessary coupling between the platform, its features, business modules, and builder runtimes.

The architecture should make it possible to introduce different layouts, templates, themes, and module experiences without duplicating core functionality or compromising maintainability.

The documentation describes the current agreed direction. It must evolve together with the implementation and remain an accurate reflection of the decisions made during development.

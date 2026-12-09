# Frontend Architecture

## 1. Purpose

This document defines the frontend architecture of CMS-Modular Platform.

It describes the frontend application structure, architectural boundaries, routing, shared components, state management, API communication, and module integration.

The frontend must provide a consistent user experience while supporting the platform's core functionality, CMS capabilities, application builders, and independently developed business modules.

## 2. Architectural Principles

The frontend architecture follows these principles:

- Feature-based organization.
- Reusable shared components.
- Clear separation of platform and module functionality.
- Centralized authentication and authorization handling.
- Consistent API communication.
- Type safety.
- Maintainability and testability.
- Extensibility without unnecessary coupling.

## 3. Application Structure

The frontend will initially be implemented as one application.

The application will contain several logically separated areas:

### Platform Shell

Provides the common application environment.

Responsibilities:
- Application layout.
- Main navigation.
- Organization selection.
- User profile.
- Global notifications.
- Theme configuration.
- Authentication state.
- Permission-aware navigation.

### Platform Features

Contains functionality shared across the platform.

Examples:
- Authentication.
- Organization management.
- User management.
- Role management.
- Permission management.
- Platform settings.
- Module management.

### CMS Features

Contains content management functionality.

Examples:
- Static CMS.
- Dynamic CMS.
- Page management.
- Rich-text editor.
- Media library.
- Navigation management.
- Translation management.
- Publishing workflows.
- Collection management.

### Application Features

Contains functionality related to application configuration and management.

Examples:
- Application overview.
- Application configuration.
- Application navigation.
- Application permissions.
- Website and portal configuration.

### Module Features

Contains the frontend functionality of registered business modules.

Examples:
- CRM.
- HR Management.
- Asset Management.
- Booking.
- E-commerce.

## 4. Proposed Folder Structure

The following structure is the initial architectural proposal:

```text
src/
├── app/
│   ├── App.tsx
│   ├── providers/
│   ├── router/
│   ├── layouts/
│   └── config/
│
├── core/
│   ├── auth/
│   ├── api/
│   ├── permissions/
│   ├── organizations/
│   ├── navigation/
│   └── notifications/
│
├── features/
│   ├── dashboard/
│   ├── users/
│   ├── organizations/
│   ├── roles/
│   ├── permissions/
│   ├── modules/
│   ├── static-cms/
│   ├── dynamic-cms/
│   ├── websites/
│   └── applications/
│
├── modules/
│   └── [module-name]/
│       ├── components/
│       ├── pages/
│       ├── routes/
│       ├── services/
│       └── index.ts
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utilities/
│   ├── types/
│   └── constants/
│
├── assets/
├── styles/
└── main.tsx
```

This structure is a target proposal, not an instruction to create all directories immediately.

The final structure must be validated against the frontend codebase before implementation.

## 5. Routing Architecture

Routing must support platform functionality and registered modules.

### Platform Routes

Examples:

- `/login`
- `/dashboard`
- `/organizations`
- `/users`
- `/settings`
- `/modules`
- `/cms/pages`
- `/cms/media`
- `/cms/collections`
- `/applications`

### Organization Context

Organization-specific functionality must operate within an explicitly selected organization context.

A possible route structure is:

`/organizations/:organizationId/...`

The final routing strategy must be evaluated against usability, security, and application requirements.

### Module Routes

Modules must be able to register their own routes through a controlled routing interface.

Example:

`/apps/:moduleId/...`

A module must not be able to override protected platform routes.

## 6. Layout Architecture

The frontend should provide reusable layouts.

### Authentication Layout

Used for login, registration, password recovery, and other authentication screens.

### Platform Layout

Used for general platform administration.

### CMS Layout

Used for content management workflows.

### Application Layout

Used for configurable business applications.

### Module Layout

Used by modules that require their own navigation or application structure.

Layouts should share common visual components wherever appropriate.

## 7. Component Architecture

Components are divided into three categories.

### Shared Components

Reusable UI elements used throughout the platform.

Examples:
- Buttons.
- Inputs.
- Dialogs.
- Tables.
- Forms.
- Dropdowns.
- Notifications.
- Loading indicators.

### Feature Components

Components belonging to a specific platform feature.

Examples:
- Organization selector.
- User management table.
- Page editor.
- Collection builder.
- Application configuration forms.

### Module Components

Components owned by individual modules.

Module-specific components must remain isolated unless there is a clear reason to promote them into shared functionality.

## 8. State Management

Frontend state must be separated according to its responsibility.

### Authentication State

Contains:
- Current user.
- Authentication status.
- Session information.
- Available organizations.

### Organization State

Contains:
- Selected organization.
- Organization configuration.
- Organization-specific context.

### Permission State

Contains:
- Available roles.
- Effective permissions.
- Authorized navigation options.

The backend remains the authoritative source for permission enforcement.

### Feature State

Contains state belonging to individual features, such as CMS editing, collection management, and application configuration.

### Server State

Data retrieved from backend APIs should be managed consistently.

Caching, invalidation, loading states, and error handling must be standardized.

The exact state management libraries will be selected after the technical audit.

## 9. API Integration

The frontend must communicate with the backend through a centralized API layer.

Responsibilities include:

- Base URL configuration.
- Authentication handling.
- Organization context propagation.
- Request and response typing.
- Error handling.
- Request cancellation where appropriate.
- Consistent API response processing.

Feature-specific API services should be located within their corresponding feature boundaries.

Direct API calls from unrelated UI components should be avoided.

## 10. Authentication and Authorization

Authentication must be handled centrally.

The frontend must support:

- Login and logout.
- Authentication state restoration.
- Protected routes.
- Organization selection.
- Session expiration handling.
- Permission-aware navigation.

Frontend authorization checks improve the user experience but must never replace backend authorization.

Unauthorized requests must be rejected by the backend.

## 11. Module Frontend Integration

The frontend must support independently organized module interfaces.

Each module should provide:

- Module identifier.
- Display metadata.
- Navigation entries.
- Route definitions.
- Required permissions.
- Frontend components.
- Module-specific services.

The platform shell is responsible for registering and presenting authorized module functionality.

The initial implementation will use trusted modules bundled with the frontend application.

Dynamic remote code loading and third-party frontend plugin execution are outside the initial implementation scope.

## 12. Rich Text Editing

The Static CMS requires a reusable rich-text editing architecture.

The editor should support:

- Structured document content.
- Headings.
- Paragraphs.
- Lists.
- Links.
- Images.
- Tables where appropriate.
- Extensible editor functionality.

TipTap is a candidate technology.

The existing editor implementations, if any, must be audited before deciding how they will be consolidated.

The preferred direction is to use a consistent structured document format rather than maintaining multiple incompatible editor formats.

## 13. Internationalization

The frontend must support multiple interface languages.

Requirements include:

- Centralized translation resources.
- Language selection.
- Consistent translation keys.
- Localized dates and numbers.
- Separation between interface translations and CMS content translations.

The final internationalization library will be selected during technical validation.

## 14. Styling and Design System

The frontend should use a consistent design system.

It should define:

- Typography.
- Colors.
- Spacing.
- Borders.
- Shadows.
- Component variants.
- Responsive behavior.
- Light and dark themes where required.

Shared components should follow consistent design rules.

Feature and module interfaces may extend the design system without duplicating its foundations.

## 15. Error Handling and Notifications

The frontend must provide consistent handling for:

- API errors.
- Validation errors.
- Authentication failures.
- Permission failures.
- Unexpected application errors.
- Network failures.

User-facing notifications should be consistent and actionable.

Technical details should be logged appropriately without exposing sensitive information.

## 16. Testing Strategy

The frontend should include:

### Unit Tests

For utilities, hooks, and isolated component logic.

### Component Tests

For reusable components and feature interactions.

### Integration Tests

For routing, authentication, API integration, and feature workflows.

### End-to-End Tests

For critical user journeys such as login, organization selection, content editing, and publishing.

## 17. Accessibility and Responsiveness

The frontend must aim to provide:

- Keyboard navigation.
- Semantic HTML.
- Accessible form labels.
- Appropriate focus management.
- Screen-reader-compatible controls.
- Responsive layouts.
- Consistent behavior across supported screen sizes.

## 18. Architectural Constraints

The following constraints must be maintained:

- Platform Core functionality must not depend on individual business modules.
- Modules must not directly modify the platform shell.
- Shared components must not contain application-specific business logic.
- Feature boundaries must be respected.
- API access must follow centralized conventions.
- Permission enforcement must remain authoritative on the backend.
- Module integration must use documented interfaces.

## 19. Open Technical Decisions

The following choices require technical validation:

- Final frontend folder structure.
- Routing implementation.
- State management solution.
- API client strategy.
- Internationalization library.
- UI component strategy.
- Design system implementation.
- TipTap editor architecture.
- Frontend testing tools.
- Module route registration mechanism.

## 20. Guiding Principle

The frontend must function as a unified platform experience while preserving the independence of its core features and business modules.

The architecture should make it possible to introduce new functionality without creating unnecessary dependencies between existing components.
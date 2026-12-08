# Phase 3 — Static CMS

## 1. Objective

The objective of Phase 3 is to implement the Static CMS functionality of the CMS-Modular Platform.

The Static CMS allows organizations to create, manage, translate, organize, and publish structured website and portal content without requiring custom development for every page.

The CMS must support multiple organizations and integrate with Platform Core for authentication, authorization, and tenant isolation.

The initial implementation should focus on reliable content management and rendering. Advanced visual page-building capabilities can be developed incrementally in a later stage.

## 2. Scope

This phase includes:

- Page management.
- Structured page content.
- Rich-text editing.
- Content blocks.
- Media management.
- Navigation management.
- Multilingual content.
- Draft and publishing workflows.
- Slug and URL management.
- SEO metadata.
- Content permissions.
- Public content rendering.
- Basic CMS administration interface.

The following capabilities are outside the initial scope unless required by the implementation:

- Advanced visual website builder.
- Dynamic data collections.
- Complex workflow automation.
- Third-party plugin execution.
- Advanced personalization.

## 3. Content Architecture

### 3.1 Content Page

A Content Page represents a manageable page within an organization.

Tasks:

- [ ] Define the Content Page entity.
- [ ] Define organization ownership.
- [ ] Define page title.
- [ ] Define page slug.
- [ ] Define page description.
- [ ] Define page status.
- [ ] Define page type where required.
- [ ] Define page metadata.
- [ ] Define creation and modification timestamps.
- [ ] Define author and editor references.
- [ ] Establish page uniqueness rules.
- [ ] Add automated tests.

### 3.2 Page Content

Page content should be stored in a structured format that supports editing and rendering.

Tasks:

- [ ] Define the page content representation.
- [ ] Support structured rich-text content.
- [ ] Define supported content block types.
- [ ] Define content validation rules.
- [ ] Define rendering requirements.
- [ ] Define content version compatibility.
- [ ] Review compatibility with existing MatchIT content.
- [ ] Add automated tests.

The preferred direction is to use TipTap JSON for rich-text content, subject to validation during implementation.

HTML may still be required for rendering, importing, or compatibility purposes.

### 3.3 Content Blocks

Content blocks provide reusable building blocks for composing page layouts.

Initial block candidates:

- Rich text.
- Heading.
- Image.
- Image with text.
- Button or call to action.
- Video embed.
- Divider.
- Spacer.

Tasks:

- [ ] Define the content block architecture.
- [ ] Define block identification and ordering.
- [ ] Define block-specific configuration.
- [ ] Define validation rules.
- [ ] Define rendering behavior.
- [ ] Define how new block types can be introduced.
- [ ] Ensure unsupported block types are handled safely.

The initial block system should remain manageable and extensible without becoming a full visual page builder prematurely.

## 4. Rich-Text Editor

### 4.1 Editor Architecture

- [ ] Review the existing MatchIT TipTap implementations.
- [ ] Define a shared editor integration.
- [ ] Establish a consistent structured content format.
- [ ] Define supported extensions.
- [ ] Define editor configuration.
- [ ] Establish reusable editor components.
- [ ] Define serialization and deserialization behavior.
- [ ] Define validation of stored editor content.

### 4.2 Initial Editor Features

- [ ] Paragraphs.
- [ ] Headings.
- [ ] Bold and italic text.
- [ ] Lists.
- [ ] Links.
- [ ] Blockquotes.
- [ ] Images where appropriate.
- [ ] Undo and redo.
- [ ] Basic formatting controls.

Additional editor extensions can be introduced when justified by actual content requirements.

### 4.3 Security

- [ ] Validate structured editor content on the backend.
- [ ] Sanitize HTML when rendering or importing HTML content.
- [ ] Prevent unsafe scripts and event handlers.
- [ ] Validate external links and embedded content.
- [ ] Define allowed embed providers where applicable.
- [ ] Test malformed and potentially malicious content.

## 5. Media Management

### 5.1 Media Assets

A Media Asset represents a file managed by an organization.

Tasks:

- [ ] Define the Media Asset entity.
- [ ] Define organization ownership.
- [ ] Store file metadata.
- [ ] Support image uploads.
- [ ] Support appropriate document uploads.
- [ ] Define allowed file types.
- [ ] Define file size limits.
- [ ] Generate or manage unique storage identifiers.
- [ ] Store upload and modification metadata.
- [ ] Implement media deletion and lifecycle rules.

### 5.2 Media Storage

- [ ] Evaluate the storage requirements.
- [ ] Define the storage abstraction.
- [ ] Support local development storage.
- [ ] Define production storage requirements.
- [ ] Separate file storage from database metadata.
- [ ] Define public and private media access.
- [ ] Define access-control requirements.
- [ ] Define backup and retention requirements.

The implementation should avoid tightly coupling CMS functionality to one storage provider.

### 5.3 Media Library Interface

- [ ] Implement media listing.
- [ ] Implement image previews.
- [ ] Implement upload interface.
- [ ] Implement media selection in the editor.
- [ ] Implement media metadata editing.
- [ ] Implement deletion with appropriate safeguards.
- [ ] Implement search or filtering where useful.

## 6. Navigation Management

### 6.1 Navigation Structure

Navigation allows organizations to define menus for websites and portals.

Tasks:

- [ ] Define the Navigation entity.
- [ ] Define navigation items.
- [ ] Support hierarchical navigation.
- [ ] Support internal page links.
- [ ] Support external links.
- [ ] Support ordering.
- [ ] Support visibility settings.
- [ ] Define organization ownership.
- [ ] Define navigation uniqueness rules.

### 6.2 Navigation Administration

- [ ] Implement navigation listing.
- [ ] Implement navigation creation.
- [ ] Implement navigation editing.
- [ ] Implement item creation and deletion.
- [ ] Implement item ordering.
- [ ] Implement nested items.
- [ ] Implement link validation.
- [ ] Implement navigation preview.

### 6.3 Navigation Rendering

- [ ] Provide navigation data through an API.
- [ ] Resolve internal page references.
- [ ] Handle unpublished or unavailable pages.
- [ ] Support multilingual navigation labels.
- [ ] Ensure organization-specific navigation is returned.
- [ ] Add automated tests.

## 7. Multilingual Content

### 7.1 Language Configuration

- [ ] Define supported languages per organization or website.
- [ ] Define the default language.
- [ ] Define language identifiers.
- [ ] Define language availability rules.
- [ ] Define fallback behavior.

### 7.2 Page Translations

- [ ] Define the Content Translation entity or equivalent structure.
- [ ] Connect translations to their original pages.
- [ ] Support translated titles.
- [ ] Support translated content.
- [ ] Support translated descriptions.
- [ ] Support translated SEO metadata.
- [ ] Support language-specific slugs where required.
- [ ] Define translation publication status.
- [ ] Define behavior for missing translations.

### 7.3 Translation Administration

- [ ] Implement translation listing.
- [ ] Implement translation creation.
- [ ] Implement translation editing.
- [ ] Display translation status.
- [ ] Identify missing translations.
- [ ] Support translation-specific publishing.
- [ ] Add automated tests.

Translations must remain connected to the same logical page while allowing language-specific content and publication states.

## 8. Publishing Workflow

### 8.1 Content Status

The initial content lifecycle should support:

- Draft.
- Published.
- Private.
- Archived.

Tasks:

- [ ] Define content status transitions.
- [ ] Define who can create drafts.
- [ ] Define who can edit published content.
- [ ] Define who can publish content.
- [ ] Define who can archive content.
- [ ] Define public visibility rules.
- [ ] Define private content access.
- [ ] Define behavior when published content is changed.

### 8.2 Publishing Operations

- [ ] Implement draft creation.
- [ ] Implement content updates.
- [ ] Implement publishing.
- [ ] Implement unpublishing.
- [ ] Implement archiving.
- [ ] Record publishing timestamps.
- [ ] Record publishing users.
- [ ] Validate content before publication.
- [ ] Prevent unauthorized publishing.

### 8.3 Versioning

- [ ] Evaluate content versioning requirements.
- [ ] Define whether published content requires immutable snapshots.
- [ ] Define revision history requirements.
- [ ] Define restoration behavior.
- [ ] Document versioning decisions.

A full revision-management interface may be introduced separately if it is not required for the initial publishing workflow.

## 9. Slug and URL Management

- [ ] Define slug generation rules.
- [ ] Support manual slug editing.
- [ ] Enforce uniqueness within the appropriate organization and website scope.
- [ ] Support language-specific slugs where required.
- [ ] Define reserved URL segments.
- [ ] Handle slug changes.
- [ ] Evaluate redirect requirements.
- [ ] Prevent invalid or conflicting URLs.

## 10. SEO Metadata

Initial SEO fields may include:

- SEO title.
- Meta description.
- Canonical URL.
- Robots directives.
- Social sharing title.
- Social sharing description.
- Social sharing image.

Tasks:

- [ ] Define SEO metadata structure.
- [ ] Implement metadata editing.
- [ ] Support translated metadata.
- [ ] Validate metadata input.
- [ ] Provide metadata to public rendering.
- [ ] Define safe defaults.
- [ ] Test metadata output.

## 11. Permissions and Tenant Isolation

### 11.1 CMS Permissions

Define and implement appropriate permissions, including:

- `content.read`
- `content.create`
- `content.update`
- `content.delete`
- `content.publish`
- `content.archive`
- `media.read`
- `media.upload`
- `media.update`
- `media.delete`
- `navigation.manage`

Tasks:

- [ ] Register CMS permissions with Platform Core.
- [ ] Protect CMS administration endpoints.
- [ ] Protect publishing operations.
- [ ] Protect media management operations.
- [ ] Enforce organization membership.
- [ ] Validate resource ownership.
- [ ] Add authorization tests.

### 11.2 Tenant Isolation

- [ ] Scope pages to the correct organization.
- [ ] Scope media assets to the correct organization.
- [ ] Scope navigation to the correct organization.
- [ ] Scope translations to their owning page.
- [ ] Prevent cross-organization content access.
- [ ] Test direct API access to other organizations' content.

## 12. Backend Implementation

- [ ] Implement Static CMS module structure.
- [ ] Implement page services.
- [ ] Implement content validation.
- [ ] Implement page administration endpoints.
- [ ] Implement publishing endpoints.
- [ ] Implement media endpoints.
- [ ] Implement navigation endpoints.
- [ ] Implement translation endpoints.
- [ ] Implement public content endpoints.
- [ ] Integrate Platform Core authorization.
- [ ] Document API contracts.
- [ ] Add unit and integration tests.

## 13. Frontend Implementation

### 13.1 CMS Administration

- [ ] Implement CMS dashboard.
- [ ] Implement page listing.
- [ ] Implement page creation.
- [ ] Implement page editing.
- [ ] Implement content editor.
- [ ] Implement page status indicators.
- [ ] Implement publishing controls.
- [ ] Implement SEO editing.
- [ ] Implement translation management.

### 13.2 Media and Navigation

- [ ] Implement media library.
- [ ] Implement upload and selection workflows.
- [ ] Implement navigation management.
- [ ] Implement navigation ordering.
- [ ] Implement navigation preview.

### 13.3 Public Rendering

- [ ] Implement page retrieval.
- [ ] Implement content rendering.
- [ ] Implement block rendering.
- [ ] Implement navigation rendering.
- [ ] Implement language selection.
- [ ] Implement SEO metadata output.
- [ ] Handle unavailable pages and translations.

The public rendering implementation must respect the intended website or portal context and must not expose unpublished content to unauthorized visitors.

## 14. API Design

Initial API resource areas:

| Resource | Responsibility |
|---|---|
| Pages | Page creation and management |
| Translations | Language-specific page content |
| Media | File and media asset management |
| Navigation | Menu and navigation management |
| Publishing | Content publication operations |
| Public Content | Publicly accessible published content |

Tasks:

- [ ] Define endpoint conventions.
- [ ] Define request and response structures.
- [ ] Define pagination and filtering where needed.
- [ ] Define validation behavior.
- [ ] Define authorization requirements.
- [ ] Document public and administrative endpoints.
- [ ] Maintain API documentation.

Exact endpoint paths should be finalized during implementation.

## 15. Testing Requirements

### Unit Tests

- [ ] Page services.
- [ ] Content validation.
- [ ] Slug generation.
- [ ] Translation handling.
- [ ] Publishing transitions.
- [ ] Navigation services.
- [ ] Media metadata handling.
- [ ] Permission evaluation.

### Integration Tests

- [ ] Page creation and updates.
- [ ] Publishing and unpublishing.
- [ ] Translation management.
- [ ] Media upload and access.
- [ ] Navigation management.
- [ ] Public content retrieval.
- [ ] Organization-scoped queries.

### Security Tests

- [ ] Unpublished content is not publicly accessible.
- [ ] Private content requires authorization.
- [ ] Unauthorized users cannot publish content.
- [ ] Users cannot access another organization's pages.
- [ ] Users cannot access another organization's media.
- [ ] Malicious editor content is safely handled.
- [ ] Upload restrictions are enforced.

## 16. Deliverables

The expected deliverables are:

- Static CMS backend module.
- Page and translation data models.
- Structured content representation.
- Rich-text editor integration.
- Content block architecture.
- Media management infrastructure.
- Navigation management.
- Publishing workflow.
- SEO metadata management.
- CMS administration interface.
- Public content rendering.
- Platform Core permission integration.
- Automated tests.
- Updated API and architecture documentation.

## 17. Phase Completion Criteria

Phase 3 is considered complete when:

- [ ] Organizations can create and manage pages.
- [ ] Pages support structured rich-text content.
- [ ] Content blocks can be managed and rendered.
- [ ] Media can be uploaded and managed securely.
- [ ] Navigation can be configured and rendered.
- [ ] Pages support multilingual content.
- [ ] Draft, published, private, and archived states work correctly.
- [ ] SEO metadata can be managed.
- [ ] Public rendering exposes only eligible published content.
- [ ] CMS permissions are enforced by the backend.
- [ ] Tenant isolation is verified.
- [ ] Automated tests cover the essential workflows.
- [ ] API and architecture documentation are updated.

## 18. Constraints and Risks

| Risk | Mitigation |
|---|---|
| Editor implementations become inconsistent | Establish one shared editor architecture |
| Structured content becomes difficult to evolve | Define and validate a content format |
| Unsafe HTML or embedded content | Validate and sanitize content |
| Media access exposes private files | Enforce storage and authorization rules |
| Translation relationships become inconsistent | Define explicit page and translation relationships |
| Publishing exposes unintended content | Implement explicit backend publication rules |
| Static CMS becomes an overly complex page builder | Keep advanced visual building outside the initial scope |

## 19. Expected Outcome

At the end of Phase 3, organizations should be able to manage and publish multilingual website and portal content through the CMS-Modular Platform.

The Static CMS must provide a reusable content foundation for future website builders, portal builders, and business modules.

The next development phase is **Phase 4 — Dynamic CMS**.
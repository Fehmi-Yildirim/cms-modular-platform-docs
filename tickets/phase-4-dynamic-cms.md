# Phase 4 — Dynamic CMS

## 1. Objective

The objective of Phase 4 is to implement the Dynamic CMS functionality of the CMS-Modular Platform.

The Dynamic CMS allows organizations to define and manage their own structured data models without requiring custom backend development for every use case.

Organizations should be able to create collections, define fields, establish relationships, manage records, and expose controlled APIs for their data.

The Dynamic CMS must integrate with Platform Core for authentication, authorization, organization context, and tenant isolation.

## 2. Scope

This phase includes:

- Collection management.
- Dynamic data model definitions.
- Field definitions.
- Field types and validation.
- Relationships between collections.
- Record management.
- Dynamic API infrastructure.
- Tenant-aware data access.
- Permission management.
- Data validation.
- Basic administrative interfaces.

Potential future capabilities include:

- Dynamic forms.
- Workflow automation.
- Advanced filtering and reporting.
- Visual application building.
- Advanced data import and export.
- External API integrations.

These capabilities should be introduced incrementally rather than expanding the initial scope unnecessarily.

## 3. Core Architecture

The Dynamic CMS consists of three primary concepts:

1. **Collections** — define logical data structures.
2. **Fields** — define the properties of those structures.
3. **Records** — contain the actual data.

Relationships connect records across collections.

The implementation must distinguish between metadata describing a data model and the actual data stored within that model.

## 4. Collection Management

### 4.1 Collection Definition

A Collection represents a configurable data structure owned by an organization.

Tasks:

- [ ] Define the Collection entity.
- [ ] Define organization ownership.
- [ ] Define collection name.
- [ ] Define collection identifier.
- [ ] Define collection description.
- [ ] Define collection status.
- [ ] Define creation and modification timestamps.
- [ ] Define collection ownership and access rules.
- [ ] Establish collection uniqueness constraints.
- [ ] Add automated tests.

### 4.2 Collection Administration

- [ ] Implement collection listing.
- [ ] Implement collection creation.
- [ ] Implement collection editing.
- [ ] Implement collection deletion or archival.
- [ ] Implement collection activation and deactivation where required.
- [ ] Prevent invalid collection identifiers.
- [ ] Define behavior when a collection contains records.
- [ ] Define collection lifecycle rules.

Collection identifiers should remain stable and suitable for API usage.

### 4.3 System and Module Collections

The architecture must distinguish between:

- Organization-defined collections.
- Platform-managed data structures.
- Module-owned data structures.

Platform Core and platform modules should not depend on arbitrary organization-defined collections for their essential internal domain models.

## 5. Field Management

### 5.1 Field Definitions

A Field defines a property within a collection.

Tasks:

- [ ] Define the Field entity.
- [ ] Connect fields to collections.
- [ ] Define field names and identifiers.
- [ ] Define field labels.
- [ ] Define field descriptions.
- [ ] Define field types.
- [ ] Define required and optional behavior.
- [ ] Define default values where supported.
- [ ] Define field ordering.
- [ ] Define field configuration.
- [ ] Establish uniqueness rules.
- [ ] Add automated tests.

### 5.2 Initial Field Types

The initial implementation should evaluate support for:

| Field type | Description |
|---|---|
| Text | Short text values |
| Long Text | Longer text content |
| Number | Numeric values |
| Decimal | Decimal values |
| Boolean | True or false |
| Date | Date values |
| DateTime | Date and time values |
| Email | Email address |
| URL | Web address |
| Single Select | One selected option |
| Multi Select | Multiple selected options |
| Relation | Reference to another collection |
| JSON | Structured data where explicitly allowed |

Additional types such as files, images, rich text, currency, and calculated fields can be added when their requirements are understood.

### 5.3 Field Validation

- [ ] Define field-specific validation rules.
- [ ] Support required fields.
- [ ] Support string length constraints.
- [ ] Support numeric constraints.
- [ ] Support allowed values for selection fields.
- [ ] Validate email and URL formats.
- [ ] Validate date and datetime values.
- [ ] Define null and empty-value behavior.
- [ ] Validate default values.
- [ ] Return consistent validation errors.

Validation must be performed on the backend regardless of frontend validation.

### 5.4 Field Lifecycle

- [ ] Define field creation rules.
- [ ] Define field update rules.
- [ ] Define field deletion rules.
- [ ] Evaluate the impact of field changes on existing records.
- [ ] Define behavior when a required field is introduced.
- [ ] Define behavior when field types change.
- [ ] Define migration and compatibility requirements.

Destructive field changes must not silently invalidate existing records.

## 6. Relationships

### 6.1 Relationship Architecture

Relationships allow records in different collections to reference one another.

Initial relationship types to evaluate:

- One-to-One.
- One-to-Many.
- Many-to-One.
- Many-to-Many.

Tasks:

- [ ] Define the Relationship metadata model.
- [ ] Define source and target collections.
- [ ] Define relationship cardinality.
- [ ] Define relationship identifiers.
- [ ] Define deletion behavior.
- [ ] Define validation rules.
- [ ] Prevent invalid relationship configurations.
- [ ] Add automated tests.

### 6.2 Relationship Data Access

- [ ] Support relationship assignment.
- [ ] Validate referenced records.
- [ ] Enforce organization boundaries.
- [ ] Prevent references to inaccessible records.
- [ ] Define relationship retrieval behavior.
- [ ] Define pagination for large relationship results.
- [ ] Avoid uncontrolled recursive data expansion.

Relationships must not allow records from different organizations to be connected unless an explicitly approved platform-level use case requires it.

## 7. Record Management

### 7.1 Record Architecture

A Record represents an individual data entry within a collection.

Tasks:

- [ ] Define the Record model or storage representation.
- [ ] Connect records to collections.
- [ ] Define organization ownership.
- [ ] Define record identifiers.
- [ ] Define creation and modification timestamps.
- [ ] Define creation and modification user references.
- [ ] Define record status where required.
- [ ] Define data validation behavior.
- [ ] Add automated tests.

### 7.2 Record Operations

- [ ] Implement record creation.
- [ ] Implement record retrieval.
- [ ] Implement record updates.
- [ ] Implement record deletion or archival.
- [ ] Implement record listing.
- [ ] Implement pagination.
- [ ] Implement filtering.
- [ ] Implement sorting.
- [ ] Implement search where supported.
- [ ] Validate all operations against collection definitions.

### 7.3 Record Integrity

- [ ] Validate required fields.
- [ ] Validate field types.
- [ ] Validate relationships.
- [ ] Enforce collection ownership.
- [ ] Enforce organization ownership.
- [ ] Define deletion behavior for related records.
- [ ] Prevent invalid or unauthorized updates.
- [ ] Add integrity tests.

## 8. Dynamic Data Persistence Strategy

The persistence strategy is one of the most important architectural decisions in this phase.

Possible approaches include:

### Relational Tables

Each collection or data model receives dedicated database tables and columns.

Potential advantages:

- Strong relational constraints.
- Conventional SQL queries.
- Familiar database structure.

Potential disadvantages:

- Dynamic schema changes are more complex.
- Schema migrations may become frequent.
- Operational complexity can increase.

### JSONB Storage

Dynamic records are stored in structured JSONB columns.

Potential advantages:

- Flexible data structures.
- Fewer physical schema migrations.
- Suitable for configurable data models.

Potential disadvantages:

- Complex relationships require additional handling.
- Validation and indexing require careful design.
- Query performance must be evaluated.

### Hybrid Storage

A hybrid architecture combines relational metadata and storage with flexible record data.

Potential advantages:

- Flexible field definitions.
- Centralized metadata management.
- Potentially simpler schema evolution.

Potential disadvantages:

- More complex data access implementation.
- Requires careful indexing and validation.
- May introduce additional application-level responsibilities.

Tasks:

- [ ] Define realistic Dynamic CMS use cases.
- [ ] Evaluate expected record volumes.
- [ ] Evaluate query and filtering requirements.
- [ ] Evaluate relationship requirements.
- [ ] Evaluate indexing requirements.
- [ ] Compare relational, JSONB, and hybrid approaches.
- [ ] Create a technical proof of concept where necessary.
- [ ] Measure representative query performance.
- [ ] Document the selected persistence strategy.
- [ ] Validate migration and backup implications.

**Important:** Do not finalize the persistence strategy based solely on implementation convenience. The decision must account for data integrity, query requirements, scalability, and maintainability.

## 9. Dynamic API Infrastructure

### 9.1 API Architecture

The Dynamic CMS should provide controlled APIs for managing records and accessing collection metadata.

Tasks:

- [ ] Define collection API conventions.
- [ ] Define record API conventions.
- [ ] Define metadata retrieval endpoints.
- [ ] Define query and filtering conventions.
- [ ] Define pagination behavior.
- [ ] Define sorting behavior.
- [ ] Define validation error responses.
- [ ] Define API versioning requirements.
- [ ] Document API contracts.

### 9.2 API Operations

Evaluate support for:

- Collection listing.
- Collection metadata retrieval.
- Record listing.
- Record retrieval.
- Record creation.
- Record updates.
- Record deletion.

The API must not expose arbitrary database operations or allow clients to bypass collection definitions.

### 9.3 Query Restrictions

- [ ] Define allowed filter operators.
- [ ] Validate requested fields.
- [ ] Validate sorting fields.
- [ ] Limit query complexity.
- [ ] Implement pagination limits.
- [ ] Prevent unauthorized field access.
- [ ] Prevent unbounded relationship expansion.
- [ ] Protect against expensive or abusive queries.

## 10. Permissions and Tenant Isolation

### 10.1 Dynamic CMS Permissions

Initial permission candidates:

- `collections.read`
- `collections.create`
- `collections.update`
- `collections.delete`
- `collections.manage_fields`
- `collections.manage_relationships`
- `records.read`
- `records.create`
- `records.update`
- `records.delete`

Tasks:

- [ ] Register permissions with Platform Core.
- [ ] Define collection-level permission requirements.
- [ ] Define record-level permission requirements where needed.
- [ ] Protect administrative operations.
- [ ] Enforce backend authorization.
- [ ] Add permission tests.

### 10.2 Tenant Isolation

- [ ] Scope collections to organizations.
- [ ] Scope records to the correct organization.
- [ ] Validate relationship ownership.
- [ ] Scope collection metadata access.
- [ ] Prevent cross-organization queries.
- [ ] Prevent unauthorized access through direct API calls.
- [ ] Test cross-tenant access attempts.

### 10.3 Field-Level Security

Evaluate whether individual fields require additional access restrictions.

- [ ] Identify potential sensitive field types.
- [ ] Define field-level read restrictions where required.
- [ ] Define field-level write restrictions where required.
- [ ] Ensure restricted fields are not exposed through APIs.
- [ ] Add tests for restricted field access.

Field-level security should be implemented when justified by real requirements, not as unnecessary complexity in the initial version.

## 11. Dynamic CMS Administration Interface

### 11.1 Collection Builder

- [ ] Implement collection listing.
- [ ] Implement collection creation.
- [ ] Implement collection editing.
- [ ] Implement collection configuration.
- [ ] Implement collection archival or deletion safeguards.

### 11.2 Field Builder

- [ ] Implement field creation.
- [ ] Implement field editing.
- [ ] Implement field type selection.
- [ ] Implement field configuration.
- [ ] Implement required-field settings.
- [ ] Implement field ordering.
- [ ] Display field validation requirements.
- [ ] Handle incompatible field changes.

### 11.3 Relationship Builder

- [ ] Implement relationship creation.
- [ ] Implement source and target selection.
- [ ] Implement relationship type selection.
- [ ] Display relationship configuration.
- [ ] Prevent invalid configurations.

### 11.4 Record Manager

- [ ] Implement record listing.
- [ ] Implement record creation.
- [ ] Generate forms from field definitions.
- [ ] Implement record editing.
- [ ] Implement record deletion or archival.
- [ ] Implement filtering and sorting.
- [ ] Implement pagination.
- [ ] Display validation errors.

## 12. Backend Implementation

- [ ] Implement Dynamic CMS module structure.
- [ ] Implement collection services.
- [ ] Implement field services.
- [ ] Implement relationship services.
- [ ] Implement record services.
- [ ] Implement dynamic validation.
- [ ] Implement selected persistence strategy.
- [ ] Implement dynamic API infrastructure.
- [ ] Integrate Platform Core authorization.
- [ ] Implement tenant-aware data access.
- [ ] Document API contracts.
- [ ] Add unit and integration tests.

## 13. Testing Requirements

### Unit Tests

- [ ] Collection management.
- [ ] Field definition validation.
- [ ] Field type validation.
- [ ] Relationship validation.
- [ ] Record validation.
- [ ] Permission evaluation.
- [ ] Query validation.
- [ ] Persistence services.

### Integration Tests

- [ ] Collection creation and updates.
- [ ] Field creation and updates.
- [ ] Relationship management.
- [ ] Record CRUD operations.
- [ ] Dynamic filtering and sorting.
- [ ] Pagination.
- [ ] API authorization.
- [ ] Organization-scoped data access.

### Security Tests

- [ ] Unauthenticated API access.
- [ ] Unauthorized collection management.
- [ ] Unauthorized record access.
- [ ] Cross-organization record access.
- [ ] Invalid relationship assignments.
- [ ] Restricted field access.
- [ ] Excessive query complexity.
- [ ] Malformed dynamic data.

## 14. Deliverables

The expected deliverables are:

- Dynamic CMS architecture.
- Collection management.
- Field management.
- Field validation infrastructure.
- Relationship management.
- Record management.
- Selected persistence strategy.
- Dynamic API infrastructure.
- Tenant-aware data access.
- Permission integration.
- Collection builder interface.
- Field builder interface.
- Relationship builder interface.
- Record management interface.
- Automated tests.
- Updated API and architecture documentation.

## 15. Phase Completion Criteria

Phase 4 is considered complete when:

- [ ] Organizations can define collections.
- [ ] Collections support the agreed initial field types.
- [ ] Field definitions can be managed.
- [ ] Field validation is enforced by the backend.
- [ ] Relationships between collections work correctly.
- [ ] Records can be created, retrieved, updated, and deleted according to permissions.
- [ ] Dynamic APIs expose controlled data operations.
- [ ] Filtering, sorting, and pagination work within defined limits.
- [ ] Data persistence is implemented according to a documented decision.
- [ ] Tenant isolation is verified.
- [ ] Permissions are enforced by the backend.
- [ ] Automated tests cover the essential data operations and security boundaries.
- [ ] API and architecture documentation are updated.

## 16. Constraints and Risks

| Risk | Mitigation |
|---|---|
| Persistence strategy does not support real use cases | Evaluate representative workloads before deciding |
| Dynamic queries become expensive | Apply query limits, indexes, and performance tests |
| Schema changes invalidate existing records | Define explicit field lifecycle and migration behavior |
| Relationships bypass tenant boundaries | Validate ownership for every relationship operation |
| Dynamic APIs expose sensitive data | Apply authorization and field-level restrictions where needed |
| Collection builder becomes overly complex | Start with a clearly defined set of field types |
| Dynamic CMS becomes tightly coupled to business modules | Maintain clear data ownership and module boundaries |

## 17. Expected Outcome

At the end of Phase 4, organizations should be able to define their own structured data models and manage records through the CMS-Modular Platform.

The Dynamic CMS should provide a reusable data foundation for forms, dashboards, portals, workflows, and future application-building capabilities.

The next development phase is **Phase 5 — Module System**.
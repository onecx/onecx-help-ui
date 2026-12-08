# help-api Specification

## Purpose

The help BFF API contract the UI depends on: CRUD, search, and export/import operations over help items, their permission mapping, and the `HelpSnapshot` JSON file format that carries help items between environments.

## Requirements

### Requirement: Help item CRUD operations

The API SHALL provide:

| Operation    | Method | Notes                                                |
| ------------ | ------ | ---------------------------------------------------- |
| Create       | POST   | returns the created item                             |
| Read by ID   | GET    | —                                                    |
| Update by ID | PUT    | requires the modification count (optimistic locking) |
| Delete by ID | DELETE | —                                                    |

Update and delete SHALL report not-found for unknown IDs.

#### Scenario: Create returns location

- **WHEN** a valid help item is created
- **THEN** the created item is returned with HTTP 201 and a Location header

#### Scenario: Update with stale modification count

- **WHEN** an update is sent whose modification count does not match the stored item
- **THEN** the update is rejected with a problem detail response

#### Scenario: Delete unknown item

- **WHEN** delete is called for an unknown ID
- **THEN** a not-found response is returned

### Requirement: Search help items by criteria

The API SHALL search help items with:

- criteria: article ID, product name (among others)
- optional pagination: page number, page size (default 100, max 1000)
- response: matching items plus total element and page metadata

#### Scenario: Paginated search

- **WHEN** a search is sent with page number and size
- **THEN** the matching page of items plus total metadata is returned

### Requirement: Resolve help item by product and article

The API SHALL resolve the help item for a given product name and help article ID (GET by product, article ID as query parameter). If no item exists, a default item SHALL be created and returned.

#### Scenario: First access creates default

- **WHEN** the item for a product/article combination does not exist
- **THEN** a default item is created and returned

### Requirement: List products with help items

The API SHALL return the list of product names to which help items are assigned (GET product names).

#### Scenario: Product list

- **WHEN** the product-names endpoint is called
- **THEN** the distinct product names with assigned help items are returned

### Requirement: Export and import in snapshot format

The API SHALL support:

- **Export**: POST with a list of product names; returns a JSON snapshot of those products' help items
- **Import**: POST with a snapshot body; imports the contained help items

The snapshot format SHALL be a JSON object:

- optional `id` and `created` metadata
- `helps`: map of product name → article ID → `{ baseUrl, resourceUrl, context }`

#### Scenario: Export selected products

- **WHEN** export is called with a list of product names
- **THEN** a JSON snapshot containing the help items of those products is returned

#### Scenario: Import snapshot

- **WHEN** import is called with a valid snapshot body
- **THEN** the contained help items are imported

### Requirement: Permission mapping

API operations SHALL be protected by the OneCX permission model:

| Permission    | Operations                                          |
| ------------- | --------------------------------------------------- |
| `help:write`  | create, update, import                              |
| `help:delete` | delete                                              |
| `help:read`   | get, search, product names, item resolution, export |

#### Scenario: Missing write permission

- **WHEN** a create request is sent by a caller without `help:write`
- **THEN** the request is rejected with a forbidden response

### Requirement: Problem details on errors

Error responses SHALL use the problem-detail format including:

- optional error code
- detail message
- parameter information

So clients can map errors to localized messages.

#### Scenario: Validation error with code

- **WHEN** a create request violates a uniqueness constraint
- **THEN** the response carries a problem detail with an error code identifying the constraint violation

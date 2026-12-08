# Spec Delta

## Purpose

The help article admin page where operators manage the links between product applications, help article IDs, and external help page URLs — including search, create, copy, edit, view, delete, export and import, gated by the `HELP#*` permission set.

## ADDED Requirements

### Requirement: Search page is permission-gated

The admin page SHALL only be usable by users holding the `HELP#SEARCH` permission.

#### Scenario: User without search permission

- **WHEN** a user without `HELP#SEARCH` opens the help page
- **THEN** the page content is not rendered for that user

### Requirement: Search by article ID and product

The system SHALL search help items by help article ID (with wildcard support) and by product application. Search criteria SHALL be mirrored into the page URL query parameters (`itemId`, `productName`) and restored from them on page load.

#### Scenario: Search with criteria

- **WHEN** the user enters an article ID or selects a product and triggers search
- **THEN** matching help items are listed and the criteria appear in the URL query parameters

#### Scenario: Page reload with criteria in URL

- **WHEN** the page is opened with `itemId` or `productName` query parameters
- **THEN** the criteria form is pre-filled and the search runs automatically

#### Scenario: No results

- **WHEN** a search returns no items
- **THEN** an informational message informs the user that no results were found

### Requirement: Result table with client-side operations

The result table SHALL show product name (as display name), help article ID, and help page URL, and SHALL support client-side sorting, client-side pagination (default page size 10, options 10/30/100), and a global free-text filter over article ID, product name, and product display name.

#### Scenario: Global filter narrows results

- **WHEN** the user types into the global filter
- **THEN** only rows whose article ID, product name, or display name contain the filter text (case-insensitive) remain visible

#### Scenario: Product without display name

- **WHEN** a row's product has no display name in the product master data
- **THEN** the product column shows a placeholder ("- unknown -")

### Requirement: Row and page actions are permission-gated

The page SHALL offer Create, Export, and Import actions, and per-row View, Edit, Delete, and Copy actions, each gated by `HELP#CREATE`, `HELP#EXPORT`, `HELP#IMPORT`, `HELP#VIEW`, `HELP#EDIT`, `HELP#DELETE`, and `HELP#CREATE` respectively. Actions the user may not perform SHALL NOT be offered.

#### Scenario: User without delete permission

- **WHEN** a user without `HELP#DELETE` views the result table
- **THEN** no delete action is shown for any row

#### Scenario: Copy action

- **WHEN** the user triggers Copy on a row
- **THEN** the detail dialog opens pre-filled with that item's values in create mode

### Requirement: Create and edit help items with validation

The detail dialog SHALL support create, copy, edit, and view modes with field validation: product required; article ID required, 2–255 characters; base URL required, max 255 characters; resource URL and context max 255 characters. Save SHALL be disabled while the form is invalid.

#### Scenario: Invalid form blocks save

- **WHEN** a required field is empty or a length constraint is violated
- **THEN** the Save button is disabled and an invalid-form message is shown if save is attempted

#### Scenario: Successful create

- **WHEN** the user saves a valid new item
- **THEN** the item is created, a success message is shown, and the result list refreshes

#### Scenario: Edit carries optimistic lock

- **WHEN** the user saves an edited item
- **THEN** the update includes the item's modification count so concurrent changes are rejected

### Requirement: Operator items are protected from manual editing

A help item flagged as operator-managed SHALL display its operator flag as read-only information and SHALL NOT be editable through the detail dialog.

#### Scenario: Opening an operator item for edit

- **WHEN** the user opens an operator-managed item
- **THEN** the operator flag is shown read-only and the item's URL fields cannot be changed by the user

### Requirement: Delete requires explicit confirmation

Deleting a help item SHALL require confirmation in a dialog that states deletion is irreversible, and SHALL warn additionally when the item is operator-managed.

#### Scenario: Confirmed delete

- **WHEN** the user confirms deletion
- **THEN** the item is deleted, a success message is shown, and the row is removed from the result list

#### Scenario: Cancelled delete

- **WHEN** the user cancels the confirmation dialog
- **THEN** no change is made

### Requirement: Export produces a downloadable JSON snapshot

Export SHALL let the user select one or more products and download the help items of those products as a JSON file named `onecx-help-items_<timestamp>.json`.

#### Scenario: Export with product selection

- **WHEN** the user selects at least one product and confirms export
- **THEN** a JSON snapshot file is downloaded and a success message is shown

#### Scenario: Export without selection

- **WHEN** no product is selected
- **THEN** the export action is disabled

### Requirement: Import accepts snapshot files

Import SHALL accept a `.json` file up to 1 MB, validate that it is a help snapshot, list the products contained in it, and import the items on confirmation.

#### Scenario: Valid snapshot file

- **WHEN** the user selects a valid snapshot file
- **THEN** the contained products are listed and import proceeds on confirmation with a success message

#### Scenario: File with wrong structure

- **WHEN** the selected file does not contain a help snapshot structure
- **THEN** an import content error is shown and the file is not imported

#### Scenario: Unparseable file

- **WHEN** the selected file cannot be parsed as JSON
- **THEN** a general import error is shown and the file is not imported

### Requirement: Error messages map HTTP status to localized text

Failures SHALL be reported through the portal message service with messages keyed by the mapped HTTP status (400, 401, 403, 404, 500; any other status maps to a generic error), in the user's language.

#### Scenario: Forbidden search

- **WHEN** a search fails with HTTP 403
- **THEN** an error message corresponding to the 403 status is shown

### Requirement: Server error codes map to validation messages

Backend error codes on create/update (e.g. item already exists, merge failure, optimistic lock conflict, constraint violation) SHALL be shown as localized validation messages.

#### Scenario: Duplicate item on create

- **WHEN** creating an item whose article ID and product combination already exists
- **THEN** a localized "already exists" validation message is shown and the dialog stays open

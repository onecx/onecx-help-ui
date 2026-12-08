# Spec Delta

## Purpose

The two contextual topbar components that other OneCX applications embed to open the help page for the currently displayed article (show-help) or to quickly edit that article's help link (help-item-editor), with zero per-app configuration beyond permissions.

## ADDED Requirements

### Requirement: Show-help button in consuming app topbar

The system SHALL provide a remote topbar component rendering a help button that is visible only to users with `HELP#VIEW`. The component SHALL require no explicit inputs: it derives the help article ID from the current page state and the product from the currently mounted microfrontend.

#### Scenario: Button visibility

- **WHEN** a consuming app embeds the show-help component and the user holds `HELP#VIEW`
- **THEN** a help button appears in the topbar; without the permission, no button is rendered

#### Scenario: Contextual article resolution

- **WHEN** the user clicks the help button
- **THEN** the component resolves the help article ID of the current page and the product of the current microfrontend and looks up the corresponding help item

### Requirement: Opening the resolved help page

When a help item with a base URL exists, clicking the help button SHALL open the help page in a new browser tab. The URL SHALL be composed from base URL, optional resource path, and optional context fragment; absolute URLs SHALL be used as-is, relative URLs SHALL be resolved against the current deployment.

#### Scenario: Item with base URL

- **WHEN** the resolved help item has a base URL
- **THEN** the composed URL opens in a new tab

#### Scenario: Missing help item

- **WHEN** no help item exists for the current article and product
- **THEN** a dialog informs the user that no help item is defined for this page

#### Scenario: Item without base URL

- **WHEN** the help item exists but has no base URL
- **THEN** a dialog informs the user that the help page URL is missing

#### Scenario: Lookup failure

- **WHEN** the help item lookup fails with an error
- **THEN** an error message is shown

### Requirement: Consuming app controls the BFF endpoint

The remote components SHALL accept a remote component configuration input whose base URL determines the help BFF endpoint they call, so each consuming shell can point the component at the correct backend.

#### Scenario: Configured base URL

- **WHEN** the component is initialized with a configuration containing a base URL
- **THEN** all help API calls are sent to that base URL

### Requirement: Quick help-item editor in consuming app topbar

The system SHALL provide a remote topbar component rendering an edit button gated by `HELP#EDIT` that opens a dialog to create or update the help item for the current page's article and product. The product name SHALL be displayed but not editable; article ID (required, 2–255), base URL (required, max 255), resource URL and context (max 255) SHALL be editable.

#### Scenario: Edit existing item

- **WHEN** exactly one help item exists for the current article and product
- **THEN** the dialog opens pre-filled and saving updates the existing item including its modification count

#### Scenario: Create item from editor

- **WHEN** no help item exists for the current article and product
- **THEN** the dialog opens for a new item and saving creates it

#### Scenario: Invalid form blocks save

- **WHEN** the form is invalid
- **THEN** the primary (save) action stays disabled or shows a validation error and the dialog remains open

#### Scenario: Missing context

- **WHEN** the current page or microfrontend context cannot be resolved
- **THEN** an error message is shown and the dialog does not open

#### Scenario: Save failure

- **WHEN** saving fails on the server
- **THEN** an error message including the server error is shown and the dialog remains open

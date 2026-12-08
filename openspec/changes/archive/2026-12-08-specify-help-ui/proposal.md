# Proposal

## Why

`onecx-help-ui` is a long-running production system (Angular 20 microfrontend, deployed in several product environments) with no written specification of its behavior. Future changes are currently reviewed against code alone. Capturing the existing behavior as OpenSpec specs creates a durable baseline so that new requirements can be described and reviewed against it, and so regressions can be identified.

## What Changes

- Document the existing behavior of the help admin UI (search, create, copy, edit, view, delete, export, import) and its permission model as specs.
- Document the two remote topbar components (`ocx-show-help-component`, `ocx-help-item-editor-component`) and their consumption contract for other OneCX applications.
- Document the BFF API surface the UI depends on, including the request/response models and the import/export `HelpSnapshot` JSON format (the cross-environment interop contract).
- Document the microfrontend runtime behavior: dual bootstrap (standalone shell vs. shell-mounted web component), module federation exposures, i18n, and runtime configuration.
- No code changes. Current behavior is captured faithfully. Known open issues (unused `HELP#SAVE` permission, client-side paging capped at the first BFF page, `startDate` default sort field matching no column) are deliberately NOT spec'd — they are to be fixed in future changes.

## Capabilities

### New Capabilities

- `help-admin-ui`: The help article admin page — search with criteria, result table, detail dialogs (view/create/copy/edit), delete confirmation, export and import flows, field validation, optimistic locking, and the `HELP#*` permission gating.
- `help-item-remotes`: The two contextual remote components other OneCX apps embed in their topbars — show-help (open the help page for the current article) and help-item-editor (quick edit of the current article's help link), including their input contract and URL resolution rules.
- `help-api`: The BFF API contract consumed by the UI — CRUD/search/export/import operations, the `Help` and related models, permission mapping (`help:read|write|delete`), and the `HelpSnapshot` import/export file format.
- `help-microfrontend`: How the app runs — standalone mode with the standalone shell, shell-mounted mode as web component `ocx-help-component`, the three module federation exposures, i18n (en/de), and runtime/environment configuration.

### Modified Capabilities

(none — no specs exist yet; this change establishes the baseline)

## Impact

- No source code changes. Artifacts live under `openspec/`.
- The specs reference existing code: `src/app/help/**`, `src/app/remotes/**`, `src/assets/api/openapi-bff.yaml`, generated API client, `helm/values.yaml` (permission and MFE registration), `src/assets/i18n/{en,de}.json`.
- Future changes to help behavior will be proposed as deltas against these specs.

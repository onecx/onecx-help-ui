# help-microfrontend Specification

## Purpose

How the application runs as an OneCX microfrontend: standalone mode with its own shell, shell-mounted mode as web components, the module federation exposures consumed by the operator, translations, and runtime configuration.

## Requirements

### Requirement: Standalone operation

The application SHALL run standalone without a portal shell, providing its own shell viewport and routing to the help admin page at the root path.

#### Scenario: Standalone start

- **WHEN** the application is started outside a shell
- **THEN** the shell viewport renders and the help admin page is reachable at the root route

### Requirement: Shell-mounted operation as web component

When mounted by the OneCX shell, the application SHALL:

- expose the admin UI as the web component `ocx-help-component`
- be registered under the route path `/mfe/help/` by the platform operator
- keep routing synchronized with the portal app state

#### Scenario: Mounted by shell

- **WHEN** the shell mounts `ocx-help-component` under `/mfe/help/`
- **THEN** the help admin page renders inside the shell and navigation stays in sync with app state

### Requirement: Module federation exposures

The build SHALL expose these remotes via module federation:

| Remote                         | Web component tag                |
| ------------------------------ | -------------------------------- |
| `OneCXHelpModule`              | `ocx-help-component`             |
| `OneCXShowHelpComponent`       | `ocx-show-help-component`        |
| `OneCXHelpItemEditorComponent` | `ocx-help-item-editor-component` |

Angular framework code and OneCX shared libraries SHALL be shared with the hosting shell, not duplicated.

#### Scenario: Consumer loads a remote

- **WHEN** another application loads one of the exposed remotes
- **THEN** the remote resolves against the shared framework libraries without loading duplicate copies

### Requirement: English and German translations

All user-visible text SHALL be available in English and German, and the UI SHALL render text in the language selected by the user.

#### Scenario: Language switch

- **WHEN** the user switches the portal language to German
- **THEN** all help UI text renders in German

### Requirement: Runtime configuration

The application SHALL obtain its API base path and platform configuration at runtime from the deployment environment, with a build-time API prefix (`bff`) applied to all backend calls.

#### Scenario: Deployed configuration

- **WHEN** the application runs in a product environment with injected runtime configuration
- **THEN** API calls are directed to the configured help BFF endpoint

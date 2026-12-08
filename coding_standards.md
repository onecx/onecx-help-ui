# Coding Standards — onecx-help-ui

In this section, the term _help_ is used as main business topic (feature) in this project.

---

## Architecture

```
src/app/
  app.module.ts              # Root NgModule (standalone-shell bootstrap)
  app.component.ts           # Root app component (standalone shell viewport)
  app.component.spec.ts      # Root app component tests
  app-entrypoint.component.ts
  app-entrypoint.component.html
  onecx-help-remote.module.ts  # Module Federation shell bootstrap (web component)
  help/                      # Root directory for business components (feature)
    help.module.ts           # Lazy-loaded feature module (routes to search page)
    help-search/             # Smart container — search help items (+ help-criteria/ subcomponent)
    help-detail/             # Dialog: view/create/copy/edit one help item
    help-delete/             # Dialog: confirm delete
    help-export/             # Dialog: export help items as JSON snapshot
    help-import/             # Dialog: import help items from JSON snapshot
  remotes/                   # Remote web components exposed via Module Federation
    show-help/               # Topbar button: open help page for current article
    help-item-editor/        # Topbar button: quick edit of current article's help link
  types/                     # Import/export snapshot type definitions (helpSnapshot.ts, eximHelp.ts)
  shared/
    generated/               # ⚠️ AUTO-GENERATED — do not edit (run npm run apigen)
    label.resolver.ts        # Route breadcrumb resolver (not currently wired into any route)
    utils.ts                 # Shared utility functions (object pattern)
src/assets/                  # Assets
  env.json                   # Environment variables
  api/                       # Openapi definition file provided by BFF
  i18n/                      # Translation files (en, de)
src/environments/            # Environment files
```

### Generated API layer

`src/app/shared/generated/` is **entirely auto-generated** from `src/assets/api/openapi-bff.yaml`.
Do not edit those files — run `npm run apigen` to regenerate after changing the spec.

---

## Code style

The project use Prettier + ESLint (`npm run lint`). Key settings contained in `.prettierrc.json` and `eslint.config.mjs` (flat config — `.eslintrc.json` was removed with the Angular 20 migration).

- Component selectors: `app-` prefix, kebab-case element (`app-help-search`)
- Directive selectors: `app` prefix, camelCase attribute
- `@typescript-eslint/no-explicit-any` is disabled — but prefer typed alternatives when feasible
- Enforce the ID pattern: `hm_<dialog|page>_<subsection>_<name>` using underscores only (app abbreviation: `hm` = help management, e.g. `hm_detail_form_item_id`, `hm_search_criteria_product_name`).
- If ID is calculated then use the pattern `[id]="'hm_page_action_' + element.id"`, prevent using {{}} syntax

---

## Coding patterns

### Interactive HTML Elements

- Every interactive element (`a`, `p-button`, `input`, etc.) **MUST** have an `id`, `[ariaLabel]`, and `[pTooltip]`.

### Class member grouping

Use short inline section comments to group class members consistently:

```typescript
// signals
public readonly visible = signal(false)
// data
private readonly dataSubject$ = new BehaviorSubject<HelpItem[]>([])
public data$: Observable<HelpItem[]> = this.dataSubject$.asObservable()
// dialog
public loading = false
public exceptionKey: string | undefined = undefined
// api
public helpApi = inject(HelpsInternalAPIService)
```

### Type aliases for UI state

Define string literal union types at the top of the file for component-level states and modes:

```typescript
export type ChangeMode = 'VIEW' | 'CREATE' | 'COPY' | 'EDIT'
```

### Error handling with `exceptionKey`

Use a single `exceptionKey` property (not a signal) to hold the i18n key for errors displayed via `<p-message>`. Map HTTP status codes through `Utils.mapping_error_status()`:

```typescript
public exceptionKey: string | undefined = undefined

catchError((err) => {
  this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status) + '.HELP_ITEM'
  console.error('methodName', err)
  return of(undefined)
})
```

Always log the raw error with `console.error('calledMethodName', err)`.

### Data loading with Subject trigger

For reloadable lists, use a `BehaviorSubject` for the data stream and a `Subject` as the reload trigger:

```typescript
private readonly dataSubject$ = new BehaviorSubject<RowListGridData[]>([])
public data$: Observable<RowListGridData[]> = this.dataSubject$.asObservable()
private readonly loadTrigger$ = new Subject<void>()

constructor() {
  this.loadTrigger$
    .pipe(
      switchMap(() => {
        this.loading = true
        return this.api.search({}).pipe(
          map((data) => data.stream ?? []),
          catchError((err) => { this.exceptionKey = ...; return of([]) }),
          finalize(() => (this.loading = false))
        )
      }),
      takeUntilDestroyed(this.destroyRef)
    )
    .subscribe((data) => this.dataSubject$.next(data))
}

public loadData(): void {
  this.loadTrigger$.next()
}
```

### Utils — object pattern for Jasmine spy compatibility

All shared utility functions live in the `Utils` const object in `src/app/shared/utils.ts` — not as standalone exports. This allows `spyOn(Utils, 'methodName')` in Jasmine:

```typescript
// ✅ correct — spyable
export const Utils = {
  sortByDisplayName(a: { displayName?: string }, b: { displayName?: string }): number { ... }
}

// ❌ wrong — standalone functions cannot be spied on in Jasmine
export function sortByDisplayName(...): number { ... }
```

### Slot mechanism (cross-micro-frontend communication)

Inject `SlotService` and check whether a slot consumer component is registered before rendering the slot:

```typescript
private readonly slotService = inject(SlotService)
public pdIsComponentDefined$: Observable<boolean> = this.slotService.isSomeComponentDefinedForSlot('onecx-product-data')
```

When receiving data back from a slot, use `EventEmitter` (not `Subject`) because `ocx-slot [outputs]` calls `.emit()` on the provided instance:

```typescript
// EventEmitter required here — ocx-slot [outputs] is typed as { [key: string]: EventEmitter<any> }
public readonly slotEmitter = new EventEmitter<Workspace[]>()
```

Subscribe in `ngOnInit()` with `takeUntilDestroyed(this.destroyRef)`. Requires: `destroyRef = inject(DestroyRef)` within the inject() section.

### Remote components

> **Migration status:** the signals migration for component IO is planned as a future iteration. The `@Input()` requirement below is therefore the rule for the web-component contract — and for now the style to match in all other component code as well, until that iteration lands.

Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent`. They **must** use `@Input()` (not `input()`) for the web-component interface contract:

```typescript
@Input() set ocxRemoteComponentConfig(config: RemoteComponentConfig) {
  this.ocxInitRemoteComponent(config)
}
```

The setter applies the consumer-supplied base URL to the help API configuration:

```typescript
this.helpApi.configuration = new Configuration({
  basePath: joinWithSlash(config.baseUrl, environment.apiPrefix)
})
```

Dialog sub-components (e.g. `NoHelpItemComponent`, `HelpItemEditorFormComponent`) implement `DialogResult` / `DialogButtonClicked` from the OneCX dialog protocol and also use `@Input()` for their data inputs.

Each remote has a `.component.main.ts` (dynamic import entry), a `.component.bootstrap.ts` (custom-element bootstrap registering the tag name), and a `*.harness.ts` (CDK test harness) file.

---

## Testing patterns (project-specific)

The use of a TestBed setup is mandatory.

### Standard TestBed setup (for example XComponent)

- `X` is used in the following as a placeholder for a feature name

```typescript
describe('XComponent', () => {
  let component: XComponent
  let fixture: ComponentFixture<XComponent>

  // Declare spies at describe-level for access across all beforeEach/it blocks
  const apiSpy = jasmine.createSpyObj<APIService>('APIService', ['getX', 'updateX'])
  const msgServiceSpy = jasmine.createSpyObj<PortalMessageService>('PortalMessageService', ['success', 'error'])

  function initTestComponent(): void {
    fixture = TestBed.createComponent(XComponent)
    component = fixture.componentInstance
    fixture.detectChanges()
  }

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        XComponent,
        TranslateTestingModule.withTranslations({
          de: require('src/assets/i18n/de.json'),
          en: require('src/assets/i18n/en.json')
        }).withDefaultLanguage('en')
      ],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        providePermissionService(),
        provideNoopAnimations(),
        provideRouter([{ path: '', component: XComponent }])
      ]
    })
      .overrideComponent(XComponent, {
        add: {
          providers: [
            { provide: XAPIService, useValue: apiSpy },
            { provide: PortalMessageService, useValue: msgServiceSpy }
          ]
        }
      })
      .compileComponents()
  })

  beforeEach(() => {
    // Reset all spies and set sensible defaults BEFORE creating the component
    apiSpy.getX.calls.reset()
    msgServiceSpy.success.calls.reset()
    apiSpy.getX.and.returnValue(of({ resource: {} }) as XResponse)

    initTestComponent()
  })
})
```

**Rules:**

- Inject API services via `overrideComponent(..., { add: { providers: [...] } })`, not in root `providers`. In remote components (standalone bootstrap without a hosting module), `overrideComponent` is not available — provide spies in root `providers` instead.
- Type spy objects: `jasmine.createSpyObj<ServiceType>()`.
- Plain spy-object literals (e.g. a hand-rolled `UserService` mock with `lang$` and `hasPermission`) are acceptable when `jasmine.createSpyObj` cannot express the shape.
- Reset **all** spy call counters and re-set default return values in `beforeEach()` **before** `initTestComponent()`.
- Use `TranslateTestingModule.withTranslations({ de: require(...), en: require(...) })` — never stub `TranslatePipe` inline.
- Always add `provideNoopAnimations()` and `providePermissionService()`.
- Keep `initTestComponent()` as a local helper so tests can re-create the component after changing spy defaults (e.g. to cover constructor branches).

### Testing signals and effects

- Set `model`/`input` signal values with `fixture.componentRef.setInput('name', value)` followed by `fixture.detectChanges()`
- To test constructor logic that depends on a spy return value, change the spy **then** call `initTestComponent()`.
- For standard asynchronous tasks (Promises, Observables, Rendering), always use native `async/await` combined with `await fixture.whenStable()`.
- `fakeAsync` + `tick()` is a legacy pattern still present in a few remote-component specs (e.g. `help-item-editor.component.spec.ts`); do not use it in new tests — prefer `async/await` + `whenStable()`. The app is zone-based (`zone.js`), so `fakeAsync` still works, but new code should not depend on it.
- For time-delayed logic (e.g., `setTimeout` or debounce timers), use the fake timers of your test runner (`jasmine.clock().tick()`).

### Component harnesses (remote components)

Remote topbar components are tested through CDK `ComponentHarness` classes (`*.harness.ts`, loaded via `TestbedHarnessEnvironment.harnessForFixture`) instead of querying the DOM directly — see `show-help.harness.ts` and `help-item-editor.harness.ts`.

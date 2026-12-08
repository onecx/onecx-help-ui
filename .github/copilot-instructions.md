# Coding Standards

All code changes and architectural decisions must strictly adhere to the rules in [coding_standards.md](../coding_standards.md).

## Project overview

Angular 20 micro-frontend with **standalone components**, **OnPush change detection**

Testing framework: **Karma + Jasmine** — do NOT replace with Jest and do NOT add Jest dependencies.

Linting uses the ESLint **flat config** (`eslint.config.mjs`).


## Before changing code

- Read `package.json` and `angular.json` before any change.
- Follow the existing coding style precisely.
- Remove unused imports. Before removing a module import, verify it is not used in the template.
- After changing a component, check the template, the spec file, and every usage of the component's public API.
- Explain all breaking changes before modifying code.
- Use English for all comments and documentation.

### Import section order
```
Angular (@angular/core, @angular/common, @angular/forms, …)
RxJS interop (@angular/core/rxjs-interop)
RxJS (rxjs, rxjs/operators)
Third-party (primeng/*, ngx-translate/*, file-saver, …)
OneCX (@onecx/*)
Local (src/app/*)
```

### Module Imports
- Between the sections, add a blank line.
- Do not suggest legacy NgModules.
- Avoid adding redundant template imports in spec files since standalone components self-contain their template dependencies.
- If there are multiple imports from the same module, combine them into a single import statement and order them alphabetically.

---

## Angular 20 patterns (mandatory)

### Components
- All components are **standalone** (`standalone: true` in `@Component`).
- Always use **`ChangeDetectionStrategy.OnPush`**.
- Use **`inject()`** for dependency injection — never inject via constructor parameters.
- Do not use these modules in component templates: `CommonModule`, `BrowserModule`. Standalone components self-contain their template dependencies. In case of CommonModule use the specific parts of it which are needed, e.g. `AsyncPipe`, `NgIf`, `NgForOf`, `NgClass`, etc.

### Component API — signals only
> **Migration status:** the existing code does NOT use signals for component IO yet — all components currently use `@Input()`/`@Output()` decorators. A dedicated signals migration is planned as a future iteration. Until then, **match the existing decorator style** of the component you are modifying; do not introduce `input()`/`output()`/`model()` in new code.

| Decorator (old) | Modern equivalent |
|---|---|
| `@Input()` | `input<T>()` / `input.required<T>()` |
| `@Output() EventEmitter` | `output<T>()` |
| Two-way `@Input()` + `@Output()` | `model<T>()` / `model.required<T>()` |
| `@ViewChild()` | `viewChild<T>()` |
| `@ViewChildren()` | `viewChildren<T>()` |
| `@ContentChildren()` | `contentChildren<T>()` |

**Exception:** Remote components that implement `ocxRemoteComponent` / `ocxRemoteWebcomponent` keep `@Input()` as required by the web-component interface contract.

### Signals — local state
- Writable state → `signal<T>(initialValue)` — always mark `readonly`.
- Derived state → `computed(() => ...)` — always mark `readonly`.
  - **`computed()` must be pure**: no side effects, no signal writes, no DOM access.
- Side effects reacting to signal changes → `effect(() => ...)` in the constructor.
  - Signal writes inside `effect()` remain allowed in Angular 20, but prefer keeping effects free of signal writes.
- Convert observables to signals with `toSignal()` from `@angular/core/rxjs-interop`.
- The app is still zone-based (`zone.js` + `provideZoneChangeDetection`); do NOT migrate to zoneless change detection without an explicit decision.

```typescript
// ✅ correct
public readonly count = signal(0)
public readonly doubled = computed(() => this.count() * 2)

constructor() {
  effect(() => {
    if (this.visible()) this.resetState()  // side effect
  })
}

// ❌ wrong — side effects in computed
public readonly headers = computed(() => {
  this.resetState()  // throws NG0600 at runtime
  return new HttpHeaders()
})
```

### Observables & subscriptions
- Prefer `toSignal()` over the `async` pipe for observable-to-template binding.
- Use `takeUntilDestroyed(this.destroyRef)` for subscriptions that must be cleaned up.
- Do **not** use `@UntilDestroy()` from `@ngneat/until-destroy` — use the Angular-native approach.
- For cancellable HTTP calls use a `Subject` + `switchMap` pipeline (not a manual `Subscription` variable).
- Single-emission HTTP calls (HTTP verbs that complete after one value) may use `.subscribe()` without explicit cleanup.
- `EventEmitter` is only valid as an `@Output()` or where required by an external API contract (e.g. `ocx-slot [outputs]`). Use `Subject` for all other internal event streams.

### Templates
- Use **`@if`**, **`@for`**, **`@switch`** — never `*ngIf`, `*ngFor`, `*ngSwitch`.
- Extract conditions with more than one operand into named `computed()` signals.
- Bind signal values directly: `[prop]="mySignal()"`. Use `async` pipe only for observables not converted to signals.

### Angular 19 → 20 migration changes (already applied)
- **Animations**: `BrowserAnimationsModule` / `provideAnimations()` are removed — the PrimeNG theme ships the animations. Do not re-add them.
- **ngx-translate 17**: use the functional providers `provideTranslateService()`, `provideTranslateLoader(OnecxTranslateLoader)` and `provideMissingTranslationHandler(MultiLanguageMissingTranslationHandler)` instead of `TranslateModule.forRoot(...)`.
- **PrimeNG**: replace `p-fieldset` with native `<fieldset>`/`<legend>`; shared styles come from the `ocx-fieldset` / `ocx-p-floatlabel` mixins in `src/app/_hm-mixins.scss`. Do not add `::ng-deep` overrides for PrimeNG internals.
- **DI**: prefer `inject()` field initializers over constructor-parameter DI (the migration converted the remaining constructors).
- **Lint**: `eslint.config.mjs` (flat config) replaces `.eslintrc.json`; `src/app/shared/generated/**` and `src/assets/api/*` are lint-ignored.

### Notifications (OneCX)
- Use **`PortalMessageService`** from `@onecx/angular-integration-interface` for all user-visible messages.
- Do **not** import `ToastModule` or place `<p-toast>` in component templates — the portal shell owns the global toast outlet.

---

## Testing (Karma / Jasmine)

- **100% coverage** (statements, branches, functions, lines) for all new or changed code.
- Use `TestBed.createComponent()` — no shallow rendering, no `NO_ERRORS_SCHEMA`.
- Do not stub templates via `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with **`fixture.componentRef.setInput('name', value)`**.
- Trigger change detection and flush pending effects with **`fixture.detectChanges()`**.
  - Prefer `fixture.detectChanges()` over `TestBed.flushEffects()` in these zone-based (Karma) tests.
- Use **`spyOn(...).and.callThrough()`** when the spy must also execute the real implementation.
- Test **one behaviour per `it()` block** — do not combine unrelated assertions.
- Name tests: `should <behaviour> when <condition>`.
- Verify that a method or signal exists in the source before writing a test for it.
- Mock services with `jasmine.createSpyObj()` or `{ provide: X, useValue: mockObj }`.

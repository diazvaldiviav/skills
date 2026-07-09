---
name: flutter-feature-first-architecture
description: >
  Defines the scalable feature-first folder skeleton for Flutter applications:
  a `lib/features/<feature>/` tree where each feature self-contains its
  state-logic, data, and presentation, sitting on top of generic `core/` and
  `shared/` layers wired at startup. USE when scaffolding a new Flutter app,
  adding a feature to an existing one, deciding where a file belongs
  (feature vs core vs shared), reviewing folder structure, or when other skills
  (UI, CRUD, dashboard, state-management) need a host structure to plug into.
  Triggers: "feature-first", "folder structure", "where does this go",
  "scaffold a Flutter app", "add a feature", "lib/features", "core vs shared".
  Do NOT use to choose a state-management library (Bloc vs Riverpod — that is a
  separate skill), to write business logic, to design UI visuals, or for
  non-Flutter projects. This skill is state-management-agnostic: it defines the
  skeleton, not the engine inside it.
license: Complete terms in LICENSE.txt
---

# Feature-First Architecture (Flutter Foundation Layer)

This is the **foundation architecture layer**. It defines the application skeleton
that UI, UX, CRUD, dashboard, state-management, and interaction skills plug into.
It is intentionally agnostic of state library, UI style, and product domain.

Patterns below were mined from three high-quality production repos:
AppFlowy (`AppFlowy-IO/AppFlowy`), Harpy (`robertodoering/harpy`), and
GitJournal (`GitJournal/GitJournal`). Where conventions diverge, the invariant is
stated and the variants are noted.

## When to use this skill

- Scaffolding a new Flutter application from scratch.
- Adding a new feature to an existing app and deciding its internal layout.
- Deciding whether a file belongs in a feature, in `core/`, or in `shared/`.
- Reviewing or refactoring a Flutter project's folder structure for scalability.
- Establishing the host structure another skill will plug into (e.g. a CRUD skill targeting `features/<entity>/`).

## When NOT to use this skill

- Choosing or implementing a state-management library (Bloc, Riverpod, Cubit) — defer to a state-management skill. This skill only reserves the *slot* state lives in.
- Writing business logic, repository implementations, or UI widgets — this skill defines *where* they go, not *what* they contain.
- Visual/design-system decisions (spacing, color, typography) — defer to a UI skill that plugs into `shared/`.
- Non-Flutter / non-Dart projects.

## Instructions

Apply these steps when scaffolding or evaluating structure.

### 1. Establish the top-level `lib/` layers

Create these layers. Mandatory layers appeared in all three references; optional ones appeared in at least one.

```
lib/
├── features/        # MANDATORY — one folder per feature (AppFlowy `features/`, Harpy `components/`, GitJournal domain dirs)
├── core/            # MANDATORY — app-wide infrastructure: router, theme, config, services, logger, notifications
├── shared/          # MANDATORY — generic, feature-agnostic reusable widgets/extensions/utils
├── startup/         # bootstrap + DI wiring (AppFlowy `startup/deps_resolver.dart`); may instead be app.dart + main.dart
├── app.dart         # root widget + provider/DI scope (GitJournal)
├── app_router.dart  # central route table (or core/router/)
└── main.dart        # entry point only — delegates to startup/app
```

Rule of placement: code goes in a feature unless it is needed by two or more features (then `shared/` for generic UI/utils, `core/` for infrastructure).

### 2. Compose each feature module with three invariant slots

Every feature self-contains its own **state-logic**, **data**, and **presentation**. The folder *names* vary by state library; the three-slot composition does not.

```
features/<feature>/
├── data/
│   ├── models/                       # feature DTOs / value objects
│   └── repositories/
│       ├── <feature>_repository.dart            # ABSTRACT interface
│       └── <backend>_<feature>_repository_impl.dart  # concrete impl(s), e.g. rust_/local_/rest_
├── logic/            # STATE SLOT — bloc: <feature>_bloc.dart + _event.dart + _state.dart
│                     #   (Riverpod variant: provider/ ; legacy variant: application/)
├── models/           # optional feature-local models not tied to data layer
└── presentation/
    ├── <feature>.dart        # feature entry widget / barrel
    └── widgets/              # feature-scoped widgets, including loading/error/empty states
```

Observed variants for the state slot: `logic/` (AppFlowy modern), `provider/` (Harpy/Riverpod), `bloc/` (GitJournal `folder_listing/bloc`), `application/` (AppFlowy legacy). Pick one per project and keep it consistent.

### 3. Apply the repository pattern with swappable backends

In `data/repositories/`, define an **abstract** repository and one or more
concrete `_impl` classes. AppFlowy ships both `rust_*_repository_impl.dart` and
`local_*_repository_impl.dart` behind one interface — this is the seam that lets
features stay backend-agnostic. Features depend on the abstract type only.

### 4. Make loading / error / empty first-class

Create dedicated widgets in `presentation/widgets/`, e.g.
`<feature>_loading.dart`, `<feature>_error.dart`, `<feature>_empty.dart`
(pattern observed verbatim in AppFlowy's `shared_section`). State-handling skills
plug in here.

### 5. Enforce dependency direction

- Features may depend on `core/` and `shared/`. Features must NOT import each other directly; cross-feature needs go through `core/` services or shared abstractions.
- `core/` and `shared/` must stay generic — they never import from `features/`.
- Business logic lives in `logic/` + `data/`, never inside presentation widgets.
- DI/wiring happens once at startup (`startup/deps_resolver.dart`, `app.dart` provider scope, or Riverpod root) — features receive dependencies, they do not construct global ones.

### 6. Apply naming conventions

- `snake_case` for all files and folders.
- Bloc triad: `<feature>_bloc.dart`, `<feature>_event.dart`, `<feature>_state.dart`.
- Repositories: `<feature>_repository.dart` (abstract) + `<backend>_<feature>_repository_impl.dart`.
- Barrel files named after their folder: `core.dart`, `settings.dart`, `components.dart`, `api.dart` — re-export the public surface so other layers import one path.

### 7. Extract stable, reusable code into packages

When a chunk of `shared`/`core` is self-contained and reusable across apps,
promote it to `packages/<name>/` with its own `pubspec.yaml`
(GitJournal extracted `packages/git_setup`). This is the scalability escape hatch
for multi-team / multi-app growth.

### 8. Provide plug-in points for downstream skills

State explicitly where other skills attach:

- UI / design-system skills → `shared/` (and `core/` theme).
- Product UX / onboarding skills → `features/<flow>/presentation/`.
- CRUD / entity skills → `features/<entity>/` (full data+logic+presentation slot).
- Dashboard skills → `features/dashboard/`.
- State-management skills → the feature `logic/` (or `provider/`) slot.
- Interaction/animation skills → feature `presentation/widgets/`.

## Examples

**Input:** "Add a billing feature to my AppFlowy-style app, backed by a REST API, with loading/error states."

**Expected output (structure only — this skill does not write the logic):**

```
lib/features/billing/
├── data/
│   ├── models/
│   │   └── invoice.dart
│   └── repositories/
│       ├── billing_repository.dart          # abstract
│       └── rest_billing_repository_impl.dart # concrete
├── logic/
│   ├── billing_bloc.dart
│   ├── billing_event.dart
│   └── billing_state.dart
└── presentation/
    ├── billing.dart
    └── widgets/
        ├── invoice_list.dart
        ├── billing_loading.dart
        ├── billing_error.dart
        └── billing_empty.dart
```
Wiring: register `RestBillingRepositoryImpl` as `BillingRepository` in `startup/deps_resolver.dart`. `billing/` imports only `core/` + `shared/`, never another feature.

**Input:** "Where do I put a reusable rounded-button widget used on 4 screens?"
**Expected output:** `lib/shared/widgets/` (generic, feature-agnostic UI) — not in any single feature, and not in `core/` (which is infrastructure, not UI).

## Notes / Constraints

- **State-library-agnostic by design.** The `logic/` slot is a placeholder; `logic/` (Bloc), `provider/` (Riverpod), and `application/` (legacy) are all valid — choose one and keep it consistent. Do not let this skill dictate the engine.
- **`core` vs `shared` boundary:** `core/` = app-wide *infrastructure* (router, theme tokens, services, config, logger, DI); `shared/` = reusable *presentation/utilities* (widgets, extensions, formatters). Note GitJournal places domain models in `core/`; treat that as a documented variant, not the default.
- These conventions are mined from real repos, not invented; when a project already follows a coherent variant, conform to it rather than imposing the canonical names.
- This is a foundation layer: it should be applied before, and referenced by, all downstream feature/UI/UX/CRUD/state skills.

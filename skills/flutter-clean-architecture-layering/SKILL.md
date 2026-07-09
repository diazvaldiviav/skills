---
name: flutter-clean-architecture-layering
description: >
  Defines the layered (data / domain / presentation) architecture for scalable
  Flutter apps and the dependency rules between layers: where repositories,
  services, DTOs/entities, use cases, view-models/blocs, and screens live; which
  layer may import which; how to keep external infrastructure (HTTP, DB, prefs)
  isolated behind injected abstractions; and how layering integrates with Bloc/
  Cubit/ViewModel state. USE when deciding which layer a class belongs to,
  designing repository contracts + swappable implementations, placing or writing
  use cases, separating DTOs from domain models, reviewing dependency direction,
  or scaffolding a layered feature. Triggers: "clean architecture", "data domain
  presentation", "where does this class go", "repository interface", "use case",
  "DTO vs entity", "dependency direction", "layer boundary", "data layer",
  "domain layer", "presentation layer", "separation of concerns".
  Do NOT use to choose the on-disk FOLDER skeleton (defer to
  feature-first-architecture), to implement Bloc/Cubit internals (defer to
  bloc-cubit-state), to design UI visuals/themes, or for non-Flutter projects.
  This skill defines layer BOUNDARIES and dependency flow, not folder names or
  the state engine itself.
license: Complete terms in LICENSE.txt
---

# Clean Architecture Layering (Flutter Dependency-Boundary Layer)

This is the **layering and dependency-direction layer**. It sits between the
folder skeleton (`feature-first-architecture`) and the reactive engine
(`bloc-cubit-state`): the skeleton decides *where files sit*, this skill decides
*what each layer may contain and depend on*, and the state skill decides *how the
presentation layer reacts*.

It is **not** an Uncle-Bob essay and produces no toy todo app. Every rule below
was mined from production Flutter codebases with explicit layering: the official
Flutter architecture sample compass_app (`flutter/samples`), flutter_pokedex
(`scitbiz/flutter_pokedex`), and openreads (`mateusz-bak/openreads`). Where the
repos diverge, the invariant is stated and the variants are named — because real
Flutter layering is a spectrum, not a single diagram.

## When to use this skill

- Deciding which layer a new class belongs to (data, domain, or presentation).
- Designing a repository **contract** plus one or more swappable implementations.
- Placing or writing a **use case** and deciding whether you even need one.
- Separating wire/DTO models from domain entities and mapping between them.
- Reviewing or fixing **dependency direction** and layer-boundary violations.
- Scaffolding the layered internals of a feature before wiring state.
- Establishing where async orchestration, business rules, and side-effects live.

## When NOT to use this skill

- Choosing the on-disk **folder skeleton** (`lib/features` vs global `lib/data`) — defer to `feature-first-architecture`. This skill defines layer *contents and boundaries*, which map onto either skeleton.
- Implementing **Bloc/Cubit internals** (state shape, events, emit, testing) — defer to `bloc-cubit-state`. This skill only fixes where that engine sits and what it may import.
- Pure **UI/visual** work (layout, theming, animation).
- Picking a state library or DI library — those are orthogonal choices this skill accommodates.
- Non-Flutter / non-Dart projects.

## Instructions

Apply these steps when scaffolding or reviewing layered code.

### 1. Establish three responsibilities, then pick a layer count that fits

Every reference enforces three *responsibilities*, even when it uses different
folder names. Name them explicitly and keep them apart:

- **Data** — talks to the outside world: API clients, DB, shared preferences,
  serialization, and the repository implementations that hide them.
- **Domain** — framework-free business model and logic: entities/models, and
  (optionally) use cases. No Flutter imports.
- **Presentation** — UI + the state holder that drives it (ViewModel or Bloc/Cubit).

Observed layer shapes (choose one; all are valid):

```
# A. Full three-layer MVVM — compass_app (official, recommended default)
lib/
├── data/        # services/ (api_client, local_data_service, prefs) + repositories/ (contract + _remote/_local/_dev impls)
├── domain/      # models/ (entities) + use_cases/ (orchestration)
├── ui/          # <feature>/view_model/ + <feature>/widgets/   (+ ui/core/ shared)
├── config/      # dependencies.dart (composition root)
├── routing/     # router + routes
└── utils/       # Result, Command, typedefs

# B. Layered without use_cases — openreads
lib/
├── ui/          # screens (presentation)
├── logic/       # bloc/ + cubit/  (state = orchestration lives here)
├── resources/   # services (OpenLibraryService, ConnectivityService)
├── model/       # entities
├── database/    # local persistence
└── core/        # constants, helpers

# C. Light 3-folder hybrid — flutter_pokedex
lib/
├── presenter/   # UI + app
├── data/        # entities/ + repositories/ (contract + impl) + states/ (bloc)   ← domain collapsed into data
└── core/        # cross-cutting
```

Default to shape **A** for new, large apps; **B** for mid-size apps that don't
need use cases; **C** only for small apps (and note its boundary compromises in §7).

### 2. Make the data layer the *only* place external dependencies live

All `dio`/`http`, `isar`/`drift`/`sqflite`, `shared_preferences`, and (de)serialization
code stays inside the data layer. compass_app isolates `ApiClient`,
`AuthApiClient`, `LocalDataService`, and `SharedPreferencesService` under
`data/services/`, and only repositories talk to them. Nothing above the data
layer imports a networking or storage package.

### 3. Define repositories as abstract contracts with swappable implementations

This is the single most consistent pattern across all three repos.

- Declare an **abstract** repository exposing intent-level methods.
  compass `AuthRepository` (login/logout/isAuthenticated); pokedex
  `abstract class PokemonRepository` (getAllPokemons/getPokemons/getPokemon).
- Provide one or more concrete impls behind it, named by backend:
  `_remote`, `_local`, `_dev`, `_memory` (compass ships
  `AuthRepositoryRemote`, `AuthRepositoryDev`, `DestinationRepositoryLocal`, etc.).
- Everything above depends on the **abstract type only**; the concrete impl is
  chosen at the composition root (§6).

Repository **interface placement** is the one real divergence: the Flutter
official guide and pokedex put the contract in the **data** layer (the
idiomatic, recommended Flutter placement); textbook Clean Architecture puts it in
**domain**. Pick one convention per project; data-layer placement is the default
recommendation here because the reference set and Flutter's own guide use it.

### 4. Separate wire/DTO models from domain models, and map at the boundary

Keep API/DB shapes (DTOs, freezed JSON models, `*.g.dart`) in the data layer and
map them to clean domain entities before they cross upward, so a backend change
never ripples into UI. Domain entities are immutable and framework-free
(compass `domain/models/`, pokedex `entities/`). Mapping lives in the data layer
(mappers/adapters or repository methods) — never in widgets.

### 5. Put multi-source orchestration in a use case — or knowingly skip it

A **use case** orchestrates several repositories and encodes a business rule,
returning a typed result. compass `BookingCreateUseCase.createFrom(...)` reads
destination + activity + booking repositories, validates dates, and returns
`Result<Booking>`; it depends only on repository abstractions and is pure Dart
(its only import beyond domain is `logging`).

Decision rule from the reference set:
- **Add use cases** when logic spans multiple repositories, is reused by several
  screens, or carries non-trivial business rules (compass).
- **Skip them** when each screen maps to one repository and orchestration is thin —
  let the Bloc/Cubit orchestrate directly (openreads, pokedex). Do not create
  pass-through use cases that only forward one call.

### 6. Wire concrete dependencies once at a composition root

Construct concrete implementations and inject them downward in exactly one place;
features receive abstractions, never build them.

- **Provider environment lists** (compass `config/dependencies.dart`): separate
  `providersRemote` / `providersLocal` lists register the same abstractions with
  different impls (`... as AuthRepository`), and use cases are `Provider`s that
  `context.read()` their repositories. Swapping data sources = swapping one list.
- **get_it + injectable codegen** (pokedex `di.dart`): `@InjectableInit`,
  `configureDependencies()`, `getIt.get<T>()`, repos/blocs annotated `@singleton`
  and resolved by type.
- **Repository + Bloc providers** (openreads): `MultiRepositoryProvider` exposes
  services, `MultiBlocProvider` exposes state objects that read those services via
  `RepositoryProvider.of<T>(context)`.

All three achieve the same thing: **dependency inversion at the edge** — the inner
layers know only interfaces.

### 7. Enforce the dependency direction (and watch for the smells)

Allowed direction:

```
presentation ──▶ domain ──▶ (repository contracts) ◀── data implementations
```

- Presentation depends on domain (and on repository abstractions); it must **not**
  import `data/services` or any networking/DB package.
- Data depends on domain (entities/contracts); domain depends on **nothing**
  Flutter- or infrastructure-specific.
- Concrete data implementations are referenced **only** at the composition root.
- Features must not import each other directly (see `feature-first-architecture`).

Boundary smells to flag in review: a widget calling an `ApiClient` or DAO
directly; a DTO/`*.g.dart` type used in a widget; a domain entity importing
`package:flutter`; a Bloc/ViewModel constructing a concrete repository instead of
receiving an abstraction; the data layer importing presentation. (pokedex placing
its blocs under `data/states/` is a documented compromise of shape C — acceptable
for a small app, but in strict layering the state holder belongs to presentation.)

### 8. Integrate state management as a presentation-layer concern

The state holder is the seam between presentation and domain, and it lives with
presentation:

- **ViewModel + Command** (compass MVVM): `LoginViewModel` receives
  `AuthRepository`, wraps the async action in a `Command`, and returns `Result` —
  zero networking code of its own.
- **Bloc/Cubit** (openreads, pokedex): the bloc receives an injected repository
  and orchestrates inside its handlers (pokedex `PokemonBloc` injects
  `PokemonRepository`, uses a `switchMap` transformer, emits a status-enum state).
  For everything *inside* the bloc — state shape, events, emit discipline,
  testing — defer to `bloc-cubit-state`.

Whichever engine you use, it consumes domain abstractions and exposes UI-ready
state; business rules do not leak into widgets, and infrastructure does not leak
into the state holder.

### 9. Propagate outcomes as typed results, not thrown exceptions

Cross-layer calls return an explicit success/failure value so callers handle both
branches. compass uses a sealed `Result<T>` (`Ok` / `Error`) consumed with a
`switch`; pokedex folds `try/catch` into a `status` enum on its state. Either way,
errors become data at the boundary, never an exception thrown into the UI. (This
mirrors the Result/fold convention in `bloc-cubit-state` §4.)

## Examples

**Input:** "Add a `bookings` feature: load a destination + activities from two repositories, validate, create a booking, show loading/error in the UI. Where does each piece go?"

**Expected output (shape A, compass_app style):**

```
data/
  services/api/api_client.dart                         # HTTP (data only)
  repositories/destination/destination_repository.dart # abstract contract
  repositories/destination/destination_repository_remote.dart  # impl
  repositories/booking/booking_repository.dart         # abstract contract
  repositories/booking/booking_repository_remote.dart  # impl
domain/
  models/booking/booking.dart                          # immutable entity (no Flutter)
  use_cases/booking/booking_create_use_case.dart       # orchestrates the 3 repos -> Result<Booking>
ui/
  booking/view_model/booking_view_model.dart           # calls the use case, exposes state
  booking/widgets/booking_screen.dart                  # renders state, dispatches intent only
config/dependencies.dart                               # registers impls `as` abstractions
```
```dart
// domain/use_cases/...  (pure Dart, depends only on repository abstractions)
class BookingCreateUseCase {
  BookingCreateUseCase({required DestinationRepository destinationRepository,
                        required BookingRepository bookingRepository, ...});
  Future<Result<Booking>> createFrom(ItineraryConfig cfg) async {
    final d = await _destinationRepository.getDestinations();   // Result<...>
    switch (d) { case Error(): return Result.error(d.error); case Ok(): }
    // ...validate, then:
    return Result.ok(booking);
  }
}
```
```dart
// config/dependencies.dart — swap data source by swapping the impl, contract unchanged
Provider(create: (c) => BookingRepositoryRemote(apiClient: c.read()) as BookingRepository),
// providersLocal would instead register BookingRepositoryLocal as BookingRepository
```
The widget never imports `api_client.dart`; it talks to the view-model, which talks
to the use case, which talks to repository abstractions.

**Input:** "My app is mid-size and every screen maps to one repository. Do I need a domain/use_cases folder?"
**Expected output:** No — use shape **B** (openreads). Keep `model/` (entities),
`resources/` (services), `database/`, and let each Bloc/Cubit in `logic/`
orchestrate its single repository directly. Add use cases later only if logic
starts spanning multiple repositories or is reused across screens (§5). Skipping
pass-through use cases is the correct call, not a shortcut.

**Input:** "Is it OK to call `dio` from my widget's `onPressed` to refresh data?"
**Expected output:** No — that violates the dependency direction (§2, §7). The
widget dispatches intent to its state holder; the state holder calls an injected
repository abstraction; the repository implementation (data layer) is the only
code that touches `dio`. Inject the repository at the composition root (§6).

## Notes / Constraints

- **This skill defines boundaries, not folder names or the state engine.** Folder
  layout comes from `feature-first-architecture`; Bloc/Cubit internals from
  `bloc-cubit-state`. The three compose: skeleton → layering → engine.
- **Layer count is a spectrum.** Three named layers (compass) is the recommended
  default; `domain` may be folded into `data` for small apps (pokedex) or replaced
  by `model` + state-as-orchestration (openreads). The *responsibilities* are the
  invariant; the *folder count* is the variant.
- **Repository-interface placement differs by school.** Data-layer placement is
  the Flutter-idiomatic default (official guide + pokedex); domain-layer placement
  is textbook Clean Architecture. Choose one per project and stay consistent.
- **Use cases are optional, not mandatory.** Only the official MVVM sample uses a
  dedicated use-case layer; adding pass-through use cases is over-engineering.
- **`setState`/local UI state is fine** within presentation; it is not a layering
  violation. The violations are infrastructure leaking up (DTOs/clients in
  widgets) or business rules leaking down (logic in widgets).
- Patterns are mined from real repos, not invented. When a codebase already
  follows a coherent variant, conform to it rather than imposing shape A.

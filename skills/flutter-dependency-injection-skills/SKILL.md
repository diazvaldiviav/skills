---
name: flutter-dependency-injection-skills
description: >
  Canonical reference for scalable, production-grade dependency injection in Flutter apps.
  Use this skill when designing, reviewing, refactoring, or scaling dependency wiring in a Flutter
  codebase — specifically when working with get_it, injectable, service locators, composition roots,
  startup/bootstrap orchestration, service registration, repository/use-case injection, feature-level
  dependency boundaries, service lifecycles (singleton / lazySingleton / factory / factoryParam), or
  Riverpod-as-service-locator. Trigger on requests like "set up DI for my Flutter app", "how should I
  register my repositories", "structure my get_it container", "wire features into the locator",
  "make my blocs/cubits testable", "handle dev/staging/prod environments in DI", or "my injection
  file is a mess". Do NOT use for non-Flutter/Dart DI, for basic "what is dependency injection"
  tutorials, or for unrelated Flutter UI/layout/state-logic questions that don't touch dependency
  wiring.
license: Complete terms in LICENSE.txt
---

# Scalable Dependency Injection Architecture for Flutter

This skill encodes recurring, production-grade dependency-injection conventions mined from real,
high-quality Flutter codebases — **AppFlowy** (large modular app, `get_it` + launch-task bootstrap),
**Pokedex clean-architecture apps** (`get_it` + `injectable` codegen, and manual modular `get_it`),
and **Spotube** (Riverpod-as-service-locator). Apply it to make dependency graphs predictable,
modular, testable, and able to grow with features and teams. It is a decision and review framework,
not a get_it setup tutorial.

## When to use this skill

- Designing or bootstrapping DI for a new Flutter app (choosing a container, a composition root, a registration layout).
- Refactoring a tangled `injection.dart` / service-locator file where registrations are scattered or duplicated.
- Deciding the right lifecycle for a dependency (singleton vs lazySingleton vs factory vs factoryParam).
- Wiring repositories, API clients, data sources, use cases, and blocs/cubits across clean-architecture layers.
- Establishing feature-level dependency boundaries so features own their own wiring.
- Making the dependency graph test-friendly (mock/fake overrides, environment-specific registration).
- Integrating DI with flutter_bloc, Cubit, or Riverpod state management.
- Reviewing a Flutter PR/codebase for DI smells and recommending concrete fixes.

## When NOT to use this skill

- General "what is dependency injection" explanations or beginner get_it tutorials.
- Non-Flutter / non-Dart dependency injection (Spring, .NET, Angular, etc.).
- Flutter questions unrelated to dependency wiring (animations, layout, navigation UI, pure widget state).
- Tiny throwaway/sample apps where a single `main()` wiring is genuinely sufficient and scalability is a non-goal.

## Core conceptual definition

Scalable Flutter DI rests on four invariants. Use them as the lens for every decision below:

1. **One composition root.** The object graph is assembled in exactly one place at startup, never deep inside widgets or business logic. Application code *resolves* dependencies; it does not *construct* them.
2. **Modular registration with feature ownership.** The root delegates to per-feature / per-layer registration units, so adding a feature means adding one registrar, not editing a global file.
3. **Intentional lifecycles.** Every registration's lifetime (eager singleton, lazy singleton, factory, parameterized factory) is a deliberate choice tied to ownership and memory, not a default.
4. **Inversion at the boundaries.** Consumers depend on abstractions (interface types), and the container is the only place that knows the concrete implementation — which is what makes environment-swapping and testing cheap.

## Instructions

Follow these steps when designing or reviewing Flutter DI. They are ordered from container choice down to scalability review.

### 1. Choose and expose a single container

Pick one mechanism and expose it as one global handle:

- **`get_it` (manual)** — best when you want full control and no codegen. Declare one global: `final getIt = GetIt.instance;` (AppFlowy) or `final sl = GetIt.instance;` (the Pokedex service-locator style).
- **`get_it` + `injectable` (codegen)** — best for large clean-architecture apps with many interface→impl bindings; annotations remove hand-written wiring. Entry point is a single `@InjectableInit` function: `Future<void> configureDependencies() async => init(GetIt.instance);`.
- **Riverpod-as-locator** — when the app is already Riverpod-first; top-level `Provider`/`NotifierProvider` globals act as the locator, resolved through `ref.watch`/`ref.read` instead of a container. Swapping is done with `ProviderScope` overrides rather than re-registration.

Do not mix two locators for the same concern. (Spotube ships `get_it` in `pubspec.yaml` but never wires it — a dormant dependency is a smell; remove it or use it.)

### 2. Establish the composition root

Centralize all graph creation in one bootstrap path invoked from `main()`. Two proven shapes:

- **Single init call** (Pokedex / injectable): `main()` calls `await configureDependencies();` (codegen) or `await DIContainer.initialize();` (manual) exactly once before `runApp`.
- **Ordered launch-task pipeline** (AppFlowy, for apps with heavy/async startup): a `FlowyRunner.run()` resets the container (`await getIt.reset();`), repopulates it (`initGetIt`), then runs an ordered `List<LaunchTask>` sequentially. This lets the entire graph be rebuilt on relaunch (e.g. switching local↔cloud backends) and gives each subsystem a disciplined init/dispose hook.

Rule: if startup needs ordered async steps (SDK init, plugin loading, localization, platform services), prefer an explicit task pipeline over piling logic into `main()`. Otherwise a single init call is enough.

### 3. Split registration into modular registrars

Never register everything in one flat function. Have the root call small registrars, each owning one feature or one layer:

- **By feature** (AppFlowy `DependencyResolver.resolve`): `_resolveUserDeps`, `_resolveHomeDeps`, `_resolveFolderDeps`, `_resolveCommonService` — each owns its blocs, services, and listeners.
- **By layer** (manual Pokedex `DIContainer`): `registerCache()`, `registerNetwork()`, `registerGateways()`, `registerUseCases()`, `registerPresentation()`, then `await sl.allReady();`.
- **By annotation** (injectable Pokedex): each class is self-registering via `@injectable` / `@singleton` / `@Injectable(as: ...)`; third-party objects go in an `@module`. Codegen aggregates them into `injection.config.dart`.

A new feature should add a new registrar (or annotated classes), not edit a god-file. Resolve ordering dependencies explicitly (register data sources before the repositories that need them, repositories before use cases, use cases before blocs).

### 4. Select lifecycles intentionally

Map each dependency to a lifetime based on ownership and cost. Conventions observed across all repos:

- **`registerFactory<T>`** — new instance per resolve. Default for **blocs/cubits**, stateless services, routers, pickers. (`getIt.registerFactory<SignInBloc>(() => SignInBloc(getIt<AuthService>()));`)
- **`registerLazySingleton<T>`** — one instance, built on first use. Default for **repositories, API clients, data sources, and heavy long-lived services**. (`sl.registerLazySingleton<IPokemonRepository>(() => PokemonRepositoryImpl(sl(), sl()));`)
- **`registerSingleton<T>`** — built eagerly at registration. Only for things that must exist immediately or hold app-global state (SDK handles, plugin sandboxes, app-lifetime blocs). Attach a `dispose:` callback for anything holding resources, since `getIt.reset()` will invoke it.
- **`registerFactoryParam<T, P1, P2>`** — factory needing a runtime argument (an entity/id passed at resolve time). Use for per-entity blocs: `getIt.registerFactoryParam<ViewBloc, ViewPB, void>((view, _) => ViewBloc(view: view));`, resolved as `getIt<ViewBloc>(param1: view)`.
- **injectable equivalents**: `@injectable` → factory, `@lazySingleton` → lazy singleton, `@singleton` → eager singleton.

Red flag: *everything* registered as a singleton. Blocs and per-entity objects as singletons leak state across screens and break tests.

### 5. Inject through abstractions at the boundaries

Register the interface type and hide the implementation so consumers never name a concrete class:

- **Manual**: `sl.registerLazySingleton<IPokemonRepository>(() => PokemonRepositoryImpl(sl<IPokemonRemoteDatasource>(), sl<IPokemonCacheDatasource>()));`
- **injectable**: `@Injectable(as: PokemonsUseCase) class PokemonsUseCaseImpl implements PokemonsUseCase { ... }` — codegen emits `gh.factory<PokemonsUseCase>(() => PokemonsUseCaseImpl(gh<Pokedex>()));`
- **Runtime-selected impl** (AppFlowy): pick the concrete class by environment inside the registrar, but always register it under the interface key, so consumers stay identical:
  ```dart
  switch (currentCloudType()) {
    case AuthenticatorType.local:
      getIt.registerFactory<AuthService>(() => BackendAuthService(AuthTypePB.Local));
    default:
      getIt.registerFactory<AuthService>(() => AppFlowyCloudAuthService());
  }
  ```

Consumers take the abstraction by constructor: `SignInBloc(this.authService)` with `final AuthService authService;`. This is what keeps presentation depending on domain, and domain isolated from infrastructure.

### 6. Wire clean-architecture layers bottom-up

Register in dependency order so each layer only sees the layer beneath it:

`Dio / http client → IApiClient → IService → IRemoteDatasource + ICacheDatasource → IRepository → UseCase → Bloc/Cubit`

Keep `data` (impls, DTOs, clients), `domain` (interfaces, use cases, entities), and `presentation` (blocs, pages) separate, and only let the container cross those lines. Infrastructure types must never appear in presentation constructors.

### 7. Integrate DI with state management deliberately

For **flutter_bloc**, apply the dominant rule observed in AppFlowy:

- **App-lifetime / shared blocs** → register in the locator (`registerSingleton`/`registerLazySingleton`) and hand to the tree by value: `BlocProvider.value(value: getIt<ActionNavigationBloc>())`.
- **Screen/entity-scoped blocs** → register as `factory`/`factoryParam` and resolve fresh: `BlocProvider(create: (_) => getIt<PokemonsBloc>()..add(Init()))`.
- **Purely view-local cubits** → create inline in `BlocProvider(create:)` without touching the locator.

For **Riverpod** (Spotube), there is no container: declare services/repositories as top-level providers and resolve collaborators via `ref`:
```dart
final databaseProvider = Provider((ref) => AppDatabase());
final youtubeEngineProvider = Provider((ref) {
  final mode = ref.watch(userPreferencesProvider.select((v) => v.youtubeClientEngine));
  return mode == YoutubeClientEngine.ytDlp ? YtDlpEngine() : YouTubeExplodeEngine();
});
```
Inject one provider into another with `ref.read`/`ref.watch` inside notifiers, never with constructor containers.

### 8. Make the graph testable by construction

Testability is a property of the wiring, not an afterthought:

- **get_it**: in tests call `getIt.reset()` then register fakes, or expose an override hook in the bootstrap (AppFlowy's `didInitGetItCallback` lets tests register/replace entries right after `initGetIt`). Because consumers depend on interfaces, swapping `IRepository` for a fake is a one-line registration.
- **injectable**: use `@dev`/`@test`/`@prod` environment annotations or a `@testInit` config so the generated container registers test doubles.
- **Riverpod**: override providers at the root — `ProviderScope(overrides: [databaseProvider.overrideWith((ref) => fakeDb)])` (Spotube overrides `databaseProvider` in `main()` this way).

If mocking a dependency requires editing production code, the wiring is wrong — push the dependency behind an interface and register it.

### 9. Make registration environment-aware

Drive implementation choice from a single environment/config source resolved at startup:

- Compute an environment/mode once (AppFlowy's `IntegrationMode` = develop/release/unitTest/integrationTest; or injectable's `Environment`), and branch registrations on it: `getIt.registerFactory<ApplicationDataStorage>(() => mode.isTest ? MockApplicationDataStorage() : ApplicationDataStorage());`.
- Register the config object itself as a dependency (AppFlowy registers `AppFlowyCloudSharedEnv`), so any service can resolve current backend/feature-flag state instead of reading globals.
- Conditionally register optional subsystems (`if (isAppFlowyCloudEnabled) getIt.registerSingleton(AppFlowyCloudDeepLink());`) and guard consumers with `getIt.isRegistered<T>()`.

### 10. Review for scalability smells

When auditing, flag these and prescribe the fix:

| Smell | Fix |
| --- | --- |
| One flat god-file registering everything | Split into per-feature/per-layer registrars (Step 3) |
| Dependencies `new`-ed inside widgets/blocs | Move construction to the composition root; resolve only (Step 2) |
| Everything `registerSingleton` | Re-classify: blocs→factory, repos→lazySingleton (Step 4) |
| Concrete types in constructors | Introduce interfaces; register `as` the interface (Step 5) |
| No clear bootstrap / scattered init | Single init call or ordered launch-task pipeline (Step 2) |
| Hard-to-mock tests, global mutable state | Interface-based registration + reset/override hooks (Step 8) |
| Env handled with scattered `if(kReleaseMode)` | One environment source driving registration (Step 9) |
| Feature A imports feature B's internals to wire deps | Each feature owns its registrar; share only via abstractions (Step 3) |

## Examples

**Example 1 — Recommending a registration layout (input → output)**

Input: "My Flutter app's `injection.dart` is 400 lines of `getIt.registerX` calls and every new feature makes it worse. How should I structure it?"

Output: Recommend a single composition root that delegates to per-feature registrars, each owning its layer wiring bottom-up, with lifecycle guidance:
```dart
// composition root
Future<void> configureDependencies() async {
  registerCore(getIt);          // env/config, http client, db  (lazySingletons)
  await _resolveAuthDeps(getIt); // auth feature
  _resolveProfileDeps(getIt);    // profile feature
  _resolveFeedDeps(getIt);       // feed feature
}

void _resolveAuthDeps(GetIt getIt) {
  getIt.registerLazySingleton<AuthApi>(() => AuthApiImpl(getIt()));
  getIt.registerLazySingleton<AuthRepository>(() => AuthRepositoryImpl(getIt<AuthApi>()));
  getIt.registerFactory<SignInUseCase>(() => SignInUseCase(getIt<AuthRepository>()));
  getIt.registerFactory<SignInBloc>(() => SignInBloc(getIt<SignInUseCase>()));
}
```
Plus the rationale: repos/clients = `lazySingleton`, use cases/blocs = `factory`, register the interface not the impl, and add `auth` by adding `_resolveAuthDeps` — never by editing other features.

**Example 2 — Choosing a lifecycle (input → output)**

Input: "Should my `PokemonRepository` and my `PokemonsBloc` be singletons?"

Output: Register `PokemonRepository` as a `lazySingleton` (one shared, stateless, cached data source, built on first use) but register `PokemonsBloc` as a `factory` (each screen needs a fresh bloc; a singleton bloc leaks state across navigation and breaks tests). If the bloc is bound to a specific entity, use `registerFactoryParam` and pass the entity at resolve time.

**Example 3 — Making it testable (input → output)**

Input: "My widget tests can't mock the network repository."

Output: Diagnose that the bloc constructs the concrete repository directly. Prescribe: declare an `abstract class WeatherRepository`, register `getIt.registerLazySingleton<WeatherRepository>(() => WeatherRepositoryImpl(...))`, inject the interface into the bloc, and in `setUp()` do `getIt.reset(); getIt.registerLazySingleton<WeatherRepository>(() => MockWeatherRepository());`. One-line swap, no production edits.

## Notes / Constraints

- This is a **design and review framework**, not a library tutorial. Do not output "what is DI" introductions or basic get_it setup walkthroughs.
- Patterns are extracted from real repos: AppFlowy (`lib/startup/startup.dart`, `deps_resolver.dart`, `tasks/app_widget.dart`), injectable Pokedex (`brunogabriel/pokedex-flutter`: `di/injection.dart`, `network/network_module.dart`, `feature/*/domain/*_use_case.dart`), manual Pokedex (`Ahmad-Hamwi/pokedex-flutter`: `di/*_module.dart`), and Spotube (`KRTirtho/spotube`: `lib/provider/*`, `main.dart`).
- Recommend **one** container per codebase. Riverpod and get_it can coexist in a migration, but not as competing locators for the same dependency.
- Prefer interface-keyed registration whenever a dependency is mocked in tests or swapped per environment; skip the interface only for trivially stable leaf types where abstraction adds no value.
- When startup is simple, do not over-engineer a launch-task pipeline — a single init call is the right default. Reach for the ordered pipeline only when async, ordered startup work demands it.
- Assumes Flutter/Dart with `get_it` (optionally `injectable`) or Riverpod. For other ecosystems, this skill does not apply.

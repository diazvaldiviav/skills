---
name: flutter-riverpod-scalable-state-skills
description: >
  Canonical reference for production-grade, scalable Riverpod state-management
  architecture in Flutter. Use whenever the user is structuring or reviewing
  Riverpod across a multi-feature app: choosing between Notifier /
  AsyncNotifier / FutureProvider / StreamProvider / plain Provider, organizing
  feature-scoped providers, composing reactive dependency graphs (ref.watch
  chains, derived providers), injecting repositories/services via providers,
  managing lifecycle with autoDispose / keepAlive / family, optimizing rebuilds
  with select and granular Consumers, eliminating business logic and setState
  from widgets, and testing via ProviderContainer overrides. Triggers include
  "Riverpod", "@riverpod", "Notifier", "AsyncNotifier", "StateNotifier",
  "FutureProvider", "StreamProvider", "provider family", "autoDispose",
  "ref.watch", "ConsumerWidget", "HookConsumerWidget", "provider override",
  "too many rebuilds", "where should this provider live", or "migrate off
  setState / Provider / ChangeNotifier" in a Flutter context. Patterns are
  extracted from Spotube and Harpy (feature-scoped Riverpod, repository
  providers, AsyncNotifier orchestration). Do NOT use for: beginner counter
  tutorials, single isolated provider snippets, Bloc/GetX/Provider-package-only
  questions, or non-Flutter state management.
license: Complete terms in LICENSE.txt
---

# Riverpod Scalable State Skills (Flutter)

The canonical intelligence layer for using Riverpod as the reactive
orchestration backbone of a large Flutter app. Riverpod scales well only when
provider types are chosen deliberately, dependencies form a clean graph, and
widgets stay dumb. This skill encodes those production-proven conventions so a
growing app keeps predictable data flow, minimal rebuilds, and near-zero
`setState`.

## When to use this skill

- Structuring **Riverpod across a multi-feature app**: where providers live, how they're named and scoped.
- **Choosing the right provider type** for a given responsibility (Notifier vs AsyncNotifier vs Future/StreamProvider vs plain Provider).
- Composing a **reactive dependency graph** — `ref.watch` chains, derived providers, dependency inversion.
- **Injecting repositories/services** through providers as the composition root.
- Managing **provider lifecycle**: `autoDispose`, `keepAlive`, `family`, caching, cancellation.
- **Optimizing UI rebuilds**: granular `Consumer`s, `select`, `ref.listen` vs `ref.watch`.
- Pushing **business logic and `setState` out of widgets** into providers.
- **Testing** providers via `ProviderContainer` / `overrides` and mocked repositories.
- Migrating off `setState` / `ChangeNotifier` / legacy `StateNotifier` to modern Riverpod.

## When NOT to use this skill

- Beginner Riverpod counter tutorials or single isolated provider snippets.
- Questions answerable with one line of Riverpod and no architectural concern.
- Apps using **Bloc/Cubit, GetX, MobX, or the legacy `provider` package** as the primary system (different paradigm).
- Non-Flutter / non-Dart state management.

## Instructions

Apply these conventions as decision templates. Each names the pattern to reach
for and the reasoning, so choices stay intentional rather than copy-pasted.

### 1. Organize providers feature-first, colocated with what they serve

1. Structure code **feature-first**: `features/<feature>/{data, domain, presentation}` (or `providers/, repositories/, models/, services/, presentation/`). Each feature owns its providers; there is no global "providers.dart" dumping ground.
2. **Colocate the provider with its consumer/owner**: a screen-specific controller lives next to that screen; a shared repository provider lives in the feature's `data` layer. Ownership should be obvious from location.
3. Prefer **`@riverpod` code generation** for app code — it removes boilerplate, gives strong typing, consistent naming, and makes `autoDispose`/`family` declarative. Reserve manual provider declarations for edge cases.
4. Name by responsibility (`projectsRepositoryProvider`, `projectListControllerProvider`), so the graph reads like a sentence.

### 2. Choose the provider type by responsibility

Pick deliberately — the type encodes intent and determines how the UI reads state:

1. **`Provider`** → dependency injection of stateless things: repositories, services, API clients, config. This is the composition root; UI never news these up directly.
2. **`Notifier` / `NotifierProvider`** → synchronous mutable state with logic (filters, selection, form state, view-model-style controllers).
3. **`AsyncNotifier` / `AsyncNotifierProvider`** → the default for state backed by async sources you also mutate (fetch + create/update/refresh). It has built-in `AsyncValue` loading/error and clean `ref.invalidateSelf`/`state = await ...` refresh. Prefer it over `FutureProvider + StateNotifier`.
4. **`FutureProvider`** → read-only one-shot async reads with no mutation (a derived fetch).
5. **`StreamProvider`** → reactive streams (websockets, DB watch, auth state) where the source pushes updates.
6. Treat **`StateProvider` and legacy `StateNotifier`/`ChangeNotifierProvider` as legacy** — reach for `Notifier`/`AsyncNotifier` instead. Avoid `StateProvider` for anything beyond trivial toggles.

### 3. Build a clean reactive dependency graph

1. Compose providers with **`ref.watch` to declare dependencies**; a controller watches its repository provider, a derived provider watches its sources. Recomputation then flows automatically and predictably.
2. Create **derived providers for computed state** (filtered/sorted views) instead of recomputing in widgets — this isolates recomputation and keeps widgets dumb.
3. Enforce **dependency inversion**: providers depend on repository *abstractions* exposed by other providers, never on concrete infrastructure or `BuildContext`.
4. Keep the graph **acyclic and shallow**; if two providers want to watch each other, extract the shared state into a third. Tangled or circular `watch` chains are the main Riverpod scaling failure.
5. Use **`ref.read` for one-off imperative calls** (event handlers), **`ref.watch` for reactive dependencies**, and **`ref.listen` for side effects** (navigation, snackbars) — mixing these up causes either stale reads or rebuild storms.

### 4. Orchestrate async centrally in AsyncNotifier

1. Put **loading/error/refresh logic inside the AsyncNotifier**, not the widget: `build()` does the initial fetch; mutation methods do `state = const AsyncLoading()` → `state = await AsyncValue.guard(...)`.
2. Expose async state as **`AsyncValue<T>`** so the UI renders `.when(data/loading/error)` uniformly (pairs naturally with the async-UX state skill).
3. Implement **refresh via `ref.invalidateSelf()` or re-running the fetch**, and rely on Riverpod's **automatic cancellation** of superseded `ref.watch`-triggered rebuilds for stale-request safety.
4. Centralize retry as a Notifier method so every screen retries the same way.

### 5. Inject repositories and services through providers

1. Expose each **repository/service as a `Provider`** — this is Riverpod's DI. Controllers `ref.watch` the repository provider; nothing constructs repositories inline.
2. This makes the **composition root the provider graph itself**, so swapping implementations (real/mock/fake) is a single override.
3. Keep infrastructure (HTTP, DB) behind repository abstractions so feature providers stay transport-agnostic.

### 6. Integrate with the UI for minimal rebuilds

1. Use **`ConsumerWidget` / `HookConsumerWidget`** rather than threading state through constructors; read providers via `ref`.
2. **Watch the narrowest slice**: use `ref.watch(provider.select((s) => s.field))` so a widget rebuilds only when the field it uses changes — this is the single biggest rebuild-performance lever.
3. **Scope `Consumer` tightly** around just the reactive subtree instead of wrapping a whole page, so unrelated widgets don't rebuild.
4. Use **`ref.listen`** for side effects (show error snackbar, navigate on success) — never trigger side effects from `build`.

### 7. Drive toward near-zero setState

1. Keep **all business logic and shared/async state in providers**; widgets become declarative projections of provider state. This is what makes the app testable and the data flow traceable.
2. Limit **`setState` to genuinely ephemeral, widget-local UI** with no business meaning — an `AnimationController`, a hover flag, an expand/collapse toggle. That's fine and not worth a provider.
3. Manage **form/transient input** with a `Notifier` (or hooks) when it has validation/business rules; reserve raw local state for throwaway interaction.
4. Red flag: if a widget holds mutable state that another widget or a repository needs, it belongs in a provider.

### 8. Manage lifecycle and performance intentionally

1. Default to **`autoDispose`** (the code-gen default): providers die when no one watches, freeing memory and ensuring fresh state on re-entry.
2. Opt into **`keepAlive`** only deliberately — for caches/session/auth that should survive navigation — and document why, ideally via `ref.keepAlive()` after a successful load so failures don't get cached.
3. Use **`family`** for parameterized providers (by id, filter, route param) instead of one mega-provider holding a map — this gives per-argument caching and disposal.
4. Keep providers **granular**: many small, focused providers isolate recomputation far better than a few god-providers.

### 9. Test through the provider graph

1. Test with a **`ProviderContainer`** (or `ProviderScope` in widget tests) and **`overrides`** to swap repository providers for mocks/fakes — this is why DI-via-providers matters.
2. Test **Notifier/AsyncNotifier logic in isolation** by reading state after invoking methods; assert on `AsyncValue` transitions.
3. Override at the **repository-provider boundary**, not deep internals, so tests stay behavior-focused and resilient.

### 10. Position Riverpod as the orchestration layer

1. Riverpod is where **feature-first architecture, repositories, navigation, and async UX meet**: routers read auth/session providers for guards; screens read controller providers; controllers read repository providers.
2. Keep each layer's dependency one-directional (presentation → domain/controller → data/repository) and expressed through the provider graph, so the whole app's reactive structure is inspectable in one mental model.

## Examples

**Example A — feature controller with async CRUD**

Input: "Set up Riverpod for a projects feature that loads, creates, and refreshes projects."

Expected output (plan):
- `projectsRepositoryProvider` (`Provider`, DI) wrapping the data source.
- `projectsControllerProvider` (`AsyncNotifier`): `build()` fetches via the repo; `addProject()`/`refresh()` mutate with `AsyncValue.guard` + `invalidateSelf`.
- Derived `filteredProjectsProvider` (`Provider`) watching controller + a `filterProvider` (`Notifier`).
- UI: `HookConsumerWidget` reads `controller` as `AsyncValue` and renders `.when`; watches `.select` on the filter; `ref.listen` shows error snackbars. `autoDispose` on; `family` if scoped by workspace id.

**Example B — rebuild optimization**

Input: "My whole list rebuilds every time one field changes."

Expected output: replace the broad `ref.watch(controllerProvider)` with `ref.watch(controllerProvider.select((s) => s.value?.length))` (or the specific field); push the per-row read into a small `Consumer` inside the row; move computed/filtered data into a derived provider.

**Inferred Riverpod fingerprint** (emit when summarizing an app's state layer):
```json
{
  "provider_style": "@riverpod code-gen, feature-scoped",
  "async_strategy": "AsyncNotifier + AsyncValue",
  "di_strategy": "repositories/services via Provider",
  "lifecycle": "autoDispose default, deliberate keepAlive",
  "parameterization": "family by id/filter",
  "rebuild_strategy": "select + granular Consumers",
  "setState_policy": "ephemeral UI only",
  "testing": "ProviderContainer + repository overrides"
}
```

## Notes / Constraints

- This is a **reference/decision skill**, not a code generator: it prescribes which Riverpod pattern fits a responsibility; adapt names to the host codebase and Riverpod version.
- Patterns reflect modern Riverpod (2.x/3.x): **`Notifier`/`AsyncNotifier` are current; `StateNotifier`, `StateProvider`, `ChangeNotifierProvider` are legacy.** If the target repo is on an older API, honor its conventions but note the migration direction.
- Patterns are extracted from **Spotube** and **Harpy** (feature-scoped Riverpod, repository providers, AsyncNotifier-style async orchestration) plus official Riverpod guidance.
- **Scalability principles** that override stylistic preference: feature-scoped colocated providers; provider type chosen by responsibility; acyclic shallow dependency graph; async logic centralized in notifiers; DI through providers; rebuild minimization via `select`; `setState` only for ephemeral UI; `autoDispose` by default; testability through overrides.
- The throughline is **disciplined reactivity**: dumb widgets, deliberate provider types, a clean graph — that's what lets Riverpod scale instead of sprawl.
- If the request is a one-line provider question or a beginner tutorial, it's out of scope — this skill is for app-wide reactive architecture.

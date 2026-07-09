---
name: flutter-bloc-cubit-state
description: >
  Defines the production-grade Bloc/Cubit state-management layer for scalable
  Flutter apps: how to choose Cubit vs Bloc, model immutable typed state
  (freezed unions / Equatable / copyWith), drive event/method flows, orchestrate
  async + side-effects through repositories, wire dependency injection (get_it +
  BlocProvider), integrate with widgets (BlocBuilder/Listener/Consumer), persist
  state (HydratedBloc), and test with bloc_test + mock repositories. USE when
  adding or reviewing the state-logic of a Flutter feature, deciding Cubit vs
  Bloc, shaping a state/event class, handling loading/success/error, debouncing
  async work, providing a bloc to a widget subtree, or writing bloc/cubit tests.
  Triggers: "bloc", "cubit", "flutter_bloc", "BlocProvider", "BlocBuilder",
  "emit", "state class", "event", "copyWith", "freezed state", "RequestState",
  "HydratedBloc", "blocTest", "where should business logic live".
  Do NOT use to choose the app FOLDER skeleton (defer to feature-first-architecture),
  to pick Riverpod over Bloc (separate skill), to design pure UI visuals/themes,
  to define the repository/data layer internals (defer to repository skill), or
  for non-Flutter projects. This skill defines the ENGINE that lives in a
  feature's state slot, not the slot itself.
license: Complete terms in LICENSE.txt
---

# Bloc / Cubit State Management (Flutter Reactive Engine)

This is the **reactive state-management layer**. It plugs into the `logic/`
(or `application/`, `bloc/`, `cubit/`) slot reserved by the
`feature-first-architecture` skill and defines *what goes inside it*: how state
is modeled, mutated, orchestrated, injected, observed, persisted, and tested.

It is **not** a Bloc tutorial and never produces counter demos. Every pattern
below was mined from production repositories that use flutter_bloc at scale:
AppFlowy (`AppFlowy-IO/AppFlowy`), Butterfly (`LinwoodCloud/Butterfly`),
GitJournal (`GitJournal/GitJournal`), AuthPass (`authpass/authpass`),
spacex-go (`jesusrp98/spacex-go`), and BloomeeTunes (`HemantKArya/BloomeeTunes`).
Where conventions diverge, the invariant is stated and the variants are noted.

## When to use this skill

- Implementing the state-logic of a Flutter feature with flutter_bloc.
- Deciding whether a piece of state should be a **Cubit** or a **Bloc**.
- Designing an immutable state class, an event union, or the loading/success/error lifecycle.
- Orchestrating async work (repository calls, streams, listeners) and side-effects inside a state object.
- Providing a bloc/cubit to a widget subtree and wiring its dependencies (get_it / constructor injection).
- Connecting widgets to state (`BlocBuilder`/`BlocListener`/`BlocConsumer`) and minimizing rebuilds.
- Persisting state across restarts (`HydratedCubit`/`HydratedBloc`).
- Writing or reviewing bloc/cubit tests with `bloc_test` and mock repositories.

## When NOT to use this skill

- Choosing the application **folder skeleton** (`lib/features/...`, `core`, `shared`) — defer to `feature-first-architecture`. This skill fills the state slot it reserves.
- Choosing a **different** state library (Riverpod, MobX, signals) — that is a separate decision/skill. This skill assumes Bloc/Cubit has been chosen.
- Implementing the **data layer** (HTTP clients, DB schemas, repository internals) — this skill *consumes* an injected repository interface, it does not define one.
- Pure **UI/visual** work (layout, theming, animation) with no state-logic change.
- Non-Flutter / non-Dart projects.

## Instructions

Apply these steps when creating or reviewing a feature's state logic.

### 1. Choose Cubit or Bloc deliberately

Use the recurring split observed in Butterfly and spacex-go: **Cubit for simple
or ephemeral state, Bloc for complex event-driven domain logic.**

- **Cubit** — when mutations are a small set of direct method calls and there is
  no need to model "what happened". Expose plain methods that `emit(...)`.
  *Real examples:* spacex-go `ThemeCubit`, `ImageQualityCubit`, `BrowserCubit`;
  Butterfly `CurrentIndexCubit`, `TransformCubit`, `SettingsCubit`.
- **Bloc** — when behavior is event-driven, comes from multiple sources
  (UI + listeners + streams), needs an audit trail, replay/undo, or concurrency
  control. *Real examples:* AppFlowy `DocumentBloc`, `ViewBloc`;
  Butterfly `DocumentBloc` (with `replay_bloc` for undo/redo and
  `bloc_concurrency` for event ordering).

Default to a Cubit; promote to a Bloc only when the event vocabulary earns it.
Keep one Cubit/Bloc per feature concern — do not build god-blocs.

### 2. Model state as one immutable, typed class with `copyWith`

State is always immutable and value-comparable. Pick **one** codegen/equality
strategy per project and stay consistent:

- **freezed unions** (AppFlowy, Butterfly) — `@freezed`, `part 'x.freezed.dart';`,
  a single state factory plus a named `factory State.initial()` seed.
- **Equatable** (Butterfly state, common across the set) — extend `Equatable`,
  hand-write `copyWith`, list `props`.

Represent the request lifecycle in one of two recurring shapes:

- **Sealed/union state** — `RequestState.loading | loaded(data) | error(msg)`
  (spacex-go via `flutter_request_bloc`). Best when the screen is "one resource,
  one of four phases".
- **Single flag-bearing state** — one class carrying `isLoading`, a nullable
  `error`, and nullable payload(s), updated via `copyWith` (AppFlowy
  `DocumentState`/`ViewState` carry `isLoading`, `error`, `editorState`, plus a
  `successOrFailure` result). Best when several sub-fields evolve independently.

Always provide a deterministic initial state (`State.initial()` / `State.init(arg)`).
Never expose mutable fields; the only way to change state is `emit`.

### 3. Keep the mutation surface tiny: events/methods → handler → emit

- **Cubit:** one public method per intent; each does the work then `emit`s a new
  state. Centralize the loading/loaded/error cycle in a **generic base** when it
  repeats — spacex-go's `RequestCubit<Repository, T>` defines `loadData()` once so
  every feature cubit only overrides the fetch.
- **Bloc:** define a **freezed event union** with one named factory per intent,
  and register a **single** `on<Event>` handler that dispatches with
  `event.when(...)` / `event.map(...)`. AppFlowy's `ViewBloc` and `DocumentBloc`
  both follow exactly this `on<Event>((e, emit) => event.map(...))` shape.

Business logic lives here and nowhere else — never inside widgets.

### 4. Orchestrate async through an injected repository and fold the result

Inside a handler/method: call the injected repository/service, then convert its
outcome into state. Two recurring error conventions:

- **Result/Either fold** (AppFlowy `FlowyResult` / `result.fold(success, failure)`)
  — map success and failure branches into `copyWith`, then `emit`. Errors become
  typed state, never thrown into the UI.
- **try/catch → error state** (spacex-go) — `emit(loading)` then
  `try { emit(loaded(await repo.fetchData())) } catch (e) { emit(error(...)) }`.

For high-frequency or cancellable work, apply the observed controls:
- **Debounce / throttle** expensive reactions (AppFlowy `Debounce`/`Throttler`
  on selection + doc sync).
- **`bloc_concurrency`** transformers (`droppable`, `restartable`, `sequential`)
  to control overlapping events (Butterfly).
- Run CPU-heavy work off the UI isolate (Butterfly imports assets via `Isolate`).

### 5. Turn external streams/listeners into events (don't emit from callbacks)

When state must react to outside sources (sockets, file listeners, repository
streams), subscribe in the constructor and **feed an event back in** rather than
emitting from the callback. AppFlowy's `DocumentBloc`/`ViewBloc` start listeners
that call `add(DocumentEvent.syncStateChanged(...))` /
`add(ViewEvent.viewDidUpdate(...))`. Always guard with `if (!isClosed)` before
`add`/`emit` from an async callback.

### 6. Manage lifecycle in `close()`

Override `close()` to release everything the object acquired, then call
`super.close()`: cancel `StreamSubscription`s, stop listeners, dispose
debouncers/timers, and unregister from any registries. AppFlowy `DocumentBloc`
cancels subscriptions, disposes the debounce/throttle, clears editor state, and
removes itself from a static instance map; `ViewBloc` stops its listeners and
unregisters its expander. For shareable instances, a static
`Map<id, Bloc>` registry (AppFlowy `_documentBlocMap` + `findOpen(id)`) lets a
single bloc be found and reused instead of duplicated.

### 7. Inject dependencies; never construct globals inside a bloc

- Pass repositories/services through the **constructor** (spacex-go injects
  `LaunchesRepository` into `LaunchesCubit`; Butterfly injects the file system).
- Resolve app-wide singletons/registries through **get_it** (`getIt<T>()` in
  AppFlowy: `AuthService`, `CachedRecentService`, `KeyValueStorage`,
  `ViewExpanderRegistry`). Register them once at startup (see
  `feature-first-architecture` §5), not inside features.
- A bloc receives its dependencies; it does not new-up global infrastructure.

### 8. Provide blocs at the right scope and connect widgets correctly

- **`MultiBlocProvider` at the root** for genuinely app-global cubits
  (spacex-go provides Theme/ImageQuality/Browser/Notifications + feature cubits in
  `main.dart`). Use `BlocProvider.value` to expose an already-built instance.
- **Feature-scoped `BlocProvider`** above only the subtree that needs it, so the
  bloc is created and disposed with the feature.
- Connect widgets by intent:
  - `BlocBuilder` — rebuild UI from state.
  - `BlocListener` — fire-and-forget side effects (navigation, snackbars, dialogs).
  - `BlocConsumer` — when you need both (spacex-go's root `BlocConsumer<ThemeCubit>`).
- **Minimize rebuilds** with `buildWhen`, `BlocSelector`/`context.select`, and by
  splitting widgets so only the smallest subtree rebuilds.
- Purely local, transient widget state (selection mode, canvas gestures) may stay
  in `setState` *on top of* a real bloc layer — this is healthy (GitJournal
  selection state; Butterfly canvas). Logic-in-widget is the smell, not all `setState`.

### 9. Persist state that must survive restarts with Hydrated*

For settings/theme/session-like state, extend `HydratedCubit`/`HydratedBloc` and
implement `fromJson`/`toJson` (spacex-go `ThemeCubit extends HydratedCubit`).
Initialize `HydratedBloc.storage` in `main()` before `runApp`. Optionally install
a `Bloc.observer` for centralized logging (spacex-go `CherryBlocObserver`).

### 10. Test with `bloc_test` and mocked repositories

Recurring test convention across the set:

- Mock the repository (`class MockXRepository extends Mock implements XRepository`)
  with mockito or mocktail.
- `setUp` builds the cubit/bloc with the mock; `tearDown` calls `close()`.
- Use `blocTest<Bloc, State>(build:, act:, expect:, verify:)` and assert the
  **exact emitted state sequence**.
- Cover **both** the success branch and the error branch
  (spacex-go's `launches_test.dart` expects `[loading, loaded]` and
  `[loading, error]`).

## Examples

**Input:** "Add the state logic for a `launches` feature that loads a list from a repository and shows loading / loaded / error."

**Expected output (union-state Cubit with a reusable base, spacex-go style):**

```dart
// features/launches/logic/launches_cubit.dart
class LaunchesCubit extends RequestCubit<LaunchesRepository, List<Launch>> {
  LaunchesCubit(LaunchesRepository repository) : super(repository);

  @override
  Future<void> loadData() async {
    emit(RequestState.loading(state.value));
    try {
      emit(RequestState.loaded(await repository.fetchData()));
    } catch (e) {
      emit(RequestState.error(e.toString()));
    }
  }
}
```
```dart
// provide it (feature-scoped) and render it
BlocProvider(
  create: (_) => LaunchesCubit(context.read<LaunchesRepository>())..loadData(),
  child: BlocBuilder<LaunchesCubit, RequestState>(
    builder: (context, state) => switch (state.status) {
      RequestStatus.loading => const LaunchesLoading(),
      RequestStatus.error   => LaunchesError(message: state.value),
      RequestStatus.loaded  => LaunchesList(items: state.value),
      _ => const SizedBox.shrink(),
    },
  ),
);
```
```dart
// test/features/launches/launches_cubit_test.dart
class MockLaunchesRepository extends Mock implements LaunchesRepository {}

void main() {
  late LaunchesCubit cubit;
  late MockLaunchesRepository repo;
  setUp(() { repo = MockLaunchesRepository(); cubit = LaunchesCubit(repo); });
  tearDown(() => cubit.close());

  blocTest<LaunchesCubit, RequestState>(
    'emits [loading, loaded] on success',
    build: () { when(repo.fetchData()).thenAnswer((_) async => [Launch(id: '1')]); return cubit; },
    act: (c) => c.loadData(),
    expect: () => [const RequestState.loading(), RequestState.loaded([Launch(id: '1')])],
  );
}
```

**Input:** "This feature reacts to a file-change listener and a UI rename action, and can fail. Cubit or Bloc, and how do I shape it?"

**Expected output (event-driven Bloc with freezed unions, AppFlowy style):**

```dart
@freezed
class ViewEvent with _$ViewEvent {
  const factory ViewEvent.initial() = Initial;
  const factory ViewEvent.rename(String newName) = Rename;
  const factory ViewEvent.viewDidUpdate(FlowyResult<ViewPB, FlowyError> r) = ViewDidUpdate; // from listener
}

@freezed
class ViewState with _$ViewState {
  const factory ViewState({
    required ViewPB view,
    required FlowyResult<void, FlowyError> successOrFailure,
    @Default(true) bool isLoading,
  }) = _ViewState;
  factory ViewState.init(ViewPB v) => ViewState(view: v, successOrFailure: FlowyResult.success(null));
}

class ViewBloc extends Bloc<ViewEvent, ViewState> {
  ViewBloc({required this.view}) : listener = ViewListener(viewId: view.id), super(ViewState.init(view)) {
    on<ViewEvent>((event, emit) => event.map(
      initial: (_) async => listener.start(
        onViewUpdated: (r) => add(ViewEvent.viewDidUpdate(FlowyResult.success(r))), // stream -> event
      ),
      rename: (e) async => emit((await svc.updateView(view.id, e.newName))
          .fold((_) => state.copyWith(successOrFailure: FlowyResult.success(null)),
                (err) => state.copyWith(successOrFailure: FlowyResult.failure(err)))),
      viewDidUpdate: (e) async => e.result.fold((v) => emit(state.copyWith(view: v)), (_) {}),
    ));
  }
  final ViewPB view;
  final ViewListener listener;
  @override
  Future<void> close() async { await listener.stop(); return super.close(); } // §6 lifecycle
}
```
Decision: **Bloc**, because state changes arrive from two sources (UI + listener) and can fail — the listener pushes an *event* (`add`), errors are folded into typed state, and `close()` stops the subscription.

**Input:** "Where should I put the API call — in the widget's `onPressed`?"
**Expected output:** No. The widget dispatches intent only (`context.read<XBloc>().add(XEvent.submit())` or `context.read<XCubit>().submit()`); the repository call, error handling, and `emit` live inside the bloc/cubit (Instructions §3–4). The repository itself is injected (§7), not constructed in the widget.

## Notes / Constraints

- **This is the engine, not the skeleton.** Folder placement, barrels, and the
  `core`/`shared` split come from `feature-first-architecture`; the abstract
  repository it calls comes from a repository/data skill. This skill assumes both
  exist and only defines the Bloc/Cubit contents.
- **Pick one equality/codegen strategy per project.** freezed unions and
  Equatable both appear in the reference set; mixing them inside one project hurts
  consistency. freezed adds codegen (`build_runner`) cost but removes boilerplate
  for unions + `copyWith`.
- **Cubit vs Bloc is a spectrum, not dogma.** The observed rule is "Cubit for
  ephemeral/simple, Bloc for event-driven/auditable/undoable/concurrent." Don't
  add event classes for a two-method cubit; don't hide multi-source async behind
  opaque cubit methods.
- **`setState` is not the enemy.** High `setState` density *with* a real bloc
  layer (Butterfly canvas, GitJournal selection) is legitimate local UI state;
  `setState` *as* the state layer (logic in widgets) is the anti-pattern this
  skill exists to prevent.
- **Always guard async emits** with `if (!isClosed)` and always release resources
  in `close()` — the most common production bug in this layer is emitting/holding
  after disposal.
- Patterns are mined from real repos, not invented. When a codebase already
  follows a coherent variant (e.g. AuthPass's custom Bloc layer, GitJournal's
  Bloc+Provider mix), conform to it rather than imposing the canonical shape.

---
name: flutter-repository-pattern-skills
description: >
  Canonical reference for designing the data-access / repository layer in scalable Flutter
  applications. Use this skill when building, reviewing, or refactoring how a Flutter app
  separates business logic from data sources — specifically when defining repository interfaces
  and implementations, abstracting remote APIs / local databases / secure storage / cloud
  providers behind a single source, composing remote + local for offline-first or caching,
  mapping DTOs to domain models, wiring repositories into Bloc/Cubit/Riverpod/Provider, or
  registering them through a composition root or get_it. Trigger on phrases like "repository
  pattern", "data layer", "offline-first", "sync layer", "data source abstraction", "cache +
  API", "clean architecture data layer", "where should this API call live", or any review of a
  Flutter file that calls an HTTP client or database directly from a widget/state object. Do NOT
  use for non-Flutter/Dart stacks, for pure UI/widget work, for one-off scripts, or for general
  "how does the repository pattern work" tutorials — this skill encodes production conventions
  and decisions, not a beginner explainer.
license: Complete terms in LICENSE.txt
---

# Flutter Repository-Pattern Architecture

This skill is mined from three production Flutter apps that solve the data-access problem in
three distinct ways, so the conventions below are recurring patterns, not one app's style:

- **spacex-go** (jesusrp98) — read-only public API, `Service → Repository → Cubit` layering, state-persistence cache via `hydrated_bloc`.
- **GitJournal** — offline-first, git-backed notes; local-first writes with background sync, a central `GitJournalRepo` + `RepositoryManager`.
- **AuthPass** — KeePass manager syncing to many cloud backends; the strongest *source abstraction* (`FileSource` + `CloudStorageProvider`) with template-method caching and 3-way merge.

Use it to make decisions about where data logic lives and how sources are hidden — not to copy any single app wholesale. When two of the three agree on a convention, treat it as the default; where they diverge, the skill explains the tradeoff.

## When to use this skill

- Designing or reviewing a Flutter **data layer**: repository interfaces, implementations, remote/local data sources, caches.
- Deciding **where an API or database call belongs** (the answer is almost never "in the widget or directly in a Cubit/Notifier").
- Building **offline-first** behavior: local-first reads/writes, background sync, cache-then-origin, conflict handling.
- Abstracting **multiple interchangeable sources** behind one type (e.g. local file + Dropbox + WebDAV; remote API + SQLite cache).
- Defining **DTO ↔ domain mapping** boundaries and deciding whether models should be split.
- Wiring repositories into **Bloc / Cubit / Riverpod / Provider** and into a **composition root or get_it**.
- Auditing a codebase for **data-access anti-patterns** (infrastructure leaking into UI, god-object repositories, fused repository/state layers).

## When NOT to use this skill

- Non-Flutter/Dart stacks, or backend/server repository layers.
- Pure presentation work: widget layout, animations, theming, navigation.
- A one-file script or throwaway prototype where an abstraction boundary adds no value.
- A request for a generic "explain the repository pattern" tutorial or toy CRUD demo — this skill encodes production conventions, not pedagogy.
- DAO/ORM internals or simple "wrap one HTTP endpoint" helpers with no source orchestration.

## Instructions

Work top-down: settle the abstraction boundary first, then the source composition, then mapping, then wiring. Each step states the decision to make, the recurring convention, and what to avoid.

### 1. Place the repository and own the interface from the domain side

Put the **interface (abstract class) on the domain/business side** and the **implementation on the data side**, so business logic depends on an abstraction it owns and infrastructure depends inward. Two layouts recur and both are acceptable — choose by app size:

- **Layer-first** (small/medium apps, spacex-go): parallel `services/`, `repositories/`, `models/`, plus the state layer, one class per domain kept in lockstep, each folder with a barrel `index.dart`.
- **Feature-first** (large apps): `features/<feature>/domain/repositories/` for interfaces and `features/<feature>/data/repositories/` for implementations.

The non-negotiable is the **dependency direction**: `Presentation → (UseCase) → Repository interface → Repository impl → Data source`. A repository must never import a widget, a `BuildContext`, or a state-management base class. If you find an abstract class extending `Cubit`/`ChangeNotifier`, the repository and state layers have fused — separate them (see anti-patterns).

### 2. Abstract every data source behind a narrow, replaceable interface

The repository's job is to **hide source complexity** so callers can't tell local from remote. Define one abstract type per *kind* of source and make implementations swappable. AuthPass is the reference: a single `FileSource` abstracts a local file, a URL, web storage, and any cloud backend; a separate `CloudStorageProvider` abstracts Dropbox/Drive/OneDrive/WebDAV.

Apply the **template-method pattern** so caching and cross-cutting logic live in the base, and subclasses implement only the raw I/O:

```dart
abstract class FileSource {
  bool get supportsWrite;

  @protected Stream<FileContent> load();                 // subclass: raw read
  @protected Future<Metadata?> write(Uint8List bytes, Metadata? previous);  // subclass: raw write

  // public API the repository calls — adds caching uniformly:
  Stream<FileContent> content({bool updateCache = true}) async* {
    if (_cached != null) yield _cached!;                 // cache first
    await for (final fresh in load()) { yield fresh; _cached = fresh.asCache(); }
  }
}
```

Keep source-specific terminology *inside* the implementation. Centralize endpoints/queries as constants (spacex-go keeps all URLs in `Url` and request bodies in `ApiQuery`) so the remote source stays declarative.

### 3. Compose remote + local inside the repository, never in the UI

Source **selection and orchestration must be centralized in the repository**, not scattered across screens. Three composition strategies recur — pick by data freshness needs:

- **Cache-then-origin stream** (AuthPass): `content()` yields the cached copy immediately, then the fresh remote copy, so the UI paints offline data instantly and upgrades when the network returns. Model reads as a `Stream`, not a one-shot `Future`, when this matters.
- **Local-first write, background sync** (GitJournal): the canonical mutation pipeline is **write to local store → update in-memory model + notify → commit locally → `unawaited(sync())` to the remote**. The UI never awaits the network.

  ```dart
  Future<Note> addNote(Note note) async {
    note = await NoteStorage.save(note);   // 1. local
    note.parent.add(note);                 // 2. memory + notify
    await _gitOpLock.synchronized(() => _gitRepo.addNote(note));  // 3. local commit
    unawaited(_syncNotes());               // 4. background remote
    return note;
  }
  ```

- **Hydrated persistence** (spacex-go): restore last-known-good state from disk on startup, fall back to network only if nothing valid was restored; "refresh" re-fetches and overwrites.

Serialize concurrent access to shared mutable sources behind locks (GitJournal uses a `_gitOpLock` for mutations and a separate `_networkLock` for fetch/push). Expensive source work (large tree walks, decryption) should be offloaded to an isolate via `compute(...)`.

### 4. Keep infrastructure models out of the domain

Decide the mapping boundary deliberately. The recurring **good** convention: DTOs/serialization models are isolated, the repository performs the transformation, and the domain never sees raw JSON. Use immutable models with value equality (`Equatable`, `built_value`, or `freezed`) and `copyWith` for mutation. GitJournal's `Note`/`File` are immutable value objects keyed by a stable identity (the git `oid`); AuthPass uses `built_value`/`freezed` plus a single `OpenedFile` DTO that serializes *any* `FileSource` down to `(sourceType, sourcePath, …)` and reconstructs it.

Where a source needs an opaque round-trip token (an ETag, a revision id), pass it as **typed-but-source-agnostic metadata** threaded back into the next write — this is how AuthPass keeps optimistic concurrency backend-neutral.

Explicitly avoid spacex-go's shortcut of **fusing DTO and domain into one class that imports `flutter/material.dart` and takes `BuildContext`** for formatting. It works for a tiny read-only app but couples the data layer to the UI framework and doesn't scale.

### 5. Design intention-revealing repository APIs

Repository methods should read as **business operations**, not raw endpoints: `addNote`, `updateNote`, `removeNote`, `syncNotes` (GitJournal); `openFile`, `saveFile` (AuthPass). Hide HTTP verbs, table names, and provider quirks behind these names. A repository method named `postLaunchesV5()` or that returns a raw `Response`/`DocumentSnapshot` is leaking infrastructure upward — wrap it.

Model load/error/loading as a single immutable, equatable state value rather than scattered booleans. spacex-go's `RequestState<T>` (`status` enum + `value` + `errorMessage`, with `.loading(previousValue)` preserving stale data during refresh) is a clean, copyable template.

### 6. Let the state layer consume repositories — keep them decoupled from it

State management (Cubit, Bloc, Riverpod, ChangeNotifier) **depends on the repository through its abstraction**; the repository knows nothing about state management. All three apps honor this even with very different stacks: spacex-go (flutter_bloc Cubits), GitJournal (Provider + `ChangeNotifier` with *granular* `notifyNoteAdded/Modified` events so list rows update individually), AuthPass (rxdart `BehaviorSubject`/`ValueStream`). Inject the repository into the state object's constructor; never instantiate sources inside a Cubit/Notifier, and never let a repository call `notifyListeners` on behalf of a widget.

### 7. Wire dependencies from a single composition root

The recurring real-world convention across all three apps is **manual constructor injection from one composition root** — not a service locator. spacex-go wires `Dio → Service → Repository → Cubit` in `main.dart` and exposes them via `MultiBlocProvider`; GitJournal builds a `RepositoryManager` in `app.dart`; AuthPass hand-wires a `Deps` object in `bloc/deps.dart`. Share one client instance (a single `Dio`) across sources.

If the project already uses **get_it/injectable**, register repositories **by their interface** so the implementation is replaceable, and keep all registration in one module. The test of good DI is: can you swap the implementation for a fake without touching any consumer? If repositories are `new`-ed up inline across the app, fix that first.

### 8. Make offline-first behavior predictable and repository-owned

Centralize the sync/consistency policy in the repository as an explicit, observable state machine. GitJournal models a `SyncAttempt` with `Pulling → Merging → Pushing → Done/Error` and notifies at each step. Decide conflict strategy explicitly:

- **Delegate to the medium** when each entity is an independent file (GitJournal lets git merge; conflicts are rare because writes auto-commit).
- **3-way domain merge with retry** for shared documents (AuthPass catches `StorageConflictException`, re-reads the remote, `KdbxFile.merge`s, and retries the write with the fresh metadata token).
- **Last-write-wins/overwrite** only for disposable cached reads.

Fold in external/untracked changes before syncing, and consider deferring destructive ops briefly to allow undo (GitJournal delays propagating deletes so the user can reverse them).

### 9. Exploit the abstraction in tests

The payoff of the boundary is testability. Two complementary styles recur:

- **Mock the layer below** (spacex-go): repository tests mock the *service* and assert JSON→model transformation; state tests mock the *repository* and assert the emitted state sequence with `bloc_test`. Value equality on models/state is what makes these assertions clean.
- **Integration against the real stack** (GitJournal): clone a fixture repo, run the real `GitJournalRepo`, and assert both in-memory results and on-disk state — only `SharedPreferences` is mocked.

Design for this up front: expose `@visibleForTesting` cache accessors, inject the filesystem (`package:file`) and the clock (`package:clock`) instead of using `DateTime.now()`, and provide `.fake(...)` constructors for value objects.

### 10. Validate against the scalability and anti-pattern checklist

Before finishing, confirm the design optimizes for source replacement, feature growth, and long-term maintainability — and screen for the recurring smells below.

## Examples

**Example 1 — Placing a misplaced API call**

Input: "My `LaunchListCubit` calls `dio.get('/launches')` directly and parses JSON inside the Cubit. Is that fine?"

Output: No — that fuses the source, the mapping, and the state layer. Introduce a thin `LaunchesService` that owns the `Dio` call and the URL constant, a `LaunchesRepository` that calls the service and maps `Response → List<Launch>` (sorting/grouping here), and have the Cubit depend only on the repository, emitting a single `RequestState<List<Launch>>`. Wire `Dio → Service → Repository → Cubit` in your composition root and inject the repository into the Cubit. Now the Cubit is testable by mocking the repository, and the endpoint can change without touching UI state.

**Example 2 — Adding a new cloud backend**

Input: "We support Dropbox and want to add WebDAV for syncing the vault. Where does the code go?"

Output: Implement the existing `CloudStorageProvider` abstraction (`list/loadEntity/saveEntity/createEntity/auth`) as a `WebDavProvider`, using ETag + `If-Match` as the metadata conflict token. Register it in the provider registry behind a feature flag. Because the rest of the app talks only to `FileSource`/`CloudStorageProvider`, nothing in the bloc, UI, or sync path changes — `toFileSource()` bridges the new provider into the same `FileSourceCloudStorage`, and the existing cache-then-origin read and merge-on-conflict write apply unchanged. That "add a class, touch no consumers" property is the signal the abstraction is correct.

**Example 3 — Choosing an offline-first write strategy**

Input: "Edits should feel instant but eventually reach the server. How should the repository handle a save?"

Output: Use local-first with background sync: write to the local store, update the in-memory model and notify the UI, persist locally (commit/insert), then fire `unawaited(sync())` so the UI never blocks on the network. Serialize mutations and network ops behind separate locks, expose sync as an observable `SyncAttempt` state machine, and pick a conflict policy (delegate-to-git per-file, or 3-way domain merge with retry for shared documents). Consider deferring destructive ops briefly to support undo before they propagate.

## Notes / Constraints

**Normalized architecture summary.** Presentation depends on a state object (Cubit/Bloc/Notifier), which depends on a repository **interface owned by the domain**; the data-side implementation composes one or more **abstracted sources** (remote client, local DB/file, secure storage, cloud provider), performs DTO↔domain mapping, and owns the caching/sync policy. Dependencies point inward; infrastructure types never reach the UI.

**Convention quick-reference.**
- *Ownership:* interface = domain, implementation = data; layer-first for small apps, feature-first for large ones.
- *Source abstraction:* one abstract type per source kind; template-method base for caching; source jargon stays inside the impl.
- *Composition:* cache-then-origin stream, or local-first + background sync, or hydrated restore — chosen by freshness needs; orchestration centralized, guarded by locks, heavy work in isolates.
- *Mapping:* immutable value-equality models, repository does the transform, DTOs isolated, opaque sync tokens passed as metadata.
- *API design:* business-operation method names, single immutable load/error state, no raw `Response`/snapshots upward.
- *State integration:* state layer consumes the repository; repository ignorant of state framework.
- *DI:* single composition root with manual constructor injection (or get_it registered by interface); one shared client; swappable impls.
- *Offline-first:* explicit, observable, repository-owned sync state machine; deliberate conflict strategy.
- *Testing:* mock-the-layer-below and/or integration-against-real-stack; inject filesystem/clock; `@visibleForTesting` hooks.

**Common anti-patterns (all observed in real code — avoid or flag in review).**
- *Fused repository/state layer:* an abstract "repository" that `extends Cubit`/`ChangeNotifier` (spacex-go's `RequestRepository`), forcing duplicated `loadData()` boilerplate in every consumer.
- *DTO = domain = UI:* a single model that parses JSON *and* imports `flutter/material.dart` / takes `BuildContext` (spacex-go models), coupling data to the framework.
- *God-object repository:* one class doing notes + folders + branches + remotes + export (GitJournal's `GitJournalRepo`, ~40 methods) or open/save/merge/unlock/attachments (AuthPass's `KdbxBloc`, ~900 lines). Split by responsibility.
- *Stringly-typed metadata:* opaque `Map<String, dynamic>` conflict tokens with no shared schema, re-parsed per provider (AuthPass). Prefer typed metadata.
- *Shared mutable global source state:* a `static` cache directory/field across all source instances (AuthPass `FileSourceCloudStorage._cacheDir`).
- *Reloading the source every call:* re-opening the DB/repo from disk on each operation instead of holding a handle (GitJournal's `GitNoteRepository`).
- *Source selection scattered across the app, duplicated sync logic, UI consuming an API client directly* — the failure modes this whole skill exists to prevent.

**Conceptual definition.** A Flutter repository is the **single abstraction boundary between business logic and the outside world**: it owns source selection, composition, caching, synchronization, and DTO↔domain mapping, exposing only intention-revealing business operations and immutable domain models. Its purpose is **infrastructure isolation** — callers depend on what data means, never on where it comes from or how it is stored — which is what makes the system replaceable in sources, predictable offline, testable in isolation, and maintainable as features grow.

**Limits.** These are conventions distilled from three apps, not laws. Small read-only apps can justify thinner layering; the point is to make the boundary an intentional decision. Patterns are Flutter/Dart-specific (Bloc, Provider, Riverpod, get_it, `built_value`/`freezed`, `hydrated_bloc`, `dart_git`); translate, don't transplant, to other ecosystems.

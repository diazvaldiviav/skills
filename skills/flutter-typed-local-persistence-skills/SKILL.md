---
name: flutter-typed-local-persistence-skills
description: >
  Canonical reference for designing the local persistence / offline-storage layer in scalable
  Flutter applications. Use this skill when building, reviewing, or refactoring how a Flutter app
  stores data on-device — specifically when choosing or structuring Drift, Isar, Hive, sqflite/SQLite,
  or HydratedBloc; when defining database schemas, tables/collections, type converters, DAOs, and
  migrations; when designing a cache layer, cache invalidation, or local-first / offline-first reads
  and writes; when hydrating or restoring state across app launches; when mapping persistence models
  to domain models; or when deciding who owns database access (repository vs. notifier vs. widget).
  Trigger on phrases like "local database", "offline-first", "cache", "store this on device",
  "Drift/Isar/Hive/sqflite", "HydratedBloc", "state restoration", "schema migration", "persist the
  user's data", "sync later", or any review of a Flutter file that opens a box / database or runs a
  query. Do NOT use for non-Flutter/Dart stacks, for remote-API/networking design with no on-device
  storage, for pure UI work, or for a generic "how do I use Hive/Drift" beginner tutorial — this skill
  encodes production persistence architecture and tradeoffs, not setup instructions.
license: Complete terms in LICENSE.txt
---

# Flutter Typed Local-Persistence Architecture

This skill is mined from four production Flutter apps that store data on-device in four different
ways, so the conventions below are recurring patterns observed across real codebases — and, just as
usefully, real anti-patterns to avoid:

- **Spotube** (music streaming) — **Drift** over SQLite: 10 typed tables, `schemaVersion 10`, `stepByStep` migrations backed by exported JSON schemas, `TypeConverter`-based encryption at rest, reactive `.watch()` queries feeding Riverpod. The reference for *typed relational* persistence.
- **openreads** (book tracker) — **raw sqflite**: hand-written SQL, manual versioned migrations, versioned ZIP backups, fully offline. A clean offline-first app and a deliberate **counterexample** showing what untyped SQL costs you.
- **spacex-go** (SpaceX info) — **HydratedBloc**: a `RequestPersistantRepository` mixes in `HydratedMixin` to restore last-known-good state on launch, then refresh from network. The reference for *state hydration*.
- **kacianoghelere/pokedex** — **Hive**: a single registered adapter and box for favorites. Small and instructive mostly as a catalogue of what *not* to do (provider reads `Hive.box` directly, hand-edited generated adapter, no real cache).

Use this skill to make decisions about which store to use, where persistence lives, and how it stays safe across upgrades — not to copy any one app. Where two or more apps agree, treat it as the default; where they diverge, the skill explains the tradeoff. Isar conventions are included because the task domain demands them, but flagged where they are not drawn from these four evidence repos (none of the four use Isar — openreads, sometimes cited as an Isar app, actually uses sqflite).

## When to use this skill

- Choosing a local store (Drift vs. Isar vs. Hive vs. sqflite vs. HydratedBloc vs. SharedPreferences) for a given data shape and access pattern.
- Designing or reviewing a **database/persistence layer**: schemas, tables/collections, DAOs, type converters, indexes.
- Designing **cache** behavior: cache-first vs. network-first reads, invalidation, expiration/TTL, refresh.
- Implementing **offline-first**: treating the local store as the primary source, offline reads/writes, sync-readiness.
- Implementing **state hydration / restoration** across launches (HydratedBloc or equivalent).
- Writing **schema migrations** and evolving storage safely across versions.
- Deciding **who owns database access** and how persistence integrates with repositories and state management.
- Auditing a codebase for **persistence anti-patterns** (DB access in widgets, hand-edited generated code, untyped query sprawl, missing migrations).

## When NOT to use this skill

- Non-Flutter/Dart stacks, or server-side persistence.
- Networking/remote-API design where nothing is stored on-device.
- Pure presentation work: layout, animation, theming, navigation.
- A throwaway prototype where a single `SharedPreferences` flag is genuinely all that's needed.
- A request for a beginner "how to set up Hive/Drift/Isar" tutorial — this skill is about architecture and tradeoffs, not first-run setup.

## Instructions

Work in this order: pick the store for the data shape, decide ownership, model the data, define typed access, design cache/offline behavior, plan migrations, then make it testable. Each step gives the decision, the recurring convention, and what to avoid.

### 1. Match the store to the data shape — don't default blindly

The four apps show that the *right* store depends on the data, not fashion. Use this decision frame:

- **Relational, queryable, evolving structured data** (settings, history, source matches, auth, caches with relationships) → **Drift**. Spotube stores ten such concerns as typed tables. Drift gives compile-time-checked queries, real migrations, and reactive streams — the best default for a non-trivial app.
- **Large object graphs with rich local queries/filtering/search, NoSQL feel** → **Isar** (typed collections, indexes, fast filter API). Appropriate for productivity apps with heavy on-device search; see §3 caveat on sourcing.
- **A handful of simple typed objects or a single keyed collection** (favorites, bookmarks) → **Hive**. The pokedex uses exactly one box. Cheap, but it does not scale to relational data or complex queries.
- **Bloc/Cubit state you want restored verbatim on next launch** → **HydratedBloc**. spacex-go restores cached responses instantly, then refreshes.
- **A few scalar flags/preferences** → **SharedPreferences** — but only as a *supporting* store (encryption keys, one-time-migration flags, theme), never as the primary data store. Both Spotube and openreads use it this way.

Avoid the trap openreads illustrates: it stores embedded collections (`readings`, `tags`) as delimiter-joined strings (`;`, `|`, `|||||`) inside raw-SQL `TEXT` columns because it never adopted a typed ORM — those fields become unsearchable in SQL and brittle to parse. If data has structure or relationships, choose a store that can model them.

### 2. Own persistence in the data layer, never in widgets or directly in notifiers

Persistence access should sit behind a **single ownership seam** so the rest of the app depends on intent, not on a database handle. The cleanest example here is openreads' three-layer split: `Repository` facade → `DatabaseController` (DAO, all `db.query/insert/...`) → `DatabaseProvider` (singleton owning schema + migrations). The UI/blocs talk to the repository and never see SQL.

Both weaker examples show the failure mode to avoid: Spotube exposes `AppDatabase` through a bare Riverpod `Provider` and lets **notifiers issue Drift queries inline**, and the pokedex `PokemonProvider` reads `Hive.box('favorite_pokemons')` **directly**. In both, storage details leak into the presentation/state layer, making the store hard to swap or test. Prefer at least a thin DAO/repository between the store and the consumers. (See `REPOSITORY_PATTERN_SKILLS` for the repository boundary this plugs into: `Repository → { Local DB, Cache, Remote API }`.)

Keep one database/box instance for the app, opened lazily once. Spotube wraps the connection in `LazyDatabase(() async => NativeDatabase.createInBackground(file))` so the DB opens on a background isolate; openreads holds a `static final DatabaseProvider` singleton with a `late final Future<Database> db`.

### 3. Model persistence data with isolation in mind

Use **strongly typed, generated schemas** and decide the boundary between persistence models and domain models deliberately.

- **Drift** (Spotube): one `Table` subclass per concern, each in its own file stitched via `part`/`part of`; columns declared with the typed DSL and `.map(Converter())` for complex types. Generated `*Data` (row) and `*Companion` (insert/update) classes are the typed surface.
  ```dart
  class SourceMatchTable extends Table {
    IntColumn get id => integer().autoIncrement()();
    TextColumn get trackId => text()();
    TextColumn get sourceInfo => text().withDefault(const Constant("{}"))();
    DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
  }
  ```
- **Isar**: `@collection`-annotated classes with `Id id`, `@Index()` on queried fields, and `@embedded` objects for nested value types; queries use the generated typed filter API (`.where()`, `.filter().xContains()`). *(Convention included for completeness; not sourced from the four evidence repos, which use Drift/sqflite/Hive — validate against the current Isar docs before relying on specifics.)*
- **Hive**: `@HiveType(typeId:)` + `@HiveField(n)` with **stable, never-reused** field numbers and type ids.

For complex/blob columns, prefer a **`TypeConverter`** over stringly-typed serialization scattered at call sites. Spotube converts JSON-ish columns, colors, locales, and — notably — encrypts auth tokens at rest entirely inside the column mapping:
```dart
class EncryptedTextConverter extends TypeConverter<DecryptedText, String> {
  DecryptedText fromSql(String fromDb) => DecryptedText.decrypted(fromDb);
  String toSql(DecryptedText value) => value.encrypt();
}
```

On model separation, both extremes appear and both have costs. Spotube uses generated Drift rows **directly** as its models (no hand-written domain layer) — low ceremony, but the domain is coupled to Drift. The pokedex makes one `Pokemon` class serve as GraphQL DTO, in-memory model, *and* `@HiveType` entity — convenient but lossy (its hand-edited adapter rehydrates nested `PokemonType` with `id: 0`). For larger apps, isolate persistence models and map explicitly to domain entities; for small apps, using generated rows directly is an acceptable, named tradeoff — just make it a decision, not an accident.

### 4. Prefer typed, centralized queries

Lean on the store's **compile-time-checked query API** and keep query logic in one place. Spotube's notifiers use `database.select(table).watch()` for reactive reads and `delete(table)..where((t) => t.col.equals(id)).go()` for typed mutations — Drift's reactive streams drive Riverpod `AsyncNotifier` state directly, so the UI updates when the table changes.

Contrast openreads, the counterexample: every read is a raw SQL string (`where: '(title LIKE ? OR author LIKE ?) AND deleted = 0'`), tag and rating filtering happens **in Dart memory** rather than in SQL, and there's no compile-time safety. It works, but it's exactly the "string-based query chaos / duplicated filtering" the typed stores exist to prevent. When you must use raw SQL, still funnel it through one DAO class (openreads does centralize it in `DatabaseController`, which is the redeeming move).

### 5. Make cache and offline behavior explicit and store-backed

Decide and document the read policy; don't let it be implicit.

- **Local-as-primary (true offline-first)**: openreads treats its SQLite DB as the sole source of truth — the only network use is optional cover lookup — so the entire app works offline. This is the target posture for productivity/media apps.
- **Hydrate-then-refresh**: spacex-go's `RequestPersistantRepository` restores persisted state on construction and only hits the network if nothing valid was restored:
  ```dart
  RequestPersistantRepository(S service) : super(service, autoLoad: false) {
    hydrate();                                   // restore last-known-good
    if (state.status != RequestStatus.loaded) loadData();   // else fetch
  }
  ```
  It persists **only `loaded` states** (never loading/error), so a corrupt or partial state never poisons the cache.

Beware the gap the pokedex exposes: despite a "persistent storage" claim, it only persists favorites; list/detail data uses GraphQL's **default in-memory cache** with no `HiveStore`, so browsing offline is impossible. If offline reads matter, the cache must be **disk-backed and the read path must fall back to it** — a feature flag or README claim is not a cache.

Define invalidation explicitly. None of the four implement TTL/expiration, which is itself the lesson: unbounded caches grow forever and serve stale data silently. For a real cache, decide on a refresh trigger (timestamp column + max-age check, or explicit invalidation on write) and store the timestamp alongside the data (Spotube's `createdAt` columns are the right hook for this).

### 6. Plan migrations as a first-class, versioned concern

Schema evolution is where unmanaged persistence corrupts user data. Use the store's migration framework and **export/version schemas**.

- **Drift** (Spotube, the strong example): bump `schemaVersion`, implement `MigrationStrategy.onUpgrade` with `stepByStep`, and export each schema version to JSON (`drift_schemas/`) so migrations are generated against real historical schemas:
  ```dart
  MigrationStrategy get migration => MigrationStrategy(
    onUpgrade: stepByStep(
      from1To2: (m, schema) => m.addColumn(schema.preferencesTable, schema.preferencesTable.invidiousInstance),
      from9To10: (m, schema) async {
        await m.dropColumn(schema.preferencesTable, "piped_instance").catchError((_){});
        await m.addColumn(schema.sourceMatchTable, sourceMatchTable.sourceInfo).catchError((_){});
      },
    ),
  );
  ```
  Note the real-world wrinkle: Spotube wraps steps in `.catchError`/try-catch to swallow "duplicate column" errors — a pragmatic patch for past non-idempotent migrations, and a smell worth avoiding by keeping each step strictly additive and idempotent.
- **Raw sqflite** (openreads): a manual `version` integer (now 8) with cumulative `ALTER TABLE` script lists selected by `switch (oldVersion)`, plus a documented "how to add a field" comment block as the team convention. Workable, but every step is hand-written SQL with no schema verification.
- **Hive**: there is no migration framework — evolve by **adding fields with new `@HiveField` numbers** and never reusing/removing old ones; treat removed fields as permanently retired. The pokedex's hand-edited `pokemon.g.dart` is the anti-pattern: regenerating with `build_runner` silently clobbers the edits.

Whichever store: migrations must be **additive and non-destructive** by default, versioned, and (for Drift/Isar) generated against exported historical schemas rather than written freehand.

### 7. Design for testability through the persistence seam

The ownership seam from step 2 is what makes persistence testable. Conventions that recur or are clearly enabled by these codebases:

- Keep the DB/box behind a DAO/repository so tests can substitute a fake or an in-memory instance without touching consumers (Drift supports `NativeDatabase.memory()`; sqflite supports `inMemoryDatabasePath`).
- Inject time and the filesystem rather than calling `DateTime.now()`/`File` directly, so cache-expiry and storage paths are deterministic in tests.
- For hydration, test restoration explicitly: seed the persisted state, construct the bloc/repository, and assert it emits the restored state before any network call (spacex-go's `loaded`-only persistence makes this a clean assertion).
- Avoid the openreads smell that defeats this: a **global mutable cubit singleton** (`bookCubit`) reached directly from backup/migration code bypasses DI and is hard to isolate. Reach persistence through injected dependencies, not globals.

### 8. Validate against the scalability and anti-pattern checklist

Before finishing, confirm the design favors offline scalability, safe schema evolution, and a clean ownership boundary — then screen for the smells in the Notes below.

## Examples

**Example 1 — Choosing a store**

Input: "Our Flutter app needs to cache the user's library (albums with tracks), their play history, and app settings, and keep working offline. We're currently shoving everything into SharedPreferences as JSON strings."

Output: SharedPreferences is the wrong primary store for relational, queryable data — move to Drift. Model `albums`, `tracks` (FK to album), `history`, and `settings` as typed tables; use `TypeConverter`s for any embedded JSON. Expose the DB through a DAO/repository (not directly from your notifiers), and drive the UI from Drift's reactive `.watch()` queries so the library updates when rows change. Keep SharedPreferences only for scalar flags (e.g. "last sync time", theme). Set `schemaVersion`, add `stepByStep` migrations, and export schemas to JSON so future column changes are safe. Now the app reads entirely from the local DB and is offline-first by construction.

**Example 2 — Fixing a leaky persistence boundary**

Input: "Every screen calls `Hive.box('favorites')` directly and some also parse JSON from SharedPreferences. It's getting unmanageable."

Output: That's the pokedex anti-pattern — storage handles scattered across the UI. Introduce a `FavoritesRepository` (or DAO) that owns the box and exposes intent-revealing methods (`add`, `remove`, `watchAll`). Have screens/notifiers depend on the repository, never on `Hive.box`. If favorites are the only Hive use and the rest is relational, consider consolidating onto one store. Keep `@HiveField` numbers stable and never hand-edit the generated adapter — if you need a custom round-trip, write a real `TypeAdapter` or a converter, because `build_runner` will overwrite `*.g.dart`.

**Example 3 — Adding state restoration**

Input: "When the app restarts, users lose their place — the last-loaded feed is gone and they stare at a spinner while it refetches."

Output: Use HydratedBloc-style hydrate-then-refresh. Persist only successful (`loaded`) states via `toJson`/`fromJson`, restore on construction, and render the restored data immediately; kick off a background refresh and only block on the network if nothing valid was restored. Never persist loading/error states, so a bad state can't be restored. Test it by seeding storage and asserting the bloc emits the restored state before any fetch.

## Notes / Constraints

**Normalized architecture summary.** Presentation/state depends on a repository or DAO that owns a single, lazily-opened local store (Drift/Isar/Hive/sqflite) plus, where relevant, a supporting key-value store (SharedPreferences/secure storage) and a remote source. The store uses strongly typed, generated schemas with explicit converters; queries go through the store's typed API and are centralized; the local store is treated as the primary read source for offline-first; state hydration restores last-known-good state on launch; and schema changes go through a versioned, non-destructive migration framework. Storage handles never reach widgets.

**Convention quick-reference.**
- *Store selection:* relational/evolving → Drift; rich local-query object graphs → Isar; a few typed objects/one keyed set → Hive; restore-verbatim bloc state → HydratedBloc; scalar flags only → SharedPreferences (supporting role).
- *Ownership:* one DB/box instance, opened lazily once; access behind a DAO/repository; UI/notifiers depend on intent, not on the store.
- *Modeling:* generated typed schemas (`@DriftDatabase` tables / `@collection` / `@HiveType`); `TypeConverter`s for complex columns; encrypt sensitive columns at rest via the mapping; decide persistence-vs-domain model separation deliberately.
- *Queries:* typed, compile-time-checked, centralized; reactive `.watch()` streams to drive state; avoid raw-SQL sprawl and in-memory filtering of large sets.
- *Cache/offline:* explicit read policy (local-primary, or hydrate-then-refresh); disk-backed cache with a real fallback read path; store timestamps and define invalidation/TTL — don't let caches grow unbounded.
- *Migrations:* versioned, additive, non-destructive; Drift `stepByStep` against exported JSON schemas; sqflite cumulative `ALTER` by version; Hive = never reuse field numbers, never hand-edit `*.g.dart`.
- *Testing:* in-memory DB/fakes behind the seam; injected clock/filesystem; explicit restoration tests; no global mutable store singletons.

**Common persistence anti-patterns (all observed in real code — avoid or flag in review).**
- *Storage handles in the UI/state layer:* notifiers running Drift queries inline (Spotube) or screens calling `Hive.box(...)` directly (pokedex) — no seam to test or swap.
- *Untyped query sprawl:* raw SQL strings everywhere with Dart-side filtering of tags/ratings (openreads); no compile-time safety.
- *Embedded collections as delimiter-joined strings:* `readings`/`tags` packed into one `TEXT` column with `;`/`|`/`|||||` (openreads) — unsearchable, brittle, the symptom of skipping a typed store.
- *Hand-editing generated code:* customized `pokemon.g.dart` adapter (pokedex) — clobbered by `build_runner`, and lossy (`PokemonType` rehydrated with `id: 0`).
- *One model as DTO + domain + persistence entity:* convenient at toy scale, couples the domain to the wire format and the storage format at once.
- *A cache that isn't one:* claiming offline support while list/detail data uses an in-memory GraphQL cache with no disk store (pokedex).
- *No TTL/invalidation:* unbounded caches that grow forever and serve stale data silently (all four).
- *Non-idempotent migrations patched with swallowed errors:* `.catchError` around `addColumn`/`dropColumn` to hide "duplicate column" (Spotube) — fix the migration, don't mute it.
- *Global mutable store singletons reached from anywhere:* `bookCubit` used directly in backup/migration code (openreads), bypassing DI and defeating tests.

**Conceptual definition.** Typed local persistence is the **on-device system of record**: the strongly typed, schema-versioned local store (relational, object, or key-value) that a Flutter app owns behind a single data-layer seam, exposing intent-revealing access, typed queries, explicit cache/offline policies, and safe migrations. Its purpose is to make the app **fast, offline-capable, and sync-ready** — the local store is the primary source of truth, the network is an enhancement, and state survives restarts — while keeping storage details (engine, schema, serialization) invisible to the rest of the app so the store can evolve or be replaced without ripples.

**Limits.** These conventions are distilled from four apps and the established design of the named technologies; they are defaults and tradeoffs, not laws. Small apps can justify thinner layering (using generated rows as models, a single Hive box) as long as it's a named decision. Specifics are Flutter/Dart-bound (Drift, Isar, Hive, sqflite, HydratedBloc, Riverpod/Bloc, `build_runner`); the Isar specifics in particular are not drawn from the evidence repos and should be checked against current Isar documentation before use. Translate the principles — typed schemas, owned access, explicit cache policy, versioned migrations — rather than transplanting any one app's code.

---
name: flutter-freezed-immutable-model-skills
description: >
  Canonical reference for scalable, production-grade immutable data modeling in Flutter using Freezed,
  json_serializable, and build_runner. Use this skill when designing, reviewing, or refactoring immutable
  models, DTOs, domain entities, Bloc/Cubit/Riverpod state objects, event hierarchies, sealed/union types,
  copyWith update flows, value equality, or JSON serialization in a Flutter codebase. Trigger on requests
  like "model my bloc state with freezed", "should this be a union or a single state class", "structure my
  DTOs and entities", "add json serialization to my freezed models", "design my event hierarchy", "my state
  class is mutable / hard to test", "handle model versioning/migration", or "convert my mutable models to
  immutable". Do NOT use for non-Flutter/Dart modeling, for beginner "what is Freezed / how to install
  build_runner" tutorials, or for Flutter questions unrelated to data/state modeling (UI layout, navigation,
  animations, networking mechanics).
license: Complete terms in LICENSE.txt
---

# Scalable Immutable Modeling Architecture for Flutter (Freezed)

This skill encodes recurring, production-grade immutable-model conventions mined from real Flutter codebases —
**AppFlowy** (Freezed events as unions, single-class states), **Harpy** (Freezed domain models + Riverpod
`StateNotifier` unions with optimistic rollback), **Butterfly** (large polymorphic Freezed unions + file-format
versioning/migration), **Spotube** (Freezed DTOs that double as Riverpod notifier state, union discriminators),
and **clean-architecture Riverpod/Bloc apps** (DTO↔entity↔state separation). Apply it to make models immutable
by default, states predictable, transitions explicit, and tests deterministic. It is a design and review
framework, not a Freezed tutorial.

## When to use this skill

- Modeling Bloc/Cubit/Riverpod state and deciding between a single state class vs a sealed union.
- Designing event/command hierarchies as typed, immutable unions instead of dynamic maps.
- Structuring DTOs, domain entities, and presentation models with clear immutability boundaries.
- Adding json_serializable to Freezed models and choosing serialization conventions (`@JsonKey`, union keys).
- Establishing `copyWith`-based update flows and value-equality conventions.
- Handling model/file-format versioning and migration of persisted immutable data.
- Reviewing a Flutter codebase/PR for mutability, state-transition, or serialization smells.
- Integrating immutable models with feature-first / clean-architecture layering and DI.

## When NOT to use this skill

- Beginner "what is Freezed", "how do I run build_runner", or installation/setup walkthroughs.
- Non-Flutter / non-Dart immutability (Kotlin data classes, TypeScript types, etc.).
- Flutter questions unrelated to data/state modeling (widget layout, navigation UI, animation, raw HTTP).
- Trivial apps where a couple of plain classes are genuinely sufficient and scalability is a non-goal.

## Core conceptual definition

Production immutable modeling rests on five invariants. Use them as the lens for every decision below:

1. **Immutable by default.** Models expose no public setters and no mutable public fields. New state is produced, never edited in place. Freezed enforces this and generates `==`, `hashCode`, `toString`, and `copyWith`.
2. **Make illegal states unrepresentable.** Model variants as sealed unions (events, polymorphic data, and async phases where appropriate) so the type system — not runtime flags — guarantees only valid shapes exist.
3. **Transitions are explicit and total.** State changes flow through `copyWith` (single-class states) or constructor swaps (union states), and consumers handle every variant via `.when`/`.map` or Dart 3 `switch`.
4. **Serialization lives at the boundary.** JSON (`fromJson`/`toJson`) belongs on DTOs/persisted models; pure UI/domain state carries no serialization. The two concerns are separated by file and by intent.
5. **Value equality drives predictability.** Generated structural equality is what makes state comparison, rebuild minimization, and assertions deterministic and cheap.

## Instructions

Follow these steps when modeling or reviewing immutable data and state. They are ordered from base model down to versioning and review.

### 1. Make every model immutable with Freezed

Default each entity, DTO, and state object to a `@freezed` class with a factory constructor and a single `part 'x.freezed.dart';` directive. Use field annotations deliberately:

- `required` — mandatory fields (`required String id`).
- nullable (`String? recordLabel`) — genuinely optional fields.
- `@Default(...)` — fields with a sensible default (`@Default([]) List<Track> tracks`, `@Default(false) bool isVerified`).
- `required` + nullable (`required FlowyResult<T, E>? successOrFail`) — must be passed explicitly but may be null (forces callers to acknowledge the slot).

Add a private constructor `const X._();` whenever the model needs computed getters or helper methods (Harpy's `LegacyTweetData._()` enables `late final isRetweet = retweeter != null;`). This keeps derived data on the immutable model instead of leaking into widgets.

### 2. Model events/commands as sealed Freezed unions

Represent every Bloc event, command, or discrete user action as one `@freezed` union per bloc, with a named factory per action redirecting to a PascalCase class:

```dart
@freezed
class TrashEvent with _$TrashEvent {
  const factory TrashEvent.initial() = Initial;
  const factory TrashEvent.didReceiveTrash(List<TrashPB> trash) = ReceiveTrash;
  const factory TrashEvent.putback(String trashId) = Putback;
  const factory TrashEvent.delete(TrashPB trash) = Delete;
}
```

Convention: constructor names are lowerCamelCase verbs (`signInWithOAuth`, `didReceiveTrash`); single payloads are positional, multi-field payloads use `required` named params. Dispatch exhaustively with `event.when(...)` (unpacked fields) or `event.map(...)` (event object). This replaces dynamic maps/loosely-typed actions with a closed, type-checked set — the compiler flags any unhandled action.

### 3. Choose the right state shape — single class vs union

Two proven idioms; pick by how the variants relate:

- **Single state class + status/flags** — when the screen always has the same fields and only their loading/error annotations change. Use one `@freezed` class with flag fields (`isSubmitting`, `isLoading`), nullable result fields, and a status enum or a `Result<S, E>?` field. AppFlowy's `SignInState`/`DocumentState`, Spotube's `AudioPlayerState`, and clean-arch `DashboardState` all use this. Best for data-rich screens that accumulate state.

  ```dart
  @freezed
  class SignInState with _$SignInState {
    const factory SignInState({
      String? email,
      required bool isSubmitting,
      required String? emailError,
      required FlowyResult<UserProfilePB, FlowyError>? successOrFail,
      @Default(LoginType.signIn) LoginType loginType,
    }) = _SignInState;
    factory SignInState.initial() => const SignInState(isSubmitting: false, emailError: null, successOrFail: null);
  }
  ```

- **Sealed union of phases** — when the variants are mutually exclusive and carry different data (initial/loading/data/error). Use factory constructors per phase; make it generic for reuse. Harpy's `PaginatedState<T>` and the clean-arch `AuthState` use this.

  ```dart
  @freezed
  class PaginatedState<T> with _$PaginatedState<T> {
    const factory PaginatedState.initial() = PaginatedStateInitial;
    const factory PaginatedState.loading() = PaginatedStateLoading;
    const factory PaginatedState.data({required T data, int? cursor}) = PaginatedStateData;
    const factory PaginatedState.error() = PaginatedStateError;
  }
  ```

Rule of thumb: if the UI needs the previous data while loading more, a single class (or a `loadingMore({required T data})` union variant) beats a bare `loading()` that discards it. Provide a named `initial()`/`init()` factory for the bloc's `super(...)` seed.

### 4. Update state through copyWith or constructor swaps — never mutate

For single-class states, transition exclusively via `state.copyWith(...)`:

```dart
emit(state.copyWith(isSubmitting: true, emailError: null, successOrFail: null));
final result = await authService.signIn(email, password);
emit(result.fold(
  (profile) => state.copyWith(isSubmitting: false),
  (error) => state.copyWith(isSubmitting: false, successOrFail: FlowyResult.failure(error)),
));
```

For union states, swap the constructor: `state = const PaginatedState.loading();` → `state = PaginatedState.data(data: items);`.

Exploit immutability for **optimistic updates with cheap rollback**: snapshot the current value, apply an optimistic `copyWith`, and on failure reassign the snapshot (Harpy's `TweetNotifier`):

```dart
final tweet = state;
state = tweet.copyWith(retweeted: true, retweetCount: tweet.retweetCount + 1);
try {
  await api.retweet(id: tweet.id);
} catch (_) {
  state = tweet; // rollback to the previous immutable snapshot
}
```

### 5. Serialize at the boundary with json_serializable

For DTOs and persisted models, pair Freezed with json_serializable: add the second part directive and a `fromJson` factory.

```dart
part 'document_awareness_metadata.freezed.dart';
part 'document_awareness_metadata.g.dart';

@freezed
class DocumentAwarenessMetadata with _$DocumentAwarenessMetadata {
  const factory DocumentAwarenessMetadata({
    // ignore: invalid_annotation_target
    @JsonKey(name: 'cursor_color') required String cursorColor,
    @JsonKey(name: 'user_name') required String userName,
  }) = _DocumentAwarenessMetadata;
  factory DocumentAwarenessMetadata.fromJson(Map<String, Object?> json) =>
      _$DocumentAwarenessMetadataFromJson(json);
}
```

Conventions observed: use `@JsonKey(name: 'snake_case')` (with the `// ignore: invalid_annotation_target` suppression Freezed requires on constructor params) only when API keys differ from Dart names — when they match (Spotube, DummyJSON apps), skip it. For union DTOs, set a discriminator: `@Freezed(unionKey: 'type')` with `@FreezedUnionValue('lossless')` per variant, or inject `runtimeType` in `fromJson` (Spotube's `SpotubeTrackObject.local`/`.full`). Large model sets can share one library file with `part` includes (Spotube's `metadata.dart`).

Keep serialization off pure state: AppFlowy's state/event classes carry no `.g.dart` (backend data crosses a protobuf boundary); the clean-arch `AuthState` union has only `.freezed.dart`. Add `.g.dart` only where JSON actually crosses a boundary.

### 6. Separate DTO ↔ entity ↔ state, and map between them

Layer the models and let mappers cross the lines:

- **DTO (data layer)** — Freezed + `.g.dart` + `fromJson`, mirrors the wire format (`Product`, `SpotubeFullAlbumObject`).
- **Domain entity** — Freezed, usually no `.g.dart`; hydrated from SDK/DTO via named factories (Harpy's `LegacyTweetData.fromTweet`/`.fromV2`) rather than JSON. Holds computed getters via the private constructor.
- **State/presentation model** — Freezed, no JSON; composes entities plus UI flags.

Convert explicitly at the boundary: `data.map((e) => Product.fromJson(e)).toList()` then feed into the state. A model that doubles as DTO and domain object (Spotube) is acceptable for small apps, but for multi-team / enterprise growth keep them separate so API churn doesn't ripple into the UI.

### 7. Use unions for polymorphic data, with interface wiring

When a collection holds heterogeneous items (canvas elements, feed items, media), model them as one sealed union with a factory per variant, and attach shared behavior via `@Implements<T>()` / `@With<T>()` (Butterfly's `PadElement`):

```dart
@freezed
sealed class PadElement with _$PadElement {
  const PadElement._();
  @Implements<PathElement>()
  factory PadElement.pen({@Default([]) List<PathPoint> points, @Default(PenProperty()) PenProperty property}) = PenElement;
  @Implements<SourcedElement>()
  factory PadElement.image({required String source, required double width, required double height}) = ImageElement;
  factory PadElement.fromJson(Map<String, dynamic> json) => _$PadElementFromJson(json);
  bool isStroke() => switch (this) { PenElement _ => true, _ => false };
}
```

Handle variants with Dart 3 `switch`/pattern matching or Freezed's `.when`/`.map` — both are exhaustive, so adding a variant forces every site to be updated (a maintainability win).

### 8. Version and migrate persisted immutable models

For models written to disk, keep an explicit integer version and a forward-only migration ladder that transforms older payloads, then stamps the new version via `copyWith` (Butterfly):

```dart
const kFileVersion = 12;
NoteData _migrate(NoteData data, FileMetadata meta) {
  final v = meta.fileVersion ?? kFileVersion;
  if (v < 10) { /* rename background -> backgrounds */ }
  if (v < 11) { /* wrap content into layers */ }
  if (v < 12) { /* migrate pen fill property */ }
  return data;
}
// after migrating: meta.copyWith(fileVersion: kFileVersion, updatedAt: DateTime.now())
```

Sequential `if (version < N)` blocks keep migrations composable and auditable as the schema evolves.

### 9. Lean on value equality for testing

Immutable models with generated `==` make tests deterministic: assert whole-state equality (`expect(bloc.state, SignInState.initial().copyWith(isSubmitting: true))`), use `bloc_test`'s `expect: [...]` with literal state instances, and round-trip serialization (`expect(Model.fromJson(m.toJson()), m)`). Construct events as union instances and assert on emitted state sequences. No custom equality, no field-by-field comparison.

### 10. Review for immutable-modeling smells

When auditing, flag these and prescribe the fix:

| Smell | Fix |
| --- | --- |
| Mutable model: public setters, non-final fields | Convert to `@freezed`; produce new instances via `copyWith` (Step 1) |
| Events as `Map<String, dynamic>` / loosely typed actions | Sealed `@freezed` event union, dispatched with `.when`/`.map` (Step 2) |
| Boolean-flag soup that allows impossible combos (`isLoading && hasError`) | Sealed union of phases, or a status enum (Step 3) |
| `loading()` union variant discarding existing data | Single-class state or `loadingMore({required T data})` (Step 3) |
| Hand-written `copyWith`/`==`/`fromJson` | Generate via Freezed + json_serializable (Steps 1, 5) |
| JSON logic spread across the app | DTOs own `fromJson`; map to entities at the boundary (Steps 5–6) |
| Infrastructure/DTO types leaking into UI state | Separate DTO ↔ entity ↔ state with mappers (Step 6) |
| `is`/`as` chains over runtime type for variants | Exhaustive `.when`/`.map`/Dart 3 `switch` (Steps 2, 7) |
| Persisted models with no version field | Add `kVersion` + forward-only migration ladder (Step 8) |
| Everything Freezed including throwaway/3rd-party-bridge objects | Mixed approach is fine — keep trivial/bridge models plain (Notes) |

## Examples

**Example 1 — Choosing state shape (input → output)**

Input: "My feed cubit has `bool isLoading`, `bool hasError`, `List<Post>? posts`, `String? errorMsg`. It's getting confusing — what's the right Freezed state?"

Output: Diagnose the flag-soup smell (impossible combos like `isLoading && hasError`). Because the feed must keep showing existing posts while refreshing, recommend a single `@freezed` class with a status enum plus retained data — `FeedState({@Default([]) List<Post> posts, @Default(FeedStatus.initial) FeedStatus status, String? errorMsg})` — and transition with `copyWith`. If instead the phases never coexist and carry different payloads, use a sealed union (`initial/loading/data/error`). Show both and state the deciding question: does the UI need previous data during loading?

**Example 2 — Designing an event hierarchy (input → output)**

Input: "My auth bloc takes events as a `Map` with a 'type' string. How should I model them?"

Output: Replace with a sealed `@freezed AuthEvent` union — `signInWithEmailAndPassword({required String email, required String password})`, `signInWithOAuth({required String platform})`, `signOut()`, `emailChanged({required String email})` — each redirecting to a PascalCase class, handled exhaustively via `event.when(...)`. Explain the win: the compiler now rejects unhandled events and malformed payloads, which a `Map` silently allows.

**Example 3 — DTO vs entity separation (input → output)**

Input: "My `Product` model has `fromJson` and is used everywhere including my widgets. Is that a problem at scale?"

Output: For a small app it's fine, but for multi-team growth recommend splitting: keep `ProductDto` (Freezed + `.g.dart` + `fromJson`) in the data layer, define a JSON-free `Product` entity in the domain layer with any computed getters, and map `ProductDto → Product` in the repository (`dto.toEntity()` or a named factory). This isolates API field/shape churn from the UI so a backend rename doesn't ripple into widgets.

## Notes / Constraints

- This is a **design and review framework**, not a Freezed/build_runner tutorial. Do not output installation steps, `dart run build_runner` walkthroughs, or "what is Freezed" introductions.
- Patterns are extracted from real repos: AppFlowy (`lib/user/application/sign_in_bloc.dart`, `plugins/trash/application/trash_bloc.dart`, `document_awareness_metadata.dart`), Harpy (`lib/api/twitter/data/legacy_tweet_data.dart`, `components/pagination/provider/paginated_notifier_mixin.dart`, `components/tweet/provider/tweet_provider.dart`), Butterfly (`api/lib/src/models/element.dart`, `page.dart`, `meta.dart`, `converter/note.dart`), Spotube (`lib/models/metadata/*`, `provider/audio_player/state.dart`), and clean-arch Riverpod apps (`Uuttssaavv/flutter-clean-architecture-riverpod`).
- **A mixed approach is legitimate.** Not everything must be Freezed — Spotube's `lyrics.dart` and some entities stay plain/Equatable where codegen adds no value, and AppFlowy uses protobuf (`...PB`) for backend data (no Dart JSON codegen). Recommend Freezed where immutability, equality, unions, or `copyWith` pay off; don't force it onto trivial or third-party-bridge objects.
- Freezed v2 uses `@freezed class X with _$X`; Freezed v3 / Dart 3 favors `sealed`/`abstract` and `switch` pattern-matching over `.when`/`.map` (Butterfly). Match the codebase's existing version and idiom rather than mixing both.
- Keep state/event/bloc co-location consistent with the codebase: AppFlowy keeps `XEvent`, `XState`, and `XBloc` in one `*_bloc.dart` sharing a single `.freezed.dart` part; other projects split `*_state.dart` / `*_event.dart`. Either is fine — be consistent.
- Assumes Flutter/Dart with `freezed` (+ optional `json_serializable`) and `build_runner`. Does not apply to other ecosystems.

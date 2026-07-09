---
name: flutter-theme-system-skills
description: >
  Canonical reference for designing the theme / design-system layer in scalable Flutter
  applications. Use this skill when building, reviewing, or refactoring how a Flutter app handles
  visual design at scale — specifically when defining design tokens (color, typography, spacing,
  radius, elevation), building light/dark/adaptive themes, creating semantic color systems,
  centralizing typography, theming components, implementing theme switching or user-selectable
  accent colors/named themes, persisting and restoring the chosen theme, or wiring a ThemeExtension
  / token system into MaterialApp. Trigger on phrases like "design system", "design tokens", "theme
  architecture", "dark mode", "light mode", "theme switching", "ThemeExtension", "semantic colors",
  "color scheme", "typography system", "component theming", "theme persistence", "accent color",
  "make theming consistent", or any review of a Flutter file with hardcoded colors / scattered
  TextStyles / magic numbers. Do NOT use for non-Flutter/Dart stacks, for one-off widget styling
  with no system implications, for pure layout/animation work, or for a beginner "how do I add dark
  mode / use ThemeData" tutorial — this skill encodes production design-system architecture and
  tradeoffs, not setup instructions.
license: Complete terms in LICENSE.txt
---

# Flutter Theme-System & Design Architecture

This skill is mined from two production Flutter apps with mature theme systems that sit at opposite
ends of the build-vs-borrow spectrum, so the conventions below are recurring patterns, not one app's
style:

- **AppFlowy** (Notion alternative) — the sophisticated end. It runs a `ThemeExtension` (`AFThemeExtension`) on Material `ThemeData` *and* a newer token-driven design system (`appflowy_ui`) with **primitive → semantic** color layering, codegen'd from JSON, four built-in named themes, JSON-serializable custom/plugin themes, and backend-persisted settings. The reference for token architecture and extensibility.
- **Spotube** (music app) — the lean, pragmatic end. Built on the `shadcn_flutter` design system: 12 user-selectable accent colors and light/dark/system mode, persisted in a single Drift row, applied through a fully reactive preferences→theme loop. The reference for theme persistence and a smaller, faster setup — and a clear catalogue of what cutting corners looks like.

Use this skill to decide how a theme layer is structured, where design values live, and how the chosen theme survives a restart — not to copy either app. Where the two agree, treat it as the default; where they diverge, the skill explains the tradeoff between a heavyweight in-house token system and leaning on a design-system package.

## When to use this skill

- Designing or reviewing a Flutter **theme / design-system layer**: token organization, ownership, registration.
- Defining **design tokens** — color, typography, spacing, radius, elevation — and a primitive/semantic hierarchy.
- Building **light, dark, and adaptive** themes with parity, and **theme switching** (mode and/or named themes/accents).
- Creating a **semantic color system** (surface, primary, error, hover, selected…) instead of raw hex at call sites.
- Centralizing **typography** and theming **components** (buttons, cards, dialogs, inputs, navigation).
- Implementing **theme persistence**: storing and restoring the user's theme/mode/accent across launches.
- Wiring a **`ThemeExtension`** or token container into `MaterialApp`/app root and exposing it via `of(context)`.
- Auditing for **theme anti-patterns**: scattered colors, magic numbers, god-extensions, inline theme builders, parallel hand-maintained maps.

## When NOT to use this skill

- Non-Flutter/Dart stacks, or backend work with no UI theming.
- Styling a single widget in isolation where there's no system or reuse concern.
- Pure layout, animation, or navigation work unrelated to design tokens/themes.
- A throwaway prototype where the framework defaults are genuinely sufficient.
- A beginner request to "add dark mode" or "use ThemeData" — this skill is about architecture and tradeoffs, not first-run setup.

## Instructions

Work from the foundation up: establish a dedicated theme layer, define tokens in a primitive→semantic hierarchy, build dark/light with parity, centralize typography and components, make switching and persistence reactive, then guard accessibility and screen for smells. Each step gives the decision, the recurring convention, and what to avoid.

### 1. Give theming a dedicated, owned layer

Design values must live in a **dedicated theme/design-system layer**, never scattered across widgets. AppFlowy isolates everything in packages — `flowy_infra` (the `AppTheme` model, `AFThemeExtension`, `FlowyColorScheme`, size/font tokens) and `appflowy_ui` (the modern token system under `lib/src/theme/`) — so design decisions have a single home that the whole app and its plugins depend on.

Spotube shows the failure mode to avoid even when small: its "tokens" live *inside the settings dialog that consumes them* (`color_scheme_picker_dialog.dart`) and its theme is built inline in `main.dart`'s `build`. It works at Spotube's size, but there's no extractable `buildLightTheme`/`buildDarkTheme`, which makes the theme hard to test, reuse, or reason about. Extract theme construction into named builders in a theme module from the start.

Expose the layer through the idiomatic Flutter accessor: a static **`of(context)`** on your token container. AppFlowy uses both `AFThemeExtension.of(context)` (`Theme.of(context).extension<AFThemeExtension>()!`) and `AppFlowyTheme.of(context)` (an `InheritedWidget`). Widgets read tokens through these — never reach for a global or a raw constant.

### 2. Layer tokens primitive → semantic; widgets only ever see semantic

The defining convention of a mature system is a **two-tier token hierarchy**: raw *primitive* values (a neutral/blue/red/green scale, a numeric spacing/radius scale) that widgets never touch directly, mapped to *semantic* tokens named by purpose. AppFlowy's modern system is the reference:

```dart
// primitives → semantic roles (auto-generated, never hand-edited)
final textColorScheme = AppFlowyTextColorScheme(
  primary: AppFlowyPrimitiveTokens.neutral1000, secondary: AppFlowyPrimitiveTokens.neutral600,
  action: AppFlowyPrimitiveTokens.blue600, error: AppFlowyPrimitiveTokens.red600,
  success: AppFlowyPrimitiveTokens.green600, warning: AppFlowyPrimitiveTokens.orange600);
final fillColorScheme = AppFlowyFillColorScheme(
  primary: neutral100, primaryHover: neutral200,
  themeSelect: blueAlphaBlue50015, errorLight: red100, errorThick: red600);
```

Two naming conventions worth adopting wholesale: **encode interaction state in the token name** (`primary` / `primaryHover`, `…Select`) and **encode emphasis** (`…Light` / `…Thick`), so a widget asks for `fill.primaryHover` rather than computing a hover color. Spacing and radius follow a **numeric scale mapped to t-shirt sizes** (`spacing100=4 … spacing600=20` → `xs/s/m/l/xl/xxl`), so layout never hardcodes pixels.

Magic numbers and raw hex at call sites are the anti-pattern this whole step exists to kill. If a widget contains a `Color(0xFF…)` or a bare `16.0` padding, it's bypassing the token system.

### 3. Carry semantic colors and design-system extras in a ThemeExtension

Material's `ColorScheme` doesn't cover everything a real app needs (hover backgrounds, selection tints, sidebar/topbar surfaces, code/callout text styles). The recurring solution is a **`ThemeExtension`** that holds the semantic colors and design-system values Material lacks, attached to `ThemeData`:

```dart
class AFThemeExtension extends ThemeExtension<AFThemeExtension> {
  static AFThemeExtension of(BuildContext c) => Theme.of(c).extension<AFThemeExtension>()!;
  final Color warning, success, tint1, greyHover, greySelect, textColor, borderColor;
  final TextStyle code, callout, caption;
  @override AFThemeExtension copyWith({...}) => /* every field */;
  @override ThemeExtension<AFThemeExtension> lerp(other, t) =>
      AFThemeExtension(warning: Color.lerp(warning, other.warning, t), /* … */);
}
// registered:
ThemeData(colorScheme: colorScheme, extensions: [AFThemeExtension(warning: theme.yellow, …)]);
```

Always implement `copyWith` and `lerp` so themes animate smoothly and can be partially overridden. But heed AppFlowy's own smell: `AFThemeExtension` grew to ~35 fields mixing generic colors with feature-specific ones (`gridRowCountColor`, `calendarWeekendBGColor`), producing a **god-extension** with a huge hand-maintained `copyWith`/`lerp`. Keep the extension to genuinely cross-cutting semantic tokens; push feature-specific colors into feature-scoped extensions or the semantic scheme.

### 4. Author dark and light as deliberate, parallel mappings

Treat dark and light as **two first-class, separately authored mappings of the same semantic slots** — not one theme with runtime color math. AppFlowy hand-authors a `light()` and `dark()` builder per scheme that remap the same semantic roles to different primitive steps (`surface.primary: neutralWhite` vs `neutral900`; `text.primary: neutral1000` vs `neutral200`), and even ships brightness-specific shadows. This guarantees parity: every semantic token exists in both themes, so there are no "dark mode holes."

Model the user's choice as **two independent axes**: brightness (`ThemeMode.light/dark/system`) and, if you support it, a named theme or accent. AppFlowy keeps `themeMode` and a theme *name* (`AppTheme.fromName(...)`) separate; Spotube keeps `themeMode` and `accentColorScheme` separate. Feed both into the app root's `theme` / `darkTheme` / `themeMode` slots so Flutter resolves system brightness for you:

```dart
ThemeData get lightTheme => _getThemeData(Brightness.light);
ThemeData get darkTheme  => _getThemeData(Brightness.dark);
// MaterialApp(theme: state.lightTheme, darkTheme: state.darkTheme, themeMode: state.themeMode)
```

Offering **multiple named themes or accent colors** is a maturity signal (AppFlowy: 4 built-in themes; Spotube: 12 accents). When you do, resolve the choice through a single map/lookup, and beware Spotube's anti-pattern of **two parallel string-keyed maps** (`colorsMap` for swatches, `colorSchemeMap` for builders) that must be edited in lockstep and already carry a latent case-mismatch (`"slate"` vs `"Slate"`). One source of truth per concept.

### 5. Centralize typography as named roles

Typography should be a **centralized set of named, reusable text roles** — `heading1–4`, `title`, `body`, `caption` — accessed through the token container, not ad-hoc `TextStyle`s at call sites. AppFlowy's modern system exposes `AppFlowyTheme.of(context).textStyle` with a role per name and a `customFontFamily` factory; its legacy path maps semantic roles onto Material's `TextTheme` slots (`displayLarge`→h2, `titleLarge`→title, `bodyMedium`→body) with a `getGoogleFontSafely` fallback so a missing font never crashes.

Leaning on a design-system package (Spotube → `shadcn_flutter`'s `Typography`, with call-site helpers like `Text(...).large()`) is a legitimate way to get centralized typography for free — the point is that *something* owns the hierarchy. Random per-widget font sizes and weights are the anti-pattern.

### 6. Theme components centrally, two complementary ways

Component appearance should be defined once, not repeated across widgets. Two strategies recur and are best used together:

- **Material component themes on `ThemeData`** for built-in widgets — AppFlowy configures `scrollbarTheme`, `tooltipTheme`, `textSelectionTheme`, `iconTheme` from semantic tokens, with interactive states resolved via `WidgetStateProperty`.
- **Self-theming shared components** that read tokens directly — AppFlowy's `appflowy_ui` ships button/input components pulling from `AppFlowyTheme.of(context)`; Spotube uses `shadcn_flutter` variants (`Button.primary`, `Button.outline`, `Chip(style: ButtonVariance.primary)`).

When mixing design systems, normalize the chrome: Spotube supplies a flattened `materialTheme` shim (`NoSplash.splashFactory`, transparent `AppBarTheme`, zero elevation) so embedded Material widgets match the shadcn flat aesthetic. The anti-pattern is component styling copy-pasted across screens — if the same `BoxDecoration`/padding recurs, lift it into a component theme or a shared widget.

### 7. Persist and restore the theme through a reactive loop

A chosen theme must **survive restart** and apply seamlessly. The recurring shape is: a state holder (Bloc/Cubit or Riverpod notifier) owns `themeMode` + theme/accent, writes changes to a store, and the app root rebuilds from that state.

- **Spotube** persists into a single Drift preferences row and is fully reactive: the notifier subscribes to `watchSingle()`, so any `setData` write re-emits, the selectors recompute, and `ShadcnApp` rebuilds with the new theme — one source of truth, no manual refresh. The accent is stored as a **self-describing `"Name:argb"` string** via a `TypeConverter`, preserving the scheme name for lookup:
  ```dart
  class SpotubeColorConverter extends TypeConverter<SpotubeColor, String> {
    SpotubeColor fromSql(String db) => SpotubeColor.fromString(db);
    String toSql(SpotubeColor v) => v.toString();   // "Slate:0xff64748b"
  }
  ```
- **AppFlowy** persists appearance settings to its Rust backend as protobuf (so they can sync), with a thin local key-value store only for device-specific values (text scale) explicitly *not* synced. The cubit is constructed from the loaded settings, so the correct theme is present before first paint.

Decide deliberately what is synced vs. device-local (AppFlowy's split is the model). And note: persisting theme is a specialization of the state-hydration pattern — persist the resolved choice, restore it on launch before rendering, and never reset to default on restart. (See `TYPED_LOCAL_PERSISTENCE_SKILLS` for the storage/migration mechanics; note Spotube's real `from4To5` migration that remapped the stored accent default.)

### 8. Treat accessibility as a theme responsibility

Contrast and readability are design-system concerns, handled primarily by maintaining **separate, hand-tuned light/dark mappings** (step 4) rather than runtime contrast math — both apps rely on paired light/dark foreground/background tokens to stay legible. Beyond that:

- Support **RTL** as a first-class axis if you have any international ambition (AppFlowy models `LayoutDirection` and a per-feature `AppFlowyTextDirection` ltr/rtl/auto).
- Be careful not to *cap* accessibility. AppFlowy clamps text scale to `0.7..1.0` to avoid layout breakage — a pragmatic choice that also **prevents users from enlarging text**, which is an accessibility limitation. Prefer fixing layouts to flex with larger text over hard-capping the scale.
- Validate contrast intent explicitly where it matters (action/error/success on their backgrounds); neither app computes WCAG ratios, which is the gap to close in a truly accessibility-first system.

### 9. Build for extensibility and screen for smells

For a system meant to grow, two AppFlowy techniques pay off: make themes **data, not code** — `FlowyColorScheme` is `@JsonSerializable` with `fromJsonSoft` (merge user JSON over defaults) and `getMissingKeys` (validation), enabling **user/plugin custom themes**; and **generate semantic tokens from a single JSON source** (`script/generate_theme.dart` emits the `semantic.dart` files marked "DO NOT EDIT"), so the palette has one source of truth. Then validate against the anti-pattern checklist in the Notes before finishing.

## Examples

**Example 1 — Killing scattered colors**

Input: "Our app has `Color(0xFF3B82F6)` and hardcoded `EdgeInsets.all(16)` in dozens of widgets, and dark mode looks broken in half of them. How should we restructure?"

Output: Stand up a dedicated theme layer with a primitive→semantic token hierarchy: define primitive scales once, map them to semantic roles (`fill.primary`, `text.action`, `surface.layer01`, `spacing.m`), and have widgets read only semantic tokens via a `ThemeExtension` exposed through `of(context)`. Author `light()` and `dark()` as parallel mappings of the *same* semantic slots so every token exists in both — that closes the "dark mode holes." Encode hover/selected states into token names so widgets stop computing colors. Replace the `EdgeInsets.all(16)` with `spacing.m`. The hardcoded hex and magic numbers are the smell; after this, a widget never names a raw color again.

**Example 2 — Adding user-selectable accent + persistence**

Input: "We want users to pick an accent color and light/dark/system, and have it stick across restarts."

Output: Model two independent axes — `themeMode` and `accentColor` — in a state holder, and feed them into the app root's `theme`/`darkTheme`/`themeMode`. Resolve the accent through a single lookup (avoid parallel maps that must be edited in lockstep). Persist both to your local store; store the accent as a self-describing `"Name:argb"` string via a `TypeConverter` so you keep the human-readable key. Make the loop reactive: subscribe to the store so a write re-emits and the app rebuilds with no manual refresh, and load the saved values before first paint so there's no flash of the default theme.

**Example 3 — Inferring a design-language profile for a review**

Input: "Summarize the maturity of this app's theme system."

Output (the design-language profile this skill produces):
```json
{
  "theme_architecture": "token_based",
  "token_hierarchy": "primitive_to_semantic",
  "dark_mode_support": "full_parity",
  "color_strategy": "semantic",
  "typography_strategy": "centralized",
  "component_theming": "theme_extension + self_theming_components",
  "theme_persistence": "enabled_reactive",
  "custom_themes": "json_serializable",
  "accessibility": "rtl_aware; contrast_via_paired_mappings; text_scale_capped",
  "design_system_maturity": "high"
}
```
Map each field to evidence (e.g. `theme_persistence: enabled_reactive` ← a notifier that rebuilds the app from a `watchSingle()` store stream), and flag where the app falls short of the mature end.

## Notes / Constraints

**Normalized architecture summary.** A dedicated theme/design-system layer owns design tokens in a primitive→semantic hierarchy. Widgets consume only semantic tokens, accessed via a static `of(context)` on a `ThemeExtension` (for Material apps) or a token `InheritedWidget`. Dark and light are authored as parallel mappings of the same semantic slots, guaranteeing parity; the user's choice is two axes (brightness + named theme/accent) fed into the app root. Typography and components are centrally defined; the chosen theme is persisted and restored through a reactive state→store→app loop. Mature systems make themes data (JSON-serializable, codegen'd from one source) and treat RTL/contrast as theme responsibilities.

**Convention quick-reference.**
- *Organization:* one owned theme layer/package; theme construction in named builders; access via `of(context)`.
- *Tokens:* primitive→semantic two-tier; semantic names encode interaction state (`…Hover`, `…Select`) and emphasis (`…Light`/`…Thick`); numeric spacing/radius scale mapped to t-shirt sizes; zero raw hex / magic numbers at call sites.
- *ThemeExtension:* carries semantic colors + extras Material lacks; full `copyWith`/`lerp`; kept lean (no god-extension).
- *Dark/light:* parallel hand-authored mappings, full token parity, brightness-specific shadows; two independent axes (mode + theme/accent) into `theme`/`darkTheme`/`themeMode`.
- *Typography:* centralized named roles via the token container; safe font fallback; or delegate to a design-system package — but something owns the hierarchy.
- *Components:* Material component themes for built-ins + self-theming shared widgets reading tokens; normalize chrome when mixing design systems.
- *Persistence:* state holder → store → reactive app rebuild; restore before first paint; decide synced vs device-local; self-describing serialized values via `TypeConverter`.
- *Accessibility:* paired light/dark mappings for contrast; first-class RTL; don't hard-cap text scale; validate action/error/success contrast where it matters.
- *Extensibility:* JSON-serializable themes (`fromJsonSoft` + validation) for custom/plugin themes; codegen semantic tokens from one JSON source of truth.

**Design-language profile.** This skill can emit a normalized JSON profile (see Example 3) summarizing `theme_architecture`, `token_hierarchy`, `dark_mode_support`, `color_strategy`, `typography_strategy`, `component_theming`, `theme_persistence`, `custom_themes`, `accessibility`, and `design_system_maturity` — useful for auditing an app or comparing systems.

**Common theme-system anti-patterns (all observed in real code — avoid or flag in review).**
- *Scattered design values:* raw `Color(0xFF…)` and magic-number paddings in widgets, bypassing tokens (the baseline failure both systems exist to prevent).
- *Inline theme construction:* the whole theme built inside `main.dart`'s `build` with no extractable `buildLightTheme`/`buildDarkTheme` (Spotube) — untestable, unreusable.
- *God-extension:* a `ThemeExtension` with dozens of ad-hoc, feature-specific fields and a giant hand-maintained `copyWith`/`lerp` (AppFlowy's `AFThemeExtension`, ~35 fields).
- *Parallel hand-maintained maps:* swatches and scheme-builders in two string-keyed maps that must change together, with latent case-mismatch (Spotube `colorsMap` vs `colorSchemeMap`).
- *Two coexisting theme systems mid-migration:* a `ThemeExtension` and an `InheritedWidget` token system in the same app, so widgets must know which to read from (AppFlowy) — powerful but high cognitive load; migrate decisively.
- *Inconsistent base / deprecated APIs:* `useMaterial3: false` while a sibling package defines M3 tokens (AppFlowy); mixing deprecated `Color.value` with `toARGB32()` (Spotube).
- *Dark-mode holes:* a semantic token defined in light but missing in dark, from runtime color math instead of parallel authored mappings.
- *Accessibility regressions:* capping text scale below users' needs; no contrast validation on action/error colors.

**Conceptual definition.** A theme system is the **foundational design layer** of a Flutter app: the single owned source of design tokens (color, typography, spacing, radius, elevation) organized primitive→semantic, the dark/light/adaptive mappings of those tokens, and the machinery that exposes them to widgets, themes components, lets users switch and persist their choice, and stays accessible. Its purpose is **consistency at scale and change without ripples** — every screen draws from the same semantic vocabulary, light and dark stay at parity, a brand or palette change happens in one place, and the user's theme survives restarts — while keeping raw design values invisible to the rest of the app so the design system can evolve independently.

**Limits.** These conventions are distilled from two apps plus the established design of Flutter's theming and the named packages; they are defaults and tradeoffs, not laws. A small app can legitimately lean on a design-system package (shadcn_flutter, Material 3) for tokens/typography/components and persist a single accent — that's a named decision, not a shortcut, as long as something owns the hierarchy. Specifics are Flutter/Dart-bound (`ThemeData`, `ThemeExtension`, `ColorScheme`, `shadcn_flutter`, Bloc/Riverpod, codegen); translate the principles — owned token layer, semantic naming, dark/light parity, reactive persistence — rather than transplanting either app's code.

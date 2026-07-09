---
name: flutter-responsive-layout-skills
description: >
  Canonical reference for designing the responsive / adaptive layout architecture in scalable
  Flutter applications across mobile, tablet, desktop, and web. Use this skill when building,
  reviewing, or refactoring how a Flutter app adapts its layout to screen size and platform —
  specifically when defining breakpoints, building adaptive app shells, switching navigation between
  bottom nav / rail / sidebar / drawer, composing master-detail or split views, adapting dashboards
  and data tables to width, managing resizable or collapsible panels, controlling information
  density, or deciding whether layout mode should be derived from width or held as user-overridable
  state. Trigger on phrases like "responsive layout", "adaptive layout", "breakpoints", "mobile vs
  desktop UI", "tablet layout", "navigation rail", "sidebar vs bottom nav", "master-detail", "split
  view", "two-pane", "resizable sidebar", "make it work on desktop and mobile", "responsive
  dashboard", "responsive admin portal", or any review of a Flutter file doing width checks or
  platform branching for layout. Do NOT use for non-Flutter/Dart stacks, for a single non-adaptive
  widget, for pure styling/theming questions, or for a beginner "how do I use MediaQuery /
  LayoutBuilder" tutorial — this skill encodes production multi-platform layout architecture and
  tradeoffs, not widget setup.
license: Complete terms in LICENSE.txt
---

# Flutter Responsive-Layout & Multi-Platform Architecture

This skill is mined from three production Flutter apps that solve responsiveness in three genuinely
different ways, so the conventions below are recurring patterns triangulated across philosophies, not
one app's habit:

- **Spotube** (music app) — **fluid width-breakpoints + a user layout-mode override**. A centralized `Breakpoint` enum and Tailwind-style `*AndUp`/`*AndDown` getters drive self-hiding shell widgets that morph bottom-nav → rail → sidebar as width grows. The reference for a breakpoint vocabulary.
- **AppFlowy** (Notion alternative) — **platform-split presentation trees + width-aware desktop**. Separate `desktop/` and `mobile/` UI trees chosen by platform, with a real breakpoint class (`PageBreaks`) inside desktop driving a drag-resizable, auto-collapsing sidebar whose width is persisted. The reference for desktop workspace productivity.
- **InvoiceNinja** (admin portal) — **layout-as-state**. Width is sampled *once* into an `AppLayout` enum stored in Redux; everything reads `isMobile(context)`/`isDesktop(context)` off that stored enum, so layout is overridable, persistable, and testable. The reference for SaaS master-detail portals.

Use this skill to decide how an app classifies screens, where layout logic lives, how navigation and split views evolve across form factors, and whether layout should be a query or a piece of state. Where the three agree, treat it as the default; where they diverge, the skill explains the tradeoff.

## When to use this skill

- Designing or reviewing a Flutter **responsive/adaptive layout system**: breakpoints, app shells, layout ownership.
- Defining a **breakpoint architecture** (mobile/tablet/desktop/large) and where it's owned and consumed.
- Building an **adaptive app shell** and **navigation adaptation** (bottom nav ↔ rail ↔ sidebar ↔ drawer).
- Composing **master-detail / split / two-pane** layouts that collapse to single-pane on mobile.
- Adapting **dashboards, data tables, forms, and grids** to width and managing **information density**.
- Implementing **resizable / collapsible panels** and persisting their state.
- Deciding whether layout mode is **derived from width** or held as **user-overridable application state**.
- Auditing for **responsive anti-patterns**: scattered width checks, duplicated layout code, mobile UX forced onto desktop or vice-versa.

## When NOT to use this skill

- Non-Flutter/Dart stacks, or backend work with no UI.
- A single widget that doesn't need to adapt, or a screen with one obvious layout.
- Pure theming/spacing-token questions (that's the theme system) with no layout-structure change.
- A throwaway prototype targeting one form factor.
- A beginner "how do I use MediaQuery/LayoutBuilder" request — this skill is about architecture and tradeoffs, not widget mechanics.

## Instructions

Work outside-in: classify screens with a centralized breakpoint system, decide whether layout is a query or state, build an adaptive shell, adapt navigation and split views, then handle density, persistence, and platform specifics. Each step gives the decision, the recurring convention, and what to avoid.

### 1. Centralize the breakpoint/layout classification — never scatter width checks

The foundational rule: **one place owns the mapping from screen width to a layout category**, and the rest of the app consumes a named result, never a raw `MediaQuery.of(context).size.width > 1024`. All three apps centralize, in three instructive forms:

- **A breakpoint enum + thresholds + ergonomic getters** (Spotube). A `Breakpoint { xs, sm, md, lg, xl, xxl }` with width thresholds and Tailwind-style ladders so call sites read `mediaQuery.lgAndUp` / `smAndDown`:
  ```dart
  enum Breakpoint { xs, sm, md, lg, xl, xxl; bool operator >=(o) => index >= o.index; }
  const Breakpoints = (xs: 480.0, sm: 640.0, md: 820.0, lg: 1024.0, xl: 1280.0);
  bool get lgAndUp => isLg || isXl || is2Xl;   // extension on MediaQueryData/Size/BoxConstraints
  ```
- **A breakpoint constants class** (AppFlowy's `PageBreaks { largePhone 550, tabletPortrait 768, tabletLandscape 1024, desktop 1440 }`).
- **A single width→enum function feeding state** (InvoiceNinja's `calculateLayout` → `AppLayout.mobile|desktop` at a 700px cutoff).

The anti-pattern this kills is hardcoded width comparisons duplicated across widgets, which drift out of sync and make a breakpoint change a find-and-replace nightmare. Pick three-to-five named tiers and a single owner.

Two refinements worth copying: expose the breakpoint getters on **multiple constraint sources** so any of `MediaQueryData`, `Size`, `BoxConstraints`, `SliverConstraints` yields `lgAndUp` (Spotube — though factor the shared logic into a mixin rather than copy-pasting it four times, which is Spotube's own smell). And **separate "how wide" from "what OS"** — InvoiceNinja keeps responsive helpers (`isMobile/isDesktop`) and OS helpers (`isDesktopOS/isApple`) as distinct families in the same file; conflating "is a phone-sized window" with "is running on iOS" is a common bug.

### 2. Decide deliberately: is layout a query or a piece of state?

This is the highest-leverage architectural choice, and the three apps stake out the spectrum:

- **Layout-as-query** (Spotube, AppFlowy desktop): read the breakpoint at build time from `MediaQuery`/`context.widthPx`; the UI is a pure function of current width. Simplest, always correct to the viewport, but the user can't override it and it's harder to unit-test without pumping widget sizes.
- **Layout-as-state** (InvoiceNinja): sample width **once** into an `AppLayout` enum, store it (Redux `PrefState.appLayout`), and have every call site read the *stored* enum. This is the pattern to reach for in SaaS/admin apps because it unlocks three things at once: the user can **force** a layout (a tablet user can choose "desktop"), the choice is **persisted** and serializable, and layout-dependent logic is **testable** by setting state instead of faking a viewport. InvoiceNinja even ships an `ImportantMessageBanner(suggestedLayout: …)` that reconciles a user-forced layout that disagrees with the viewport.

A pragmatic middle ground recurs: keep structural layout width-driven but expose a **user layout-mode override** for the parts users care about. Spotube's `LayoutMode { adaptive, extended, compact }` does exactly this — `adaptive` honors width, `extended` forces the sidebar, `compact` forces the mobile shell — combined with the breakpoint as `breakpoint × preference`. Default to query for content layout; promote to state when the user should have a say or when you need persistence/testability.

### 3. Build an adaptive shell that owns the form-factor decision

The app's top-level scaffold is where responsiveness should concentrate. Two shapes recur:

- **One shell with self-adapting pieces** (Spotube, InvoiceNinja). A single scaffold composes a navigation region and a content region; the navigation widget decides its own form (and may collapse to nothing on mobile). Spotube's root puts the bottom-nav and player as `footers` and wraps content in a `Sidebar` that self-hides on mobile; InvoiceNinja's `MainScreen` is a `Row` of `[ if (showMenu) MenuDrawer(), Expanded(screen) ]` with the menu becoming a hamburger `drawer` on mobile.
- **Platform-split shells** (AppFlowy). Entirely separate `DesktopHomeScreen` and mobile home trees, chosen by `UniversalPlatform.isDesktop/isMobile` at the router. This buys maximum per-platform control (desktop gets a Stack of resizable panels; mobile gets a bottom-nav scaffold) at the cost of **duplicated page/scaffold code** — the classic AppFlowy tradeoff. Choose the split only when desktop and mobile UX genuinely diverge (a productivity workspace vs. a phone reader); otherwise one adaptive shell is more maintainable.

Whichever shape, keep the adaptation decision in the shell and a few shared widgets — not sprinkled through feature screens. Prefer **self-hiding widgets** (a sidebar that returns its child unwrapped on mobile, a bottom-nav that returns `SizedBox()` on desktop) over a giant central conditional, so each region encapsulates its own responsive behavior.

### 4. Evolve navigation across form factors

The recurring navigation ladder is: **mobile → bottom navigation (or hamburger drawer); medium/tablet → icon-only navigation rail; desktop → full labeled sidebar**, with an optional collapsed-rail state on desktop. Spotube implements the full ladder in one widget — hidden on mobile, `NavigationRail` (icons) below `lgAndUp`, `NavigationSidebar` (labels + brand) at `lgAndUp`, with the content as a second `Expanded` pane:
```dart
Row(children: [
  Column(children: [ Expanded(child: mediaQuery.lgAndUp ? NavigationSidebar(...) : NavigationRail(...)) ]),
  const VerticalDivider(),
  Expanded(child: child),   // detail/content pane
]);
```

Model sidebar presence/width as its own concern, ideally **orthogonal to the mobile/desktop axis**. InvoiceNinja's `AppSidebarMode { float, visible, collapse }` is the cleanest version: `float` → hamburger drawer, `visible` → fixed sidebar, `collapse` → 65px icon rail — independent of `AppLayout`, so a desktop user can collapse to a rail without "becoming mobile." AppFlowy adds width-driven automation on top: below `tabletLandscape` (1024) the sidebar auto-hides, below `tabletPortrait` (768) it renders as a drawer, unless the user collapsed it manually (a `hasCollapsedMenuManually` guard so automation never fights the user). The anti-pattern is forcing one platform's navigation everywhere — a bottom-nav stranded on a wide desktop, or a dense sidebar crammed onto a phone.

### 5. Use split / master-detail views on wide screens, collapse on mobile

Productivity and admin apps should exploit horizontal space with **two-pane master-detail** that collapses to single-pane navigation on mobile. Two implementations recur:

- **Flex-ratio panes** (InvoiceNinja). List and detail coexist in a `Row` with flex weights, and the list reclaims the full width when nothing is selected — smoother than a hard one-pane/two-pane swap:
  ```dart
  const previewFlex = 2; int listFlex = 3;
  if ((prefState.isModuleTable || mainRoute == '/task') && !isPreviewShown) listFlex = 5;
  ```
- **Sidebar-as-detail-frame** (Spotube): the same `Row` that holds the nav rail/sidebar puts the routed content in the trailing `Expanded`, so navigation and detail are one composition.

On mobile, the detail becomes a pushed route rather than a pane, preserving context via normal navigation. The anti-patterns: collapsing a desktop two-pane workflow into a cramped single column unnecessarily (wasting desktop space), or conversely trying to show two full panes on a phone. Decide the pane behavior per breakpoint and let nothing-selected states reflow gracefully.

### 6. Adapt components and information density, don't just reflow boxes

Responsiveness is also about **what** is shown, not only where. Recurring component adaptations:

- **Tables ↔ lists**: model the choice explicitly (InvoiceNinja's `ModuleLayout { list, table }` with `isModuleTable`) rather than ad-hoc width checks at each table; desktop gets dense `DataTable`s, mobile gets cards/tiles.
- **Forms**: single column on mobile, multi-column or full-screen editor on desktop. InvoiceNinja's `isEditorFullScreen(entityType)` returns `false` on mobile and lets desktop users opt per-entity into a sidebar vs. full-width editor (`useSidebarEditor` map) — a clean per-screen override on top of the global mode.
- **Grids**: compute `crossAxisCount` from the breakpoint, not a magic constant.
- **Labels and chrome**: hide labels on a collapsed rail (`label: lgAndUp ? Text(title) : null`), show desktop-only affordances (multi-select checkboxes, command palette) behind a breakpoint/platform check.

Drive density from the **theme's spacing/typography tokens** (see `THEME_SYSTEM_SKILLS`) so "comfortable on desktop, compact on mobile" is a token choice, not bespoke padding. The principle: preserve critical content and information hierarchy at every size; use progressive disclosure (collapse secondary panels, move filters into a drawer) rather than either overcrowding mobile or wasting desktop.

### 7. Make panel resize/collapse stateful and persistent

When desktop users can resize or collapse panels, treat those as **persisted preferences**, not ephemeral widget state. AppFlowy's resizable sidebar is the model: a `SidebarResizer` (a `MouseRegion` + `GestureDetector`) dispatches drag deltas to a bloc, the offset is **clamped** to a sane range and **saved** to appearance settings on drag-end, and the initial width is seeded from the saved value so it survives restarts:
```dart
editPanelResized: (e) => emit(state.copyWith(
    resizeOffset: (state.resizeStart + e.offset).clamp(0, 200).toDouble())),
editPanelResizeEnd: (e) => _appearanceSettingsCubit.saveMenuOffset(state.resizeOffset),
```
Collapsed/visible state is likewise persisted. Toggle animation durations by interaction (instant while dragging, eased on programmatic slide) so resizing feels direct. The anti-pattern is panel state that resets on every launch, forcing users to re-tune their workspace each session.

### 8. Optimize per platform where workflows genuinely differ

Match the UX to the form factor's strengths: **desktop-first productivity** (multi-pane, dense tables, keyboard/command palette, resizable workspace), **mobile-first simplicity** (single column, bottom nav, pushed detail routes, larger touch targets). AppFlowy gates the command palette to non-mobile and gives desktop a resizable Stack workspace while mobile gets its own scaffold; InvoiceNinja restricts multi-select and sidebar editors to desktop. Use a **platform** signal (not width) for truly platform-specific chrome — desktop title bars/window controls (`kIsDesktop`, `window_manager`), edge-to-edge on Android — and keep it separate from width-based layout. The anti-pattern is identical UX on every platform regardless of context: a desktop that's just a stretched phone, or a phone drowning in desktop density.

### 9. Validate against the scalability and anti-pattern checklist, and emit a design-language profile

Confirm the system favors maintainability (centralized breakpoints, shells own adaptation, components adapt by token), platform expansion, and consistency — then screen for the smells in the Notes. For audits, emit the normalized responsive design-language profile (see Example 3).

## Examples

**Example 1 — Replacing scattered width checks**

Input: "Our screens are full of `if (MediaQuery.of(context).size.width > 600)` and the desktop sidebar logic is copy-pasted in five places. Adding a tablet tier is terrifying."

Output: Centralize first. Define a breakpoint vocabulary in one place (an enum with thresholds plus `*AndUp`/`*AndDown` getters on `MediaQueryData`/`BoxConstraints`) and replace every raw width check with a named getter. Move the sidebar/nav adaptation into the app shell as a single self-adapting widget (bottom-nav on mobile, rail at medium, labeled sidebar at desktop) so feature screens stop making layout decisions. Model sidebar collapse as its own state (`float/visible/collapse`) orthogonal to the breakpoint. Now adding a tablet tier is one threshold and a couple of getter call sites, not a five-file hunt.

**Example 2 — Letting users force a layout in a SaaS portal**

Input: "Tablet users complain our auto-detected 'mobile' layout wastes their screen, but if we just raise the breakpoint, phone landscape breaks."

Output: Switch from layout-as-query to layout-as-state. Sample width once into an `AppLayout { mobile, desktop }` enum, store it in your app state, and read `isMobile/isDesktop` off the stored value everywhere. Seed it from width but let the user override and persist the choice; show a gentle banner when their forced layout disagrees with the viewport. This decouples "what the user wants" from "how wide the window is," fixes the tablet complaint without destabilizing phone landscape, and makes the behavior unit-testable by setting state instead of faking a viewport.

**Example 3 — Emitting a responsive design-language profile for review**

Input: "Summarize this app's responsive architecture."

Output (the profile this skill produces):
```json
{
  "breakpoint_strategy": "centralized",
  "layout_resolution": "state_backed | width_query | hybrid",
  "navigation_adaptation": "bottom_nav_to_rail_to_sidebar",
  "sidebar_model": "float_visible_collapse",
  "split_view": "flex_ratio_master_detail",
  "dashboard_strategy": "adaptive_density",
  "workspace_style": "desktop_productivity",
  "layout_composition": "adaptive_shell | platform_split_trees",
  "panel_persistence": "enabled",
  "platform_support": "mobile_tablet_desktop_web"
}
```
Map each field to evidence (e.g. `layout_resolution: state_backed` ← width sampled once into a stored enum read via `isMobile`) and flag gaps.

## Notes / Constraints

**Normalized architecture summary.** One owner classifies screen width into a small set of named tiers (or a single `AppLayout`). The app decides whether layout is a build-time query of width or a piece of overridable/persisted state (or a hybrid: width-driven structure + a user layout-mode override). An adaptive shell concentrates the form-factor decision, evolving navigation along the bottom-nav → rail → sidebar/drawer ladder and composing master-detail panes (by flex ratio) on wide screens that collapse to pushed routes on mobile. Components adapt their kind and density (table↔list, multi-column↔single-column form) driven by theme tokens, not bespoke padding. Resizable/collapsible panels persist their state. Platform-specific chrome keys off a platform signal kept separate from width. Either one adaptive shell or split desktop/mobile trees, chosen by how much the UX genuinely diverges.

**Convention quick-reference.**
- *Breakpoints:* one owner; 3–5 named tiers; ergonomic `*AndUp`/`*AndDown` getters on multiple constraint sources (via a shared mixin); "how wide" separated from "what OS".
- *Resolution:* width-query for content; state-backed `AppLayout` when users should override or you need persistence/testability; hybrid via a `LayoutMode` user preference.
- *Shell:* adaptation concentrated in the shell + self-hiding region widgets; platform-split trees only when desktop/mobile UX truly diverge.
- *Navigation:* bottom-nav/drawer (mobile) → icon rail (medium) → labeled sidebar (desktop); sidebar mode (`float/visible/collapse`) orthogonal to the breakpoint; width-auto-collapse guarded against fighting manual user choice.
- *Split views:* flex-ratio master-detail on wide screens, list reflows when nothing selected; pushed detail routes on mobile.
- *Components/density:* explicit table↔list and full-screen↔sidebar form modes; grid `crossAxisCount` from breakpoint; labels/affordances gated by tier; density from theme tokens.
- *Panels:* resize/collapse state clamped, persisted, restored; interaction-aware animation.
- *Platform:* desktop-productivity vs mobile-simplicity; platform-specific chrome off `kIsDesktop`/platform, not width.

**Design-language profile.** This skill can emit a normalized JSON profile (see Example 3) capturing `breakpoint_strategy`, `layout_resolution`, `navigation_adaptation`, `sidebar_model`, `split_view`, `dashboard_strategy`, `workspace_style`, `layout_composition`, `panel_persistence`, and `platform_support` — for auditing an app or comparing systems.

**Common responsive-layout anti-patterns (all observed in real code — avoid or flag in review).**
- *Scattered width checks:* raw `MediaQuery…width > N` duplicated across widgets — the baseline failure centralized breakpoints exist to prevent.
- *Copy-pasted breakpoint logic:* the same `is*`/`*AndUp` getters pasted across several extensions with no shared mixin (Spotube `constrains.dart`).
- *Stateful breakpoint hook overhead:* a `useBreakpoints()` hook holding unnecessary state — Spotube deliberately removed theirs in favor of cheap extension getters ("clogs up memory"); prefer pure reads.
- *Duplicated platform trees:* fully parallel `desktop/` and `mobile/` presentation code that duplicates scaffolds/pages (AppFlowy) — powerful but high-maintenance; justify the divergence.
- *Mobile sizes smuggled into desktop classes:* `m`-prefixed mobile constants inside desktop-named size classes (AppFlowy `HomeSpaceViewSizes.mViewHeight`) instead of a clear mobile token set.
- *Imperative Stack layout:* absolutely `.positioned(...)` panels with manual offsets instead of declarative `Row`/`Flexible`/`LayoutBuilder` (AppFlowy desktop home) — gives fine control but is brittle to change.
- *Layout helpers duplicated in two homes:* the same `isMobile/isDesktop` as both free functions and model getters (InvoiceNinja) — pick one source.
- *Giant per-entity layout switches:* a hand-maintained `switch` over every entity type repeated across list/edit/view builders (InvoiceNinja `main_screen.dart`) — easy to drift; prefer typed dispatch.
- *One platform's UX forced everywhere:* bottom-nav stranded on desktop, dense sidebar on a phone, or a desktop that's just a stretched phone — adaptation that ignores context.
- *Ephemeral panel state:* resizable/collapsible panels that reset every launch.

**Conceptual definition.** Responsive layout is the **adaptation layer** of a Flutter app: the single owned system that classifies screen size and platform, decides whether layout is a query or overridable state, and reshapes the app shell, navigation, panes, components, and density to fit mobile, tablet, desktop, and web. Its purpose is to deliver a **context-appropriate UX on every form factor from one codebase** — desktop productivity, mobile simplicity, graceful tablet/web in between — while concentrating adaptation decisions so the layout can evolve and new platforms can be added without scattering width checks across the app.

**Limits.** These conventions are distilled from three apps plus the established design of Flutter's adaptive widgets; they are defaults and tradeoffs, not laws. A single-form-factor app needs none of this; a content app may need only a breakpoint vocabulary; a SaaS portal benefits from the full state-backed, persisted, master-detail treatment. Specifics are Flutter/Dart-bound (`MediaQuery`, `LayoutBuilder`, `NavigationRail`, `universal_platform`, Bloc/Riverpod/Redux, `shadcn_flutter`, `styled_widget`); translate the principles — centralized classification, deliberate query-vs-state, shell-owned adaptation, navigation/pane evolution, persisted panels — rather than transplanting any one app's code. Integrates with `NAVIGATION_SYSTEM_SKILLS` (the adapted navigation), `THEME_SYSTEM_SKILLS` (density tokens), `DASHBOARD_UX_SKILLS` / `CRUD_ADMIN_PORTAL_SKILLS` (what's being laid out), and `STATE_HANDLING_UX_SKILLS` (layout-as-state).

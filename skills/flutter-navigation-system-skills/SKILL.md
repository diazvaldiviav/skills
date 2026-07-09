---
name: flutter-navigation-system-skills
description: >
  Canonical reference for designing scalable, application-wide navigation
  architecture in production-grade Flutter apps. Use whenever the user is
  building or restructuring routing for a multi-feature Flutter application:
  setting up go_router/auto_route, shell routes, nested navigation, persistent
  sidebar/bottom-nav shells, responsive desktop/mobile route adaptation, deep
  linking, URL synchronization, route guards, authenticated/session-aware
  flows, feature-owned route modules, route transitions, or navigation state
  persistence. Triggers include "routing", "go_router", "auto_route",
  "ShellRoute", "StatefulShellRoute", "deep linking", "route guard",
  "redirect", "nested navigation", "sidebar navigation", "bottom navigation",
  "navigation architecture", "app shell", "protected routes", or
  "navigation not scaling" in a Flutter context. Patterns are extracted from
  Spotube (go_router + StatefulShellRoute), AppFlowy (router as a GetIt
  singleton, feature-first), and InvoiceNinja (state-driven navigation).
  Do NOT use for: beginner Navigator.push tutorials, single-screen demos,
  toy tab bars, isolated routing snippets, non-Flutter routing (React Router,
  Next.js), or pure backend/API work.
license: Complete terms in LICENSE.txt
---

# Navigation System Skills (Flutter)

The canonical orchestration layer for app-wide navigation in scalable Flutter
applications. Navigation is the spine that connects auth, dashboards, CRUD
workflows, and responsive layouts — this skill encodes the recurring,
production-proven conventions so route structure stays predictable and modular
as the app grows from a handful of screens to dozens of features.

## When to use this skill

- Setting up or restructuring **routing for a multi-feature Flutter app** (SaaS dashboard, productivity tool, admin portal).
- Choosing and configuring **go_router or auto_route** at scale, including typed routes and code generation.
- Building **persistent app shells** (sidebar + bottom nav) with per-tab/per-branch state preservation.
- Adding **deep linking, URL synchronization, or browser-history integration**.
- Implementing **route guards / redirects** for authenticated, onboarding, or role-based flows.
- Making navigation **responsive** — adapting the same route tree from desktop rail to mobile bottom nav.
- Letting **features own their own routes** so new modules plug in without touching a monolithic router.
- Diagnosing "**navigation doesn't scale**" symptoms: duplicated nav logic, tangled back-stacks, lost tab state.

## When NOT to use this skill

- Beginner `Navigator.push` / `Navigator.pop` tutorials or single-screen demos.
- Toy tab bars or isolated routing snippets with no app-wide structure.
- A one-off modal or dialog that doesn't belong in the route tree.
- Non-Flutter routing stacks (React Router, Next.js, Vue Router, native iOS/Android).
- Pure backend/API/deep-link *server* configuration unrelated to the Flutter route tree.

## Instructions

Apply these conventions in order. Each is a decision template — choose the
named pattern that fits the requirement rather than improvising per screen.

### 1. Establish one centralized, typed route tree

1. Adopt a **declarative router** (`go_router` or `auto_route`) over imperative `Navigator` calls — every screen gets a distinct URL path, which is what makes deep linking, web URLs, and history "free."
2. Define a **single root router** as the source of truth, but compose it from **feature-owned route lists** (each feature exports its `List<RouteBase>`/`AutoRoute` definitions). The root aggregates; it does not redefine.
3. Use **typed routes / path constants** (go_router's `TypedGoRoute` or auto_route codegen) so route names and params are compiler-checked, not stringly-typed.
4. Establish **path conventions** early: `/entity`, `/entity/:id`, `/entity/:id/edit`, `/settings/:section`. Keep them RESTful and stable so URLs are shareable and predictable.
5. Make the router accessible **without `BuildContext`** by registering it as a DI singleton (AppFlowy uses `GetIt`) — this lets blocs/services trigger navigation from side effects.

### 2. Use shell routes for persistent app chrome

1. Wrap the primary navigation surface (sidebar, bottom nav, top rail) in a **`ShellRoute`** so chrome persists and only the inner content swaps on route change — never rebuild the shell per route.
2. For multi-tab apps where **each tab keeps its own back-stack and scroll/state**, use **`StatefulShellRoute.indexedStack`** (Spotube's pattern) — each branch is an independent Navigator preserved across tab switches.
3. Reserve **nested child Navigators** for genuinely nested workspaces (a detail panel with its own sub-flow), not for every screen — over-nesting makes back behavior unpredictable.
4. Keep **shell selection driven by the current route** (derive the active tab from the location), so deep links land on the correct tab with correct highlighting.

### 3. Make navigation responsive

1. Drive layout from a **breakpoint strategy** (`desktop ≥ 1024`, `tablet 600–1023`, `mobile < 600`) inside the shell builder — the same route tree renders a **persistent collapsible sidebar/NavigationRail on desktop** and a **BottomNavigationBar on mobile**.
2. Swap **navigation containers, not routes**: the child route content stays identical across form factors; only the shell chrome adapts. This avoids divergent route trees per platform.
3. On desktop, prefer **master–detail (list + detail) within a branch**; on mobile, collapse to **push navigation** (list → detail) inside the same branch.

### 4. Guard authenticated and permissioned flows centrally

1. Put auth logic in a **single `redirect` callback** (go_router) or **global route guard** (auto_route), not scattered per screen — it inspects session/role and redirects unauthenticated users to `/login`, onboarding-incomplete users to `/onboarding`, etc.
2. **Capture the intended destination** on redirect (e.g. `?from=/invoices/42`) and restore it after login — this is deep-link recovery and is essential for shared links and cold starts.
3. Drive redirects from **observable auth state** (`refreshListenable` / bloc stream) so login/logout re-evaluates routes automatically without manual navigation.
4. Express **role/permission boundaries** as guard predicates on route subtrees, keeping permission logic declarative and colocated with the routes it protects.

### 5. Preserve navigation state and sync URLs

1. Use `StatefulShellRoute` branch state (or `IndexedStack`) so **tab stacks, scroll positions, and form state survive switching** — productivity users expect to return exactly where they left off.
2. Keep **URL ⇄ app state in sync**: route params and query strings are the canonical state for the current view, so refresh (web) and deep links reconstruct the screen exactly.
3. Persist **shell-level UI state** (sidebar collapsed/expanded, last active workspace) separately from route state so preferences survive restarts.

### 6. Keep transitions coherent and platform-aware

1. Define a **small set of shared transitions** (platform-adaptive default for pushes, fade/no-transition for tab switches inside a shell, slide-up for modal routes) rather than bespoke animation per screen.
2. Register **modal/overlay routes** (dialogs, side sheets, command palettes) as real routes when they should be deep-linkable or back-dismissible; keep ephemeral popups out of the route tree.

### 7. Add productivity navigation aids

1. Provide **contextual aids for deep hierarchies**: breadcrumbs on desktop, a global **command palette / quick-switcher** for jumping between entities, and predictable back-stack behavior.
2. Surface **navigation counts/state** (active section highlight, badges) derived from the current route so users always know where they are.

### 8. Integrate with app architecture

1. Organize routes **feature-first**: each feature module owns its `routes.dart` (definitions), screens, and the bloc/cubit that backs them; the root router only composes them.
2. Let **navigation be a side effect of state** where appropriate (InvoiceNinja's Redux-driven navigation): blocs/middleware request navigation through the DI-registered router instead of holding `BuildContext`.
3. Treat the router as the **orchestration layer** that ties together auth, dashboard shells, CRUD entity screens, and responsive layouts — it is the one place the whole app's structure is visible.

## Examples

**Example A — persistent shell with per-tab state, responsive**

Input: "Set up navigation for a productivity app with Home, Projects, Settings tabs that keep their own state, working on desktop and mobile."

Expected output (plan):
- `StatefulShellRoute.indexedStack` with three branches (each an independent Navigator).
- Shell builder uses `LayoutBuilder`: `NavigationRail`/collapsible sidebar ≥1024px, `BottomNavigationBar` <600px; active index derived from current location.
- Typed routes per feature: `/projects`, `/projects/:id`; feature-owned route lists composed at root.
- Branch state preserved across tab switches; URLs sync so deep links land on the right tab.

**Example B — authenticated deep-link recovery**

Input: "Users opening a shared `/invoices/42` link while logged out should land there after login."

Expected output: single `redirect` callback reads auth stream via `refreshListenable`; unauthenticated → `/login?from=/invoices/42`; on successful login, restore `from`. Permissioned subtrees guarded by predicates.

**Inferred navigation fingerprint** (emit when summarizing an app's navigation):
```json
{
  "router": "go_router",
  "shell_strategy": "StatefulShellRoute.indexedStack",
  "route_ownership": "feature-owned, root-composed",
  "responsive_strategy": "adaptive shell (rail ↔ bottom nav)",
  "auth_strategy": "centralized redirect + deep-link recovery",
  "state_persistence": "per-branch stacks + URL sync",
  "router_access": "DI singleton (context-free)"
}
```

## Notes / Constraints

- This is a **reference/decision skill**, not a code generator: it prescribes which production navigation pattern to apply, then adapt names to the host codebase.
- Patterns are extracted from real repositories — **Spotube** (`go_router` + `StatefulShellRoute` for persistent shells and per-branch state), **AppFlowy** (router as a `GetIt` singleton, feature-first modular routes), and **InvoiceNinja** (state/Redux-driven navigation). Honor whichever router the target repo already uses; do not mix `go_router` and `auto_route`.
- **Scalability principles** that override stylistic preference: one centralized but feature-composed route tree; typed routes; one ShellRoute for persistent chrome; one central auth redirect; URL as canonical state; per-branch state preservation; router reachable without `BuildContext`.
- Responsive means **swap the shell, not the routes** — never maintain divergent route trees per platform.
- If a request is really a single-screen or `Navigator.push` question, it's out of scope — this skill is for app-wide orchestration.

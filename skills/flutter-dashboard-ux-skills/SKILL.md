---
name: flutter-dashboard-ux-skills
description: >
  Canonical reference for scalable, production-grade dashboard and productivity-workspace UX in Flutter —
  information architecture, layout shells, KPI/metric card systems, data density, filtering, responsive
  adaptation, and dashboard state handling. Use this skill when designing, reviewing, or refactoring a
  data-dense dashboard, analytics screen, KPI/overview surface, operations console, CRM/ERP/SaaS admin home,
  productivity workspace, or management portal in Flutter. Trigger on requests like "design my analytics
  dashboard layout", "lay out KPI cards and charts", "build a productivity workspace shell with a sidebar",
  "make my dashboard responsive desktop-to-mobile", "add date-range/comparison filters to my dashboard",
  "structure a master-detail operations console", or "my dashboard feels cluttered / hard to scan". Do NOT
  use for chart-library mechanics (how to draw a specific chart), isolated single widgets, generic
  navigation-only or CRUD-form-only questions (defer to navigation/CRUD skills), or non-Flutter UI work.
license: Complete terms in LICENSE.txt
---

# Scalable Dashboard & Productivity-Workspace UX for Flutter

This skill encodes recurring dashboard UX, layout, and information-architecture conventions mined from real
Flutter codebases — **AppFlowy** (desktop-first productivity workspace: resizable sidebar + plugin/tab stack
+ secondary split view) and **InvoiceNinja admin-portal** (analytics/operations console: tabbed dashboard,
user-configurable KPI grid, chart panels driven by global filters, master-detail split). Apply it to make
dashboards scannable, information-dense without clutter, responsive, and able to act as the operational hub
of an app. It is an IA and layout framework, not a dashboard tutorial and not about chart libraries.

The two repos represent the two dominant archetypes; name the one you're building before applying patterns:

- **Productivity workspace** (AppFlowy): a persistent navigation shell hosting interchangeable content surfaces. Sidebar + main canvas + optional split/secondary pane + tabs. Entity-focused, low-friction navigation, content is the hero.
- **Analytics / operations console** (InvoiceNinja): a summary-first surface. KPI grid → charts → drill-down lists, all governed by global filters (date range, comparison, currency). Metrics are the hero.

## When to use this skill

- Composing a dashboard/home/overview screen: deciding section order, zones, and what's visible first.
- Designing KPI/metric/summary card systems and reusable dashboard primitives.
- Building a productivity-workspace shell (sidebar + content area + panels/tabs/split views).
- Placing charts and the filter controls (date range, comparison, currency, group-by) that drive them.
- Making a data-dense dashboard responsive across desktop, tablet, and mobile.
- Handling dashboard loading/empty/refresh/partial-data states.
- Wiring dashboard-to-detail (drill-down) and master-detail navigation.
- Reviewing a dashboard for density, hierarchy, or scannability problems.

## When NOT to use this skill

- Chart-library mechanics — how to render a specific bar/line chart, axis config, animation tuning.
- A single isolated widget with no dashboard/IA context.
- Pure navigation-system or pure CRUD-form questions (those belong to the navigation / CRUD-portal skills); use this skill only for the dashboard surface itself, and reference those skills at the boundary.
- Non-Flutter UI work, or backend/data-modeling questions.

## Core conceptual definition

Production dashboard UX rests on five invariants. Use them as the lens for every decision below:

1. **Summary-first information architecture.** The most decision-critical information (KPIs, status, alerts) occupies the top/primary zone and is scannable without scrolling or navigation. Detail and exploration come after.
2. **A stable shell, swappable content.** Navigation chrome (sidebar, tabs, filter header) persists; only the content region changes. This preserves context across tasks and makes the dashboard an operational hub rather than a dead-end page.
3. **Density with grouping, not clutter.** High information density is achieved through consistent spacing scales, card/panel grouping, and a typographic hierarchy — never by cramming. Every metric belongs to a labeled group.
4. **Filters are global and visible.** Exploration controls (date range, comparison, currency, group-by, search) live in a persistent header/toolbar and re-drive the whole surface, not buried per-widget.
5. **Desktop-first, gracefully degrading.** These surfaces optimize for wide screens (multi-column, master-detail), then collapse panels into drawers/tabs and reduce column counts at breakpoints — without hiding critical information.

## Instructions

Follow these steps when designing or reviewing a dashboard. Ordered from shell down to state handling and review.

### 1. Pick the archetype and lay out the shell

Decide workspace vs analytics console (above), then build the appropriate shell:

- **Workspace shell** (AppFlowy): a persistent left **sidebar** + a main **content stack**, optionally an animated **secondary/split pane** on the right and a **tab bar** above content. AppFlowy positions these as animated layers and pushes the main content in by the sidebar/panel widths rather than a naive flex `Row`, which lets panels slide in/out smoothly. The main area hosts interchangeable "plugin" surfaces (document, grid, board) selected from the sidebar.
- **Analytics shell** (InvoiceNinja): a **tabbed scaffold** (e.g. Overview / Activity / Logs) where the primary tab is a scrollable column of panels, with a **floating filter header** overlaid above the scroll area and, on wide screens, a **master-detail `Row`** (content `flex: 3` + detail/list sidebar `flex: 2`).

Keep the shell defined once at the top level; never let individual content screens reinvent the chrome.

### 2. Order content by an explicit, module-gated section list

Drive the dashboard body from an ordered list/enum of sections rather than hand-placed widgets, and gate each by whether its module/feature is enabled (InvoiceNinja's `DashboardSections`):

```dart
final sections = [
  DashboardSections.messages,        // alerts / promos / onboarding nudges
  if (hasTasks && runningTasks != null) DashboardSections.runningTasks,
  DashboardSections.overview,        // KPI grid + combined chart
  if (modules.invoice) DashboardSections.invoices,
  if (modules.payment) DashboardSections.payments,
  // ... one section per enabled entity
];
```

This makes the IA data-driven and scalable: adding a capability adds a section in priority order; disabled modules vanish cleanly. Standard priority: **alerts/onboarding → in-progress work → KPI summary → per-domain detail panels.**

### 3. Build a reusable KPI/metric card system

Render KPIs as a consistent grid of a single card primitive, not bespoke widgets. Each KPI card carries three rows — **label / value / period (or delta)** — centered, with value in the largest type (InvoiceNinja's `StaggeredGrid.count` of `FormCard`s):

```dart
StaggeredGrid.count(
  crossAxisCount: isMobile(context) ? fieldsPerRowMobile : fieldsPerRowDesktop,
  crossAxisSpacing: 8, mainAxisSpacing: 12,
  children: dashboardFields.map((f) => FormCard(children: [
    Text(label(f), style: textTheme.titleMedium, textAlign: TextAlign.center),
    Text(formatValue(f), style: textTheme.headlineSmall, textAlign: TextAlign.center),
    Text(period(f), style: textTheme.bodySmall, textAlign: TextAlign.center),
  ])).toList(),
);
```

Make the KPI set **user-configurable** for power-user surfaces: store the fields as a reorderable list (a settings dialog with a `ReorderableListView` to add/remove/reorder, plus a "fields per row" control). Group available metrics by entity type so the picker is navigable. Format by type — currency, integer count, or duration — and label each with its period (current/previous/total) and calculation (sum/average/count).

### 4. Place charts as panels governed by global filters

Treat each chart as a self-contained **panel** (one per domain) plus optionally one combined overview panel. The chart library is irrelevant here — what matters is placement and control:

- Put charts **below** the KPI summary, one domain per panel, each titled.
- Drive every panel from a single **filter header**, not per-chart controls: a date-range picker, previous/next period offset arrows, a compare-to-previous toggle (renders a muted "previous" series), and width-gated dropdowns for group-by (day/month/year), gross/net, and currency.
- Cache each panel's built chart against its data so re-renders preserve user selection.
- Compute the "previous period" by rebuilding the same query with `offset + 1` — comparison is a derived dataset, not a separate code path.

### 5. Manage density with a spacing scale and grouping

Centralize sizing in a design-token file and reuse it everywhere (AppFlowy's `HomeSizes`/`HomeSpaceViewSizes`: sidebar min width 268, top bar 44, panel 400, row heights). Conventions:

- Group related metrics into cards/panels with consistent padding (`EdgeInsets`), inter-card spacing (`crossAxisSpacing`/`mainAxisSpacing`), and a small set of corner radii.
- Establish a typographic hierarchy: section title > card label > value > sublabel — and apply it uniformly so scanning is predictable.
- Increase touch-target sizes on mobile via dedicated tokens (AppFlowy's `m`-prefixed constants: row height 30 desktop → 48 mobile) rather than ad-hoc tweaks.

High density is fine when grouping and the spacing scale carry the structure; wasted space and inconsistent card styles are the actual smells.

### 6. Support workspace navigation, tabs, and split views

For workspace archetypes, give users multi-context efficiency:

- **Tabs** over the content area (AppFlowy's `TabsBloc` with select/close/pin; pinned tabs sort first and resist closing) so multiple entities stay open.
- A **secondary/split pane** for side-by-side reference (AppFlowy's resizable `SecondaryView` at ~3/7 width, min ~450, with its own top bar and close/expand) — useful for "peek" or comparison without losing the primary context.
- **Sidebar-to-content** wiring: selecting a tree item opens it in the active tab (dedupe if already open), expands ancestors to reveal it, and persists the latest-open view so the app restores context on relaunch.

### 7. Wire drill-down and master-detail navigation

The dashboard is a hub: every summary should drill into its detail.

- **Chart/KPI drill-down**: tapping a data point cross-navigates to the matching detail list and selects the underlying entities behind that point (InvoiceNinja animates the side tab controller to the entity and pushes the selection).
- **Master-detail on wide screens**: split content `flex: 3` + a bordered detail/list pane `flex: 2`; collapse the detail pane to a separate route/drawer on narrow screens.
- **Global search as exploration escape hatch**: a filter field in the app bar that, when non-empty, replaces the dashboard body with a flat cross-entity result list (icon + title + matched subtitle + chevron), each row tapping through to the entity.

Keep the heavy list/detail mechanics in the navigation/CRUD layer; the dashboard just hands off context.

### 8. Handle dashboard-specific states: loading, partial, empty, refresh

Operational continuity matters more than a single global spinner:

- **Gate on static/reference data** with one full-screen `LoadingIndicator` only until the shell can render; after that, prefer per-panel loading.
- **Per-panel loading** with a card-style spinner, and render a panel as soon as *any* cached data exists (`isLoaded || entityList.isNotEmpty`) so cached dashboards aren't blank on refresh.
- **Inline activity** for background refresh/save: an overlaid `LinearProgressIndicator` on top of the existing content, not a blocking overlay.
- **Pull-to-refresh** (`RefreshIndicator`) per tab/surface.
- **Contextual empty/onboarding states**: render the empty zone as actionable cards (AppFlowy's `BlankPage` default surface; InvoiceNinja's dismissible "add a payment gateway" nudge in the messages section) rather than a blank screen.

### 9. Adapt responsively, desktop-first

Optimize for wide screens, then degrade by collapsing — not by hiding critical data:

- Use clear helpers/breakpoints (`isDesktop`/`isMobile`, plus a `LayoutBuilder` width threshold like `isWide = maxWidth > 500`).
- **Sidebars/panels → drawers** below a tablet breakpoint (AppFlowy turns the docked sidebar into a `menuIsDrawer` below `tabletPortrait`); **master-detail `Row` → single column**.
- **Tabs relocate**: inline in the app bar on desktop, moved to the app-bar bottom (and made scrollable) on mobile, sometimes absorbing the detail sidebars as extra mobile tabs.
- **Reduce KPI columns and inline filter controls** on narrow widths (fold group-by/currency/tax into the settings dialog), keeping the date range always visible.

### 10. Review for dashboard UX smells

When auditing, flag these and prescribe the fix:

| Smell | Fix |
| --- | --- |
| Key metrics below the fold or behind navigation | Summary-first zone; KPI grid before charts/detail (Steps 2–3) |
| Hand-placed, reordered-by-editing sections | Ordered, module-gated section list (Step 2) |
| Inconsistent / bespoke KPI cards | One card primitive, label/value/period, shared grid (Step 3) |
| Per-chart filter controls, or hidden filters | Single persistent filter header re-driving the surface (Step 4) |
| Clutter / wasted space / ad-hoc spacing | Centralized spacing-token file + card grouping + type hierarchy (Step 5) |
| Navigation that loses context (full-page swaps) | Persistent shell + tabs + split view (Steps 1, 6) |
| Summaries that don't drill down | Chart/KPI tap → detail list + entity selection (Step 7) |
| Whole-screen spinner on every refresh; blank on reload | Per-panel loading, render from cache, inline progress bar (Step 8) |
| Layout breaks or hides data on mobile | Desktop-first with drawer/column collapse, never data hiding (Step 9) |
| Chrome reinvented per screen | Define shell once at top level (Step 1) |

## Examples

**Example 1 — Laying out an analytics dashboard (input → output)**

Input: "I'm building a SaaS billing dashboard. I have revenue, outstanding, active subscriptions, churn, plus monthly revenue and payments charts. How should I lay it out?"

Output: Recommend a summary-first analytics shell: a filter header pinned at top (date range + prev/next offset + compare-to-previous + currency), then a KPI grid of uniform label/value/period cards (revenue, outstanding, active subs, churn — formatted as currency/count/percent), then one chart panel per domain (revenue, payments) below, each titled and driven by the same header. Make the KPI set user-configurable via a settings dialog with a reorderable list. On wide screens add a master-detail split so clicking a chart point drills into the underlying invoices; collapse to single column with fewer KPI columns on mobile.

**Example 2 — Designing a workspace shell (input → output)**

Input: "My note-taking app's home is just a list that pushes a full-screen editor. It feels clunky when jumping between notes."

Output: Diagnose the context-loss smell (full-page swaps). Recommend a workspace shell: a persistent resizable sidebar (workspace switcher → favorites → folder/space tree → trash/settings footer) beside a content area that hosts the editor, with a tab bar so multiple notes stay open and pinnable, and an optional secondary split pane for side-by-side reference. Wire sidebar selection to open/dedupe a tab, expand ancestors, and persist the latest-open note for restore on relaunch. Below a tablet breakpoint, collapse the sidebar into a drawer.

**Example 3 — Dashboard state review (input → output)**

Input: "Every time my ops dashboard refreshes it shows a full-screen spinner and everything flashes."

Output: Prescribe operational-continuity state handling: gate the full-screen spinner only on first load of reference data; give each panel its own card-style loader that renders as soon as cached data exists (`isLoaded || list.isNotEmpty`) so refresh doesn't blank the screen; show background refresh as an overlaid `LinearProgressIndicator` above existing content; and use `RefreshIndicator` for explicit pull-to-refresh. Result: the dashboard stays readable during refresh instead of flashing.

## Notes / Constraints

- This is an **IA, layout, and UX framework**, not a tutorial and not about chart libraries. Do not output chart-drawing code, axis/animation config, or "how to install a charting package."
- This skill overlaps with navigation, CRUD-admin, and state-handling skills. Stay in the dashboard lane: shell composition, IA, KPI/density, filters, drill-down hand-off. At the boundary, defer list/detail mechanics and routing to those skills rather than duplicating them.
- Patterns are extracted from real repos: AppFlowy (`frontend/appflowy_flutter/lib/workspace/presentation/home/` — `desktop_home_screen.dart`, `home_stack.dart`, `home_layout.dart`, `home_sizes.dart`, `menu/sidebar/sidebar.dart`, `application/tabs/tabs_bloc.dart`) and InvoiceNinja admin-portal (`lib/ui/dashboard/dashboard_screen.dart`, `dashboard_panels.dart`).
- The two archetypes are guidance, not a straitjacket — real apps blend them (a workspace can host an analytics tab; a console can have a workspace-style sidebar). Name the dominant archetype, then borrow.
- Centralize design tokens (spacing, sizes, radii, breakpoints) in one file and reuse; per-screen literals are the most common source of dashboard inconsistency at scale.
- Assumes Flutter with a state-management layer (Bloc/Redux/Riverpod). Desktop-first responsive guidance assumes the dashboard targets wide screens as a primary surface.

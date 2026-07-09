---
name: flutter-crud-admin-portal-skills
description: >
  Canonical reference for building scalable, production-grade Flutter admin
  portals, SaaS dashboards, and business CRUD systems. Use when the user is
  designing or implementing multi-entity management software in Flutter:
  admin dashboards, entity list/detail/edit screens, data tables with
  filtering/sorting/pagination, bulk actions, settings panels, sidebar
  navigation, responsive desktop-first business UX, or async state handling
  (loading/empty/error/optimistic). Triggers include "admin portal",
  "dashboard", "CRUD", "entity management", "data table", "settings screen",
  "bulk actions", "SaaS UI", "back-office", "internal tool", "productivity
  app" in a Flutter context. Patterns are extracted from InvoiceNinja
  (flutter_redux, BaseEntity model, EntityType/EntityAction enums) and
  AppFlowy-style feature-first Clean Architecture with Bloc/Cubit.
  Do NOT use for: beginner CRUD tutorials, toy todo apps, single isolated
  widgets, marketing/landing pages, mobile-only consumer apps with no
  management surface, or non-Flutter web admin frameworks.
license: Complete terms in LICENSE.txt
---

# CRUD & Admin Portal Skills (Flutter)

The canonical intelligence layer for building scalable business admin portals
and CRUD workflows in Flutter. It encodes recurring, production-proven
conventions so a new entity, screen, or dashboard can be built consistently
instead of reinvented each time.

## When to use this skill

- Building or extending a Flutter **admin dashboard, SaaS portal, back-office, or internal management tool**.
- Adding a new **managed entity** (list → detail → create/edit → delete/archive) to an existing portal.
- Designing **data tables** with sorting, filtering, search, pagination/infinite scroll, multi-select, or bulk actions.
- Designing **settings / preferences / account / configuration** screens with grouped sections and validation.
- Designing **responsive admin layouts** that adapt a sidebar + detail workspace from desktop to mobile.
- Standardizing **async UX states** (loading, empty, error, retry, optimistic update, save/sync indicators).
- Deciding how CRUD UX should **integrate with architecture** (state management, repositories, entity modules).

## When NOT to use this skill

- Beginner CRUD tutorials, toy todo apps, or "hello world" form demos.
- A single isolated widget with no surrounding management context.
- Consumer marketing pages, landing pages, onboarding flows, or content sites.
- Mobile-only consumer apps that have no entity-management or back-office surface.
- Non-Flutter stacks (React admin frameworks, Django admin, Retool, etc.).
- Pure data/back-end work with no UX layer.

## Instructions

Apply the conventions below in order. Each section is a decision template:
pick the named pattern that matches the requirement rather than improvising.

### 1. Establish the dashboard layout shell first

1. Use a **persistent sidebar + detail workspace** as the default shell. Left rail = primary entity navigation; center/right = the active entity list or detail.
2. Make the sidebar **collapsible** and drive its state from app/UI state (not local widget state) so it survives navigation and persists across sessions.
3. Define a **layout breakpoint strategy** up front, e.g. `desktop ≥ 1024`, `tablet 600–1023`, `mobile < 600`. Build a single `ResponsiveLayout`/`LayoutBuilder` widget that the whole portal routes through.
4. Keep **navigation predictable**: the same entity always lives in the same rail position; never reorder by recency. Optimize for power-user muscle memory.
5. For multi-record context, prefer **master–detail (list + detail panel)** on desktop; collapse to **stacked navigation (list → push detail)** on mobile.

### 2. Standardize the CRUD workflow per entity

1. Model every managed entity on a shared **`BaseEntity`** abstraction exposing common lifecycle: `id`, `isActive`, `isArchived`, `isDeleted`, `archive()`, `restore()`, `delete()`. (InvoiceNinja pattern.)
2. Represent entity kinds and operations with **enums** — `EntityType` and `EntityAction` (view/edit/archive/restore/delete/clone) — so list/detail UIs render actions generically from one switch.
3. Give every entity the same **screen quartet**: `EntityListScreen`, `EntityViewScreen` (read), `EntityEditScreen` (create+edit unified), and a `ViewModel`/state slice binding them to the store.
4. Treat **create and edit as one form** seeded by an empty vs. fetched entity. Do not build separate create and edit screens.
5. Use **soft delete / archive + restore** as the default destructive action; reserve hard delete for explicit confirm flows. Surface state filters (active / archived / deleted) on the list.
6. Make destructive and bulk actions **optimistic with undo** where possible (snackbar "Archived — Undo") instead of blocking confirmation dialogs for low-risk operations.

### 3. Build tables and lists for density and scale

1. Default list pattern: **filter-first management** — a search box + filter chips/dropdowns above a sorted, paginated table or list.
2. Support **column sorting**, **multi-field filtering**, and **free-text search** driven by a single list-state object (sort field, sort dir, filters, search term, page).
3. For large datasets use **server-side pagination or infinite scroll with virtualization** (`ListView.builder` / lazy data tables); never load tens of thousands of rows into memory.
4. Add **multi-select + a contextual bulk-action bar** that appears when ≥1 row is selected (archive, delete, export, assign).
5. Manage **density responsively**: full data table on desktop; condensed card/list rows on mobile that surface only the 2–3 most important fields plus an overflow menu.

### 4. Organize forms and settings

1. Group form fields into **labeled sections / cards**; use **progressive disclosure** (expandable advanced sections) to keep the primary path short.
2. Validate **inline and on blur**, with field-level messages; block submit only on hard errors and keep a persistent save/validation summary for long forms.
3. Structure **settings** as a sidebar of categories (Account, Company, Localization, Notifications, Integrations, Billing) → a detail panel per category — the same master–detail pattern as entities.
4. Support **draft/dirty state**: track unsaved changes, warn on navigation away, and offer explicit Save / Cancel.

### 5. Optimize for productivity (power users)

1. Provide **contextual row actions** (hover/overflow menu) and a global **command/quick-create** affordance for frequent entities.
2. Minimize navigation friction: support **entity switching** without losing list context (keep filters/scroll position), and **keyboard shortcuts** for save, new, search where feasible.
3. Surface **counts and status at a glance** (badges on nav, summary cards on the dashboard home) so users orient before drilling in.

### 6. Handle every async state explicitly

1. Render the **full state matrix** for every list and detail: loading (skeletons, not spinners, for tables), empty (with a primary CTA), error (with retry), and loaded.
2. Use **optimistic updates** for edits/archives and reconcile on server response; show a **non-blocking save/sync indicator** rather than freezing the UI.
3. Never leave a blank screen — an unhandled state is a bug.

### 7. Integrate with architecture

1. Pick one state system and apply it uniformly: **Redux/flutter_redux** (InvoiceNinja: middleware for side effects, reducers per entity slice, store split into `data` / `UI` / `auth` for selective persistence) **or** **Bloc/Cubit over a repository layer** (AppFlowy-style feature-first Clean Architecture).
2. Organize code **feature-first**: each entity/feature owns its `presentation` (screens + bloc/viewmodel), `domain` (entity + use cases), and `data` (repository + data sources).
3. Route all I/O through a **repository per domain**; UI talks to state/bloc, bloc talks to repository, repository talks to API/local DB. Keep CRUD UX decoupled from transport.
4. Persist **UI state separately from data state** so preferences (sidebar, filters, theme) survive without persisting large record sets.

## Examples

**Example A — adding a new "Vendors" entity to an existing portal**

Input: "Add vendor management to the admin app."

Expected output (plan the agent should produce):
- `Vendor extends BaseEntity`; register `EntityType.vendor`; reuse `EntityAction` set.
- `VendorListScreen` (filter-first table: search + status chips, sortable columns, pagination, multi-select bulk bar) → `VendorViewScreen` → unified `VendorEditScreen`.
- Reducer/Cubit slice + `VendorRepository`; sidebar entry placed in fixed alphabetical/group position.
- Soft archive + restore as default delete; optimistic update with undo snackbar.
- Full state matrix (skeleton / empty-with-CTA / error-retry / loaded), responsive desktop table → mobile cards.

**Example B — settings screen**

Input: "Build a settings area for company config."

Expected output: master–detail settings shell (category rail → detail panel), grouped section cards, inline validation, dirty-state guard with Save/Cancel, advanced options behind progressive disclosure.

**Inferred design-system fingerprint** (emit this profile when summarizing a portal):
```json
{
  "design_language": "enterprise productivity SaaS",
  "navigation_pattern": "sidebar + detail workspace",
  "crud_density": "high",
  "interaction_style": "desktop productivity",
  "responsive_strategy": "adaptive sidebar",
  "table_strategy": "filter-first management",
  "workspace_style": "multi-panel"
}
```

## Notes / Constraints

- This is a **reference/decision skill**, not a code generator: it prescribes which production pattern to apply, not a copy-paste implementation. Adapt names to the host codebase.
- Patterns are extracted from real repositories — **InvoiceNinja** (`flutter_redux`, `BaseEntity`, `EntityType`/`EntityAction`, split persisted store) and **AppFlowy-style feature-first Clean Architecture with Bloc/Cubit + repositories**. Honor whichever state system the target repo already uses; do not mix paradigms.
- **Scalability principles** that override stylistic preference: one shared entity abstraction; one list-state object per table; server-side paging for large data; UI state persisted separately from data; soft-delete by default; every async state handled.
- Desktop-first, but **never desktop-only** — always specify the mobile collapse for sidebar, table, and master–detail.
- If a request actually mixes several unrelated purposes (e.g. "admin portal + marketing site + chat app"), split it: this skill covers only the admin/CRUD surface.

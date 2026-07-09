---
name: flutter-state-handling-ux-skills
description: >
  Canonical reference for production-grade asynchronous UI state handling in
  Flutter apps. Use whenever the user is designing or implementing how the UI
  behaves while data loads, fails, syncs, refreshes, or is empty: skeleton
  loaders, shimmer, empty/first-run states, inline error + retry, optimistic
  updates with rollback, auto-save and sync indicators, pull-to-refresh and
  background revalidation, offline/local-first UX, and non-blocking async
  transitions. Also use when modeling Bloc/Cubit states for these conditions
  or building reusable loading/empty/error components. Triggers include
  "loading state", "skeleton loader", "shimmer", "empty state", "error
  handling UI", "retry", "optimistic update", "rollback", "auto-save",
  "sync indicator", "pull to refresh", "offline UX", "stale data", "loading
  spinner everywhere", or "the screen flashes/jumps while loading" in a
  Flutter context. Patterns are extracted from AppFlowy (local-first
  optimistic updates, reactive auto-save) and Spotube (media loading,
  skeletons, caching), grounded in sealed Bloc state modeling.
  Do NOT use for: a one-off CircularProgressIndicator, beginner FutureBuilder
  tutorials, generic full-screen loading overlays, non-Flutter frontends, or
  pure backend/sync-engine implementation with no UI concern.
license: Complete terms in LICENSE.txt
---

# State Handling UX Skills (Flutter)

The canonical intelligence layer for resilient, polished async UX in Flutter.
Most of an app's perceived quality lives in the gaps — the moments while data
is loading, failing, saving, or syncing. This skill encodes production-proven
conventions so those moments feel continuous and recoverable instead of
jarring, across every screen and entity.

## When to use this skill

- Designing how a screen behaves across the **full async lifecycle**: loading, empty, error, loaded, refreshing.
- Adding **skeleton/shimmer placeholders**, partial/progressive loading, or content-preserving refresh.
- Designing **empty states** (first-run, empty list/dashboard) that teach and guide rather than dead-end.
- Building **inline error + retry** UX that preserves the user's context instead of fatal dialogs.
- Implementing **optimistic updates** with pending indicators and graceful rollback.
- Designing **auto-save / sync indicators** and unsaved-changes handling for productivity apps.
- Implementing **pull-to-refresh, background revalidation, or stale-while-revalidate** that preserves scroll/state.
- Handling **offline / local-first** UX and reconnect behavior.
- Modeling **Bloc/Cubit states** for these conditions or building reusable async-feedback components.
- Diagnosing "**spinners everywhere / white flashes / layout jumps**" symptoms.

## When NOT to use this skill

- A single one-off `CircularProgressIndicator` or a trivial loading boolean.
- Beginner `FutureBuilder` / "show a spinner" tutorials.
- Generic full-screen blocking loading overlays as the only requirement.
- Non-Flutter frontends (React, SwiftUI, web).
- Pure backend sync-engine or queue implementation with no UI/UX surface.

## Instructions

Apply these conventions per screen and per mutation. Each is a decision
template — pick the named pattern that fits, rather than defaulting to a
spinner.

### 1. Model the full state lifecycle explicitly

1. Represent async UI with a **sealed state set** (Bloc/Cubit), covering every condition: `idle`, `loading`, `empty`, `error`, `loaded` (and `refreshing` when distinct). An unhandled state is a bug — the sealed set forces the UI to address each.
2. Carry **enough data in each state** for the UI to stay continuous: a `refreshing` state should hold the previous data so the screen never blanks during a reload.
3. Keep this state shape **reusable across entities** (a generic `AsyncState<T>` / `DataState<T>`), so loading/empty/error rendering is written once and reused everywhere.

### 2. Loading: preserve structure, avoid blocking

1. Default to **skeleton/shimmer placeholders that mirror the final layout** (same list rows, card shapes), not centered spinners — this prevents layout jumps and signals what's coming.
2. Load **incrementally and per-section**: render the shell and already-cached parts immediately, hydrate the rest progressively. Never show a full-screen blocker for a partial fetch.
3. Reserve **full-screen loaders** for genuine cold starts only; for refreshes and background work, keep the existing content visible with a subtle inline indicator.
4. For long lists, combine **lazy loading (`ListView.builder`) with skeleton rows** at the tail while the next page loads.

### 3. Empty states: teach and offer the next action

1. Treat empty states as **onboarding surfaces**, not error screens: an illustration/icon, a one-line explanation of what lives here, and a **primary call-to-action** (e.g. "Create your first invoice").
2. Distinguish **"empty because new" (educational + CTA)** from **"empty because filtered" (offer to clear filters)** — they need different copy and actions.
3. Never ship a bare "No data" — a dead-end empty state is a missed activation moment.

### 4. Errors: inline, contextual, recoverable

1. Prefer **inline error UI scoped to the failed region** (a card, a list section) over app-wide fatal dialogs, so the rest of the screen stays usable.
2. Always pair an error with a **retry action** and a human-readable message; preserve the user's input/context so retry doesn't lose work.
3. **Differentiate failure types**: transient/network (retry + offline banner), permission (explain + redirect), validation (inline field message). Generic "Something went wrong" is a last resort.
4. Degrade gracefully: when one section fails, show the rest with the failed part isolated.

### 5. Optimistic updates with rollback

1. For high-success mutations (toggle, archive, reorder, like), **apply the change locally and instantly**, then reconcile with the server — the UI should feel immediate.
2. Show a **subtle pending indicator** for in-flight optimistic state, and on failure **roll back to the prior value** with a clear, non-blocking message (snackbar "Couldn't save — Undo/Retry").
3. Keep the **previous value** in state so rollback is exact; handle race conditions by keying mutations to their target.

### 6. Save & sync feedback

1. For editors/forms, prefer **auto-save with a subtle status indicator** ("Saving… / Saved / Offline — will sync") over explicit Save buttons where appropriate (AppFlowy-style continuous persistence).
2. Track **dirty/unsaved state** and warn on navigation away when changes can't be persisted yet.
3. Surface **background sync state** unobtrusively (a small status chip), and queue writes when offline so the user is never blocked (local-first pending-ops queue).

### 7. Refresh & revalidation that preserves continuity

1. Support **pull-to-refresh and background revalidation** that **preserve scroll position and existing content** — reload data underneath, swap in when ready (stale-while-revalidate).
2. Apply **partial/incremental updates** rather than tearing down and rebuilding the whole list on refresh.

### 8. Async transitions: no jarring jumps

1. Keep **layout structure stable across state changes**: the loaded layout and its skeleton should occupy the same space so transitions don't reflow.
2. Use **progressive hydration** on navigation — render the route shell instantly, fill content as it arrives, rather than blocking the transition on a fetch.

### 9. Build it as a reusable design system

1. Factor a **small set of reusable widgets**: `SkeletonList`/`Shimmer`, `EmptyState` (icon + message + CTA slots), `ErrorState` (message + retry slot), and a sync/save indicator — and route every screen through them for consistency.
2. Drive them from the **generic async state** so a new feature gets polished states for free.

### 10. Wire state UX to architecture

1. Let the **repository be the single source of truth**; in local-first apps it reads/writes a local DB and exposes a **reactive stream** the UI watches, so optimistic writes reflect instantly and sync happens in the background.
2. Keep async-UX state in the **bloc/cubit (presentation layer)**, fed by repositories — UI renders states, blocs map repository results/errors into the sealed state set.
3. Combine **caching + optimistic updates** for offline resilience; record local writes in a **pending-ops queue** and reconcile on reconnect.

## Examples

**Example A — list screen, full lifecycle**

Input: "Make the projects list handle loading, errors, and empty nicely."

Expected output (plan):
- Sealed `DataState<List<Project>>`: loading → skeleton rows mirroring the list; empty → illustration + "Create your first project" CTA (vs. "Clear filters" when filtered); error → inline card with message + Retry, preserving any active filters; refreshing → keep current rows visible with a subtle top indicator.
- Reusable `SkeletonList` / `EmptyState` / `ErrorState` widgets; stable layout so no reflow between states.

**Example B — optimistic archive with auto-save editor**

Input: "Archiving should feel instant, and the detail editor should auto-save."

Expected output: archive applies locally immediately + pending indicator; on failure, roll back with "Couldn't archive — Undo" snackbar. Editor auto-saves to local DB (reactive stream → instant UI), status chip shows "Saving…/Saved/Offline", dirty-state guard on exit, writes queued and synced on reconnect.

**Inferred async-UX fingerprint** (emit when summarizing a screen/app):
```json
{
  "loading_strategy": "skeleton-first, layout-preserving",
  "error_strategy": "inline recoverable + retry",
  "empty_state_style": "educational onboarding + CTA",
  "sync_feedback": "subtle productivity indicators",
  "refresh_strategy": "background revalidation, scroll-preserving",
  "optimistic_strategy": "instant local + rollback",
  "transition_style": "non-blocking progressive hydration"
}
```

## Notes / Constraints

- This is a **reference/decision skill**, not a code generator: it prescribes which production async-UX pattern to apply; adapt names to the host codebase.
- Patterns are extracted from real repositories — **AppFlowy** (local-first optimistic updates, reactive auto-save, background sync) and **Spotube** (media loading, skeletons, caching) — grounded in **sealed Bloc/Cubit state modeling**. Honor the target repo's existing state-management approach.
- **Scalability principles** that override stylistic preference: model every async state explicitly (sealed set); preserve layout + content during loading/refresh; errors are inline and recoverable; mutations feel instant via optimism + rollback; build states as reusable widgets driven by a generic async state; repository is the single source of truth.
- The throughline is **continuity and recoverability**: the user should never lose context, never face a dead-end, and rarely be blocked.
- If the request is truly a single spinner or a `FutureBuilder` one-liner, it's out of scope — this skill is for app-wide, production-grade async UX systems.

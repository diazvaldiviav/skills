# Codebase analysis (brownfield mode)

When a repository or code is available, planning without reading it produces a generic
plan disguised as a specific one. The value of this mode is that **every epic, sprint,
and task points to real files**. That requires understanding the terrain first. This
reference explains how to explore it efficiently and how to anchor the plan to concrete
paths.

## Explore before planning (but don't read everything)

You don't need to read the whole repository. You need to build a map sufficient to
anchor the requested work. Work from general to specific:

1. **Tree view.** List the folder structure (2–3 levels) to understand the overall
   organization: monorepo? layer-based separation (Domain/Application/Infra)?
   feature-based? front and back in the same repo?
2. **Entry points.** Locate the app's startup: `Program.cs`/`Startup`, `main.py`,
   `index.ts`/`app.tsx`, `manage.py`, etc. The entry point reveals how the system is
   composed and where dependencies are registered.
3. **Configuration and build.** Look at `*.csproj`/`*.sln`, `package.json`,
   `pyproject.toml`/`requirements.txt`, `appsettings.json`, `.env(.example)`,
   Dockerfile. This tells you the real stack, the dependencies, and how it runs and
   deploys.
4. **Drill down only into the area the work touches.** If the requested work is about
   payments, read the payment files and their immediate neighbors thoroughly; don't read
   the whole app. Sample the relevant slice, not the universe.
5. **Tests and conventions.** Skim the test folder to learn which framework is used and
   what's covered, and detect the conventions (naming, folder structure, dependency
   injection style) so your plan **conforms to the existing code instead of fighting
   it**.

If the repo is very large, explicitly state which part you sampled and what basis you're
planning on, so the user knows the scope of your reading.

## What counts as an "important file"

Important files are the ones that carry architectural weight or that the work hinges on.
This taxonomy helps you identify them:

- **Entry points / composition root** — where the app starts and dependencies are
  registered (`Program.cs`, `main.py`, `index.ts`).
- **Domain models / core entities** — the structures representing the heart of the
  business (aggregates, entities, central types).
- **API surface** — controllers, endpoints, routers: the contract with the outside.
- **Persistence** — `DbContext`, migrations, repositories, schema, data-access layer.
- **Configuration** — `appsettings`, `.env` schema, build/project files.
- **Cross-cutting infrastructure** — authentication, middleware, error handling,
  logging, cache.
- **The files the requested work changes most directly** — even if they're not
  "architectural", they're important for this plan because the change lands in them.

In the plan, it's useful to include a brief **inventory of important files** (path +
one-line role) at the start of the analysis, and then reference those paths from the
epics, stories, and tasks.

## How to anchor plan elements to files

Anchoring is what sets this mode apart. Apply it at all three levels:

- **Epic** → the **main modules/folders** where it lives ("Epic: Billing — lives in
  `src/Payments/` and `src/Billing/`").
- **Story** → the **key files** the story cuts through end-to-end.
- **Task** → the precise list of **files touched** with `[create]` / `[modify]` /
  `[delete]` marks and a one-line note, and additionally each **logical step** names its
  file (see `task-and-step-design.md`).

Recommended format for "Files touched" in a task:

```
Files touched:
- src/Auth/Security/IPasswordHasher.cs      [create]   hash/verify abstraction
- src/Auth/AuthEndpoints.cs                 [modify]   use the hasher in register/login
- src/Program.cs                            [modify]   register the hasher in DI
- tests/Auth/PasswordHasherTests.cs         [create]   round-trip and rejection
```

## Conform to existing conventions

A good brownfield plan respects how the code is already done:

- **Naming and folders** — if the repo uses `FeatureFolders`, don't propose an alien
  layer-based structure; if it uses suffixes like `...Endpoints`/`...Service`, follow
  them.
- **Dependency-injection / composition style** — register things where the repo already
  registers them.
- **Test framework** — write the verification steps in the framework the repo already
  uses (xUnit, pytest, Jest…), not a new one.
- **Existing patterns** — if there's already a pattern (Result<T>, mediator,
  repositories), extend it instead of introducing a competing one without justification.

Detecting and following these conventions makes the plan immediately adoptable, because
the tasks fit into the code as it is, not into an ideal code that doesn't exist.

## When the code contradicts the request

If, on reading the repo, you discover the request clashes with the code's reality (for
example, "add X to the service layer" is requested but there's no such layer, or a
partial implementation of what's asked already exists), **say so in the plan** and
adjust: reuse what already exists, name the partial implementation to complete instead of
duplicating it, and adapt the tasks to the real structure. A plan that ignores what the
code already says is a plan that generates duplicate work and conflicts.

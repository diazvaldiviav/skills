# Task and logical-step design

This is the most important part of the skill. Everything else (epics, sprints,
estimation) is scaffolding to get here: **executable tasks whose micro-plan of steps
lets a human or an agent carry them out without coming back to ask what they mean**.

A user story describes *what* value is delivered. A task describes *how* a part of that
value gets built. Logical steps describe *in what order and with what verification* the
task is executed. When people say a plan "didn't work", it's almost always because it
stopped at the task level ("Implement the login") and never went down to the step level.

## Anatomy of a well-formed task

Every task you produce should have these elements. It's not a template to fill in
mechanically; it's the minimum that makes the task executable.

- **Title** — A concrete verb and a concrete object. "Implement PBKDF2 hashing in
  register and login", not "Password security".
- **Files touched** — The paths the task creates / modifies / deletes. In brownfield
  they're real repo paths; in greenfield they're intended paths with the responsibility
  they'll carry. Mark each as `[create]`, `[modify]`, or `[delete]` with a one-line note
  on the change.
- **Logical steps** — The ordered sequence of the micro-plan (see rules below). It's the
  heart of the task.
- **Acceptance criteria / task DoD** — How you know, observably, that the task is done.
- **Estimate** — Story points or a relative size.
- **Dependencies** — Which other tasks must be done first, if any.

## The rules of a good logical step

A logical step is not just any bullet. It's a unit of work that respects these rules.
Internalize them; they're the difference between a plan that gets executed and one that
gets reinterpreted.

1. **Causal ordering.** Each step must be executable assuming the previous ones are
   done. Dependencies go first. You can't wire a handler to an interface you haven't
   defined, nor write the migration before deciding the schema. If you notice a step
   needs something that appears further down, reorder them. Order *is* information: it
   communicates the critical path within the task.

2. **File-anchored.** Each step says where the change lands. In brownfield, with the
   real path (`src/Auth/Security/Pbkdf2PasswordHasher.cs`). In greenfield, with the
   intended path. A step with no anchor ("set up security") forces whoever executes it
   to guess the location — exactly what the plan should prevent.

3. **Right granularity.** A step roughly equals *one coherent commit of a single idea*:
   big enough to be worth stating, small enough to verify. Not "implement the feature"
   (that's the whole task, not a step) nor "add the import" or "close the brace"
   (noise). Rule of thumb: **3 to 10 steps per task**. Fewer than 3 suggests the task is
   trivial and might merge with another; more than 10 suggests it's two tasks disguised
   as one.

4. **Ends in a verification.** The last steps establish how you know it works: a passing
   test, a concrete manual check, a clean build, a call that returns what's expected. A
   micro-plan with no verification step leaves the task at "I think it's done", which
   isn't a state.

5. **Contract-first for parallelism.** When a step introduces an interface, an API
   contract, a schema, or a shared type, say so explicitly and place it early. That's
   the point that lets other tasks (or other people) move in parallel against the
   contract without waiting for the implementation. Naming the seams is what turns a
   sequential plan into a parallelizable one.

6. **Migration and rollback awareness (brownfield).** When the change touches a
   production system or existing data, include the migration/backfill step and the
   rollback consideration. "Rehash existing passwords on next login" or "idempotent
   migration that can be re-run" aren't details: they're the difference between a safe
   change and one that breaks real users.

7. **Vertical-slice bias.** When you can, order the steps so they produce something
   demoable end-to-end as early as possible, instead of completing an entire horizontal
   layer before touching the next. A thin path that works from start to finish surfaces
   integration problems early.

## Granularity heuristic (when to split)

- Does the task have **more than ~10 steps**, or do the steps jump between unrelated
  domains (e.g. UI + DB schema + third-party integration)? → It's several tasks. Split
  it.
- Does the task have **1 or 2 steps** that are almost the title repeated? → It's too
  small. Merge it with a sibling task or demote it to a simple checklist item.
- Does an individual step hide a big "and" ("implement and test and document")? →
  Separate it; the "and" is almost always a step boundary.

## Worked example — brownfield (real paths)

**Story:** As a registered user, I want my password stored securely so that a database
leak doesn't expose my credentials.

**Task:** Replace the weak password storage with PBKDF2 hashing in register and login.

**Files touched:**
- `src/Auth/Security/IPasswordHasher.cs` `[create]` — hash/verify abstraction.
- `src/Auth/Security/Pbkdf2PasswordHasher.cs` `[create]` — implementation with per-user
  salt and configurable iterations.
- `src/Auth/AuthEndpoints.cs` `[modify]` — use the hasher in `/register` and `/login`.
- `src/Program.cs` `[modify]` — register the hasher in the DI container.
- `tests/Auth/PasswordHasherTests.cs` `[create]` — round-trip and wrong-password
  rejection.

**Logical steps:**
1. Define `IPasswordHasher` in `src/Auth/Security/IPasswordHasher.cs` with
   `string Hash(string password)` and `bool Verify(string password, string encoded)`.
   *(Contract-first: other auth tasks can depend on this interface already.)*
2. Implement `Pbkdf2PasswordHasher` using `Rfc2898DeriveBytes` with a random per-user
   salt and a configurable iteration count; encode `iterations.salt.hash` into a single
   string field.
3. Register `IPasswordHasher → Pbkdf2PasswordHasher` as a singleton in `Program.cs`.
4. In `AuthEndpoints.cs`, `MapPost("/register")` endpoint: replace the direct password
   store with `hasher.Hash(password)` before persisting.
5. In `AuthEndpoints.cs`, `MapPost("/login")` endpoint: replace the plaintext comparison
   with `hasher.Verify(password, storedHash)`.
6. Add a compatibility migration: flag existing users to "rehash on next successful
   login", so the transition is transparent and reversible.
7. In `PasswordHasherTests.cs`, write two tests: (a) `Hash` followed by `Verify` with the
   same password returns `true`; (b) `Verify` with a wrong password returns `false`.
8. **Verify:** a new user is stored hashed; an existing user can log in and their
   password gets rehashed; a wrong password is rejected; the test suite passes green.

**Acceptance criteria:** no password is persisted in plaintext; login and register work
end-to-end; the new tests pass.

Notice how the order isn't arbitrary: interface → implementation → registration → wiring
→ migration → tests → verification. Each step is executable because the previous ones
are, each names its file, and the task ends knowing how to check it's done.

## Worked example — greenfield (intended paths)

**Story:** As a contractor, I want to create an estimate from a natural-language
description so I don't have to fill in a long form.

**Task:** Endpoint that takes free text and returns a structured list of material line
items.

**Files touched (intended):**
- `api/estimates/extract_materials.py` `[create]` — endpoint handler.
- `api/estimates/schemas.py` `[create]` — request/response models (`MaterialItem`).
- `api/llm/material_extractor.py` `[create]` — prompt + parsing of the LLM response.
- `tests/estimates/test_extract_materials.py` `[create]` — cases with sample text.

**Logical steps:**
1. Define the data contract in `schemas.py`: `MaterialItem` (name, quantity, unit) and
   `ExtractResponse` (list of items). *(Contract-first: fix the output shape before
   touching the LLM or the endpoint.)*
2. In `material_extractor.py`, write the function that builds the extraction prompt and
   parses the LLM response into `List[MaterialItem]`, handling an empty or malformed
   response.
3. In `extract_materials.py`, create the `POST /estimates/extract` endpoint that
   validates the input text, calls the extractor, and returns `ExtractResponse`.
4. Add error handling: empty input → 422; LLM failure → 502 with a clear message.
5. In the test file, write two cases: a realistic text that yields ≥2 items, and an empty
   text that returns 422.
6. **Verify:** calling the endpoint with sample text returns valid structured items; the
   empty case returns 422; the tests pass.

## Anti-patterns (and how to fix them)

- **"Implement the feature" as a single step.** That's the whole task undecomposed —
  exactly what this skill exists to prevent. → Break it into the real build sequence.
- **Steps that repeat the title.** "Step 1: implement password hashing" inside the task
  "Implement password hashing" adds nothing. → Each step must be a distinct action, more
  specific than the title.
- **Out-of-order steps.** Writing tests before the thing they test exists (unless
  deliberate TDD, in which case say so). → Reorder by causality.
- **Steps with no anchor in brownfield.** "Set up authentication" when the repo is
  available. → Name the exact file and function/endpoint.
- **Over-granularity.** "Add import", "open brace", "save file". → Raise the level: a
  step is a coherent idea, not a keystroke.
- **No verification.** The task ends at "done" without saying how it's checked. → Add a
  final observable step (test, call, build).

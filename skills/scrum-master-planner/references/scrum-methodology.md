# Scrum methodology, well applied

The goal of this reference is for you to plan like a Scrum Master with judgment, not to
recite ceremonies. Each level of the hierarchy exists to reduce a specific kind of risk;
if a level isn't reducing risk, it's excess.

## The hierarchy and what each level is for

```
Product Goal      → the outcome the whole effort pursues
  └─ Epic         → a large body of business value (weeks)
       └─ Story   → a vertical slice of value, demoable (hours–days)
            └─ Task → a concrete unit of construction (hours)
                 └─ Logical step → the ordered micro-plan to execute the task
```

- **Product Goal** — The sentence that answers "what does this exist for?". It anchors
  every prioritization decision. If an epic doesn't contribute to the Product Goal, it's
  a candidate to leave the scope.
- **Epic** — A large block oriented to **business outcome**, not technical layer.
  "Billing and invoicing" is an epic; "Repository layer" is not (it's a layer that cuts
  across many epics). Rule: if your epic's name is a technical noun, you're probably
  slicing by layer instead of by value.
- **User Story** — A **vertical slice**: a thin feature that cuts through all the
  necessary layers and delivers something observable to a user or system. Written "As a
  [role], I want [action], so that [benefit]".
- **Task** — The unit of construction. A story is fulfilled by one or more tasks. Tasks
  are technical in nature and it's normal for them to name files.
- **Logical step** — See `task-and-step-design.md`. It's where the plan becomes
  executable.

## Epic vs Story vs Task (the most common confusion)

- An **epic** is too large for a sprint and is measured in weeks. It groups related
  stories by value.
- A **story** fits in a sprint (ideally in a few days), delivers demoable value, and can
  be accepted or rejected against criteria.
- A **task** is a technical piece of a story; on its own it usually delivers no user
  value (e.g. "create the DB migration"), but it's necessary for the story that does.

Quick test: if something "can't be demoed to a user but is necessary", it's a task; if
it "can be demoed and has a benefit for someone", it's a story; if it "groups several
related demos", it's an epic.

## Vertical slice vs horizontal layer

This is the most expensive planning mistake. Slicing by **horizontal layers** (sprint 1:
all the database; sprint 2: all the logic; sprint 3: all the UI) means you have nothing
demoable or integrated until the end, and all the integration risk explodes in the last
sprint, when there's no room left.

Slicing by **vertical slices** (each story cuts through DB + logic + API/UI for a thin
feature) means each sprint closes with something that works end-to-end, integration risk
is paid early and spread out, and there's always something to show. Barring a justified
exception, slice vertically.

## INVEST — the test of a good story

A healthy story is:
- **I**ndependent — can be built without rigidly depending on another.
- **N**egotiable — describes the what and the why, doesn't freeze the how.
- **V**aluable — delivers observable value to a user or system.
- **E**stimable — the team can size it.
- **S**mall — fits comfortably in a sprint.
- **T**estable — has verifiable acceptance criteria.

If a story fails several of these, split or rewrite it before planning sprints around it.

## Sprint Goal

Every sprint has a **single Sprint Goal**: one sentence capturing the sprint's coherent
purpose ("A user can register, log in, and see their dashboard"). It's not the list of
stories; it's the thread that ties them together. If you can't write the goal in one
sentence without using "and also", the sprint is a grab bag: reorganize the stories until
each sprint pursues one thing.

The Sprint Goal serves two purposes: it gives the team focus when scope has to be
negotiated mid-sprint, and it defines what gets demoed at the end.

## Demoable increment per sprint

At the end of each sprint there must be an **increment**: something integrated and
demoable, even if thin. "You can create an empty estimate and save it" is a valid
increment for an early sprint. Plan so that the first sprint already produces a walking
skeleton: the thinnest possible path that cuts through the whole architecture
end-to-end. That validates the structural decisions before investing in depth.

## Definition of Done

The DoD is the list of conditions any work must meet to count as finished, beyond its
specific acceptance criteria. State it once at the project level. Common examples: code
reviewed, tests covering the new behavior and passing, build not broken, minimal docs
updated, deployable. Acceptance criteria are per story/task; the DoD is cross-cutting.

## Match ceremony to complexity

All of this is a tool, not a ritual. On a small project, two epics, a handful of
well-sliced stories, and tasks with clear steps are worth more than a full hierarchy
applied mechanically. Use each level only while it's reducing real risk. The signal of
over-ceremony is when you're filling fields no one will read; the signal of
under-ceremony is when tasks come back to the team with "what does this even mean?".

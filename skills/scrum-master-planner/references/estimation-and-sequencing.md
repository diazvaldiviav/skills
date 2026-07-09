# Estimation and sequencing

Estimating and ordering the backlog isn't guessing dates; it's making relative size,
risk, and dependencies explicit so you can decide what gets done first. This reference
gives just enough to do it with judgment.

## Story points (relative sizing)

Story points measure **relative effort/complexity/uncertainty**, not hours. A Fibonacci
scale (1, 2, 3, 5, 8, 13) is used because uncertainty grows with size: telling a 1 from
a 2 is easy, telling a 20 from a 21 is an illusion.

- Anchor with a **reference story**: pick a small, clear story, give it a 2, and
  estimate everything else relative to it.
- An **8** or **13** is a warning sign: the story is probably too large and should be
  split before it enters a sprint.
- If you can't estimate due to pure technical uncertainty, don't invent a number: add a
  **spike** (see below).

When you don't know the team's velocity (common at the start), use points for relative
size and communicate the uncertainty; don't convert them into firm dates.

## Capacity and velocity

- **Velocity** = points a team completes per sprint. It's known by observing it after a
  few sprints; at the start it's an estimate.
- **Capacity** = how much work actually fits in the sprint given team size, sprint
  length, and unavailable time (meetings, support, vacation).
- For a new plan with no history, propose an explicit **velocity hypothesis** (e.g. "I'm
  assuming ~20 points/sprint for one full-time dev on 2-week sprints") and allocate
  against it, making clear it's an assumption to calibrate after sprint 1.

Don't load sprints to the theoretical limit; leave slack for the unexpected. A sprint
planned at 100% of theoretical capacity gets missed the moment any surprise appears.

## Choosing the sprint length

If the user doesn't set it, use **2 weeks** as a reasonable default and say so. A solo
person or a very exploratory project may prefer 1 week for shorter feedback cycles; teams
with very stable work can go to 3. Adjust if the context calls for it, but keep the
length constant across sprints: comparing velocity only makes sense with equal-length
sprints.

## Dependency mapping

Before sequencing, identify what depends on what:

- **Technical dependency** — B can't start until A exists (the endpoint needs the schema;
  the front needs the API contract).
- **Knowledge dependency** — until a spike is resolved, you can't estimate or build with
  confidence.
- **External-resource dependency** — an API key, an access, a pending business decision.

Make dependencies visible in the plan (a "depends on: T-03" note on the task).
Undeclared dependencies are the number-one cause of sprints that block mid-way.

## How to sequence (order matters)

Order the backlog combining three forces, in this spirit:

1. **Front-load risk.** The technically uncertain or architecturally decisive goes
   first, while there's room to react. Leaving the riskiest for the end means discovering
   the problems when there's no time left.
2. **Respect dependencies.** What unblocks other tasks goes before them. Build the
   contracts and interfaces early so the rest can move in parallel.
3. **Deliver value early and demoably.** Order so each sprint closes with a visible
   increment, starting with the walking skeleton (the thinnest path that cuts through the
   whole architecture end-to-end).

When these forces conflict (the most valuable is also the riskiest, or it depends on
something late), explain it briefly in the plan and make a reasoned decision instead of
hiding it.

## Spikes (for the unknown)

When there's genuine technical uncertainty that prevents estimating or building with
confidence, add a **spike**: a time-boxed task whose deliverable is *knowledge*, not
product ("Investigate whether library X supports Y; decide the approach; max 1 day"). The
spike is placed before the tasks that depend on its result. An honest spike is preferable
to an invented estimate over something no one understands yet.

## A note on precision

Don't promise calendar dates unless the user gives real velocity and concrete capacity.
With assumptions, present the plan in terms of sprints and points, with the assumptions
declared. A plan that fakes certainty it doesn't have is worse than one that's honest
about its uncertainty.

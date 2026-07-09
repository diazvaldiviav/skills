# Output document template

Emit the plan following this structure. It's a guide to content and order, not a
straitjacket: if a section doesn't apply (e.g. the brownfield block in a greenfield
project), omit it. What's non-negotiable is that **tasks arrive with their logical
steps** and that in **brownfield they're anchored to real files**.

Keep the output in Markdown by default. If the user asks for a Word/.docx, preserve this
same structure and hand off to the `docx` skill. Produce the document in the user's
language.

---

## Recommended structure

```markdown
# Scrum Plan — [Project/feature name]

## 1. Product Goal
One or two sentences: the outcome the whole effort pursues.

## 2. Scope and assumptions
- MVP boundary: what's in now and what's for later.
- Constraints: stack, team, sprint length, target date if any.
- Declared assumptions (hypothetical velocity, pending decisions you're assuming).

## 3. Codebase analysis  [BROWNFIELD ONLY]
- Summary of the repo structure and the real stack detected.
- Inventory of important files (path — one-line role).
- Existing conventions the plan follows.
- Which part of the repo was sampled (if it's large).

## 4. Epics
For each epic:
- **Epic N: [Name]** — goal and value statement.
- (Brownfield) Modules/folders where it lives.
- Stories it contains (reference).

## 5. Story backlog
For each story:
- **[ID] Title** — "As a [role], I want [action], so that [benefit]".
- Acceptance criteria.
- Estimate (points) · Epic it belongs to · Dependencies.
- (Brownfield) Key files it cuts through.

## 6. Sprint plan
Summary table:

| Sprint | Sprint Goal (one sentence) | Stories | Points | Demoable increment |
|--------|----------------------------|---------|--------|--------------------|
| 1      | ...                        | ...     | ...    | ...                |

And for each sprint, the detail of its stories with their tasks (section 7).

## 7. Tasks with logical steps   [THE CORE]
Organized by sprint → story → tasks. For each task:

### [ID] Task title
- **Files touched:** list with `[create]`/`[modify]`/`[delete]` + one-line note.
- **Logical steps:**
  1. Concrete step, anchored to a file.
  2. ...
  N. **Verify:** how you check it's done.
- **Acceptance criteria / task DoD.**
- **Estimate · Dependencies.**

## 8. Definition of Done (cross-cutting)
The list of conditions all work meets to count as finished.

## 9. Risks and mitigations
The cross-cutting risks (technical, dependency, scope) and how they're mitigated.
Include the spikes if there are any.
```

---

## Document quality rules

- **Lead with the strategic, drill down to detail.** The reader must understand the
  direction (goal, sprints) before diving into tasks.
- **Section 7 is what justifies the document.** If space forces a cut, cut prose from
  other sections, never the breakdown of tasks into steps.
- **Consistent IDs.** Use stable IDs (E1, H-03, T-12) to reference dependencies without
  ambiguity.
- **Tables for tabular things, ordered lists for sequences.** The sprint plan and
  estimates call for a table; logical steps call for a numbered list (the number
  communicates the order).
- **No filler.** Every section must be reducing uncertainty. If a section doesn't
  contribute, remove it.

## When the plan is large

If the project is extensive, don't compress the steps to fit everything: it's better to
deliver the plan in full detail through the sprint about to be executed, with all the
step detail, and leave distant sprints with stories and estimates but sketched tasks,
explicitly noting they'll be detailed at their planning. Planning far-off sprints in
maximum detail is usually waste, because knowledge changes; fine detail pays off when the
sprint is about to begin.

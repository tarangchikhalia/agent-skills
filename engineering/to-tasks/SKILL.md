---
name: to-tasks
description: Breaks a feature specification file (a "feature_name_spec.md" style file) into a dependency-aware list of small, independently-assignable implementation tasks written to a "feature_name_tasks.md" file in /docs. Use this whenever the user asks to turn a spec into tasks, split a <feature_name>_spec.md doc into a task list, plan out implementation work for a feature, or prepare work for parallel sub-agents. Trigger even if they just say "break this spec down" or "what are the tasks for this feature" without naming the skill.
---

# to-tasks

Turns a feature spec into a task list that is actually safe to execute: tasks small enough
to reason about individually, dependencies made explicit so ordering is never guessed, and
independent tasks flagged so they can be handed to parallel sub-agents without collisions.

The output is only as good as the codebase understanding behind it. A task list written
without reading the code will invent files that don't exist, miss existing utilities, and
create tasks that silently conflict (two tasks editing the same file "independently").
Steps 1–2 exist to prevent that, and are not optional shortcuts.

## Step 1: Find and read the spec

1. Locate `<feature_name>_spec.md`. Check the current project's `/docs` directory first;
   if it isn't there, search the repo root and ask the user only if it genuinely can't be
   found.
2. Extract the feature name from the filename (the `<feature_name>` in `<feature_name>_spec.md`)
   — this drives the output filename later.
3. Read the whole spec before doing anything else. Note explicitly: the data/entities
   involved, the interfaces (API endpoints, UI surfaces, CLI commands), any stated
   constraints or non-goals, and anything the spec leaves ambiguous. Ambiguities become
   either a clarifying question to the user or an explicit assumption noted in the task
   file — never a silent guess baked into a task's scope.

## Step 2: Understand the codebase before decomposing

Skip this only if you already have working knowledge of this exact codebase from earlier
in the conversation. Otherwise:

- Map the relevant slice of the codebase: where models/schema live, where API routes are
  defined, where UI components for similar features sit, how tests are organized, and what
  naming/file conventions the project already uses.
- Identify what already exists that the feature can reuse (shared components, existing
  endpoints, helper functions) versus what's genuinely new. Tasks for "new" work and tasks
  for "extend existing" work look different — the latter should name the exact file being
  touched.
- Note the project's existing patterns for the kind of testing it uses (unit framework,
  integration test location, etc.) — this feeds the Testing considerations of every task.

The goal is that every task you write references real files, real existing patterns, and
real conventions — not idealized ones.

## Step 3: Decompose into tasks

Break the feature into tasks using these rules of thumb, not a fixed count:

- **One task, one concern.** A task should be describable in a single sentence without
  "and". If describing it needs "and", it's probably two tasks. Typical concern boundaries:
  a data model/migration, a single API endpoint or service method, a single UI
  component/view, a single integration point (e.g. wiring a new field through an existing
  form), a test suite for a completed piece.
- **Small enough to review in one sitting.** As a rough gut-check, a task should be
  completable and reviewable without needing to hold the whole feature in your head —
  think "a focused pull request," not "a sprint." If a task touches many unrelated files or
  clearly bundles multiple concerns, split it further.
- **Ordered by real dependency, not by convenience.** Foundational layers (schema, shared
  types/interfaces, migrations) come before what's built on them (API, then UI). Don't
  invent a dependency just to impose an order — only mark task B as depending on task A if B
  genuinely cannot be implemented or correctly tested without A's output existing.
- **Genuinely independent tasks are the point.** Two tasks are independent only if they
  touch disjoint files (or additive, non-conflicting regions of shared files) and neither
  consumes an interface the other produces. Independence is what lets separate sub-agents
  work on them at the same time without merge conflicts or one blocking the other — get
  this right, since a false "independent" label is worse than an unnecessary dependency.
- **Tags describe what a task needs, not just its topic.** Use tags for the dimensions that
  matter for routing and filtering work: layer (`backend`, `frontend`, `database`,
  `infra`, `docs`), and anything else useful in this project (e.g. a subsystem name). Keep
  the tag vocabulary small and reused across tasks rather than inventing a new tag per task.

## Step 4: Write the task file

Create `/docs` in the current project directory if it doesn't already exist. Write (or
overwrite, if regenerating) `/docs/<feature_name>_tasks.md` using this exact structure —
one `## Task N: Title` block per task, numbered sequentially in a sensible build order:

```markdown
# <feature_name>_tasks.md

## Task N: <Short, specific title>

### Description

<What this task delivers, in concrete terms — which files/components/endpoints it
introduces or changes, and how it fits into the feature.>

### Dependency

<"None" for a task with no prerequisites, otherwise "Depends on Task X" (list all that
apply). If independent of every other task, say so explicitly — this is what makes it
safe to parallelize.>

### Tags

<e.g. `backend`, `database`, `frontend`, `testing`, `infra`>

### Implementation considerations

<Specific files/modules to touch or create, existing patterns or utilities to follow,
edge cases the spec calls out, anything genuinely tricky about this piece.>

### Testing considerations

<What must be verified for this task specifically — unit tests, integration points,
edge cases from the spec relevant to this piece. Not "write tests" — name what to check.>

### Definition of Done

<A short checklist of concrete, verifiable conditions — e.g. "endpoint returns 201 with
the created resource", "component renders with no data and shows the empty state",
"migration runs cleanly against a fresh database". Avoid vague criteria like "works
correctly".>
```

Repeat for every task. Keep titles specific enough that someone (or some sub-agent) scanning
just the titles and dependencies understands the whole build order at a glance.

## Step 5: Sanity-check before finishing

Before presenting the file, re-read it as a dependency graph:

- Does every "independent" task actually share no files and no interfaces with any other
  independent task?
- Is there a task with a dependency cycle (A depends on B depends on A)? If so, one of them
  is scoped wrong — fix the scope, don't just relabel the dependency.
- Does the sequence, read top to bottom, correspond to a valid build order (nothing depends
  on a task numbered later, or if it must, is that called out clearly)?
- Are there spec requirements with no corresponding task? Every stated requirement in the
  spec should trace to at least one task.

Fix anything that fails this check before handing the file back.

## After writing

Tell the user where the file was written and give a one-line summary of the task count and
the parallelizable groups (e.g. "9 tasks; Tasks 2, 3, and 4 have no dependency on each other
and can run in parallel once Task 1 is done"). Don't restate every task in the chat reply —
the file is the deliverable.

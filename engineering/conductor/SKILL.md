---
name: conductor
description: Orchestrates a "feature_name_tasks.md" task list (as produced by the to-tasks skill) through to working, reviewed, documented code — dispatching each task through implement, test, code-review, and document-writer phases in dependency order, running independent tasks in parallel where possible. Use this whenever the user asks to work through, implement, build, or execute a task list file, says things like "start building these tasks", "run the agents on this task list", "let's implement feature_name_tasks.md", or wants coding work coordinated across multiple tasks with dependencies. Trigger even without the word "conductor".
---

# Conductor

A task list is a plan. This skill is what turns the plan into code: it walks the
dependency graph in a tasks file, drives each task through implementation, testing,
review, and documentation, and keeps a ledger of what's actually done — as opposed to what
looks done in the task file's checkboxes.

The core discipline is this: **never mark a task done because it was attempted — mark it
done because its Definition of Done was actually verified.** Everything below exists in
service of that one rule.

## Step 1: Load the task list and resume state

1. Find `<feature_name>_tasks.md` (ask if there's more than one candidate in `/docs`).
   Parse every task into: id, title, description, dependencies, tags, implementation
   considerations, testing considerations, definition of done.
2. Look for `/docs/<feature_name>_progress.md` — the conductor's own ledger. If it exists,
   this is a resume: load it and trust its status over any assumption about what's already
   built. If it doesn't exist, create it with every task marked `pending`.
3. The ledger's job is to survive interruption. Update it immediately after every phase
   transition (not just at the end of a task) — a crash mid-review should resume at
   "review", not restart implementation from scratch. Ledger format:

```markdown
# <feature_name>_progress.md

## Task 1: <Title>

- Status: pending | implementing | testing | in_review | changes_requested | documenting | done | blocked
- Attempts: <n>
- Notes: <short log of what happened — failed test names, review feedback, blockers>
```

## Step 2: Compute what can run now

A task is **ready** when every task in its Dependency list has status `done`. A task is
**blocked** when a dependency has status `blocked` (propagate blockage rather than waiting
forever). Recompute the ready set after every task completes — finishing one task often
unblocks several others.

Tasks explicitly marked independent of each other (per the tasks file) that are
simultaneously ready are genuine parallelization candidates:

- **If sub-agent/parallel task dispatch is available** in this environment, dispatch all
  currently-ready, mutually-independent tasks at once rather than one at a time — that's
  the entire point of the to-tasks skill flagging independence.
- **If it isn't available** (a single-threaded chat session), work through ready tasks one
  at a time, in the order listed in the tasks file. Still respect the dependency graph —
  don't start a task whose dependency isn't `done` — and say so if the user asks why things
  are going one at a time.

## Step 3: Run each task through the pipeline

For every ready task, drive it through these phases in order. Each phase hands its full
output to the next — a reviewer needs the diff, not just "task 3 is done."

### Implement

Consult the project's `implement` skill to implement the task.if one is available in this environment (check the
available skills). If none exists, implement the task directly: follow the task's
Implementation considerations, match the codebase's existing conventions (don't introduce a
new pattern where one already exists for this kind of change), and keep the change scoped
to what the task describes — resist pulling in adjacent cleanup or unrelated tasks, since
that's exactly what breaks the independence the plan relied on.

### Test

Run whatever the task's Testing considerations call for, plus the project's existing test
suite for anything the change could plausibly affect. A task is not implemented until its
tests pass — a failure here is not a handoff to review, it's a loop back to Implement with
the failure attached, so the next attempt fixes a known problem instead of guessing again.

### Review

Consult the project's `code-review` skill if available; otherwise review the diff yourself
against the task's Definition of Done and general correctness, security, and style —
holding it to the same bar an external reviewer would. Two outcomes:

- **Approved** → continue to Document.
- **Changes requested** → loop back to Implement with the specific feedback attached. This
  is a normal part of the loop, not a failure.

### Document

Check whether the task or its Definition of Done implies a documentation change (new
public API, changed behavior, new config, updated setup steps). If so, consult the
project's `document-writer` skill if available, otherwise update the relevant docs
yourself. If nothing about the task is user- or developer-facing, skip this phase
explicitly rather than silently — note in the ledger that documentation wasn't needed, so
it's clear the phase was considered, not missed.

### Close out

Verify every item in the task's Definition of Done against what was actually built and
tested — not from memory of having implemented it, but by checking each condition
concretely. Only then set the ledger status to `done`. If a condition can't be verified,
the task isn't done — figure out what's missing and loop back to the phase that should
produce it.

## Step 4: Handle stalls without looping forever

Cap retries per phase (three is a reasonable default) before escalating rather than
silently retrying indefinitely — a task that fails the same way repeatedly usually has a
scoping problem the loop can't fix by trying harder. On hitting the cap:

1. Mark the task `blocked` in the ledger with the specific reason (failing test name,
   review objection, missing dependency that turned out to be needed).
2. Propagate: any task depending on a blocked task is also blocked, not silently skipped.
3. Keep working through whatever remains ready and unblocked — one stuck task shouldn't
   halt the whole run.
4. Surface every blocked task to the user in the final summary with enough detail to act on
   it (this is the point where human judgment genuinely is needed — don't guess past it).

## Step 5: Report progress as you go, not just at the end

After each task closes (done or blocked), give a short update: which task, its outcome,
and what's now unblocked as a result. Don't wait for the full run to finish before saying
anything — a long orchestration run with no visible progress reads as stalled even when
it isn't. Close the overall run with a summary: tasks done, tasks blocked (with reasons),
and anything skipped (e.g. documentation not needed).

## A note on scope and safety

The conductor drives the pipeline, but it doesn't override judgment calls that belong to a
human: don't force-push, don't delete data, don't change CI/deployment configuration, and
don't merge or push work without the user's go-ahead, even if every task in the list is
`done`. If the project uses git, committing after each task passes review (referencing the
task number in the message) is good practice for traceability — but treat pushing,
merging, or opening a PR as a separate, explicit step the user asks for.

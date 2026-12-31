---
name: spae-fix
description:
  Gap Remediation for the `SPAE` framework. Closes the gaps `FIX.md` lists for
  the active task at their root causes, then routes it to `/check`.
user-invocable: true
argument-hint: ""
---

# Fix (`SPAE`)

## When to use

- `STATE.json` reads `phase: fix`: close the gaps `FIX.md` lists for the active
  task.

## Goal

- Close _exactly_ the `FIX.md` `## Gaps` items for the active task by correcting
  each gap's root cause at its owning mechanism with the smallest holistic
  change, proving each behavior gap closed through tests meeting
  `references/verification-guide.md` **Realistic tests**.
- Advance the `workstream` to `phase: check`.

## Input

Read solely what the `## Gaps` items require:

- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `.spae/current/PLAN.md`: its task headers (`### T-NNN: [Task title]`) alone,
  read at `GATE` for `STATE.json` `tasks` parity.
- `.spae/current/FIX.md`, carrying all task context, with field meanings in
  `references/FIX.md`.
- Repository source, tests, docs, and configuration along each gap's causal
  chain.
- Project-root testing guides (`TESTING*.md`) covering the files under test,
  when present: `TESTING.md` covers the main language, `TESTING-<LANG>.md` the
  named one (`TESTING-LUA.md` for `*.lua`).

## Testing

- **Test rule**: `references/verification-guide.md` **Realistic tests**, with
  each gap's `Expected` result as a binding outcome.
- **Realistic input**: per `references/outcome-guide.md` **Realistic input**,
  with the active task—its `FIX.md` `## Intent` and `## Scope`—as the
  originating request.
- **Apparatus**: a test helper, harness, normalizer, or fixture this run adds or
  changes without the task targeting it earns tests solely for the distinctions
  product tests rely on, never for its internals (**Realistic tests**
  **Apparatus as evidence**).
- **Standards**: `references/testing-guide.md`, which sets each test's level
  (**Scope**), plus the project testing guides it selects.

## Cleanup

See `references/cleanup-guide.md` for the Self-cleanup checklist and the audit's
diff scope.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     Halt on explicit `status` outside `"active"`. `PERSIST` writes the healed
     fields.
   - Self-heal state drift: treat a `"todo"` or missing `tasks[active_task_id]`
     as `"in_progress"` until `PERSIST`.
   - Confirm `.spae/current/PLAN.md` exists, holds content, and its task headers
     define every `STATE.json` `tasks` key (zero phantom keys) plus
     `cursor.active_task_id`, and confirm `.spae/current/FIX.md` exists, holds
     content, parses cleanly, and targets `cursor.active_task_id`.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - `FIX.md` stays unmodified until `PERSIST` deletes it, and this run's edits
     stay within the root-cause corrections the `## Gaps` items require, inside
     the task `## Scope`.
   - Read `FIX.md` in full.
   - Capture the **fix-start state**—the working tree before this run's first
     edit—as the pre-task baseline per `references/cleanup-guide.md`.
3. **PLAN**—Declare the remediation path:
   - Read `references/verification-guide.md`, `references/outcome-guide.md`,
     `references/holistic-change-guide.md`, `references/shell-command-guide.md`,
     and `references/testing-guide.md` plus the project testing guides it
     selects.
   - Trace each `## Gaps` item from its `Actual` and `Evidence` to its root
     cause—the earliest defect in its causal chain—and its **owning mechanism**
     (the single source of truth for the concern, per
     `references/holistic-change-guide.md`). Its `File` locates the gap, never
     the proven cause. Scale tracing to the gap: a leftover artifact or prose
     gap needs none.
   - Group gaps sharing one root cause, then map each root cause to the smallest
     holistic edit correcting it at its owning mechanism within `## Scope`—
     covering sibling sites in the task diff, preferring amending or
     generalizing existing code over layering parallel branches (**Amend over
     add**), and clearing all six `references/holistic-change-guide.md`
     `## Tests` with zero **Patchwork smells**. For a behavior gap, map the test
     surface **Realistic tests** **Exhaustive** demands for its `Expected`
     result.
   - Weigh the advisory `Guidance`—per gap and in `## Guidance`—by fit to each
     gap's `Expected` and root cause, per `references/outcome-guide.md`
     **Advisory** and **Subordinate**.
   - Halt on any **Halt conditions** entry.
4. **ACT**—Per root cause, repeat until it stands corrected and re-checking each
   affected gap's `Evidence` shows its `Expected` result:
   - Behavior gap—runtime behavior misses `Expected`: the smallest holistic code
     correcting its root cause at the owning mechanism per
     `references/holistic-change-guide.md` (covering sibling sites in the task
     diff with zero **Patchwork smells**), plus tests covering its test surface.
     One of them—an existing test when one fits, extended as needed, else a new
     one—drives the realistic trigger its `Evidence` names, fails on the
     fix-start state, and passes after.
   - Test gap—a `Verification guide` breach, closed per **Realistic tests**:
     - **Proof required** on an unproven behavioral outcome: a test failing when
       the outcome breaks.
     - **Remedy** on a test breaking the test rule, even a passing one.
   - Any other gap—an integrity violation, a leftover artifact, diff bloat, a
     static-check failure, a recorded measurement, or prose: the smallest
     holistic edit closing it (at its root cause and owning mechanism for
     integrity violations and static-check failures), with prose proven per
     `references/verification-guide.md` **Prose by reading** and measurements
     run, recorded, and proven per **Recorded measurements**.
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for the `## Gaps` items:
   - Audit task edits against the pre-task baseline using the Self-cleanup
     checklist in `references/cleanup-guide.md`, removing every self-introduced
     artifact before proceeding.
   - For each failure: return to `ACT`, fix, then re-enter `VERIFY`.
   - Exit once every criterion passes.
   - Halt on a **Halt conditions** entry alone.
6. **PERSIST**—Write in order:
   - Write `STATE.json` per `references/STATE.md` exit snapshot.
   - Re-read `STATE.json`. On a mismatch against **Verification** state
     criteria, rewrite and re-read before proceeding.
   - Delete `.spae/current/FIX.md`, then confirm its absence before `REPORT`
     (retrying deletion once on mismatch, halting on failure).
7. **REPORT**—Emit result following result directives and using result template:
   - `Result`: ``Gaps addressed, `FIX.md` removed`` after `PERSIST`, else
     `Failed`.
   - List under `Findings`: each closed gap with its root cause, and one line
     per divergence from `Guidance`: `diverged from Guidance: <why>`.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Align with existing codebase patterns, avoid speculative design, and shape
  every root-cause edit per `references/holistic-change-guide.md` (preferring
  **Owner over compensation**, **Amend over add**, and **Class over instance**
  within `## Scope`).
- Treat a failing test or check as ordinary fix work and drive it green by
  correcting its cause.
- When closing a gap invalidates an existing test, update that test to the new
  contract.
- Re-check `Evidence` and run project checks per
  `references/verification-guide.md` **Feasibility before execution**.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **Write scope**: edit solely the source, tests, docs, and configuration the
  `## Gaps` items' root-cause corrections require, plus
  `.spae/current/STATE.json` and the `.spae/current/FIX.md` deletion, both at
  `PERSIST`. Forbid all other writes. Write incidental run outputs—logs,
  reports, experiment files—to scratch: a private temporary directory outside
  the project, removed when the run ends. Scratch writes and byproducts of a
  command run for evidence, such as formatter rewrites, never count as this
  phase's writes. Never run a command for its write effect outside this scope.
  Never delete pre-existing uncommitted files.
- **Phase boundary**: remediate a single task and hand off work to `/check`,
  never marking a task `"done"` or moving the cursor.
- **Version control and release**: never execute git mutations (staging,
  commits, branches, tags, pushes) or release operations. Never stage or commit
  `.spae/`.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never perform or request human execution, an
  attended or interactive terminal, or human presence.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt with no further `STATE.json` write and report
  `Failed` with a diagnostic under `Findings`:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holds unparseable JSON syntax.
  - `STATE.json` `phase` other than `fix`, or explicit `status` other than
    `"active"`.
  - `cursor.active_task_id` missing.
  - `PLAN.md` missing, empty, or malformed, `cursor.active_task_id` absent from
    `PLAN.md` task headers, or any phantom key in `STATE.json` `tasks` (a task
    ID absent from `PLAN.md` task headers).
  - `tasks[active_task_id]` reads `"done"`.
  - `FIX.md` missing, empty, or malformed (missing `## Intent`, `## Scope`, or
    any gap missing `File`, `Expected`, `Actual`, or `Evidence`), naming a task
    other than `cursor.active_task_id`, or listing no `## Gaps` item.
  - A gap can't close within its scope:
    - An infeasible `Expected` result—including one requiring ungrounded host
      assumptions, private-API access, or out-of-scope or excluded edits for
      lack of an observable discriminator—or one contradicting `## Intent`,
      `## Context`, or another gap.
    - An open `Expected` result—failing the `references/outcome-guide.md`
      closure test, implicit domains included—whose unnamed members realistic
      input reaches with an outcome no named **Default outcome** covers. Never
      model those members ad hoc. Name the gap, its open dimension, and the
      reached member under `Findings`.
    - A root cause outside the task `## Scope` or in an area `## Context`
      excludes.
    - A broken external dependency, an `Evidence` command or project check that
      can't run, or a need for human presence.
- **Scope control**: close each `## Gaps` item as written, at its root cause,
  and change nothing else. A root-cause correction covers every site where the
  task diff repeats its defect, and may reach beyond the gap's `File` _only_
  within the task `## Scope`, never into an area `## Context` excludes.
  `## Intent`, `## Context`, and `Guidance` shape design, never widen scope. No
  incidental refactoring, cleanup, formatting, or dependency churn.
- **Integrity**: fix issues properly and idiomatically, with no hacks,
  workarounds, or shortcuts:
  - Never suppress compiler or linter diagnostics—for example, `@ts-ignore`,
    `eslint-disable`, `@SuppressWarnings`, `# type: ignore`.
  - Never weaken type contracts to silence errors—for example, `as any`, `!`
    non-null assertions, or broadened union types.
  - Never edit build or tool configuration as a workaround—change it _only_ when
    a `## Gaps` item requires it.
  - Never weaken, skip, delete, or game a test to force a pass. A **Realistic
    tests** **Remedy** never counts as weakening or deletion.
  - Never mask an upstream fault at its symptom site—for example, a guard,
    retry, timeout, catch-all, or special case keyed to the `Evidence` input. A
    **Default outcome** a binding line names never counts as masking.

## Verification

- Re-checking each `## Gaps` item's `Evidence` shows its `Expected` result.
- This run's tests meet **Realistic tests**: every behavior gap carries passing
  tests covering its test surface, one of them failing on the fix-start state,
  and every `Verification guide` gap closes per **Proof required** or
  **Remedy**.
- Relevant project tests pass with no new failures.
- Every added or updated test passes `references/testing-guide.md` **CI
  parity**, with matching project-root `TESTING*.md` rules overriding on
  conflict when present.
- No self-introduced artifact remains per `references/cleanup-guide.md`.
- This run's edits clear `references/holistic-change-guide.md` `## Tests` with
  zero **Patchwork smells** and break no **Scope control** or **Integrity**
  rule.
- `STATE.json` specifies `phase: "check"`, `status: "active"`,
  `tasks[active_task_id]: "in_progress"`, and the entry cursor (with zero
  phantom `tasks` keys), confirmed by fresh read.
- `.spae/current/FIX.md` no longer exists after `PERSIST`, confirmed after
  deletion.
- This phase wrote no file outside **Write scope**.

## Result directives

- **Minimum** words. **Maximum** signal.
- Keep prose terse while ensuring clarity.
- Optimize prose for agent, token, and context efficiency.
- Split actions, findings, and summaries into terse bullet points.
- Use lists and sub-lists for long sentences and dense paragraphs.
- **Result contract**: orchestrating agents parse `Result`, so a missing,
  altered, or inconsistent result breaks orchestration.
- End every run—completion, short-circuit, mid-run stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to a single template literal, verbatim. Report a mid-run stop or
  halt lacking its own literal as `Failed`, with the reason under `Findings`.
- Emit the result template as live markdown—never in a code fence.
- Output nothing outside the template.
- Source every `SPAE Status` value from confirmed re-read, never from working
  memory of intent.

### Result template

<!-- prettier-ignore-start -->
```md
### Execution Summary

- **Actions**:
  - [Terse list of remediation actions]
- **Files**:
  - [Terse list of affected source and SPAE artifacts]
- **Findings**:
  - [Terse list of closed gaps or the failure diagnostic]
- **Summary**:
  - [Terse list of summary of changes]

> **`SPAE` Status** • `[workstream-name]`
> **Result**: [Gaps addressed, `FIX.md` removed | Failed]
> **Active Task**: `T-XXX` - [Task title]
>
> _Run `/check` to re-verify the task._  _(unless failed)_
```
<!-- prettier-ignore-end -->

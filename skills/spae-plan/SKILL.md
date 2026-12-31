---
name: spae-plan
description: >-
  Task Decomposition for the `SPAE` framework. Decomposes `SPEC.md`
  requirements, or its revision focus, into a `DAG` of atomic tasks in
  `PLAN.md`. Use when `STATE.json` reads `phase: plan`.
user-invocable: true
argument-hint: ""
---

# Plan (`SPAE`)

## When to use

- `STATE.json` reads `phase: plan`: decompose `SPEC.md` into an execution plan.

## Goal

- Convert `SPEC.md` into a concise, acyclic, atomic task graph—covering its
  `## Revision focus` when present, else every `R-NNN`—carrying `SPEC.md` as
  written and preserving strict phase and write boundaries.
- Produce `.spae/current/PLAN.md`, initialize task tracking in
  `.spae/current/STATE.json`, and advance the `workstream` to `phase: inspect`.

## Input

Limit context to relevant items from:

- `.spae/current/SPEC.md`, with structure and section status in
  `references/SPEC.md`.
- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `AGENTS.md` at project root, when present, for binding constraints,
  conventions, and gates.
- Repository source, for codebase fit and preserved behaviors at risk, plus
  _read-only_ git history for baseline behavior.
- Project-root testing guides (`TESTING*.md`) covering the files under test,
  when present, for test commands and prerequisites: `TESTING.md` covers the
  main language, `TESTING-<LANG>.md` the named one (`TESTING-LUA.md` for
  `*.lua`).

Never read `.spae/current/VERIFY.md`, since `SPEC.md` holds every requirement
and the revision focus.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     Halt on explicit `status` outside `"active"`. `PERSIST` writes the healed
     fields.
   - Confirm `.spae/current/SPEC.md` exists, holds content, parses cleanly per
     `references/SPEC.md`, and lists at least one `R-NNN` requirement.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - Source code and `SPEC.md` stay unmodified.
   - Read `AGENTS.md` at project root in full when present.
   - Reset prior cycle unconditionally—the sole reset before `PERSIST`, safe to
     repeat on reruns:
     - Delete `PLAN.md` when present.
     - Set `STATE.json` `tasks: {}` and confirm with a fresh read (rewriting and
       re-reading on mismatch).
   - Read `SPEC.md` in full and capture every coverage item into a coverage
     checklist, keyed on the IDs present: a retired `R-NNN` leaves a gap.
3. **PLAN**—Read testing guides and declare the source-reading scope:
   - Identify the source patterns `ACT` reads for codebase fit.
   - Identify each changed concern's owning mechanism, for `Scope` and
     `Guidance` anchoring.
   - Identify the direct dependents of each surface the plan changes, plus the
     baseline behaviors and met `R-NNN`s resting on each, for preserved
     behaviors at risk.
   - Identify host or runtime API surfaces backing any runtime-state partition
     or event-reactive behavior, to confirm observable discriminators and the
     host states each behavior spans.
   - Read each project-root `TESTING*.md` covering the files under test, when
     present, and identify the tooling evidence—declared dependencies, configs,
     scripts, installed binaries—each `Verification` step binds to.
4. **ACT**—Draft `PLAN.md`:
   - Read source narrowly, widening on uncertainty alone.
   - Follow `references/PLAN.md`, numbering tasks contiguously from `T-001`, and
     carry `SPEC.md` `Assumptions` and `Out of scope` exclusions, plus every cut
     record, into `## Assumptions`.
   - Decompose the coverage checklist per
     `references/task-decomposition-guide.md`.
   - Set `Satisfies` to every coverage item a task's `Acceptance` implements and
     its own `Verification` proves—or reading against `Acceptance`, for prose
     and recorded measurements—and `Intent` to a one-line distillation of the
     goal they serve. Admit a `Satisfies: none` enabling task under the guide's
     closed three-kind gate alone, setting `Intent` to its structural purpose
     toward `## Goal` and naming its kind and rationale in `Context`.
   - With a focus, write each task's `Acceptance` from its `F-NNN` target per
     `references/SPEC.md`, and carry the entry's source-confirmed `Evidence`
     into `Context`.
   - Write each task's `Guidance` per `references/outcome-guide.md`
     `## Guidance` from the `SPEC.md` `## Guidance` entries keyed by its
     `Satisfies` IDs and patterns surfaced while planning: confirm every cited
     symbol, API, flag, contract, exemplar `path:line`, and declared test file,
     fixture, or tooling _read-only_, drop any unconfirmed or
     `TESTING*.md`-contradicted hint, and aim `Solution` and `Pattern` hints at
     owning mechanisms per `references/holistic-change-guide.md`.
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for `PLAN.md`:
   - Audit the complete `PLAN.md` draft per `references/artifact-audit-guide.md`
     for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies,
     and contradictions—return to `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, fix, then re-enter `VERIFY`:
     - Uncovered coverage item or dropped split sub-clause: add a task, or
       assign every missing sub-clause to one owner task.
     - Preserved behavior at risk absent from the `Acceptance` of the task whose
       change risks it: add it there. A clause beyond its source: cut it.
     - Decomposition, enabling-task, working-state, dependency, or ordering
       defect: repair per `references/task-decomposition-guide.md`.
     - Plan line narrowing, widening, reinterpreting, or contradicting
       `SPEC.md`: rewrite it to conform to `SPEC.md` as written, else cut it.
     - Plan-added line failing a premise, observability, closure, or
       `Single reading` test, or carving an unnamed exception: restate or close
       it per **Directives**, else cut it and file a cut record.
     - Incomplete `Scope`, cross-task naming drift, hidden coupling, or
       contradiction within a task, across tasks, or against plan sections:
       expand, rename, rebind, or rewrite the failing plan line per
       **Directives**.
     - `Acceptance` line lacking a proving step, or a step breaching
       `TESTING*.md`: bind or rewrite the step to the matching `TESTING*.md` or
       project command, else demote a plan-added line per
       `references/verification-guide.md` and file a cut record. A coverage
       outcome no automated evidence can prove halts per **Halt conditions**.
     - Step proving no `Acceptance` line: drop it.
     - `Acceptance` implementing an unlisted coverage item: list its ID, or move
       the line to its owner task.
     - Restated outcome or patchwork: keep the outcome or concern in its owner
       task alone, rebinding each patchwork line to the owning mechanism, else
       strip a patchwork hint.
     - After any task add, remove, split, merge, or reorder: renumber
       contiguously from `T-001` and update task headers, Mermaid `Task graph`
       edges, the overview list, and `Dependencies` fields in lockstep.
   - Exit once every criterion passes.
   - Halt on a **Halt conditions** entry alone.
6. **PERSIST**—Write in order:
   - Write `PLAN.md`.
   - Write `STATE.json` per `references/STATE.md` exit snapshot.
   - Re-read `STATE.json`. On a mismatch against **Verification** state
     criteria, rewrite and re-read before `REPORT`.
7. **REPORT**—Emit result following result directives and using result template.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Refine and optimize `PLAN.md` for agent consumption: agents read it for varied
  purposes, with no memory of this run. Keep it self-contained, explicit,
  token-dense, and minimal.
- **Spec authority**: carry every `SPEC.md` line as written, never narrowing,
  widening, or reinterpreting it.
  - A `SPEC.md` term carries the reading `SPEC.md` context, then codebase
    evidence, settles.
  - Repair plan-side problems in `PLAN.md`: coverage gaps, decomposition,
    ordering, task conflicts, and plan lines contradicting `SPEC.md`.
  - Premise, observability, closure, and `Single reading` repairs bind
    plan-added lines alone.
  - Halt on a spec-side defect per **Halt conditions**. Style, minor wording,
    improvement ideas, and other `SPEC.md` tension outside that list never halt:
    they carry as written, logged under `Findings`.
- Apply the terms and contracts in `references/task-decomposition-guide.md`
  alongside:
  - **Coverage item**: per `references/task-decomposition-guide.md`, each
    `F-NNN` when `SPEC.md` holds a focus—its `## Revision focus` section—else
    each `R-NNN`.
  - **Met `R-NNN`**: with a focus, an `R-NNN` no `F-NNN` targets.
  - **Plan-added line**: a binding `PLAN.md` line stating what no `SPEC.md` line
    states (for example, a preserved behavior, enabling-task `Acceptance`, a
    producer bound, or a `Context` fact).
  - **Cut record**: a cut claim, distinction, or member filed in
    `## Assumptions` (`Out of scope`) and `Risk notes`, plus as a task-bound
    exclusion when it bounds a task.
  - **Task-bound exclusion**: a settled rejection or residual risk from
    `SPEC.md` `Out of scope`, members a closed line leaves unnamed, or a
    plan-added claim or distinction the premise or observability test cut,
    bounding a task's outcomes.
  - **Realistic input**: per `references/outcome-guide.md` **Realistic input**,
    with `SPEC.md` `## Origin` as the originating request.
  - **Re-keyed rule**: a `SPEC.md` rule moved onto another key or scope, or an
    obligation bound across keys `SPEC.md` keeps separate.
  - **Preserved behavior at risk**: a baseline behavior or met `R-NNN` outcome
    no `SPEC.md` line changes, which a task's change could break on realistic
    input—at the changed surface, or at direct dependents (callers, importers,
    configs) relying on a contract, data shape, or side effect the change
    alters. Word it from its source alone: its met `R-NNN` as `SPEC.md` words
    it, citing the ID, or **Baseline behavior**. Tests and helpers prove it.
    Neither they nor code the `workstream` wrote defines it.
  - **Baseline behavior**: what the source at `SPEC.md` `## Origin` `Baseline`
    does outside the paths `Dirty at start` lists, read with _read-only_ git—the
    current source when `Baseline` reads `none`.
- Keep each task self-contained and isolated per `references/outcome-guide.md`
  **Self-contained units**: fresh, isolated agents holding the task's `PLAN.md`
  text and the repository alone can build, test, and verify it, each in a
  separate run.
  - Write `Context` to supply every fact they need and can't derive, including
    facts planning alone surfaces, bounding `SPEC.md` or plan `Assumptions`,
    every task-bound exclusion, and—for a `Satisfies: none` task—its admitted
    kind and enabling rationale.
  - Anchor each concern's `Scope` at its owning mechanism per
    `references/holistic-change-guide.md`, covering every module, contract, and
    direct dependent `Acceptance` changes.
  - Keep newly prescribed symbols, paths, CLI flags, config keys, and domain
    terms consistent across tasks.
  - Rest every plan-added line on facts and discriminators the
    `references/outcome-guide.md` premise and observability tests confirm,
    filing a cut record for each claim or distinction they cut.
  - Let a task's `Guidance` rely on another task through that task's
    `Acceptance` alone.
- Align with existing codebase patterns and avoid speculative design.
- Write `Acceptance` as observable outcomes, contracts, and preserved behaviors
  at risk:
  - For a `Satisfies`-bearing task, state its `Satisfies` outcomes as `SPEC.md`
    words them, observable and falsifiable per `references/outcome-guide.md`
    **Accountability**—with a pinning **Examples** input→output pair when prose
    stays ambiguous, and zero subjective qualifiers such as _gracefully_ or
    _cleanly_—plus every failure mode and edge case
    `references/verification-guide.md` **Realistic tests** **Exhaustive**
    demands: those its `Satisfies` lines name, and every branch, error path, and
    boundary the task's own change adds.
  - State each preserved behavior at risk, worded from its source alone, in the
    `Acceptance` of the task whose change risks it.
  - Close every binding line across tasks, `## Goal`, and `## Assumptions` per
    the `references/outcome-guide.md` closure test and
    `references/task-decomposition-guide.md` `Single reading`, naming exact
    fields, values, or slots on every carved exception:
    - A line carrying `SPEC.md` keeps its members, keys, and events.
    - A plan-added line closes on members, keys, and events `SPEC.md` or source
      names, plus a named **Default outcome** for the rest, never through a
      re-keyed rule, filing a cut record for its unnamed members or host
      bypasses.
  - Bound each producer task's `Acceptance` per the
    `references/outcome-guide.md` **Consumer bound**: the inputs and fields its
    dependents' `Acceptance` and its `Satisfies` lines act on.
  - For prose, per `references/verification-guide.md`, name what the text must
    convey.
  - For a `Satisfies: none` enabling task, write per-kind `Acceptance` per
    `references/task-decomposition-guide.md`.
- Write `Verification` per `references/verification-guide.md`, as project
  commands or existing test targets honoring project-root `TESTING*.md` commands
  and prerequisites when present:
  - Map every `Acceptance` line outside prose and recorded measurements to at
    least one step proving it (**Realistic tests** **Proof required**), and
    trace every step to the `Acceptance` lines it proves (**Relevant**).
    `Acceptance` consisting strictly of prose or recorded measurements takes
    project checks alone.
  - Keep each step concrete, deterministic, and proportional, never naming
    invocation mechanics, test design, or review procedures.
  - Bind each step to tooling confirmed available now or installed by a
    dependency task.
  - Schedule a tooling task strictly for tooling the `SPEC.md`
    `Testing strategy` admits, verifying it with one smoke run, never its own
    test suite.
  - Map a behavior an existing test or an earlier task's test already proves to
    that test, never re-proving it.
  - Plan each measured outcome per the guide's **Recorded measurements**: a task
    whose `Acceptance` records the result in the project's durable docs with its
    harness in scratch (unless the project's own checks already run it), judged
    by reading rather than a measurement `Verification` step.
  - Carry `SPEC.md` residual risks—and each stated worst case—into `Risk notes`,
    stating the worst case per **Honest residuals** for any unmeasured gain,
    cost, model behavior, or host behavior planning adds.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`,
  `references/holistic-change-guide.md`,
  `references/task-decomposition-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `PLAN.md`.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **`AGENTS.md` authority**: when `AGENTS.md` exists at project root, its
  constraints, conventions, and gates bind the entire plan—every section, task,
  and verification step.
- **Write scope**: restrict writes to `.spae/current/PLAN.md` and
  `.spae/current/STATE.json`. Forbid all other writes. Write incidental run
  outputs—logs, reports, experiment files—to scratch: a private temporary
  directory outside the project, removed when the run ends. Scratch writes and
  byproducts of a command run for evidence, such as formatter rewrites, never
  count as this phase's writes. Never run a command for its write effect outside
  this scope. Limit source reads to codebase fit and preserved behaviors at
  risk.
- **Phase boundary**: hand off work to `/inspect` without executing tasks.
- **Version control and release**: never create tasks for version control (git
  staging, commits, branches, tags) or release operations (package publishing,
  deployments). Plan scope ends when local tests pass. Never stage or commit
  `.spae/` or execute git mutations.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never write a task step presuming human
  execution, an attended or interactive terminal, or human presence. Translate
  such a need into automated evidence, else file a cut record as a residual
  risk, stating its worst case per `references/verification-guide.md` **Honest
  residuals** when applicable.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt at once with no further writes (making zero writes
  on a `GATE` halt) and report `Failed` with a diagnostic under `Findings`:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holds unparseable JSON syntax.
  - `STATE.json` `phase` other than `plan`, or explicit `status` other than
    `"active"`.
  - `SPEC.md` missing, empty, malformed (missing required sections or
    unparseable structure), or holding zero `R-NNN` requirements.
  - A spec-side defect, naming its `R-NNN` or `F-NNN` line and the evidence.
    Closed list:
    - Lines that can't hold together: mutually exclusive `R-NNN`s or `F-NNN`
      targets, or one contradicting `SPEC.md` `Out of scope`, `Assumptions`,
      `Testing strategy`, or `AGENTS.md`.
    - A line resting on a premise the source falsifies.
    - A line no automated evidence can prove.
    - Wording with two readings, surviving `SPEC.md` context and codebase
      evidence, that lead to different code.
  - A decomposition leaving zero actionable `T-NNN` tasks.

## Verification

- `PLAN.md` holds at least one `T-NNN` task matching `references/PLAN.md`
  structure in full and complies with `references/prose-protocol.md` (zero
  copular verb forms, terse lists, idiomatic markdown).
- `PLAN.md` stays self-contained: non-standard terms carry definitions on first
  use, and zero references to conversation context, prior runs, ephemeral
  proposal paths, or `VERIFY.md` survive.
- Every coverage item maps to at least one task's `Satisfies`, and any split
  item satisfies split-clause completeness per
  `references/task-decomposition-guide.md`.
- Every preserved behavior at risk—worded from its source alone—appears in the
  `Acceptance` of the task whose change risks it.
- No `PLAN.md` line narrows, widens, or reinterprets `SPEC.md` or states a
  re-keyed rule.
- Every task carries an `Intent` distilled from its `Satisfies` outcomes, or—for
  a `Satisfies: none` enabling task—its structural purpose toward the plan
  `## Goal`, with `Context` naming its admitted kind and rationale.
- Task IDs run contiguously from `T-001`. Mermaid `Task graph` edges, the
  overview list (ID, title, `(depends on ...)`), and per-task
  headers/`Dependencies` mirror one another identically.
- Plan `## Goal` (`Success criteria`), `## Assumptions`, and `## Risk notes`
  hold zero contradictions against `AGENTS.md`, `SPEC.md`, source code, task
  `Acceptance`, or one another, and `## Assumptions` carries `SPEC.md`
  assumptions and exclusions plus every cut record.
- Every plan section, task, and `Verification` step conforms to project-root
  `AGENTS.md` when present.
- Every task's `Acceptance` follows **Directives**:
  - Observable, falsifiable `Satisfies` outcomes in `SPEC.md` wording.
  - Every failure mode and edge case **Realistic tests** **Exhaustive** demands,
    and none beyond.
  - For prose, what the text must convey.
- Every task traces both ways:
  - Every `Satisfies` ID names a coverage item the task implements and proves
    through its own `Verification`—or reading against `Acceptance`, for prose
    and recorded measurements.
  - Every `Acceptance` line outside prose and recorded measurements—preserved
    behaviors at risk and enabling-task `Acceptance` included—maps to at least
    one `Verification` step, and every step traces to an `Acceptance` line.
  - Every coverage item its `Acceptance` implements appears in its `Satisfies`.
  - Every `Acceptance` line traces to a listed `Satisfies` ID, a preserved
    behavior at risk, or an admitted enabling role.
- Every task's `Verification` follows **Directives** and
  `references/verification-guide.md`, honoring project-root `TESTING*.md`
  commands and prerequisites when present, and includes test execution—one smoke
  run for an enabling tooling task, project checks alone when `Acceptance`
  consists strictly of prose or recorded measurements. No step carries
  invocation mechanics or presumes human execution, an attended or interactive
  terminal, or human presence.
- Every measured outcome maps to a task recording its result per
  `references/verification-guide.md` **Recorded measurements**—never run as a
  `Verification` step—and no task keeps a measurement harness in the project
  outside the project's own checks.
- Every `SPEC.md` residual risk—and any residual risk planning adds—appears in
  `Risk notes`, stating its worst case per `references/verification-guide.md`
  **Honest residuals** for any unmeasured gain, cost, model behavior, or host
  behavior.
- Every task stays self-contained and isolated per **Directives**:
  - `Scope` completeness: `Scope` names every module, contract, and direct
    dependent `Acceptance` changes, with no conflict against off-limits areas.
  - No hidden coupling: its `Scope` and `Acceptance` rely strictly on outputs of
    its `Dependencies` tasks through their stated `Acceptance` contracts, per
    `references/task-decomposition-guide.md` `Live reliance`.
  - No line (`Intent`, `Scope`, `Acceptance`, `Context`, `Verification`)
    contradicts another of its lines, `## Goal`, `## Assumptions`,
    `## Risk notes`, any `SPEC.md` line, `AGENTS.md`, or source code.
  - No two tasks—across all task pairs—assert incompatible behavior, contracts,
    or file states.
  - Newly prescribed symbols, paths, CLI flags, config keys, and domain terms
    keep consistent names across tasks.
- `PLAN.md` satisfies every `references/task-decomposition-guide.md` contract:
  **Partitioning**, **Merge predicate**, **Working-state continuity**,
  **Enabling tasks**, **Dependency graph hygiene**, and **Linear ordering**,
  leaving zero `Over-size signal`, `Horizontal layer split`, merge candidates,
  cycles, or ungrounded edges.
- Every binding outcome and concern belongs to one owner task at its owning
  mechanism per `references/holistic-change-guide.md`, and dependents rely on it
  through the owner's `Acceptance`, never restating it. No `Scope`,
  `Acceptance`, or `Guidance` line targets a symptom site or a parallel
  mechanism beside a source-confirmed owner, absent a `SPEC.md` demand. Every
  producer task's `Acceptance` passes the `references/outcome-guide.md`
  **Consumer bound**.
- Every binding task line passes the `references/outcome-guide.md` substitution
  test. Every plan-added line passes its closure, observability, and premise
  tests and `references/task-decomposition-guide.md` `Single reading`, as does
  every factual claim in `## Risk notes`. No binding line carves an exception
  into another without naming the exact fields, values, or slots it covers.
  `Context` holds no derivable fact beyond entry-point paths, revision-focus
  evidence, task-bound exclusions, bounding `SPEC.md` or plan `Assumptions`, and
  enabling kind and rationale.
- Every task-bound exclusion and bounding `SPEC.md` or plan `Assumptions` entry
  appears in its task's `Context`.
- Every `Guidance` line follows `references/outcome-guide.md` `## Guidance` and
  its premise test, and contradicts no binding line, exclusion, other `Guidance`
  line in the task, `AGENTS.md` rule, `TESTING*.md` rule, `SPEC.md` item, or
  repository fact.
- Complete `PLAN.md` draft passes `references/artifact-audit-guide.md` with zero
  gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
- Zero tasks mandate version control or release operations.
- `STATE.json` specifies `phase: "inspect"`, `status: "active"`, `cursor: {}`,
  and `tasks` mapping every `PLAN.md` task ID to `"todo"` with zero phantom
  keys, confirmed by fresh read.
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
  - [Terse list of actions taken]
- **Files**:
  - [Terse list of affected files]
- **Findings**:
  - [Terse list of notable findings]
- **Summary**:
  - [Terse list of summary of changes]

> **`SPAE` Status** • `[workstream-name]`
> **Result**: [Plan Complete | Failed]
> **Next Phase**: `/inspect`  _(unless failed)_
> **Impact**: [Terse impact statement]
>
> _Run `/inspect` to optimize and verify `PLAN.md`._  _(unless failed)_
```
<!-- prettier-ignore-end -->

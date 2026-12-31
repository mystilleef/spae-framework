---
name: spae-inspect
description: >-
  Optimization & Verification for the `SPAE` framework. Audits `PLAN.md` as one
  unit, and against `SPEC.md`, for gaps, contradictions, inconsistencies, and
  ambiguities, then repairs each. Use when `STATE.json` reads `phase: inspect`.
user-invocable: true
argument-hint: ""
---

# Inspect (`SPAE`)

## When to use

- `STATE.json` reads `phase: inspect`: audit `PLAN.md` against `SPEC.md` and
  codebase constraints before execution.

## Goal

- Find gaps, contradictions, inconsistencies, incoherence, and ambiguities
  within `PLAN.md` and against `SPEC.md` and relevant codebase context, and fix
  each fully in `PLAN.md`—carrying `SPEC.md` as written—matching correction
  depth to finding severity, not diff size.
- Advance the `workstream` to `phase: build`.

## Input

Limit reads to what the inspection requires:

- `.spae/current/SPEC.md`, with structure and section status in
  `references/SPEC.md`.
- `.spae/current/PLAN.md`, matching `references/PLAN.md`.
- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `AGENTS.md` at project root, when present, for binding constraints,
  conventions, and gates.
- Repository source, for analysis and preserved behaviors at risk, plus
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
   - Confirm `.spae/current/SPEC.md` and `.spae/current/PLAN.md` exist, hold
     content, parse cleanly per `references/SPEC.md` and `references/PLAN.md`,
     and carry at least one `R-NNN` requirement and one `T-NNN` task.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - Source code and `SPEC.md` stay unmodified, with no write before `PERSIST`.
   - Read `AGENTS.md` at project root in full when present.
   - Read `SPEC.md` and `PLAN.md` in full, capturing every coverage item into a
     coverage checklist, keyed on the IDs present: a retired `R-NNN` leaves a
     gap.
3. **PLAN**—Read testing guides and run gap analysis:
   - Read each project-root `TESTING*.md` covering the files under test, when
     present.
   - Sweep `PLAN.md` as one unit for contradictions, inconsistencies,
     incoherence, and ambiguities: each task's lines against one another, every
     task pair, plan sections against tasks, and every line against `SPEC.md`.
   - Identify the direct dependents of each surface the tasks change, plus the
     baseline behaviors and met `R-NNN`s resting on each, for preserved
     behaviors at risk.
   - Judge `PLAN.md` against every **Verification** `Must fix` and `Should fix`
     criterion, recording each failure as a finding of that class.
   - Record any other gap against `AGENTS.md`, `SPEC.md`, or the
     codebase—concrete bug, regression, contract break—under the class its
     impact matches.
   - Log notes that shouldn't expand scope as `Observations`, which change
     nothing.
   - Declare each finding's repair, halting on any **Halt conditions** entry.
4. **ACT**—Repair every `PLAN`-recorded or `VERIFY`-surfaced `Must fix` or
   `Should fix` finding in a working `PLAN.md` draft matching
   `references/PLAN.md`, changing nothing absent such a finding:
   - Template, prose, or self-containment defect: conform to
     `references/PLAN.md`, `references/prose-protocol.md`, and the
     **Verification** self-containment criterion.
   - Coverage and tracing:
     - Uncovered coverage item or dropped split sub-clause: add or extend a task
       so one owner covers each sub-clause per
       `references/task-decomposition-guide.md` **Partitioning**.
     - Overstated `Satisfies`: drop the ID, restoring lost coverage through a
       new or extended task. `Acceptance` implementing an unlisted coverage
       item: list its ID, or move the line to its owner task.
     - With a focus, `Acceptance` straying from its `F-NNN` target, or `Context`
       lacking the entry's source-confirmed `Evidence`: rewrite the `Acceptance`
       to the target, and carry the `Evidence`.
     - Preserved behavior at risk absent from the `Acceptance` of the task whose
       change risks it: add it there. A clause beyond its source: cut it.
     - Missing or vague `Intent`: backfill or sharpen from its `Satisfies`
       outcomes, or for an enabling task, from `Context` and the plan `## Goal`.
     - List standing for a referenced closed set (an `R-NNN`'s gates, a
       `SPEC.md` enumeration) yet omitting members: name every member from its
       reference.
   - Contradictions:
     - Plan line narrowing, widening, reinterpreting, or contradicting
       `SPEC.md`, stating a re-keyed rule, or—in `Acceptance`—tracing to no
       listed `Satisfies` ID, preserved behavior at risk, or admitted enabling
       role: rewrite it to `SPEC.md` as written, else cut it.
     - Conflict—one bound, value, or rule stated differently included—within a
       task, across any task pair, or among tasks, `## Goal`, `## Assumptions`,
       `## Risk notes`, `AGENTS.md`, and source code: rewrite the losing plan
       line per **Precedence**.
     - `## Assumptions` lacking a `SPEC.md` assumption or exclusion, or a cut
       record: add it, re-checking `## Goal` `Success criteria` after any cut.
   - Self-contained units, per `references/outcome-guide.md` **Self-contained
     units**:
     - Incomplete `Scope`: expand it to cover every module, contract, and direct
       dependent `Acceptance` changes, resolving off-limits conflicts per
       **Precedence**.
     - Hidden coupling: add the missing dependency, or rebind the reliance to
       the dependency's stated `Acceptance` contract.
     - Failed `references/task-decomposition-guide.md` `Live reliance`: rebind
       the consumer per that contract, else remove the reliance and file a cut
       record.
     - Producer failing `references/outcome-guide.md` **Consumer bound**: narrow
       it per that rule, counting its `Satisfies` lines as consumers, and file a
       cut record.
     - Task-bound exclusion or bounding `SPEC.md` or plan `Assumptions` entry
       missing from `Context`: add it. Derivable `Context` fact beyond
       entry-point paths, revision-focus evidence, task-bound exclusions,
       bounding `SPEC.md` or plan `Assumptions`, or enabling kind and rationale:
       trim it.
   - Binding lines, per `references/outcome-guide.md` **Rules**:
     - Prescriptive line failing the substitution test: restate it as the
       outcome or constraint it protects and move its method to `Guidance`, else
       remove it.
     - Plan-added line failing the premise, observability, or closure test or
       `references/task-decomposition-guide.md` `Single reading`, or carving an
       unnamed exception into another line: restate it per the failing rule,
       naming an exception's exact fields, values, or slots, else cut it and
       file a cut record.
     - `Acceptance` failing **Accountability**: restate it observable and
       falsifiable—a carried outcome in `SPEC.md` wording under the reading
       **Spec authority** settles—pinning ambiguous prose with an **Examples**
       pair, else cut a plan-added line and file a cut record. A
       `Satisfies: none` task takes per-kind `Acceptance` per
       `references/task-decomposition-guide.md`.
     - `Guidance` line breaking `references/outcome-guide.md` `## Guidance` or
       its premise test, or contradicting a binding line, exclusion, other
       `Guidance` line in the task, `AGENTS.md`, `TESTING*.md`, `SPEC.md`, or
       source: correct it from _read-only_ source or manifest evidence, else
       remove it.
   - Tests and evidence, per `references/verification-guide.md`:
     - `Acceptance` lacking a failure mode or edge case **Realistic tests**
       **Exhaustive** demands—one its `Satisfies` lines name, or a branch, error
       path, or boundary the task's own change adds: add it. One beyond them:
       cut it.
     - `Acceptance` line outside prose and recorded measurements lacking a
       proving step, or a step breaching `TESTING*.md`: bind or rewrite the step
       to the matching `TESTING*.md` or project command.
     - Step proving no `Acceptance` line: drop it.
     - Step breaking **Proportionality**, **Prose by reading**, **Isolation**,
       **Feasibility before execution**, or **Realistic tests** **Banned**:
       rebind it to the cheapest proving evidence.
     - Step breaking **Observation** or **Self-contained runs**: rebind it,
       first fit wins:
       1. Evidence the step derives from the state it judges.
       2. A recording the project keeps, produced through the task's `Scope` and
          `Acceptance`.
     - `Acceptance` line left unprovable by these routes: demote a plan-added
       line per **Honest residuals** and file a cut record. A `SPEC.md` outcome
       no automated evidence can prove halts per **Halt conditions**.
     - Measured outcome breaking **Recorded measurements**: rebind it per that
       rule.
     - Invocation mechanics in `Verification`: reduce to the project command.
     - `SPEC.md` residual risk missing from `Risk notes`, or a gain, cost, model
       behavior, or host behavior residual lacking its worst case: carry it and
       state its worst case per **Honest residuals**, logging under
       `Observations` when a demotion fails the **Worst-case gate**.
   - Decomposition, per `references/task-decomposition-guide.md`:
     - Invalid `Satisfies: none` task: conform it to **Enabling tasks**, else
       remove it.
     - Granularity, partitioning, or working-state defect: split
       `Over-size signal` tasks, fold, promote to an admitted enabling kind, or
       remove any `Horizontal layer split`, combine merge candidates, and
       restore `Working-state prefix` per **Working-state continuity**.
     - Restated outcome or patchwork per `references/holistic-change-guide.md`:
       keep the outcome or concern in its owner task, rebinding each dependent
       to the owner's `Acceptance` and each patchwork line to the owning
       mechanism, else strip a patchwork hint. Keep patchwork a `SPEC.md`
       requirement demands, logged under `Observations`.
     - Inconsistent naming across tasks for a newly prescribed symbol, path, CLI
       flag, config key, or term: conform to `SPEC.md` and codebase conventions,
       else to the earliest defining task's `Acceptance`.
     - Version control or release step: strip it, removing any task left empty.
     - Dependency or ordering defect: repair per **Dependency graph hygiene**
       (breaking cycles by ungrounded edge → compatible seam → merge) and
       **Linear ordering**.
     - After any add, remove, split, merge, or reorder, or on ID or graph drift:
       renumber contiguously from `T-001` and sync task headers, Mermaid
       `Task graph` edges, the overview list (ID, title, `(depends on ...)`),
       and `Dependencies` in lockstep.
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for `PLAN.md`:
   - Audit the complete `PLAN.md` draft per `references/artifact-audit-guide.md`
     for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies,
     and contradictions—return to `ACT` to fix every finding before proceeding.
   - Classify any finding as `Must fix` or `Should fix` per **Verification**.
     Return to `ACT` to fix each, then re-enter `VERIFY`.
   - Exit once every criterion passes. Halt on **Halt conditions** alone.
6. **PERSIST**—Write in order:
   - Write the refined `PLAN.md` when any repair changed it.
   - Write `STATE.json` per `references/STATE.md` exit snapshot.
   - Re-read `STATE.json`. On a mismatch against **Verification** state
     criteria, rewrite and re-read before `REPORT`.
7. **REPORT**—Emit result following result directives and using result template:
   - `Result`: `Revised` when `PERSIST` wrote `PLAN.md`, else `Ready`.
   - List findings under `Findings` by class: `Must fix`, `Should fix`,
     `Observations`.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Align with existing codebase patterns and avoid speculative design.
- Refine and optimize `PLAN.md` for agent consumption: agents read it for varied
  purposes, with no memory of this run. Keep rewritten tasks self-contained,
  explicit, and token-dense, and write each task's `Context` to supply every
  fact a fresh agent needs and can't derive, including facts inspection alone
  surfaces. Record inspection hints in the `Guidance` of each rewritten task
  once they pass the **Verification** `Guidance` criterion _read-only_.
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
    they carry as written, logged under `Observations`.
- **Precedence**: in a conflict, rewrite the losing plan line—`AGENTS.md` wins
  first, then `SPEC.md` on requirements, then source code on facts. Where all
  stay silent, conform the later task to the earlier task's `Acceptance`
  contract, and a task's own lines to its `Intent`.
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
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`,
  `references/holistic-change-guide.md`,
  `references/task-decomposition-guide.md`, and
  `references/artifact-audit-guide.md` before editing or auditing `PLAN.md`.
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
  this scope. Limit source reads to analysis.
- **Phase boundary**: hand off work to `/build` without executing tasks.
- **Version control and release**: never permit tasks for version control (git
  staging, commits, branches, tags) or release operations (package publishing,
  deployments). Never stage or commit `.spae/` or execute git mutations.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never leave a task step presuming human
  execution, an attended or interactive terminal, or human presence. Translate
  such a need into automated evidence, else file a cut record as a residual
  risk, stating its worst case per `references/verification-guide.md` **Honest
  residuals** when applicable.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt at once without writing and report `Failed` with a
  diagnostic under `Findings`:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holds unparseable JSON syntax.
  - `STATE.json` `phase` other than `inspect`, or explicit `status` other than
    `"active"`.
  - `SPEC.md` or `PLAN.md` missing, empty, or malformed (missing required
    sections or unparseable structure), `SPEC.md` holding zero `R-NNN`
    requirements, or `PLAN.md` holding zero `T-NNN` tasks (at entry or after
    repairs).
  - A spec-side defect, naming its `R-NNN` or `F-NNN` line and the evidence.
    Closed list:
    - Lines that can't hold together: mutually exclusive `R-NNN`s or `F-NNN`
      targets, or one contradicting `SPEC.md` `Out of scope`, `Assumptions`,
      `Testing strategy`, or `AGENTS.md`.
    - A line resting on a premise the source falsifies.
    - A line no automated evidence can prove.
    - Wording with two readings, surviving `SPEC.md` context and codebase
      evidence, that lead to different code.
- **Scope control**: keep `/inspect` lightweight, adding no requirements,
  features, tasks, or approval gates absent grounding in `AGENTS.md`, `SPEC.md`,
  or a concrete codebase constraint.

## Verification

- Every recorded `Must fix` and `Should fix` finding resolved in `PLAN.md`.
- Complete `PLAN.md` draft passes `references/artifact-audit-guide.md` with zero
  gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
- **`Must fix`** criteria—failure breaks requirements, contracts, safety, or
  verification:
  - `PLAN.md` holds at least one `T-NNN` task matching `references/PLAN.md` and
    `references/prose-protocol.md` (zero copular verb forms, terse lists,
    idiomatic markdown).
  - Self-containment: `PLAN.md` defines non-standard terms on first use and
    omits references to conversation context, prior runs, ephemeral proposal
    paths, or `VERIFY.md`.
  - Every task, plan section, and `Verification` step conforms to project-root
    `AGENTS.md` when present.
  - Every coverage item maps to at least one task's `Satisfies`, and any split
    item satisfies split-clause completeness per
    `references/task-decomposition-guide.md`.
  - Every preserved behavior at risk—worded from its source alone—appears in the
    `Acceptance` of the task whose change risks it.
  - No `PLAN.md` line narrows, widens, or reinterprets `SPEC.md` or states a
    re-keyed rule.
  - Every task traces both ways:
    - Every `Satisfies` ID names a coverage item the task implements and proves
      through its own `Verification`—or reading against `Acceptance`, for prose
      and recorded measurements.
    - Every coverage item its `Acceptance` implements appears in its
      `Satisfies`.
    - Every `Acceptance` line traces to a listed `Satisfies` ID, a preserved
      behavior at risk, or an admitted enabling role. With a focus, it follows
      its `F-NNN` target, and `Context` carries the entry's source-confirmed
      `Evidence`.
    - Every `Acceptance` line outside prose and recorded measurements—preserved
      behaviors at risk and enabling-task `Acceptance` included—maps to at least
      one `Verification` step.
    - Every list standing for a referenced closed set names every member of its
      reference.
  - Every `Satisfies`-bearing task's `Acceptance` names every failure mode and
    edge case `references/verification-guide.md` **Realistic tests**
    **Exhaustive** demands: those its `Satisfies` lines name, and every branch,
    error path, and boundary the task's own change adds.
  - Every plan-added binding line—across tasks, `## Goal`, and
    `## Assumptions`—passes the `references/outcome-guide.md` premise, closure,
    and observability tests and `references/task-decomposition-guide.md`
    `Single reading`, and every factual claim in `## Risk notes` passes the
    premise test. No binding line carves an exception into another without
    naming the exact fields, values, or slots it covers.
  - Every task carries an `Intent` line.
  - Task IDs run contiguously from `T-001`. Mermaid `Task graph` edges, the
    overview list (ID, title, `(depends on ...)`), and per-task
    headers/`Dependencies` mirror one another identically, forming an acyclic
    graph in topological ID order.
  - Every prefix `T-001..T-k` preserves `Working-state prefix`, and every
    `Satisfies: none` task passes **Enabling tasks**, per
    `references/task-decomposition-guide.md`.
  - The plan `## Goal` (`Success criteria`), `## Assumptions`, and
    `## Risk notes` hold zero contradictions against `AGENTS.md`, `SPEC.md`,
    source code, task `Acceptance`, or one another, and `## Assumptions` carries
    `SPEC.md` assumptions and exclusions plus every cut record.
  - Every task stays self-contained and isolated per
    `references/outcome-guide.md` **Self-contained units**:
    - `Scope` completeness: `Scope` names every module, contract, and direct
      dependent `Acceptance` changes, with no conflict against off-limits areas.
    - No missing or hidden coupling: its `Scope` and `Acceptance` rely strictly
      on outputs of its `Dependencies` tasks through their stated `Acceptance`
      contracts, per `references/task-decomposition-guide.md` `Live reliance`
      and `references/outcome-guide.md` **Consumer bound**.
    - No line—`Intent`, `Scope`, `Acceptance`, `Context`,
      `Verification`—contradicts another of its lines, `## Goal`,
      `## Assumptions`, `## Risk notes`, any `SPEC.md` line, `AGENTS.md`, or
      source code.
    - No two tasks—across all task pairs—assert incompatible behavior,
      contracts, or file states, or state one bound, value, or rule differently.
    - Every `Verification` step honors project-root `TESTING*.md` commands and
      prerequisites when present, binds to tooling confirmed available now or
      installed by a dependency task, and meets
      `references/verification-guide.md` **Feasibility before execution**,
      **Observation**, and **Self-contained runs**.
  - Zero tasks mandate version control or release operations, and zero task
    steps presume human execution, an attended or interactive terminal, or human
    presence.
  - Every measured outcome follows `references/verification-guide.md` **Recorded
    measurements**. Every `SPEC.md` residual risk—plus any the plan or
    inspection adds—appears in `Risk notes`, and every gain, cost, model
    behavior, or host behavior residual states its worst case per **Honest
    residuals**.
- **`Should fix`** criteria—failure adds risk or complicates execution:
  - Every `Intent` names an actionable goal.
  - `PLAN.md` meets `references/task-decomposition-guide.md` **Partitioning**,
    **Merge predicate**, **Dependency graph hygiene**, and **Linear ordering**,
    leaving zero `Over-size signal`, `Horizontal layer split`, merge candidates,
    ungrounded, encapsulated transitive, or artificial sequential edges, or
    ready-set order inversions.
  - Every binding outcome and concern belongs to one owner task at its owning
    mechanism per `references/holistic-change-guide.md`, and dependents rely on
    it through the owner's `Acceptance`, never restating it. No `Scope`,
    `Acceptance`, or `Guidance` line targets a symptom site or a parallel
    mechanism beside a source-confirmed owner, absent a `SPEC.md` demand.
  - Every task-bound exclusion and bounding `SPEC.md` or plan `Assumptions`
    entry appears in its task's `Context`.
  - Every `Satisfies`-bearing task's `Acceptance` states observable, falsifiable
    `Satisfies` outcomes in `SPEC.md` wording per `references/outcome-guide.md`
    **Accountability** (pinning **Examples** input→output pair when prose stays
    ambiguous, zero subjective qualifiers), and for prose, what the text must
    convey.
  - Newly prescribed symbols, paths, CLI flags, config keys, and domain terms
    keep consistent names across tasks.
  - No `Acceptance` names a failure mode or edge case beyond those **Realistic
    tests** **Exhaustive** demands.
  - Every task's `Verification` includes test execution—one smoke run for an
    enabling tooling task, project checks alone when `Acceptance` consists
    strictly of prose or recorded measurements—and every step traces to the
    `Acceptance` lines it proves, carrying no invocation mechanics and breaking
    none of **Proportionality**, **Prose by reading**, **Isolation**, or
    **Realistic tests** **Banned**.
  - Every binding task line passes the `references/outcome-guide.md`
    substitution test. `Context` holds no derivable fact beyond entry-point
    paths, revision-focus evidence, task-bound exclusions, bounding `SPEC.md` or
    plan `Assumptions`, and enabling kind and rationale.
  - Every `Guidance` line follows `references/outcome-guide.md` `## Guidance`
    and its premise test, and contradicts no binding line, exclusion, other
    `Guidance` line in the task, `AGENTS.md` rule, `TESTING*.md` rule, `SPEC.md`
    item, or repository fact.
- `STATE.json` specifies `phase: "build"`, `status: "active"`,
  `cursor: {"active_task_id": "T-001"}`, and `tasks` mapping every `PLAN.md`
  task ID to `"todo"` with zero phantom keys, confirmed by fresh read.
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
> **Result**: [Ready | Revised | Failed]
> **Next Phase**: `/build`  _(unless failed)_
> **Impact**: [Terse impact statement]
>
> _Run `/build` next._  _(unless failed)_
```
<!-- prettier-ignore-end -->

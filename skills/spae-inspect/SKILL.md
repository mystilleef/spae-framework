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
  each fully, matching correction depth to finding severity, not diff size.
- Advance the `workstream` to `phase: build`.

## Input

Read only what the inspection requires:

- `.spae/current/SPEC.md`.
- `.spae/current/PLAN.md`, matching `references/PLAN.md`.
- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `AGENTS.md` at project root, when present, for binding constraints,
  conventions, and gates.
- Repository source, for analysis.
- Project-root testing guides (`TESTING*.md`) covering the files under test,
  when present, for test commands and prerequisites: `TESTING.md` covers the
  main language, `TESTING-<LANG>.md` the named one (`TESTING-LUA.md` for
  `*.lua`).

Never read `.spae/current/VERIFY.md`, since `SPEC.md` holds all requirements.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     Halt on explicit `status` outside `"active"`. `PERSIST` writes the healed
     fields.
   - Confirm `.spae/current/SPEC.md` and `.spae/current/PLAN.md` exist, hold
     content, parse cleanly, and carry at least one `R-NNN` requirement and one
     `T-NNN` task.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - Source code and `SPEC.md` stay unmodified, with no write before `PERSIST`.
   - Read `AGENTS.md` at project root in full when present.
   - Read `SPEC.md` and `PLAN.md` in full, capturing every `R-NNN` into a
     coverage checklist.
3. **PLAN**—Run gap analysis:
   - Sweep `PLAN.md` as one unit for contradictions, inconsistencies,
     incoherence, and ambiguities: each task's lines against one another, every
     task pair, plan sections against tasks, and every line against `SPEC.md`.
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
     `references/PLAN.md` and `references/prose-protocol.md`, define
     non-standard terms on first use, and strip references to conversation
     context, prior runs, ephemeral proposal paths, or `VERIFY.md`.
   - Uncovered `R-NNN`: add or extend a task covering it.
   - Missing or vague `Intent`: backfill or sharpen from `SPEC.md`, or for an
     enabling task, from `Context` and the plan `## Goal`.
   - Plan `## Goal`, `## Assumptions`, or `## Risk notes` conflicting with
     `AGENTS.md`, `SPEC.md` (or its narrowed contract), source code, task
     `Acceptance`, or one another, or `## Assumptions` omitting `SPEC.md`
     assumptions or exclusions, or plan- or inspection-cut exclusions: rewrite
     to conform—`AGENTS.md` overrides all, `SPEC.md` (or its narrowed contract)
     wins on requirements, source code on facts. Re-check `## Goal`
     `Success criteria` and sync `## Assumptions` (`Out of scope`) whenever
     narrowing an `R-NNN` or demoting an outcome to `Risk notes`.
   - Task failing `references/outcome-guide.md` **Self-contained units**:
     - Conflict—one bound, value, or rule stated differently included—with
       `AGENTS.md`, any `SPEC.md` `R-NNN` (or its narrowed contract), `SPEC.md`
       `Out of scope`, `Assumptions`, or `Testing strategy`, source code, any
       other task (across all task pairs), `## Goal`, `## Assumptions`,
       `## Risk notes`, or its own lines: rewrite the task to
       conform—`AGENTS.md` overrides all, `SPEC.md` (or its narrowed contract)
       wins on requirements, source code on facts. Where all stay silent,
       conform the later task to the earlier task's `Acceptance` contract, and a
       task's own lines to its `Intent`.
     - Incomplete `Scope`: expand `Scope` to cover every module, contract, and
       direct dependent `Acceptance` changes (resolving off-limits conflicts),
       or narrow ungrounded `Acceptance`.
     - Hidden coupling: add the missing dependency, or rebind the reliance to
       the dependency's stated `Acceptance` contract.
     - Reliance failing **Live reliance**: rebind the consumer to an event or
       state its producer's `Acceptance` supplies when the consumer acts, else
       remove the reliance and record the cut in `Risk notes`.
     - Producer failing `references/outcome-guide.md` **Consumer bound**: narrow
       it to what consumers act on plus a named **Default outcome**, recording
       the cut in `Risk notes`.
     - `Verification` step creating, regenerating, or overwriting what it
       judges, or relying on another run's report or on state that run left
       outside the project: rebind it per `references/verification-guide.md`,
       first fit wins:
       1. Evidence the step derives from the state it judges.
       2. A recording the project keeps, produced through the task's `Scope` and
          `Acceptance`.
       3. Otherwise, demote its outcome to `Risk notes` (halting per **Halt
          conditions** when an entire `R-NNN` drops as wholly infeasible).
   - Other `SPEC.md` tension short of a **Halt conditions** entry: favor its
     requirements and log it under `Observations`.
   - Unjustified enabling task: state its rationale in `Context`, else remove
     it.
   - Prescriptive line failing the `references/outcome-guide.md` substitution
     test: restate it as the outcome or constraint it protects and move its
     method to the task `Guidance`, else remove it.
   - Binding claim or distinction the `references/outcome-guide.md` premise or
     observability test leaves unconfirmed:
     - When a confirmed observable, provable subset remains: narrow the plan
       line to that closest confirmed observable boundary, record the cut member
       in `## Assumptions` (`Out of scope`), `Risk notes`, and—when it bounds a
       task—as a task-bound exclusion, and log any `SPEC.md`-originating
       narrowing under `Observations` (judging `VERIFY` coverage against that
       narrowed contract).
     - When an entire `SPEC.md` `R-NNN` drops as wholly ungrounded,
       unobservable, or infeasible, leaving no provable narrowed contract: halt
       per **Halt conditions**.
   - `Guidance` line breaking `references/outcome-guide.md` `## Guidance` or its
     premise test—contradicting `AGENTS.md`, `SPEC.md`, source code, the task's
     binding lines, exclusions, or another `Guidance` line in the task, naming
     unconfirmed symbols, APIs, flags, contracts, exemplars, or declared test
     files/tooling, stating a binding claim, or relying on another task's
     `Guidance`: correct it from read-only source/manifest evidence, else remove
     it.
   - Ungrounded, widened, or ambiguous `Acceptance` line—including widening an
     ambiguous `SPEC.md` term, carrying an ambiguous `SPEC.md` term unresolved,
     stating a re-keyed rule, or using subjective or vague phrasing failing
     `references/outcome-guide.md` **Accountability** (or lacking a pinning
     **Examples** input→output pair when prose stays ambiguous): resolve from
     `SPEC.md` first, then codebase evidence, else narrow to the closest
     `SPEC.md`-grounded observable contract (or structural assurance for a
     `Satisfies: none` task), else remove it—recording cut readings as a
     task-bound exclusion, in `## Assumptions` (`Out of scope`), and in
     `Risk notes`, and logging any `SPEC.md` ambiguity under `Observations`.
   - Open or ambiguous binding line—in `Acceptance`, `Verification`, any other
     task field, `## Goal`, or `## Assumptions`—failing the
     `references/outcome-guide.md` closure test or **Single reading**, or
     carving an unnamed exception into another line:
     - Resolve a line failing **Single reading** to the reading `SPEC.md`, the
       task `Intent`, and source ground—naming its baseline, key scope, or
       owner—else narrow it as an open line.
     - For an unnamed exception carved into another line, name the exact fields,
       values, or slots it covers, else drop it.
     - Narrow an open line—implicit domains included—to the members, keys, and
       events `SPEC.md` names, else to the narrowest reading its requirement or
       task grounds, closing any remainder with a named **Default outcome**.
     - Record the cut members in `## Assumptions` (`Out of scope`), in
       `Risk notes`, and—when they bound a task—as a task-bound exclusion, and
       log the bounded `SPEC.md` line under `Observations`.
     - Bounding conforms to `SPEC.md`: an open line's checkable requirement
       consists of its grounded part alone. Never halt on a partial bounding
       leaving a provable contract.
   - Derivable `Context` fact beyond an entry-point path, task-bound exclusion,
     bounding `SPEC.md` or plan `Assumptions` entry, or enabling rationale: trim
     it.
   - Non-prose, non-measurement `Acceptance` line (including a preserved
     behavior at risk or enabling assurance) lacking a proving `Verification`
     step, or a command breaching project-root `TESTING*.md` commands or
     prerequisites: bind or rewrite it to the matching `TESTING*.md` or project
     command, else demote per `references/verification-guide.md` (halting per
     **Halt conditions** when an entire `R-NNN` drops as wholly infeasible).
   - Disproportionate or infeasible `Verification` step—re-proving covered
     logic, scripting assertions over prose wording, needing calibration or
     inadmissible tooling, or isolating beyond what suffices: trim it to the
     cheapest evidence, or demote it to `Risk notes` (halting per **Halt
     conditions** when an entire `R-NNN` drops as wholly infeasible).
   - Measured outcome run as a `Verification` step, left unrecorded, recorded
     only in scratch, or keeping its harness in the project outside the
     project's own checks: rebind it per `references/verification-guide.md`
     **Recorded measurements**.
   - Missing `SPEC.md` residual risk affecting execution scope, or gain, cost,
     model behavior, or host behavior residual in `Risk notes` lacking its worst
     case: carry it into `Risk notes` and state its worst case per
     `references/verification-guide.md` **Honest residuals**, logging under
     `Observations` when demoting an infeasible empirical outcome fails the
     **Worst-case gate**.
   - Tooling test suite: replace it with one smoke run.
   - Invocation mechanics in a `Verification` step: reduce it to the project
     command.
   - Overstated `Satisfies` ID: drop it, then add or extend a task when coverage
     drops.
   - Understated `Satisfies`—`Acceptance` implementing an unlisted `R-NNN`: list
     the ID, or move the line to the owner task for that outcome.
   - List standing for a referenced closed set (an `R-NNN`'s gates, a `SPEC.md`
     enumeration) yet omitting members: name every member from its reference.
   - Granularity: split a non-atomic task, and merge a merge candidate.
   - Restated outcome: keep it in its owner task, rebinding each dependent to
     the owner's `Acceptance`.
   - Inconsistent naming across tasks for a newly prescribed symbol, path, CLI
     flag, config key, or term: conform to `SPEC.md` and codebase conventions,
     else to the earliest defining task's `Acceptance`.
   - Missing task-bound exclusion or bounding `SPEC.md` or plan `Assumptions`
     entry: record it in the task's `Context`.
   - Version control or release step: strip it, removing any task left empty
     (halting per **Halt conditions** if zero tasks remain).
   - Ordering: reorder so every dependency precedes its dependent, and break a
     cycle by dropping an ungrounded edge, else merging its tasks.
   - Renumber after any add, remove, or reorder, or on non-contiguous IDs or
     overview-list/graph drift: assign contiguous IDs from `T-001` and update
     every `T-NNN` reference in lockstep—task headers, Mermaid `Task graph`
     edges, overview list (ID, title, `(depends on ...)`), and `Dependencies`
     fields.
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for `PLAN.md`:
   - Audit the complete `PLAN.md` draft per `references/artifact-audit-guide.md`
     for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies,
     and contradictions; return to `ACT` to fix every finding before proceeding.
   - Classify any audit finding as `Must fix` or `Should fix`; for any failure,
     return to `ACT`, fix, then re-enter `VERIFY`.
   - Exit only when every criterion passes; halt only on **Halt conditions**.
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
  fact a fresh agent needs and can't derive, including facts surfaced only
  during inspection. Record inspection hints in the `Guidance` of each rewritten
  task only after they pass the `references/outcome-guide.md` premise test
  read-only and contradict no binding line, exclusion, other `Guidance` line in
  the task, `AGENTS.md` rule, `SPEC.md` item, or repository fact.
- Apply these terms:
  - **Outcome group**: `Acceptance` lines sharing one component or contract,
    provable through one verification surface. An `R-NNN` spanning outcome
    groups splits into one task per group.
  - **Task-bound exclusion**: a settled rejection or residual risk from
    `SPEC.md` `Out of scope`, members a closed line leaves unnamed, or a claim,
    distinction, or reading the premise, observability, or ambiguity rules cut,
    bounding a task's outcomes.
  - **Realistic input**: per `references/outcome-guide.md` **Realistic input**,
    with `SPEC.md` as its source.
  - **Re-keyed rule**: a `SPEC.md` rule moved onto another key or scope, or an
    obligation bound across keys `SPEC.md` keeps separate.
  - **Single reading**: every consumer reads a line alike—each comparison names
    its baseline (`new`, `changed`, or `missing` against what), each match or
    identity key names the scope it spans (root, instance, or commit), each
    shared state names its owner, and no phrase admits two readings.
  - **Live reliance**: a consumed event, state, or result exists, under its
    producer's `Acceptance`, when the consumer acts; an asynchronous producer's
    state counts only after the event announcing it.
  - **Preserved behavior at risk**: existing runtime behavior of a changed
    surface's direct dependents—callers, importers, and configs—relying on a
    contract, data shape, or side effect the task's change alters on realistic
    input.
- Make each task's `Verification` concrete, deterministic, and proportional per
  `references/verification-guide.md`. Challenge each step's feasibility,
  isolation, observation, proportionality, and recorded-measurement compliance,
  then rewrite a failing step, trim an excessive one, or demote it to
  `Risk notes` (with its worst case per **Honest residuals** when applicable).
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`, and
  `references/artifact-audit-guide.md` before editing or auditing `PLAN.md`.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **`AGENTS.md` authority**: when `AGENTS.md` exists at project root, its
  constraints, conventions, and gates bind the entire plan—every section, task,
  and verification step.
- **Write scope**: write only `.spae/current/PLAN.md` and
  `.spae/current/STATE.json`. Forbid all other writes. Write incidental run
  outputs—logs, reports, experiment files—to scratch: a private temporary
  directory outside the project, removed when the run ends. Scratch writes and
  byproducts of a command run for evidence, such as formatter rewrites, never
  count as this phase's writes. Never run a command for its write effect outside
  this scope. Read source code only for analysis.
- **Phase boundary**: hand off work to `/build` without executing tasks.
- **Version control and release**: never permit tasks for version control (git
  staging, commits, branches, tags) or release operations (package publishing,
  deployments). Never stage or commit `.spae/` or execute git mutations.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never leave a task step presuming human
  execution, an attended or interactive terminal, or human presence. Translate
  such a need into automated evidence, else record it in `## Assumptions`
  (`Out of scope`) and `Risk notes` as a residual risk, stating its worst case
  per `references/verification-guide.md` **Honest residuals** when applicable.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt without writing and report `Failed` with a
  diagnostic under `Findings`:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holds unparseable JSON syntax.
  - `STATE.json` `phase` other than `inspect`, or explicit `status` other than
    `"active"`.
  - `SPEC.md` or `PLAN.md` missing, empty, or malformed (missing required
    sections or unparseable structure), `SPEC.md` holding zero `R-NNN`
    requirements, or `PLAN.md` holding zero `T-NNN` tasks (at entry or after
    repairs).
  - A `SPEC.md`-internal or `AGENTS.md` conflict no `PLAN.md` edit can resolve:
    mutually exclusive requirements, or requirements contradicting `SPEC.md`
    `Out of scope`, `Assumptions`, `Testing strategy`, or `AGENTS.md`.
  - A `SPEC.md` `R-NNN` that drops wholly as ungrounded, unobservable, or
    infeasible, leaving no provable narrowed contract to meet.
- **Scope control**: keep `/inspect` lightweight, adding no requirements,
  features, tasks, or approval gates absent grounding in `AGENTS.md`, `SPEC.md`,
  or a concrete codebase constraint.

## Verification

- Every recorded `Must fix` and `Should fix` finding resolved in `PLAN.md`.
- Complete `PLAN.md` draft passes `references/artifact-audit-guide.md` with
  zero gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
- **`Must fix`** criteria—failure breaks requirements, contracts, safety, or
  verification:
  - `PLAN.md` holds at least one `T-NNN` task matching `references/PLAN.md`
    structure and complies with `references/prose-protocol.md` (zero copular
    verb forms, terse lists, idiomatic markdown).
  - `PLAN.md` stays self-contained: non-standard terms carry definitions on
    first use, and zero references to conversation context, prior runs,
    ephemeral proposal paths, or `VERIFY.md` survive.
  - Every task, plan section, and `Verification` step conforms to project-root
    `AGENTS.md` when present.
  - Every `SPEC.md` `R-NNN` maps to at least one task's `Satisfies` (judging any
    partially narrowed `R-NNN` against its narrowed observable contract logged
    under `Observations`).
  - Every task traces both ways:
    - Every `Satisfies` ID names an `R-NNN` (or its narrowed contract) the task
      implements and proves through its own `Verification`—or reading against
      `Acceptance`, for prose and recorded measurements.
    - Every non-prose, non-measurement `Acceptance` line—including preserved
      behaviors at risk and enabling assurances—maps to at least one
      `Verification` step.
    - Every `R-NNN` its `Acceptance` implements appears in its `Satisfies`.
    - Every `Acceptance` line traces to a listed `R-NNN`, a preserved behavior
      at risk, or the enabling purpose, introducing no ungrounded widening,
      re-keyed rule, or unresolved carry-through of an ambiguous `SPEC.md` term.
    - Every list standing for a referenced closed set names every member of its
      reference.
  - Every binding line—across tasks, `## Goal`, and `## Assumptions`—plus every
    factual claim in `## Risk notes` passes the `references/outcome-guide.md`
    premise test. Every `Acceptance` and `Verification` line passes its closure
    and observability tests and **Single reading**, and no binding line carves
    an exception into another without naming the exact fields, values, or slots
    it covers.
  - Every task carries an `Intent` line.
  - Task IDs run contiguously from `T-001`. Mermaid `Task graph` edges, the
    overview list (ID, title, `(depends on ...)`), and per-task
    headers/`Dependencies` mirror one another identically, and every
    `Dependencies` ID numerically precedes its declaring task.
  - The plan `## Goal` (`Success criteria`), `## Assumptions`, and
    `## Risk notes` hold zero contradictions against `AGENTS.md`, `SPEC.md` (or
    its narrowed contract), source code, task `Acceptance`, or one another, and
    `## Assumptions` carries `SPEC.md` assumptions and exclusions plus plan- or
    inspection-cut exclusions.
  - Every task stays self-contained and isolated per
    `references/outcome-guide.md` **Self-contained units**: fresh agents holding
    only its text and the repository can build, test, and verify it, each in a
    separate run:
    - `Scope` completeness: `Scope` names every module, contract, and direct
      dependent `Acceptance` changes, with no conflict against off-limits areas.
    - No hidden coupling: its `Scope` and `Acceptance` rely only on outputs of
      its `Dependencies` tasks, only through their stated `Acceptance`
      contracts, and per **Live reliance** and **Consumer bound**.
    - No line—`Intent`, `Scope`, `Acceptance`, `Context`,
      `Verification`—contradicts another of its lines, `## Goal`,
      `## Assumptions`, `## Risk notes`, any `SPEC.md` `R-NNN` (or narrowed
      contract), `SPEC.md` `Out of scope`, `Assumptions`, or `Testing strategy`,
      `AGENTS.md`, or source code.
    - No two tasks—across all task pairs—assert incompatible behavior,
      contracts, or file states, or state one bound, value, or rule differently
      from each other or from `SPEC.md`.
    - Every `Verification` step honors project-root `TESTING*.md` commands and
      prerequisites when present, passes feasibility, and observes per
      `references/verification-guide.md`: bound to tooling confirmed available
      now or installed by a dependency task, requiring no calibration or
      inadmissible tooling, never creating, regenerating, or overwriting what it
      judges, and never relying on another run's report or on state that run
      left outside the project.
  - Zero tasks mandate version control or release operations.
  - No task step presumes human execution, an attended or interactive terminal,
    or human presence.
  - Every measured outcome runs as planned work recording its result per
    `references/verification-guide.md` **Recorded measurements**—never as a
    `Verification` step—and keeps no measurement harness in the project outside
    the project's own checks. Every `SPEC.md` residual risk affecting execution
    scope—plus any residual risk the plan or inspection adds—appears in
    `Risk notes`, and every gain, cost, model behavior, or host behavior
    residual states its worst case.
- **`Should fix`** criteria—failure adds risk or complicates execution:
  - Every `Intent` names an actionable goal.
  - Every task stays atomic: one outcome group, buildable in one run and judged
    clear in one verification pass, leaving the system working. No task's
    `Acceptance` spans outcome groups failing independently.
  - No merge candidate remains: bordering tasks form one unless any of these
    holds:
    - Each satisfies an `R-NNN` or serves as tooling setup or a final
      verification gate.
    - A third task must run between them.
    - Their merge would outgrow one run.
    - Their merge would span outcome groups failing independently.
  - Every binding outcome belongs to one owner task, and a dependent relies on
    it through the owner's `Acceptance`, never restating it.
  - Every task-bound exclusion and bounding `SPEC.md` or plan `Assumptions`
    entry appears in its task's `Context`.
  - Every `Satisfies`-bearing task's `Acceptance` states observable, falsifiable
    behaviors per `references/outcome-guide.md` **Accountability** (with a
    pinning **Examples** input→output pair when prose stays ambiguous—zero
    subjective qualifiers, for example, "gracefully" or "cleanly"), and for
    prose, what the text must convey. Every `Satisfies: none` task's
    `Acceptance` states structural assurances.
  - Newly prescribed symbols, paths, CLI flags, config keys, and domain terms
    keep consistent names across tasks.
  - Every failure mode or edge case in `Acceptance` stays grounded: `SPEC.md`
    names it, or a branch, error path, or boundary the task's own change
    introduces requires it on realistic input.
  - Every task's `Verification` includes test execution commands—one smoke run
    for an enabling tooling task, project checks alone when `Acceptance` holds
    only prose or recorded measurements—each mapped to the outcomes it proves,
    with no re-proof of covered logic, scripted assertion over prose wording,
    isolation beyond what suffices, or invocation mechanics.
  - Every binding task line passes the `references/outcome-guide.md`
    substitution test. Every binding line outside `Acceptance` and
    `Verification`—across tasks, `## Goal`, and `## Assumptions`—passes its
    closure and observability tests and **Single reading**. `Context` holds no
    derivable fact beyond entry-point paths, task-bound exclusions, bounding
    `SPEC.md` or plan `Assumptions`, and enabling rationale.
  - Every `Guidance` line follows `references/outcome-guide.md` `## Guidance`
    and its premise test, and contradicts no binding line, exclusion, other
    `Guidance` line in the task, `AGENTS.md` rule, `SPEC.md` item, or repository
    fact.
  - Every `Satisfies: none` task's `Context` states a credible enabling
    rationale.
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
- End every run—completion, short-circuit, early stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to exactly one template literal, verbatim. Report an early stop
  or halt lacking its own literal as `Failed`, with the reason under `Findings`.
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

# State-persistent atomic execution (`SPAE`) framework

The `SPAE` framework provides a high-bandwidth, state-persistent protocol for
large language model (`LLM`) agents. Agents drive every phase: they author,
consume, and act on every artifact, while humans supply intent and receive
verified outcomes. It enables complex technical execution across many sessions,
models, and harnesses without relying on conversational memory. It enforces
rigorous engineering practices: reading before writing, slicing work vertically,
and proving outcomes before advancing.

## Core principles

- **Agent-first artifacts**: agents author and consume every artifact, for
  varied purposes, with no memory of the authoring run. Refine and optimize each
  artifact for agent consumption: self-contained, explicit, and token-dense.
  Human readers come second.
- **Outcome-first artifacts**: artifacts state _what_ to achieve and _why_ as
  binding content, and may offer _how_ as advisory `Guidance`: hints and
  recommended solutions consumers weigh on their merits, then accept, partially
  accept, or ignore for a better solution. Acceptance and verification hold
  every consumer accountable, and no phase grades `Guidance` adherence.
  `outcome-guide.md` defines the rule.
- **Fault-tolerant resumption**: agents keep no internal state. Every invocation
  begins fresh, reading only external artifacts to determine the execution
  cursor. The `STATE.json` phase advances only on phase completion, so dropped
  connections, agent errors, or halted orchestration lose no finished work. Any
  harness resumes by rerunning the interrupted phase.
- **Harness agnosticism**: the protocol requires only file `I/O` and large
  language model prompting. It functions independently of specific tool wrappers
  or proprietary memory systems.
- **Maximum token density**: the system aggressively prunes context. Phases load
  only specific file sections required for the immediate task.
- **Atomic execution**: the framework decomposes all work into single-cycle
  tasks that leave the system in a working state. Each task carries one outcome
  group—`Acceptance` lines sharing one component or contract, provable through
  one verification surface—and stands alone, as each skill does: fresh, isolated
  agents build, test, and verify it in separate runs, needing only its text and
  the repository. Its lines stay closed, observable, and jointly satisfiable,
  and its `Context` names every exclusion bounding it. `/spec` audits the
  requirement set and `/inspect` audits tasks against the `outcome-guide.md`
  **Closure test**, **Premise test**, **Observability test**, **Consumer
  bound**, and **Self-contained units**.
- **Full autonomy**: no phase, task, or verification step may require human
  execution, an attended or interactive terminal, or a human physically present
  to observe or respond. Deterministic, unattended automated waits—polling,
  `backoff`, timeouts—don't count as human intervention. An
  unverifiable-without-a-human requirement classifies as a spec defect, not a
  valid testing or verification path.
- **Practical verification**: prove outcomes with automated evidence an agent
  produces unattended, never replicating manual human testing for its own sake
  or handing a human a step. Settle feasibility before execution, isolate runs
  from the user's live environment, execute requested empirical measurements
  as planned work recorded in durable docs (keeping harnesses in scratch), and
  record outcomes lacking practical evidence as residual risks—applying
  worst-case assumptions and the worst-case gate. Verification observes:
  `/check` and `/verify` rerun planned evidence on finished work (and read
  durable recordings), so no step creates, regenerates, or overwrites what it
  judges.
  `verification-guide.md` defines the evidence ladder and these rules, and
  **Verification roles** assigns each phase its part.

## Verification roles

Each phase skill states its own role, and no skill carries this list.

- **`/spec`**: decide the cheapest evidence proving each requirement, carry
  requested measurements as `R-NNN`s proven by durable recordings, record
  outcomes lacking practical evidence under `Out of scope` (with worst cases
  for unmeasured empirical residuals), and enforce the worst-case gate.
- **`/plan`**: bind each step to tooling confirmed available now, schedule
  admitted new tooling as a task, plan measured outcomes as durable-doc
  recording work with harnesses in scratch, and carry residual risks (with worst
  cases) to `Risk notes`.
- **`/inspect`**: challenge each step's feasibility, isolation, observation,
  proportionality, recorded-measurement compliance, and `Risk notes` worst
  cases, then rewrite failing steps or demote them to `Risk notes`.
- **`/build`, `/fix`**: execute steps as planned, never discovering, installing,
  or calibrating tooling ad hoc, run measurement harnesses in scratch (leaving
  none outside the project's own checks) while recording results in durable
  docs, and fail fast on a step that can't run.
- **`/check`**: run planned steps, and halt on a step that can't run for a cause
  outside the task diff. Flag as a gap a step the diff leaves unable to run, a
  task-written test breaking `verification-guide.md`, a missing or incomplete
  measurement recording whose worst case misses the outcome, or a measurement
  harness left outside the project's own checks.
- **`/verify`**: judge from automated evidence—flagging a measured `R-NNN`
  lacking a complete recording whose worst case misses the requirement—and treat
  `Out of scope` residual risks as observations, never verdict inputs.

## Execution guardrails

The framework prioritizes forward motion over workflow theater. To prevent
process inflation, agents maintaining or extending this framework must enforce
these constraints:

- **Protect the artifact limit**: reject any proposal to add new files beyond
  the core three and the ephemeral `VERIFY.md` and `FIX.md` signals.
- **Scale detail to task size**: don't force large-process behavior (heavy
  documentation) onto small tasks.
- **Prefer codebase fit**: reject speculative, new design in favor of existing
  patterns.
- **Reject process bloat**: reject any new phase or approval gate that doesn't
  materially improve execution reliability.
- **Prohibit `.spae` commits**: never stage or commit the `.spae/` directory.
  These artifacts maintain local execution state and don't belong in version
  control.
- **Enforce phase write boundaries**: `/spec`, `/plan`, `/inspect`, `/check`,
  and `/verify` may read repository code for context, but they may only write
  their designated `SPAE` artifacts. Only `/build` and `/fix` may edit source
  code, tests, configuration files, docs, or any other non-`SPAE` project file.
  Every phase writes incidental run outputs to scratch: a private temporary
  directory outside the project, removed when the run ends. Scratch writes and
  byproducts of a command run for evidence, such as formatter rewrites, never
  count as a phase's writes, and no phase runs a command for its write effect
  outside its boundary.
- **Fail forward, not sideways**: a task or phase failure in `/build`, `/check`,
  or `/fix` halts orchestration immediately and never reroutes to `/spec` or any
  other phase. Only `/verify`'s no-pass verdict returns a `workstream` to
  `/spec`.

## Artifact location and workspace management

The framework isolates artifacts using the **`Workstream` Directory Pattern**
within a `.spae/` directory at the project root. This prevents root clutter and
supports concurrent tasks.

### Directory structure

```text
.spae/
├── current -> user-auth-oauth/  (Symlink to active workstream)
├── user-auth-oauth/
│   ├── STATE.json
│   ├── SPEC.md
│   └── PLAN.md
└── database-migration/
    ├── STATE.json
    ├── SPEC.md
    └── PLAN.md
```

### Path resolution protocol

1. **Explicit**: if the user provides a `workstream` name (for example,
   `/spec user-auth` or `/plan user-auth`), the agent operates in
   `.spae/user-auth/` and updates the `current` symlink.
2. **Implicit creation**: if the user omits the name during `/spec`, the agent
   generates a slug (for example, `google-oauth-login`), creates the directory,
   and updates the `current` symlink.
3. **Implicit resumption**: if the user omits the name during `/plan`,
   `/inspect`, `/build`, `/check`, or `/fix`, the agent resolves the `current`
   symlink to locate the artifacts.

## The canonical artifacts

The framework restricts all state to three core files and two ephemeral signals
per `workstream`.

### 1. `STATE.json` (The execution cursor)

The machine-readable source of truth for orchestration. It dictates the next
action, tracks progress, and maintains the status of all tasks.

```json
{
  "version": "1.0",
  "workstream": "user-auth-oauth",
  "phase": "build",
  "status": "active",
  "cursor": {
    "active_task_id": "T-003"
  },
  "tasks": {
    "T-001": "done",
    "T-002": "done",
    "T-003": "in_progress",
    "T-004": "todo"
  }
}
```

The framework distinguishes **Critical Execution State** (`phase`,
`cursor.active_task_id`, `tasks`) from **Derivable Metadata** (`version`,
`workstream`, `status`):

- **Critical Execution State**: dictates lifecycle dispatch and task progress.
  Missing or contradictory values halt orchestration.
- **Derivable Metadata**: enriches tracking. Skills self-heal missing metadata
  automatically upon reading (injecting `version: "1.0"`, inferring `workstream`
  from the symlink target or working directory, and defaulting
  `status: "active"`).
- **Hard Halt Boundaries**: every halt leaves `phase` unchanged, writes no
  further `STATE.json` change, and reports `Result: Failed`. Execution halts
  only on:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holding unparseable JSON syntax, or a `phase` other
    than the running phase.
  - A missing or malformed input: `SPEC.md`, `PLAN.md`, `VERIFY.md` (at `/spec`
    revision), `cursor.active_task_id`, the active task's `PLAN.md` entry, or
    `FIX.md` (absent, naming another task, or listing no gap).
  - Completed-task re-entry (`"done"` task at entry to build/check/fix), or a
    task not `"done"` at entry to `/verify`.
  - Unmet task dependencies.
  - A defect no in-scope source edit closes:
    - An infeasible or host-unobservable criterion (at `/check`, `/build`, or
      `/fix`)—failing the premise or observability test, or requiring
      unavailable tooling or dependencies, ungrounded host assumptions,
      private-API access, or out-of-scope or excluded edits.
    - An open criterion (at `/check`, `/build`, or `/fix`)—failing the closure
      test—whose unnamed members realistic input reaches with an outcome no
      named default covers, since settling its domain takes a plan decision.
    - A root cause outside the task `Scope` or requiring out-of-scope or
      excluded edits.
    - A planned step that can't run, or a need for human presence.
  - Unresolvable environment blockers.
  - A `SPEC.md`-internal conflict no `PLAN.md` edit can resolve (at `/inspect`).

### 2. `SPEC.md` (The normalized truth)

Contains distilled requirements and boundaries. Agents must read the codebase
first to ensure the spec fits existing patterns.

- **What**: core goal.
- **Requirements**: specific, observable, testable, closed outcomes, contracts,
  constraints, or sourced decisions—never mechanism lacking a source.
- **Testing strategy**: global validation plan.
- **Out of scope**: explicit boundaries and residual risks.
- **Assumptions**: explicitly stated assumptions.
- **Guidance**: advisory hints per requirement—carried from a proposal or
  `VERIFY.md`—for `/plan` to pass into tasks, never binding.

### 3. `PLAN.md` (The atomic task graph)

Defines the execution sequence. Each task represents a single, verifiable unit
of work. The framework treats this file as immutable during the execution phase
(`/build`, `/check`, or `/fix`).

- **Dependencies**: prerequisite task IDs that form the `DAG` edges.
- **Satisfies**: every `SPEC.md` requirement ID the task's `Acceptance`
  implements, or `none` for an enabling task.
- **Intent**: one-line goal the task serves, so execution stays goal-aware.
- **Context**: entry-point paths, facts a fresh agent can't derive, and every
  exclusion bounding the task.
- **Scope**: the surface the task may change—modules, behaviors, contracts—plus
  off-limits areas a fresh agent can't infer, never an edit list.
- **Acceptance**: observable outcomes, contracts, and preserved behaviors at
  risk, never implementation steps.
- **Verification**: project commands or existing test targets, each mapped to
  the outcomes it proves.
- **Guidance**: optional, advisory hints—an exemplar to mirror, a recommended
  solution, a tempting wrong approach, test hints.

### 4. `VERIFY.md` (The ephemeral revision signal)

Created only when `/verify` detects gaps between implementation and
specification, or `workstream`-introduced harm or integrity violations. Contains
evidence-backed findings:

- **Hard blocks**: requirement misses, material harm, integrity violations,
  check breaks, measurement misses, and spec defects. Each states its unmet
  outcome or contract (or integrity compliance without a workaround) alongside
  concrete realistic triggers where behavior applies, causal chains to the
  earliest defect, and sibling `workstream` sites.
- **Soft findings** and **Observations**: non-verdict context.
- **Advisory `Guidance`**: root-cause remedy hints per hard block, never
  symptom-site or integrity workarounds.

`/spec` consumes this file to trigger a revision cycle. `/verify` deletes this
file upon a successful pass.

### 5. `FIX.md` (The ephemeral gap signal)

Created only when `/check` detects gaps between the active task's implementation
and its `PLAN.md` entry, or implementation defects or integrity violations its
changed code introduces. Contains:

- The task `Intent` and `Scope`.
- Any task constraints, task-bound exclusions, decisions, and non-derivable
  facts the closures depend on.
- Each gap as the unmet outcome or contract (on realistic input where behavior
  applies, or integrity compliance without a workaround), passing the premise
  and observability tests—never the edit closing it—with file pointers and
  reproducible evidence (for non-trivial gaps: concrete realistic trigger where
  behavior applies, reachable path, causal chain to the earliest defect, and
  sibling diff sites).
- Advisory `Guidance`: the task's own (minus contradicted or workaround-inviting
  hints), plus a root-cause closure hint per gap its evidence grounds—never a
  symptom-site or `Integrity` workaround.

Together they give full context to close the gaps without re-reading the whole
plan. `/fix` consumes this file to scope its edits, then deletes it upon
completion.

## The execution loop

Users or orchestrating agents invoke these skills in sequence. After `/inspect`,
`/build` executes one atomic task, `/check` gates it against the plan, and
`/fix` closes any gaps `/check` finds. The `build`-`check`-`fix` cycle repeats
per task until `/check` clears it clean, then routes to `/build` for the next
task or to `/verify` once the plan concludes.

### Step 1: `/spec` (Smart entry & requirements)

- **Input**: new `workstream`: raw user prompt + codebase context. Revision:
  `STATE.json` + `VERIFY.md` + codebase context.
- **Action**: resolve `workstream` using explicit argument or `.spae/current`
  target. For a new `workstream`, create the directory, update the symlink, and
  initialize state. For an existing `workstream`, resume an interrupted draft
  (`phase: spec`, `status: active`), or, on `status: revision_required` with
  `VERIFY.md` present, write a new `SPEC.md` from scratch using `VERIFY.md`
  findings and source inspection, halting otherwise. Audits the draft so its
  requirements hold jointly, close input partitions, event quantifiers, and
  implicit host-state domains (naming a default outcome for any remainder),
  confirm observable host discriminators, and self-heal conflicts by precedence,
  never halting on them.
- **Output**: writes `SPEC.md`. Resets `STATE.json` (`phase: plan`,
  `status: active`, `cursor: {}`, `tasks: {}`). Updates `.spae/current`.
- **Write scope**: `SPEC.md`, `STATE.json`, `.spae/current`, and the
  `workstream` directory structure required to create them.
- **Forbidden writes**: source code, tests, configuration files, docs,
  `PLAN.md`, and any other non-`SPAE` project file.

### Step 2: `/plan` (Task decomposition)

- **Input**: `SPEC.md`.
- **Action**: decomposes the specification into a Directed Acyclic Graph (`DAG`)
  of atomic tasks. Orders tasks by dependency and risk. Ensures each task
  carries one outcome group, stands alone, passes the premise and observability
  tests and the consumer bound without widening ambiguous `SPEC.md` terms, and
  leaves the system in a working state. Treats repository code as read-only.
- **Output**: overwrites `PLAN.md`. Initializes `tasks` to `todo`, resets
  `cursor: {}`, and updates `STATE.json` phase to `inspect`.
- **Write scope**: `PLAN.md` and `STATE.json`.
- **Forbidden writes**: source code, tests, configuration files, docs,
  `SPEC.md`, and any other non-`SPAE` project file.

### Step 3: `/inspect` (Optimization and verification)

- **Input**: `SPEC.md` + `PLAN.md` + optional source-code context.
- **Action**: performs gap analysis. Prioritizes concrete bugs, regressions,
  contract breaks, and verification strength. It must not evolve into a
  heavyweight governance stage. Reports findings as `Must fix`, `Should fix`, or
  `Observations`. Rewrites plan lines and tasks that contradict `SPEC.md`,
  source code, each other, or themselves—`SPEC.md` arbitrates requirements,
  source code facts. Bounds each open, widened, or host-unobservable plan line
  to the closest `SPEC.md`-grounded observable contract—closing any remainder
  with a named default outcome and limiting producer obligations to what their
  consumers act on—recording cut distinctions as task-bound exclusions and in
  `Risk notes`. Halts without writing on a `SPEC.md`-internal conflict no
  `PLAN.md` edit can resolve. Reads source code for analysis only.
- **Output**: overwrites `PLAN.md` with the optimized version. When refinement
  resizes the task set, renumbers to contiguous `T-NNN` IDs, updates every
  in-plan reference, and re-derives the `STATE.json` `tasks` registry to match.
  Sets `cursor.active_task_id: T-001` and updates `STATE.json` phase to `build`,
  which signals execution readiness for `/build`.
- **Write scope**: `PLAN.md` and `STATE.json`.
- **Forbidden writes**: source code, tests, configuration files, docs,
  `SPEC.md`, and any other non-`SPAE` project file.

### Step 4: `/build` (Atomic execution)

- **Input**: `STATE.json` (cursor), `PLAN.md` (plan `Goal`, active task, its
  `Intent`), and source code.
- **Action**: executes exactly one atomic task. Halts on state drift at entry.
  Writes the minimal code meeting each acceptance criterion and proves its
  runtime behavior through comprehensive, robust tests—expected behavior,
  failure modes, and edge cases—in whichever order it chooses, deriving tests
  from the criteria, never from the implementation's output. Weighs the task
  `Guidance` on its merits, accepting, partially accepting, or ignoring it, and
  logs each divergence. Guards each preserved behavior at risk with a test
  passing on the pre-task and post-task state. Proves tooling, configuration,
  and docs criteria through planned verification steps, or by reading for prose
  and recorded measurements (running measurement harnesses in scratch, leaving
  none outside the project's own checks). Runs project checks. Reads forward
  tasks to avoid foreclosing them but never implements beyond the active task.
  Drives task verification to green, treating a failing check as ordinary
  work—corrected at its cause—rather than a stop signal. Fails the task only
  when it can't pass within its scope—an infeasible or host-unobservable
  acceptance criterion requiring ungrounded host assumptions, private-API
  access, or out-of-scope or excluded edits, a plan or spec defect (an open
  criterion no named default closes included), or a broken external
  dependency—never by gaming a test, modeling unnamed members ad hoc, or editing
  the plan. When a task legitimately changes a contract, updates the tests it
  invalidates to match, never weakening, skipping, or deleting a test to force a
  pass.
- **Output**: mutates source code. Leaves the active task `in_progress` in the
  `tasks` registry—`/check` owns the `done` transition and cursor advance.
  Updates `STATE.json` phase to `check`. The agent never edits `PLAN.md` during
  this phase.

### Step 5: `/check` (Task verification gate)

- **Input**: `STATE.json` (cursor) + `PLAN.md` (active task in full) + source
  code + tests.
- **Action**: self-heals metadata (`version`, `workstream`, `status`) and entry
  state drift (`todo` or missing → `in_progress`, halting on `done`), grounds
  the project's runtime execution model and trust boundaries, and verifies the
  active task against `PLAN.md`:
  - Runs project checks and task `Verification` steps, confirming every
    `Acceptance` outcome on realistic input within the review model and no gap
    against `Intent`.
  - Traces each non-trivial failure backward, read-only, to the earliest defect
    in its causal chain, checks sibling diff sites, and collapses sibling defect
    or integrity sites sharing one root cause.
  - Halts without writing `FIX.md` on an infeasible `Acceptance` line, an open
    one whose unnamed members show a gap no named default covers, or any
    `Acceptance`, `Verification`, `Intent`, or `Check` gap whose root-cause
    closure requires edits outside task `Scope` or in an excluded area.
  - Reviews tracked diffs and scoped _untracked_ task files for:
    - Reachable, material implementation defects within task scope passing
      **Reachable trigger** (synthetic reproduction proves mechanism, never
      plausibility), **Material harm** (crash, wrong output, regression, or
      broken stated contract), and read-only **Practical, proportional
      root-cause closure** (never an `Integrity` workaround).
    - Task-introduced `Integrity` violations (diagnostic suppressions,
      type-contract weakening, config workarounds, weakened tests, gamed tests,
      and symptom-site masking), even when checks pass.
  - Relegates unconfirmed hypotheses, unnamed members, impractical closures
    (redesigns, unavailable dependencies, public-contract breaks, unobservable
    boundaries, disproportionate machinery, or workaround-only closures), and
    misses or harm under contrived harnesses, hypothetical callers, out-of-model
    threats, or adversarial host bypasses to observations.
  - Reads source code for analysis only and ignores pre-existing uncommitted
    files outside task scope.
- **Output (Gaps found)**: writes `FIX.md` with the findings. Updates
  `STATE.json` phase to `fix`. The active task stays `in_progress`.
- **Output (Clean)**: marks the active task `done` in the `tasks` registry. With
  tasks remaining, advances the cursor to the next `todo` task and updates
  `STATE.json` phase to `build`. On the final task, keeps the cursor and updates
  phase to `verify`.
- **Write scope**: `FIX.md` and `STATE.json`.
- **Forbidden writes**: source code, tests, configuration files, docs,
  `SPEC.md`, `PLAN.md`, and any other non-`SPAE` project file.

### Step 6: `/fix` (Gap remediation)

- **Input**: `STATE.json` (cursor), `FIX.md` (task, `Intent`, `Scope`,
  `Context`, gaps, and `Guidance`), and source code. `FIX.md` carries all task
  context.
- **Action**: addresses exactly the gaps `FIX.md` lists, correcting each at its
  root cause within the task `Scope`. Holds the same source-editing authority as
  `/build`, and weighs `FIX.md` `Guidance` the same way. Self-heals metadata
  (injects missing `version`, `workstream`, `status`) and state drift at entry
  (`todo` → `in_progress`), and halts if the active task reads `done`. Proves
  each behavior gap closed with a test failing on the pre-task state and passing
  after. Iterates until the task's tests pass, treating a failing check as
  ordinary work—corrected at its cause—rather than a stop signal. Fails the task
  only when a gap can't close within scope—an infeasible or host-unobservable
  finding requiring ungrounded host assumptions, private-API access, or
  out-of-scope or excluded edits, a root cause outside the task `Scope`, a plan
  or spec defect (an open criterion no named default closes included), or a
  broken external dependency.
- **Output**: mutates source code. Updates `STATE.json` phase to `check`, then
  deletes `FIX.md`. The active task stays `in_progress`, and the agent never
  marks it `done` or edits `PLAN.md`.

### Step 7: `/verify` (The arbiter)

- **Input**: `STATE.json`, `SPEC.md`, `PLAN.md` (task IDs and `Scope`), and
  source code.
- **Action**: grounds the project's runtime execution model and trust
  boundaries, then compares implementation strictly against explicit `SPEC.md`
  requirements. Acts as the final arbiter of `workstream` completion:
  - Inspects `workstream` tracked diffs and scoped _untracked_ files across
    `PLAN.md` task `Scope`s, tracing each non-trivial failure backward,
    read-only, to its earliest causal defect and collapsing sibling harm or
    integrity sites sharing one root cause.
  - Restricts `Revision required` verdicts to hard blocks:
    - Requirement failures on realistic input within the review model, check
      breaks, measurement misses, and spec defects (premise-falsified,
      unobservable, or unprovable requirements).
    - `workstream`-caused harm passing **Reachable trigger** (synthetic
      reproduction proves mechanism, never plausibility), **Material harm**, and
      read-only **Practical, proportional root-cause closure** (never an
      integrity workaround).
    - `workstream`-introduced `integrity` violations (diagnostic suppressions,
      type-contract weakening, config workarounds, weakened tests, gamed tests,
      and symptom-site masking), even when checks pass.
  - Relegates contrived harnesses, hypothetical callers, out-of-model threats,
    adversarial host bypasses, unconfirmed hypotheses, theoretical edge cases,
    impractical closures, workaround-only closures, and handling missing for
    unnamed members to observations.
- **Output (Revision required)**: creates `VERIFY.md` with detailed findings.
  Updates `STATE.json` with `status: revision_required`, `phase: spec`,
  `cursor: {}`, and `tasks: {}`.
- **Output (Pass)**: updates `STATE.json` with `status: completed` and
  `phase: done`, then deletes `VERIFY.md` and removes `.spae/current`.
- **Output (Failed)**: writes nothing, and `phase` stays `verify`. Covers
  missing inputs, unfinished tasks, and environment failures.
- **Write scope**: `VERIFY.md`, `STATE.json`, and `.spae/current`.
- **Forbidden writes**: source code, tests, configuration files, docs,
  `SPEC.md`, `PLAN.md`, and any other non-`SPAE` project file.

## Standardized output and feedback

Every `SPAE` skill must output a structured summary and status block upon
completion. This ensures consistent communication and clear next steps.

### 1. Execution summary

Provide a terse summary of the work performed, omitting inapplicable fields.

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
```
<!-- prettier-ignore-end -->

### 2. `SPAE` status blocks

Use Markdown `blockquotes` to display the current `workstream` state and the
required next command:

- Put `Result` directly after the status line.
- On `Failed`, omit `Next Phase` and the next-step line, and report the
  diagnostic under `Findings`.

#### A. Task implementation feedback (after `/build`)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Implemented, pending check
> **Active Task**: `T-XXX` - [Task title]
>
> _Run `/check` to verify the completed task._
```
<!-- prettier-ignore-end -->

#### B. Gap found feedback (after `/check`, gaps found)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Gaps found, `FIX.md` written
> **Active Task**: `T-XXX` - [Task title]
>
> _Run `/fix` to close the gaps._
```
<!-- prettier-ignore-end -->

#### C. Fix applied feedback (after `/fix`)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Gaps addressed, `FIX.md` removed
> **Active Task**: `T-XXX` - [Task title]
>
> _Run `/check` to re-verify the task._
```
<!-- prettier-ignore-end -->

#### D. Task clear feedback (after `/check`, clean, tasks remain)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Clear, tasks remain
> **Progress**: Task [X] of [Y] ([Z] remaining)
> **Completed**: `T-XXX` - [Task title]
> **Next Task**: `T-YYY` - [Next task title]
>
> _Run `/build` to execute the next task._
```
<!-- prettier-ignore-end -->

#### E. Plan completion feedback (after `/check` clears the final task)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Clear, final task
> **Progress**: All [X] tasks completed
> **Completed**: `T-001` through `T-XXX`
> **Next Phase**: `/verify`
>
> _Run `/verify` to validate the implementation against the specification._
```
<!-- prettier-ignore-end -->

#### F. Phase transition feedback (after `/spec`, `/plan`, or `/inspect`)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: [Phase outcome]
> **Next Phase**: `/[next-phase]`
> **Impact**: [Terse impact statement]
>
> _Run `/[next-phase]` to [brief description of next phase goal]._
```
<!-- prettier-ignore-end -->

#### G. Verdict feedback (after `/verify`)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: [Pass | Revision required]
> **Next Phase**: `/spec`  _(if revision required)_
```
<!-- prettier-ignore-end -->

#### H. Failed feedback (any phase halt)

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Failed
> **Active Task**: `T-XXX` - [Task title]  _(build, check, fix)_
```
<!-- prettier-ignore-end -->

# State-persistent atomic execution (`SPAE`) framework

The `SPAE` framework provides a high-bandwidth, state-persistent protocol for
large language model (`LLM`) agents. Agents drive every phase: they author,
consume, and act on every artifact, while humans supply intent and receive
verified outcomes. It enables complex technical execution across separate
sessions, models, and harnesses without relying on conversational memory. It
enforces rigorous engineering practices: reading before writing, slicing work
vertically, and proving outcomes before advancing.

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
  - **Binding**: outcomes, contracts, constraints, sourced decisions, and
    non-derivable facts.
  - **`Guidance`**: approaches, internal mechanisms, symbol inventories, and
    test design.
- **Fixed anchor**: `SPEC.md` `## Origin` records the request and the start
  state once, and every later judgment—requirements, realism, baseline behavior,
  verdicts—anchors to it, so no cycle's judge writes the next cycle's standard.
  [Invariants](#invariants) state the rule.
- **Fault-tolerant resumption**: agents keep no internal state. Every invocation
  begins fresh, reading external artifacts alone to determine the execution
  cursor. The `STATE.json` phase advances solely on phase completion, so dropped
  connections, agent errors, or halted orchestration lose no finished work. Any
  harness resumes by rerunning the interrupted phase.
- **Harness agnosticism**: the protocol requires file `I/O` and large language
  model prompting alone. It functions independently of specific tool wrappers or
  proprietary memory systems.
- **Maximum token density**: the system aggressively prunes context. Phases load
  specific file sections required for the immediate task alone.
- **Atomic execution**: the framework decomposes all work into single-cycle
  tasks sized for `Cold-start balance`—small enough for a fresh agent to build,
  test, and verify in one run, cohesive enough to avoid brittle handoffs—so
  every execution prefix `T-001..T-k` leaves the repository compiling and
  passing checks. Each task carries one outcome group—`Acceptance` lines sharing
  one component or contract, provable through one verification surface—and
  stands alone, as each skill does: fresh, isolated agents build, test, and
  verify it in separate runs, needing its text, listed `Dependencies` contracts,
  and the repository alone. Its lines stay closed, single-reading, observable,
  and jointly satisfiable, and its `Context` names every exclusion bounding it.
  [Step 2](#step-2-plan-task-decomposition) states the decomposition rules.
- **Full autonomy**: no phase, task, or verification step may require human
  execution, an attended or interactive terminal, or a human physically present
  to observe or respond. Deterministic, unattended automated waits—polling,
  `backoff`, timeouts—don't count as human intervention. An
  unverifiable-without-a-human requirement classifies as a spec defect, not a
  valid testing or verification path.
- **Practical verification**: prove outcomes with automated evidence an agent
  produces unattended, never replicating manual human testing for its own sake
  or handing a human a step. Settle feasibility before execution, isolate runs
  from the user's live environment, execute requested empirical measurements as
  planned work recorded in durable docs (keeping harnesses in scratch), and
  record outcomes lacking practical evidence as residual risks—applying
  worst-case assumptions and the worst-case gate. Verification observes:
  `/check` and `/verify` rerun planned evidence on finished work (and read
  durable recordings), so no step creates, regenerates, or overwrites what it
  judges.
  - **Evidence ladder**: prefer, in order, existing tests and harnesses,
    programmatic seams in existing test tooling, automated tools already
    declared or installed, then a reported residual risk. Prove prose by reading
    it against its outcome.
  - **Worst-case gate**: keep a change solely when it still pays under its
    residual worst cases. Otherwise, drop the part depending on it.
- **Realistic tests**: tests prove behavior and requirements—exhaustive within
  relevance, never fake, theoretical, or for their own sake. Each covers a
  binding outcome, a branch the change adds, or a preserved behavior at risk,
  drives realistic input through public entry points, and fails when its
  behavior breaks. Every phase applies this rule.
  - **Proof required**: a behavioral outcome automated evidence can reach, yet
    no test proves, fails verification. Correct the code and tests, never the
    requirement.
  - **Remedy**: replace a test breaking this rule, or remove one tracing to no
    outcome or re-proving a behavior another test proves, along with code
    serving it alone.
- **Defect judgment**: scan changed code across eight categories—correctness,
  null and type safety, concurrency, security, resource management, error
  handling, API misuse, and data integrity. Admit a defect solely when direct
  evidence passes all three **admission gates**:
  - **Reachable, plausible trigger**: realistic input or state traceable from a
    real caller or public entry point.
  - **Material harm**: a broken contract or invariant causing a user-observable
    crash, wrong or corrupted output, data loss, or security exposure. Glitches
    that self-recover without lasting damage never block.
  - **Practical, proportional root-cause closure**: a minimal fix at the cause
    that fits scope, public contracts, and available tooling.
- **Holistic remedies**: aim every remedy at its confirmed cause in the **owning
  mechanism**—the single source of truth for the concern—never at the symptom
  site.
  - Cover every sibling site sharing the cause, or record the rest.
  - Prefer correcting, generalizing, or deleting an existing part to adding a
    parallel one.
  - Stop at the nearest cause correctable within scope, and record a deeper one
    as a residual risk.

## Invariants

Every phase upholds these. Each skill carries its share in its own words.

- **I1 Origin record**: `/spec` writes `SPEC.md` `## Origin` once on `Draft`—the
  request's goal, settled items, and named realistic inputs, quoted, plus the
  start commit and the paths dirty at start—and every revision copies it
  verbatim.
- **I2 Fixed contract**: `Draft` fixes the `R-NNN` set. A revision narrows,
  corrects, or retires a line solely on a `spec defect` citing source or
  `## Origin` evidence, keeping every ID. Verdicts never add requirements.
- **I3 Fixed verdict basis**: `/verify` judges every `R-NNN` as written,
  regressions from the baseline and admitted implementation defects across the
  full baseline-to-worktree diff minus paths dirty at start, and integrity.
  Findings reach the next cycle through `## Revision focus` and advisory
  `Guidance`, never through requirements.
- **I4 Product over apparatus**: requirements name the request's subject. Tests,
  harnesses, normalizers, and fixtures serve as evidence, judged by one
  question: does the product verdict fail when the product breaks? An apparatus
  flaw leaves its `R-NNN` unproven—never its own requirement or harm—unless the
  request targets the apparatus.
- **I5 Realism from outside the loop**: realistic input comes from the
  originating request—`## Origin`, or the active task derived from it—and
  ordinary use. Inputs a reviewer or verifier introduced, edited copies of real
  inputs, and loop artifacts never count.
- **I6 Contracts from outside the work**: requirements, the baseline, and public
  interfaces and docs predating the work state contracts. Tests and helpers the
  reviewed work added prove contracts and never state them.
- **I7 Spec authority**: `SPEC.md` holds sole authority, and `/spec` alone
  changes it, outside-agent edits aside. `/plan` and `/inspect` carry it as
  written, repair plan-side problems in `PLAN.md`, and halt at once on a
  **spec-side defect**, reporting `Failed` with the `R-NNN` or `F-NNN` line and
  its evidence. The closed list:
  - Lines that can't hold together.
  - A line resting on a premise the source falsifies.
  - A line no automated evidence can prove.
  - Wording with two readings, surviving `SPEC.md` context and codebase
    evidence, that lead to different code.
- **I8 Self-contained consumers**: each skill carries every artifact template it
  parses. The producer's copy serves as source, and consumer copies stay
  byte-identical.

Accepted limits:

- Without git, `Baseline` reads `none`: `/plan` and `/inspect` take the current
  source as baseline behavior, and `/verify` judges no baseline regressions,
  reviewing `PLAN.md` task `Scope`s for admitted implementation defects and
  integrity instead.
- Paths dirty at start carry no baseline behavior: `workstream` edits inside
  them escape harm and integrity review, while `R-NNN` judgments still cover
  them.
- `/check` diffs the task's paths against `HEAD`, so earlier uncommitted work
  there counts as reviewed work, which never states a contract.
- `/build` can't tell baseline tests from tests earlier work wrote, so driving a
  failing test green may keep one pinning behavior no contract states. `/check`
  and `/verify` catch it through the test rule's **Remedy**.

## Execution guardrails

The framework prioritizes forward motion over workflow theater. To prevent
process inflation, agents maintaining or extending this framework must enforce
these constraints:

- **Protect the artifact limit**: reject any proposal to add new files beyond
  the core three and the ephemeral `VERIFY.md` and `FIX.md` signals. Add
  sections, never files.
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
  and `/verify` may read repository code for context, yet write their designated
  `SPAE` artifacts alone. `/build` and `/fix` alone may edit source code, tests,
  configuration files, docs, or any other non-`SPAE` project file. Every phase
  writes incidental run outputs to scratch: a private temporary directory
  outside the project, removed when the run ends. Scratch writes and byproducts
  of a command run for evidence, such as formatter rewrites, never count as a
  phase's writes, and no phase runs a command for its write effect outside its
  boundary.
- **Fail forward, not sideways**: a halt reports `Failed` to its caller and
  leaves `phase` unchanged, never rerouting to another phase. No phase asks a
  human mid-run, and no cap bounds cycles or retries. `/verify`'s
  `Revision required` verdict alone returns a `workstream` to `/spec`.
- **Outside edits, not mid-run amendments**: no phase accepts a goal change.
  When humans intervene—after a spec-side halt, for example—outside agents edit
  `SPEC.md` or `PLAN.md` directly, keeping `## Origin` in step with any intent
  change, then the run resumes at the halted phase.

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

1. **Explicit**: `/spec <name>` (for example, `/spec user-auth`) operates in
   `.spae/user-auth/` and points the `current` symlink there.
2. **Implicit at `/spec`**: without a name, `/spec` targets the `current`
   symlink. Given a proposal, it reuses that target solely when the target lacks
   `STATE.json` or reads `phase: spec`, `status: active`, else generates a slug
   (for example, `google-oauth-login`) and creates the directory. Either way, it
   points `current` at the result.
3. **Implicit resumption**: `/plan`, `/inspect`, `/build`, `/check`, `/fix`, and
   `/verify` take no name and resolve the `current` symlink.

## The canonical artifacts

The framework restricts all state to three core files and two ephemeral signals
per `workstream`. Each Markdown artifact's template lives in its producer skill,
and every consumer carries a byte-identical copy. Each skill carries its own
`STATE.json` field reference and entry and exit snapshots.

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
  further `STATE.json` change, and reports `Result: Failed`. Each skill owns its
  halt list. The shared boundaries:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing, holding unparseable JSON syntax, naming a `phase`
    other than the running phase, or holding an unexpected explicit `status`.
  - A missing or malformed input: `SPEC.md` (`## Origin` included), `PLAN.md`,
    `VERIFY.md` (at `/spec` revision), `cursor.active_task_id`, the active
    task's `PLAN.md` entry, or `FIX.md` (absent, naming another task, or listing
    no gap).
  - Completed-task re-entry (`"done"` task at entry to `/build`, `/check`, or
    `/fix`), a task not `"done"` at entry to `/verify`, or unmet task
    dependencies.
  - Zero actionable requirements at `/spec`, or zero tasks at `/plan` or
    `/inspect`.
  - A spec-side defect at `/plan` or `/inspect` (I7).
  - A task or gap no in-scope edit can pass or close, at `/build`, `/check`, or
    `/fix`: an infeasible line, an open line lacking a named default outcome
    where realistic input reaches its unnamed members (at `/check`, solely when
    they cause reachable, material harm), a root cause outside the task `Scope`,
    a step that can't run for a cause outside the work, or a need for human
    presence.
  - Unresolvable environment blockers.

### 2. `SPEC.md` (The normalized truth)

Distilled requirements anchored to a fixed origin. Agents read the codebase
first so the spec fits existing patterns. Each section states its status:

- **Origin** (fixed): the request's goal, settled items (decisions, rejected
  alternatives, accepted limits, explicit exclusions), and named realistic
  inputs, quoted, plus `Baseline` (start commit, else `none`) and
  `Dirty at start` (paths `git status --porcelain` lists at start). `Draft`
  writes it once, and every revision copies it verbatim.
- **Goal** (binding): what the `workstream` accomplishes and why, with success
  criteria.
- **Requirements** (binding): `R-NNN` lines—observable, testable, closed
  outcomes, contracts, constraints, or sourced decisions, never mechanism
  lacking a source. A retired ID leaves a gap, never a renumbering.
- **Testing strategy** (binding): each `R-NNN` mapped to its cheapest proof—a
  test for each behavioral one an evidence-ladder rung reaches.
- **Out of scope** (binding): explicit boundaries and residual risks, with worst
  cases.
- **Assumptions** (binding): constraining assumptions, else `None`.
- **Revision focus** (directive, revisions alone): one `F-NNN` entry per
  `VERIFY.md` hard block or merged cause group, each a target plus its evidence
  inline. It directs the next plan, states no requirement, and never enters a
  verdict.
- **Guidance** (advisory): hints keyed by `R-NNN` on `Draft` or `F-NNN` on a
  revision, rewritten each revision, for `/plan` to pass into tasks.

### 3. `PLAN.md` (The atomic task graph)

Defines the execution sequence. Each task represents a single, verifiable unit
of work. The framework treats this file as immutable during the execution phase
(`/build`, `/check`, or `/fix`).

- **Dependencies**: prerequisite task IDs that form the `DAG` edges.
- **Satisfies**: every coverage item the task's `Acceptance` implements—`F-NNN`s
  when `SPEC.md` holds a revision focus, else `R-NNN`s—or `none` for an enabling
  task.
- **Intent**: one-line goal the task serves, so execution stays goal-aware.
- **Context**: entry-point paths, revision-focus evidence, facts a fresh agent
  can't derive, and every exclusion bounding the task.
- **Scope**: the surface the task may change—modules, behaviors, contracts—plus
  off-limits areas a fresh agent can't infer, never an edit list.
- **Acceptance**: observable outcomes, contracts, and preserved behaviors at
  risk—baseline behavior or a met `R-NNN`—never implementation steps.
- **Verification**: project commands or existing test targets, each mapped to
  the `Acceptance` lines it proves.
- **Guidance**: optional, advisory hints—an exemplar to mirror, a recommended
  solution, a tempting wrong approach, test hints.

### 4. `VERIFY.md` (The ephemeral revision signal)

Created solely on a `Revision required` verdict. Contains:

- **Hard blocks**: each headed by its `R-NNN`, else `none`, and resting on the
  verdict basis—an `R-NNN`, a baseline behavior or admitted implementation
  defect in the review surface, an integrity site, or a spec defect's binding
  line. Its `Kind` reads `requirement miss` (a proof gap included), `harm`,
  `integrity`, `check failure`, `measurement miss`, or `spec defect`. Each
  states what its basis demands, with realistic triggers, causal chains to the
  earliest defect and its owning mechanism, and sibling sites. A spec defect
  cites source, `## Origin`, or outputs falsifying it: outputs contradicting its
  premise or realizing a residual's worst case.
- **Soft findings** and **Observations**: non-verdict context.
- **Advisory `Guidance`**: remedy hints per hard block, following **Holistic
  remedies**, never symptom-site or integrity workarounds.

`/spec` reads it on revision to amend spec defects and focus the next plan on
every hard block. `/verify` deletes it on `Pass`.

### 5. `FIX.md` (The ephemeral gap signal)

Created solely when `/check` finds gaps in the active task. Contains:

- The task `Intent` and `Scope`, verbatim.
- Task constraints, task-bound exclusions, decisions, and non-derivable facts
  the closures depend on.
- Each gap, tagged by its source (`Acceptance`, `Verification`, `Intent`,
  `Scope`, `Defect`, `Integrity`, `Check`, `Verification guide`, or `Cleanup`),
  as what its source demands—never the edit closing it—with a file pointer and
  reproducible evidence.
- Advisory `Guidance`: the task's own hints bearing on the gaps, plus a closure
  hint per gap its evidence grounds, following **Holistic remedies**, never
  symptom-site or integrity workarounds.

Together they give full context to close the gaps without re-reading the whole
plan. `/fix` consumes this file, then deletes it upon completion.

## The execution loop

Users or orchestrating agents invoke these skills in sequence. After `/inspect`,
`/build` executes one atomic task, `/check` gates it against the plan, and
`/fix` closes any gaps `/check` finds. The `build`-`check`-`fix` cycle repeats
per task until `/check` clears it clean, then routes to `/build` for the next
task or to `/verify` once the plan concludes. Each skill owns its rules: the
steps below summarize roles alone.

### Step 1: `/spec` (Smart entry & requirements)

- **Input**: `Draft`: a proposal or task plus codebase context. `Revision`:
  `SPEC.md`, `VERIFY.md`, and codebase context.
- **Role**:
  - `Draft`: writes `## Origin`, then distills testable requirements. Settled
    items bind unless a proven defect unbinds them. Maps each `R-NNN` to its
    cheapest proof, files outcomes lacking practical evidence under
    `Out of scope` with worst cases, and enforces the worst-case gate.
  - `Revision`: carries `SPEC.md` forward—`## Origin` verbatim, binding sections
    unchanged save spec-defect amendments (narrow, correct, or retire, never
    widen)—then writes one `## Revision focus` entry per hard block and rewrites
    `## Guidance` from hard-block hints. Soft findings and observations never
    add scope.
- **Output**: writes `SPEC.md`, resets `STATE.json` (`phase: plan`,
  `status: active`, `cursor: {}`, `tasks: {}`), and points `.spae/current` at
  the `workstream`.
- **Write scope**: `SPEC.md`, `STATE.json`, `.spae/current`, and the
  `workstream` directory.

### Step 2: `/plan` (Task decomposition)

- **Input**: `SPEC.md` plus _read-only_ source and git history, never
  `VERIFY.md`.
- **Role**: rewrites the plan from scratch, decomposing coverage items—each
  `F-NNN` under a revision focus, else each `R-NNN`—into a `DAG` of atomic
  tasks.
  - **Partitioning**: defaults to one task. Keeps bordering tasks separate
    solely when their outcomes fail independently, combining them makes the task
    too large, another task must run between them, or one holds an enabling
    role.
  - **Enabling tasks**: admits a task satisfying no coverage item solely for
    tooling setup, a foundation or contract two or more tasks share, or a
    cross-slice integration test gate.
  - **Working state**: keeps a breaking contract change atomic with its direct
    dependents, or sequences it as expand, migrate, then contract when that
    makes the task too large.
  - **Dependencies**: lists solely needed tooling, directly consumed contracts,
    shared file, config, or schema creation, and events, state, or results that
    must exist first. Breaks every cycle.
  - **Ordering**: places each task after its `Dependencies`, then riskiest
    first: tooling setup and breaking changes lead, while cross-slice test
    gates, standalone docs, and recorded measurements close.
  - Carries `SPEC.md` as written and halts on a spec-side defect (I7).
  - States each preserved behavior at risk—baseline behavior or a met `R-NNN`
    the task's change could break—in that task's `Acceptance`. Tests and helpers
    prove it, never define it.
  - Binds each `Verification` step to tooling available now, maps every
    `Acceptance` line outside prose to a proving step, plans measured outcomes
    as durable-doc recording work, and carries residual risks to `Risk notes`.
- **Output**: overwrites `PLAN.md`, initializes `tasks` to `todo`, keeps
  `cursor: {}`, and sets `phase: inspect`.
- **Write scope**: `PLAN.md` and `STATE.json`.

### Step 3: `/inspect` (Optimization and verification)

- **Input**: `SPEC.md`, `PLAN.md`, and _read-only_ source and git history, never
  `VERIFY.md`.
- **Role**: audits `PLAN.md` as one unit and against `SPEC.md`, then repairs
  every finding, matching correction depth to severity rather than diff size.
  - Shares `/plan`'s coverage, preserved-behavior, spec-authority, and halt
    rules.
  - Rewrites plan lines contradicting `SPEC.md`, source, other tasks, or
    themselves, and repairs decomposition, hidden coupling, dependency, and
    ordering defects.
  - Challenges each step's feasibility, isolation, observation, and
    proportionality, rebinding failing steps or demoting plan-added lines to
    `Risk notes`.
  - Reports findings as `Must fix`, `Should fix`, or `Observations`, and stays
    lightweight, never a governance stage.
- **Output**: rewrites `PLAN.md` on any repair, renumbering tasks and
  re-deriving `tasks` when the set changes, sets `cursor.active_task_id: T-001`,
  and sets `phase: build`.
- **Write scope**: `PLAN.md` and `STATE.json`.

### Step 4: `/build` (Atomic execution)

- **Input**: `STATE.json` (cursor) and `PLAN.md`—the plan `Goal`, the active
  task, its `Dependencies` contracts, and forward tasks—plus source. Never reads
  `SPEC.md`.
- **Role**: builds the active task alone.
  - Writes the minimal code meeting each `Acceptance` line and tests meeting
    **Realistic tests**, with the active task as the originating request.
  - Guards each preserved behavior at risk with a test passing on the pre-task
    and post-task state.
  - Weighs task `Guidance` on its merits and logs each divergence.
  - Executes `Verification` steps as planned, never discovering or installing
    tooling, and treats a failing check as ordinary work corrected at its cause.
  - Halts when the task can't pass within its scope, never gaming a test or
    editing the plan.
- **Output**: mutates source, leaves the active task `in_progress`, and sets
  `phase: check`.
- **Write scope**: source, tests, docs, and configuration the task requires,
  plus `STATE.json`.

### Step 5: `/check` (Task verification gate)

- **Input**: `STATE.json` (cursor), the active `PLAN.md` task, and source.
- **Role**: runs the task's `Verification` steps and project checks, judges
  `Acceptance` and `Intent` on realistic input, and scans the task diff—fix
  rounds included—per **Defect judgment**, with the task's `Intent` and
  `Acceptance` as requirements, tracing failures to their owning mechanism and
  shaping advisory `Guidance` per **Holistic remedies**.
  - Gaps: unmet `Acceptance` or `Intent`, admitted implementation defects,
    integrity violations, failing steps or checks the diff causes, diff bloat,
    leftover artifacts, and test-rule breaches—a behavioral `Acceptance` outcome
    no test proves, or a task-written test breaking **Realistic tests**, passing
    ones included.
  - Relegates every other candidate to an observation citing its failed gate,
    and reports any standalone real defect encountered outside task `Scope`
    during _read-only_ inspection solely as a non-blocking observation under
    `Findings` without writing it to `FIX.md`.
  - Halts on an infeasible or harm-causing open line, a root cause outside
    `Scope` (including an encountered out-of-scope defect causing an active-task
    failure), or a step unable to run for a cause outside the task diff.
- **Output (Gaps found)**: writes `FIX.md` and sets `phase: fix`, the task
  staying `in_progress`.
- **Output (Clear)**: marks the task `done`. With tasks remaining, advances the
  cursor and sets `phase: build`. On the final task, keeps the cursor and sets
  `phase: verify`.
- **Write scope**: `FIX.md` and `STATE.json`.

### Step 6: `/fix` (Gap remediation)

- **Input**: `STATE.json` (cursor), `PLAN.md` task headers, `FIX.md`, and
  source. Never reads `SPEC.md`.
- **Role**: closes the listed gaps alone at their root causes and owning
  mechanisms within the task `Scope` per **Holistic remedies**.
  - Proves each behavior gap with a test driving its evidence's realistic
    trigger, failing on the **fix-start state**—the working tree before the fix
    run's first edit—and passing after.
  - Closes a `Verification guide` gap—a test-rule breach—per **Realistic
    tests**: a test proving the unproven outcome (**Proof required**), or the
    **Remedy** on a rule-breaking test.
  - Weighs `FIX.md` `Guidance` as `/build` weighs task `Guidance`, and halts
    when a gap can't close within its scope.
- **Output**: mutates source, sets `phase: check`, and deletes `FIX.md`. The
  task stays `in_progress`.
- **Write scope**: source, tests, docs, and configuration the root-cause
  corrections require, plus `STATE.json` and the `FIX.md` deletion.

### Step 7: `/verify` (The arbiter)

- **Input**: `STATE.json`, `SPEC.md` with its `## Origin`, `PLAN.md` task IDs,
  and the review surface. Never reads `VERIFY.md`.
- **Role**: judges the **verdict basis** (I3) as the sole arbiter of the
  implementation:
  - Every `R-NNN` as written, a behavioral one no test proves included.
  - Regressions from the baseline and admitted implementation defects across the
    **review surface**: the diff from `Baseline` to the worktree plus
    _untracked_ files, minus `.spae/` and paths dirty at start—`PLAN.md` task
    `Scope`s when `Baseline` reads `none`—scanned per **Defect judgment**.
  - Integrity violations, and spec defects in binding lines.
  - Takes realistic input from `## Origin`, counts apparatus flaws against the
    `R-NNN` they serve (I4), traces failures to their owning mechanism and
    shapes advisory `Guidance` per **Holistic remedies**, and relegates
    candidates failing an admission gate to observations. `## Revision focus`
    and `## Guidance` never feed the verdict.
- **Output (Revision required)**: writes `VERIFY.md` and resets `STATE.json`
  (`phase: spec`, `status: revision_required`, `cursor: {}`, `tasks: {}`).
- **Output (Pass)**: sets `phase: done` and `status: completed`, then deletes
  `VERIFY.md` and removes `.spae/current`.
- **Output (Failed)**: writes nothing, and `phase` stays `verify`.
- **Write scope**: `VERIFY.md`, `STATE.json`, and `.spae/current`.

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

#### D. Task clear feedback (after `/check`, clear, tasks remain)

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

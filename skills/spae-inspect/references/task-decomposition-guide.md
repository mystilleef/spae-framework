# Task decomposition guide

## Purpose

Govern how task plans partition `SPEC.md` coverage items into atomic `PLAN.md`
tasks, admit enabling tasks, declare dependency edges, and order sequential
execution deterministically for fresh, isolated execution and verification
agents holding zero prior-run memory.

## Boundaries

- Owns partitioning, enabling-task admission, isolated-agent handoff contracts
  (`Single reading` on every binding line, `Live reliance` on every consumed
  producer output), working-state continuity, dependency hygiene, and linear
  ordering.
- Leaves binding-content rules, advisory `Guidance`, evidence selection, honest
  residuals, whole-artifact sweeps, and prose style outside this guide's scope.

## Terms

- **`DAG`**: directed acyclic graph of `PLAN.md` tasks.
- **Coverage item**: a `SPEC.md` entry the plan covers with tasks, each naming
  its ID in `Satisfies`—every `R-NNN` requirement, unless the applying skill
  names another set.
- **`Outcome group`**: `Acceptance` lines sharing one component or contract,
  provable through one verification surface.
- **`Bordering tasks`**: two tasks linked by a dependency edge or sharing
  `Scope` surface.
- **`Single reading`**: every consumer reads a binding line alike—each
  comparison names its baseline (`new`, `changed`, or `missing` against what),
  each match or identity key names its scope (root, instance, or commit), each
  shared state names its owner, and zero phrases admit two readings.
- **`Live reliance`**: a consumed event, state, or result exists under its
  producer's `Acceptance` when the consumer acts. An asynchronous producer's
  state counts after—never before—the event announcing it.
- **`Working-state prefix`**: every execution prefix `T-001..T-k` leaves the
  repository compiling and passing project checks in isolation.
- **`Over-size signal`**: any of three closed triggers showing combined work
  exceeds one isolated execution and verification cycle:
  1. Editing 2+ unrelated modules or public contracts lacking shared state or a
     single caller-callee contract.
  2. Combining behaviors verified through independent test harnesses or failure
     surfaces.
  3. Modifying a shared contract alongside consumer migrations across 2+
     independent downstream components.
- **`Horizontal layer split`**: a task whose `Acceptance` delivers zero new
  observable runtime behavior—internal types, interfaces, stubs, uncalled
  helpers, or unit tests separated from the behavior they test—and meets zero
  admitted enabling-task kinds. Exempt:
  - `SPEC.md`-backed multi-task or standalone docs.
  - Recorded measurements.
  - Work a coverage item demands without new behavior: a removal, or proof of an
    outcome the source already meets.
- **`Cold-start balance`**: task sizing for a fresh agent starting with empty
  memory—small enough to build, test, and pass verification in one run, cohesive
  enough to avoid repeated file re-reads and brittle cross-run handoffs.

## Partitioning

- **Single-task default**: default to one task (`T-001`) when every coverage
  item shares one `Outcome group`, triggers zero `Over-size signal`, and needs
  zero admitted enabling task—zero forced splitting.
- **Group (`N → 1`)**: combine coverage items targeting one component or
  contract and verification surface (happy path, validation, error modes, edge
  cases) when zero `Over-size signal` triggers.
- **Cross-cutting constraints**: fold behavioral constraints (bounds,
  immutability, compatibility, timeouts) into tasks touching the affected
  surface, with each task owning its disjoint surface-scoped clause, unless the
  constraint introduces a distinct shared component or contract (forming its own
  `Satisfies`-bearing task).
- **Split (`1 → N`)**: split a coverage item spanning independent
  `Outcome group` surfaces or triggering an `Over-size signal`.
- **Split-clause completeness**: when 2+ tasks share one coverage item in
  `Satisfies`, assign every sub-clause of that item to one owner task's
  `Acceptance`—disjoint ownership, full union coverage, zero restated outcomes.
- **Vertical over horizontal**: forbid every `Horizontal layer split`.
- **Tests, docs, and measurements**:
  - Keep unit and component tests inside the task implementing their behavior.
  - Keep doc edits confined to a single task's `Scope` surface (inline CLI help,
    symbol docs) inside that task.
  - Isolate `SPEC.md`-backed multi-task or standalone docs (`README.md`, guides,
    changelogs) and recorded measurements into separate tasks ordered after the
    behavior they document or measure.

## Merge predicate

`Bordering tasks` merge unless at least one of four closed split justifications
holds, preserving `Cold-start balance`:

1. Distinct `Outcome group` surfaces failing independently.
2. Combining them triggers an `Over-size signal`.
3. An intervening dependency task must execute between them (`A → C → B`).
4. Either task holds an admitted `Satisfies: none` enabling role distinct from
   the other task's role (tooling setup, shared foundation or contract, or
   cross-slice integration/e2e test gate).

## Working-state continuity

- Enforce `Working-state prefix` across every `T-001..T-k`.
- Keep a breaking contract change atomic with mandatory direct-dependent updates
  in one task when zero `Over-size signal` triggers. Otherwise sequence as
  **expand** (add compatible contract or seam) → **migrate** (move consumers per
  slice) → **contract** (remove legacy path).

## Enabling tasks

Admit a `Satisfies: none` task under one of three closed kinds alone, naming its
kind and rationale in `Context` and its structural purpose toward the plan
`## Goal` in `Intent`:

1. **Tooling setup**: admitted by `SPEC.md` `Testing strategy`, stating
   structural and availability assurances in `Acceptance` and running one smoke
   run in `Verification` (never a dedicated test suite).
2. **Shared foundation or contract**: admitted when 2+ independent downstream
   tasks depend on it, it establishes an observable, testable runtime contract
   or invariant (never dead types or empty stubs), and it preserves
   `Working-state prefix`. Its `Acceptance` states observable, falsifiable
   contract behaviors proven by unit or contract tests in `Verification`.
3. **Cross-slice integration/e2e test gate**: admitted when end-to-end
   verification requires authoring new cross-task integration or e2e tests after
   2+ slices land (never duplicating unit tests or final specification-level
   verification). Its `Acceptance` states the cross-slice observable outcomes
   proven by those authored tests in `Verification`.

## Dependency graph hygiene

- Admit an edge in `Dependencies` on four closed grounds alone:
  1. Admitted tooling availability.
  2. Direct contract consumption: the consumer's `Scope` or `Acceptance`
     directly relies on—consumes, integrates, documents, or measures—a contract
     or behavior defined in the dependency's `Acceptance`, even when reachable
     through an intermediate task (ensuring fresh execution agents read every
     directly consumed contract from listed `Dependencies`).
  3. Shared file, config, or schema creation.
  4. `Live reliance`.
- Forbid encapsulated transitive edges (where an intermediate dependency covers
  the upstream contract) and artificial sequential edges between independent
  tasks.
- Break cycles by dropping an ungrounded edge first, else introducing a
  compatible seam, else merging mutually dependent tasks into one task.

## Linear ordering

- **Hard admissibility filter**: schedule a task after every task in its
  `Dependencies` appears at a lower `T-NNN` ID (topological readiness).
- **Ready-set tiebreaks**: order simultaneously ready tasks by four strict
  levels:
  1. **Risk burn-down** (closed five-tier precedence):
     1. Tooling setup and breaking contract or schema changes.
     2. External or host boundary integrations.
     3. Core shared contracts, invariants, or state transitions (admitted shared
        foundation or contract tasks included).
     4. Remaining feature or behavior tasks.
     5. Cross-slice integration/e2e test gates, standalone docs, and recorded
        measurements.
  2. **Unblocking impact**: higher direct downstream dependent count, then
     longer remaining dependency chain (critical path).
  3. **Slice locality**: shares component, contract, or vertical slice with the
     directly preceding scheduled task.
  4. **Coverage order**: lowest coverage-item ID in `Satisfies` (for
     `Satisfies: none`, lowest among downstream dependents, or among
     `Dependencies` for leaf tasks), breaking same-ID ties by `SPEC.md` clause
     order then lexical task title.

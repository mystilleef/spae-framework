# Test pruning guide

Smell catalog and protocol for pruning bloated or obsolete tests and stabilizing
flaky ones. Self-contained, with no external references.

## Scope

- Among test files, edit in-scope ones alone. Survivors may live outside scope.
- Place new helpers and fixtures in an in-scope file.
- Treat unchanged files outside scope as _read-only_ baseline.

## Smell catalog

Each smell lists its signals, fix, and pitfall.

- **Duplicate invariant**:
  - **Signals**: 2+ tests assert one observable, differing solely in literals.
  - **Fix**: parameterize, deleting exact duplicates.
  - **Pitfall**: merging cases with distinct failure modes.
- **Subsumed test**:
  - **Signals**: a survivor covers its inputs and asserts a superset.
  - **Fix**: delete.
  - **Pitfall**: equal coverage with weaker assertions.
- **Obsolete test**:
  - **Signals**: references a symbol absent from the project.
  - **Fix**: delete, or update references after a recorded rename.
  - **Pitfall**: deleting the sole test of moved code.
- **Real delay**:
  - **Signals**: sleeps, real timers, or polling loops.
  - **Fix**: fake timers or condition waits.
  - **Pitfall**: stubbing out the behavior under test.
- **Flaky test**:
  - **Signals**:
    - Unseeded randomness.
    - Test-order dependence.
    - Shared state, files, or ports.
    - Live clock or network.
  - **Fix**: seed or inject randomness, isolate state and resources, and mock
    clock and network.
  - **Pitfall**: masking a production race.
- **Repeated heavy setup**:
  - **Signals**: identical costly setup in 3+ tests.
  - **Fix**: shared helper or fixture with per-test reset.
  - **Pitfall**: breaking isolation.
- **Implementation-coupled assertion**:
  - **Signals**: asserts call counts, order, or mocks without asserting an
    observable.
  - **Fix**: delete when an observable assertion covers it.
  - **Pitfall**: deleting the sole boundary-interaction contract.
- **Trivial-surface test**:
  - **Signals**: targets getters, setters, pass-through functions, or generated
    code.
  - **Fix**: delete.
  - **Pitfall**: targets carrying state, branches, or errors.

## Protocol

### Order

1. Delete or update obsolete tests, then verify green.
2. Edit production code, pruning tests its edits render obsolete, then verify
   green.
3. Capture baseline: suite runtime, slowest tests, and coverage when a tool
   exists.
4. Edit tests.

### Deletion evidence

- **Obsolete**—absence proof suffices at any tier: no project file defines the
  referenced symbol.
- **Tier A**—coverage tool present:
  - Line and branch coverage match the baseline.
  - A named surviving test asserts the same observable.
- **Tier B**—no coverage tool: delete exact duplicates alone (same call, inputs,
  and assertions). Record others in `Findings` and keep them.

### Never delete

- The sole test of a happy-path, error, boundary, or state-transition path.
- A flaky test—remove its nondeterminism instead.
- Across test levels (unit, integration, e2e) during unattended pruning:
  - Delete within one level alone, flagging cross-level redundancy in `Findings`
    and keeping both tests.
  - Escalate cross-level deletions, such as pure-logic e2e duplicates proven by
    unit tests, to a reviewable proposal.
  - Back the proposal with a closed per-deletion equivalence map preserving one
    real-environment proof per distinct rendering or process pipeline.

### Speed

- Measure the slowest tests before editing.
- Apply catalog fixes, mocking in unit tests alone.
- Re-measure, reverting any fix that fails to cut runtime.
- Leave runner and tool configuration untouched during unattended pruning.
  Escalate runner preloads or worker-scoped harness refactors to a reviewable
  proposal.

### Stability

- Run each stabilized test three times, shuffling order via an existing runner
  flag when available. Keep a fix solely when every run passes, without retries.

### Report

- List each `deleted → survivor` pair, `obsolete → missing symbol` pair,
  stabilized test, and escalated proposal under `Findings`.
- State test-count and runtime deltas under `Impact`.

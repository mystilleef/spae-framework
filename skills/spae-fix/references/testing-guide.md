# Testing guide

## Project guides

Before writing or running tests, read each project-root testing guide
(`TESTING*.md`) covering the files under test:

- `TESTING.md` covers the project's main language.
- `TESTING-<LANG>.md` covers the named language (`TESTING-LUA.md` for `*.lua`).
- Changes spanning more than one language: read every matching guide.
- Project guides override this guide on conflict. Where none covers the files,
  this guide applies alone.

## Runaway code

An infinite loop in the code under test can exhaust memory and crash the
machine. Test-runner timeouts can't interrupt a loop that never yields.

- Before running tests, trace each changed loop, retry, recursion, and
  self-triggering callback. Name what advances it toward its stop condition on
  every path: success, failure, and _early return_.
- Bound every fake the code under test can call in a loop, per **Mocking**.
- After each code change, run the narrowest affected test first, then the unit
  suite, then the build or full verification.
- Suspect an infinite loop in the code under test after a stalled run,
  out-of-memory exit, or crashed session:
  - Never rerun the same command unchanged.
  - Trace the last change for a path that stops advancing.
  - Fix the loop at its source. Never skip, delete, or weaken the test that
    exposed it.

## Scope

- Prefer unit tests.
- Reserve integration tests for behavior crossing a system boundary.
- Reserve end-to-end tests for critical user flows crossing real browser, `CSS`,
  engine, or process boundaries:
  - Keep one real-environment proof per distinct pipeline.
  - Push combinatorial matrices to unit tests.

## Structure

- Group related cases logically.
- Name each test as `verb + subject + condition + outcome`.
- Keep test bodies lean by extracting repeated setup into helper functions.
- Centralize shared fakes as small composable helpers once two or more files
  model the same boundary (`DOM`, storage, observers, temporary directories).
- Keep `CLI` and page entry files thin wrappers calling exported initializers
  (`main`, `start*`) so unit tests run in-process without child spawns,
  temporary preloads, or `PATH` shims.
- Test extracted submodules through their own exports instead of driving every
  edge case through a top-level orchestrator, splitting test files one-to-one as
  source modules split.
- Extend existing test suites when covering established units. Reserve
  standalone test files for new modules or distinct boundaries.
- Prefer parameterized tests over copy-pasted test bodies for table-driven input
  variations on identical invariants.
- Never commit focused (`only`) or unconditionally skipped (`skip`, `xit`,
  `xtest`) tests. Every conditional skip guard names its missing prerequisite in
  the skip reason.

## Isolation

- Each test passes alone, in any order, under the runner's default mode and
  every isolation flag. Isolation never excuses a leak: fix it at its source.
- Restore all mutations to global or shared state after each test, including
  globals the code under test replaces (stream writers, loggers, exit handlers):
  - Snapshot `process.env` and global descriptors inside per-test hooks, never
    at module load.
  - Delete properties absent before the test (`Reflect.deleteProperty`,
    `delete env[key]`) instead of assigning `undefined` or an empty string.
  - Code under test that patches process-wide state restores it once done. Tests
    assert the restoration.
  - Unwind nested save-and-restore pairs (`HOME`, `cwd`, `env`) newest first,
    and make each cleanup idempotent.
- Reset all shared registries and stores before each test.
- Test import-time behavior through exported functions. Module caches skip
  re-evaluation on later imports.
- Seed or inject every random source so no outcome hinges on unseeded
  randomness.
- Pin the clock before asserting order between timestamps. Two real clock reads
  can share a tick.
- Never share files, ports, or sockets across tests. Give each test its own temp
  directory, removed in per-test hooks or `finally`, and an OS-assigned port
  (`0`).

## User data

- Never read or write the real user's home or data directories.
- Point `HOME` (and `XDG_*` directories) at a guard directory from the runner's
  setup file. Make the guard block the app's data root, so a test lacking its
  own temp home fails with an error.
- Give each test touching user data its own temp home.
- Unsetting `HOME` falls back to the OS home lookup, the real home. There,
  compute paths without touching them, or stub the lookup.

## CI parity

- Never `hardcode` absolute paths. Use `path.join(__dirname, …)` or a framework
  path helper.
- Never reference undeclared environment variables. Declare all required vars
  with defaults or a skip guard.
- Never assume a running service, database, or external process. Mock or
  skip-guard instead.
- Never assume a writable working directory. Use `os.tmpdir()` or a framework
  temp helper.
- Never assume the runner's privilege level: root and `CAP_DAC_OVERRIDE` bypass
  read/write mode bits in containers and cloud sessions.
  - Confine `EACCES`/`EPERM` simulation to unit tests: mock or inject the
    filesystem failure, never use `chmod`.
  - Never assert mode-bit access denial in integration or e2e tests.
  - Assert permission-setting behavior through `stat` mode values, never through
    denied access.
- Never access live networks. Mock all HTTP clients and `DNS` resolution in unit
  tests.
- Never assume a specific timezone or locale. Freeze or mock time and locale in
  tests.
- Use cross-platform commands and path separators, never OS-specific ones.
- Never assume filesystem case sensitivity. Normalize paths and filenames
  explicitly.
- Never set local timeout overrides shorter than a suite's `CI`-calibrated
  global timeout.

## Asynchronous

- Always await `async` operations—never fire-and-forget inside a test.
- Forbid fixed-count _microtask_ spin loops
  (`for (...) await Promise.resolve()`) and `setTimeout(0)` settlement hacks.
  Expose an explicit settlement promise from code launching background work or
  lazy imports.
- Replace polling loops with condition-based wait helpers.
- Use cancellation primitives, never real timeouts, to test cancellation paths.

## Mocking

- In unit tests: mock all external processes, I/O, event sources, and
  side-effecting dependencies.
- In integration and e2e tests: use real dependencies, with no mocks mixed in.
- Prefer fakes over spies, and spies over stubs.
- Attach a failing or no-op stub to every spy on side-effecting globals
  (`fetch`, filesystem, subprocesses), even on negative paths asserting zero
  calls.
- Bound every fake the code under test can call in a loop: an open-ended fake
  feeds a runaway one forever.
  - Answer the calls the test expects, then return a promise that never settles.
    Synchronous fakes throw instead.
  - Assert the fake's call count, so an extra call fails the test.
- Restore every mock after its test, or after its file for file-level mocks.

## Assertions

- Assert observable behavior, not internal implementation.
- Assert unordered collections (sets, map keys, concurrent results) without
  depending on iteration order.
- Remove redundant assertions and never duplicate existing test coverage.
- Test shared factories and generic helpers once in their owning suite. In
  callers, verify configuration tables or wiring alone.
- Before asserting a zero count of an internal or library marker (leaks, heap
  objects, warnings, `DOM` nodes), assert a nonzero baseline. Without one, avoid
  private library fields.
- Cover the happy path and every distinct failure and cancellation path.
- Raise an error for missing required values so no test passes unnoticed on bad
  state.

## Hygiene

- Never leave `console.*`, `print`, `fmt.Println`, or similar debug-output calls
  in committed test bodies. Assert instead of print.
- Never leave `debugger` statements or active breakpoints in committed tests.
- When a test intentionally exercises stdout or stderr output (for example,
  asserting on a CLI's printed output), capture the stream and assert on the
  captured value instead of letting it pass through to the real stdout.
- Mock or suppress expected error or warning logs from the code under test. A
  clean test run must produce no incidental log output.

## Performance

- Use fake or controlled timers, never real delays, for time-dependent logic.
- Keep each test focused on one behavior, avoiding multi-concern tests.

## Browser tests

- Amortize heavy browser or context startup per worker:
  - Give each test a fresh page, isolating per-tab storage.
  - Drain async side effects through a closed teardown checklist: dynamic
    registrations, routes, permissions, offline state, and browser cache.
  - Isolate launch-flag or profile-mutating tests separately.
- Bar flaky waits, checks, and clocks:
  - `networkidle` and single- or double-frame animation waits.
  - Cross-process screenshot byte comparisons.
  - Hardcoded pixel-offset clicks.
  - Fake clocks running outside the target execution realm (for example,
    main-world browser clocks against extension isolated worlds).

## Dependencies

- Verify all imports resolve before running a test.
- Confirm required test dependencies exist in the project before writing tests.

## Verification

- Run each new or changed test file three times, shuffling order via an existing
  runner flag when available. Every run must pass, without retries, before
  declaring the task done.
- Run the full suite under the runner's default mode, then shuffled, and confirm
  zero new failures.
  - Replay an order-dependent failure with its seed. Fix the shared state, never
    pin the order.
- Verify the test runner executes the added or updated tests.
- Scan every new or changed test file for stray console/print/debugger calls and
  remove them before declaring the task done.

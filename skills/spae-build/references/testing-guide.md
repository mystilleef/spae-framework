# Testing guide

## Project guides

Before writing or running tests, read each project-root testing guide
(`TESTING*.md`) covering the files under test:

- `TESTING.md` covers the project's main language.
- `TESTING-<LANG>.md` covers the named language (`TESTING-LUA.md` for `*.lua`).
- Changes spanning more than one language: read every matching guide.
- Project guides override this guide on conflict. Where none covers the files,
  this guide applies alone.

## Scope

Prefer unit tests. Reserve integration tests for behavior crossing a system
boundary. Reserve end-to-end tests for critical user flows.

## Structure

- Group related cases logically.
- Name each test as `verb + subject + condition + outcome`.
- Keep test bodies lean by extracting repeated setup into helper functions.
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
- Restore all mutations to global/shared state after each test, including
  globals the code under test replaces (stream writers, loggers, exit handlers).
  - Code under test that patches process-wide state restores it once done. Tests
    assert the restoration.
  - Unwind nested save/restore pairs (`HOME`, `cwd`, `env`) newest first, and
    make each cleanup idempotent.
- Reset all shared registries and stores before each test.
- Test import-time behavior through exported functions. Module caches skip
  re-evaluation on later imports.
- Seed or inject every random source so no outcome hinges on unseeded
  randomness.
- Pin the clock before asserting order between timestamps. Two real clock reads
  can share a tick.
- Never share files, ports, or sockets across tests. Give each test its own temp
  directory and an OS-assigned port (`0`).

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

## Asynchronous

- Always await `async` operations—never fire-and-forget inside a test.
- Replace polling loops with condition-based wait helpers.
- Use cancellation primitives, never real timeouts, to test cancellation paths.

## Mocking

- Mock all event sources—never trigger live events in tests.
- In unit tests: mock all external processes, I/O, and side-effecting
  dependencies.
- In integration and e2e tests: use real dependencies, with no mocks mixed in.
- Prefer fakes over spies, and spies over stubs.
- Restore every mock after its test, or after its file for file-level mocks.

## Assertions

- Assert observable behavior, not internal implementation.
- Assert unordered collections (sets, map keys, concurrent results) without
  depending on iteration order.
- Remove redundant assertions and never duplicate existing test coverage.
- Cover the happy path and every distinct failure and cancellation path.
- Raise an error for missing required values so no test passes unnoticed on bad
  state.

## Hygiene

- Never leave `console.*`, `print`, `fmt.Println`, or similar debug-output calls
  in committed test bodies. Assert instead of print.
- Never leave `debugger` statements or active breakpoints in committed tests.
- When a test intentionally exercises stdout/stderr output (for example,
  asserting on a CLI's printed output), capture the stream and assert on the
  captured value instead of letting it pass through to the real stdout.
- Mock or suppress expected error/warning logs from the code under test. A clean
  test run must produce no incidental log output.

## Performance

- Use fake/controlled timers, never real delays, for time-dependent logic.
- Keep each test focused on one behavior, avoiding multi-concern tests.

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

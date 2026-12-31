# Defect categories guide

## Purpose

Standardize the eight real-defect categories, category-specific static decision
rules, and shared non-defect exclusions across judging skills without coupling
to any host's severity scale, verdict model, or workflow.

## Boundaries

- Owns the eight defect categories and their check items, the six category
  decision rules (`Termination`, `Resource leak`, `Injection`, `Null safety`,
  `Concurrency`, `Error handling`), and the five shared non-defect exclusions.
- Leaves review `model` grounding, stated-contract sources, admission gates,
  backward causal tracing, sibling collapse, relegation, requirement or
  acceptance compliance, severity scales, verdict models, test-coverage rules,
  integrity non-leniency, advisory guidance, and prose style outside this
  guide's scope and to the host.
- Needs zero companion guides or external reads, and requires zero file edits,
  zero applied patches, zero live-system probing, and zero exploit development.

## Categories and checks

Review changed code within the host's grounded `model` across all eight
categories:

### Correctness

- Inverted condition or wrong `boolean` operator
- Off-by-one in array indexing, loop bounds, or slice range
- Loop, retry, recursion, or self-triggering callback with an exit path that
  records no progress toward its stop condition
- Wrong formula, accumulator, or algorithm
- Floating-point equality comparison (`==` on floats) where precision drift can
  occur
- Integer overflow where result serves as index, size, or count
- Collection mutated during iteration

### Null and type safety

- Unguarded _dereference_ of a reachable null, undefined, or None value within
  the `model`
- Type coercion producing wrong result (for example, JS `==` or implicit
  string-to-integer conversion)
- Result, Option, or Either type unwrapped without handling the error variant
- Type-safety bypass or diagnostic suppression (`as any`, `!`, `@ts-ignore`,
  `# type: ignore`) masking a reachable type or contract mismatch within the
  `model`

### Concurrency

- Shared mutable state accessed across proven concurrent paths without
  synchronization
- Lock or `mutex` acquired without release on every exit path
- **Read-modify-write** without atomicity under concurrent execution
- Async: `await` gap between read and dependent write under verified concurrent
  execution

### Security

- User input reaching an SQL query, shell command, or path without
  _sanitization_
- **Hardcoded** credential, token, or secret
- Auth check absent or open to bypass
- `PII`, tokens, or passwords written to logs, URLs, or error messages
- Unsafe _deserialization_ of _untrusted_ input
- Missing input validation at a trust boundary (HTTP handler, `IPC`, file
  parser)

### Resource management

- File, socket, connection, lock, or allocation acquired without guaranteed
  release in a long-lived or repeated-acquisition path
- Resource acquired in a `try` block without `finally`, `defer`, or scope-bound
  release where the leak survives process or request scope
- Unclosed stream passed out of scope without documented ownership transfer

### Error handling

- Exception or error caught and discarded without logging or propagation (empty
  catch, `_ = err`), hiding user-visible corruption or broken state
- Error branch returning a success value
- Panic or crash on a recoverable error in context
- Error not propagated to a caller requiring it

### API misuse

- Deprecated function broken, unsafe, or removed in the declared target runtime
- Arguments passed in wrong order
- Return value encoding success or failure ignored
- Required option or flag omitted

### Data integrity

- _Untrusted_ input (per the `model`) _unvalidated_ before use as an index,
  size, or database key
- Serialization contract broken (field renamed, type changed, required field
  dropped)
- Truncation risk (string to fixed-width column, integer cast to smaller type)
  on realistic value ranges

## Category decision rules

Apply these static checks within the host's grounded `model` to filter
candidates before running admission gates:

- **Termination**: trace every exit path—success, failure, and _early return_—of
  loops, retries, recursion, and self-triggering callbacks. Flag solely when a
  reachable path repeats the same work from unchanged state—never flag loops
  designed to run indefinitely at a set pace, such as polling and event loops.
- **Resource leak**: trace acquisitions (open, lock, connect, `alloc`) across
  return or panic paths within the runtime `model`. Flag solely when unreleased
  handles survive beyond a short-lived process exit and cause material impact.
- **Injection**: trace inputs the `model` leaves _untrusted_ (HTTP
  `params`/headers/body, CLI `args`, file content). Flag solely when input
  reaches execution boundaries without _sanitization_.
- **Null safety**: verify guards precede _dereference_ of _nullable_ sources
  (optional return, map lookup, _untrusted_ JSON, or schema-optional `config`)
  when upstream types or invariants leave absence reachable within the `model`.
  Flag when unguarded.
- **Concurrency**: trace shared mutable state across runtime execution paths.
  Flag read-then-await-then-write patterns or lock release gaps solely when the
  runtime `model` permits concurrent execution.
- **Error handling**: verify `catch` or `except` blocks propagate, log, or
  intentionally suppress errors. Flag when a silent discard hides user-visible
  corruption or broken state—never flag cleanup or self-recovering fallbacks
  merely for lacking a comment, and route **Low-impact transient effects**
  (glitches that self-recover, clear on rerun or restart, or affect solely
  fallback or degraded paths without data loss, security exposure, or persistent
  wrong state) on fallback paths through the host's non-blocking tier.

## Shared exclusions

Omit these non-defect candidates from defect findings across every judging host:

- Missing comments or documentation
- Performance micro-optimizations lacking evidence of hot execution paths
- Candidates demanding defensive bloat, _unrequested_ guardrails, or
  over-engineered abstractions violating `KISS` or `YAGNI`
- Coverage extensions, or contracts no requirement, baseline behavior, or public
  interface or doc predating the change states
- Harmless deprecations working as expected in the declared target runtime

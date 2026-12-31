# Code review guide

## Mission

Defensively review local repository changes for incorrect behavior, data loss,
security vulnerabilities, or crashes. Emit no other findings. Use source
evidence and isolated local _read-only_ checks without applying patches,
developing weaponized exploits, probing live systems, or bypassing safeguards.

## Boundaries

- Owns diff review scope, review `model` dimensions, severity scale and default
  severities, non-flagging exclusions, intent checking, static premise and
  observability confirmation, and review calibration.
- Leaves defect-category check definitions, category-specific static decision
  rules, admission gates, backward causal tracing, sibling collapse, and prose
  style outside this guide's scope.
- Needs zero companion guides or external reads.

## Scope

**In scope**:

- Lines added or modified in the diff
- New public API contracts introduced by the diff
- Security and correctness of new logic

**Out of scope**:

- Unchanged code visible in context
- Architecture or design concerns
- Missing tests or test coverage
- Style, formatting, naming conventions
- `DRY` / abstraction suggestions

## Model

Judge reachability, trust, and concurrency within the review `model`, grounded
from repository context:

- **Runtime**: single-threaded CLI, async event loop, multi-threaded server, or
  isolated worker.
- **Threat**: single-user local tool versus multi-tenant service or
  untrusted-network boundary.
- **Trust boundaries**: user-, project-, or plugin-controlled sources carry
  realistic values, never adversarial ones.

## Severity

Rate likelihood × impact. Every severity this guide assigns sets a default,
never a floor:

- **Critical**: crash in common path · auth bypass · data loss · secret exposed
- **High**: logic error producing wrong output · resource leak · injection risk
  · swallowed failure without reporting
- **Medium**: incorrect error handling · API misuse · missing boundary
  validation · unsafe type coercion
- **Low**: suboptimal but non-broken pattern · recoverable edge case unhandled
- **Nit**: emit solely when trivially co-located with a non-inherited
  higher-severity finding

Cap at **Low** (`Verdict: Comment`), regardless of fix size, any **Low-impact
transient effect**—a glitch that self-recovers, clears on rerun or restart, or
affects solely fallback or degraded paths without data loss, security exposure,
or persistent wrong state—passing **Premise and observability confirmation**.

### Default severities

Assign **High** by default to every defect check outside these exceptions:

- **Critical**:
  - `Security`: user input reaching an SQL query, shell command, or path without
    _sanitization_
  - `Security`: **Hardcoded** credential, token, or secret
  - `Security`: auth check absent or open to bypass
- **Medium**:
  - `Correctness`: floating-point equality comparison where precision drift can
    occur
  - `Null and type safety`: type coercion producing wrong result
  - `Security`: missing input validation at a trust boundary
  - `Resource management`: unclosed stream passed out of scope without
    documented ownership transfer
  - `Error handling`: panic or crash on a recoverable error in context
  - `Error handling`: error not propagated to a caller requiring it
  - `API misuse`: deprecated function broken, unsafe, or removed in the declared
    target runtime
  - `API misuse`: return value encoding success or failure ignored
  - `API misuse`: required option or flag omitted
  - `Data integrity`: truncation risk on realistic value ranges

## Don't flag

Omit items out of scope (see [Scope](#scope)), plus:

- Missing comments or documentation
- Performance micro-optimizations lacking evidence of hot execution paths
- Candidates demanding defensive bloat, _unrequested_ guardrails, or
  over-engineered abstractions violating `KISS` or `YAGNI`
- Coverage extensions, or contracts no requirement, baseline behavior, or public
  interface or doc predating the change states
- Harmless deprecations working as expected in the declared target runtime

## Decision rules

- **Category severity defaults**: assign **Critical** to confirmed injection
  findings and **High** to confirmed resource-leak, null-safety, concurrency,
  and error-handling findings (capping **Low-impact transient effects** on
  fallback paths at **Low**).
- **Intent check**: search commits, PR descriptions, adjacent comments, or user
  intent for change rationales. Move findings with qualifying rationales to
  `Suppressed findings`.
- **Premise and observability confirmation**: confirm every finding and every
  emitted `Guidance` hint statically:
  - **Premise confirmation**: confirm every cited symbol, library/stdlib/host
    API, flag, return contract, `Pattern` exemplar (`path:line` and symbol),
    `Tests` file/fixture/declared tooling, and `Avoid` failure mode from
    repository files, manifests, type definitions, or isolated _read-only_
    checks. Never guess an unverified symbol, API, or behavior, and never apply
    or run fixes—downstream fixers own implementation and runtime verification.
  - **Observable discriminator**: require a confirmed in-scope observable
    discriminator (public field, event, signal, or return contract) for any
    defect or fix that partitions runtime states or reacts to host or external
    events.
  - Route findings with unconfirmed premises or unobservable distinctions to
    `Suppressed findings`, citing the missing confirmation or discriminator.
    Strip or replace any unconfirmed hint inside `Guidance`.

## Calibration

- **Precision over recall**: one high-confidence Critical beats five speculative
  Mediums.
- Limit evaluation to code modified in the diff.
- Relegate ambiguous or unconfirmed candidates into `Suppressed findings` rather
  than assuming defect. Note narrow contextual nuance inline solely on confirmed
  defects.
- Flag defect directly without editorializing about the author or decision.
- Respect language idioms and standard library patterns—never flag idiomatic
  code.
- Override default severities with language or stack context directives when
  supplied (for example, `Stack: Python 3.12, asyncio`).

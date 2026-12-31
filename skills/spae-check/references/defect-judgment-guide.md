# Defect judgment guide

## Purpose

Standardize review `model` grounding, stated-contract sources, real-world defect
admission, backward root-cause causal tracing, sibling collapse, and
precision-over-recall relegation across judging skills.

## Boundaries

- Owns review `model` grounding, stated-contract sources, the three
  defect-admission gates (**Reachable, plausible trigger**, **Material harm**,
  and _read-only_ **Practical, proportional root-cause closure**), backward
  causal-chain tracing, sibling collapse, and precision-over-recall relegation
  with host verdict-mapping hooks.
- Leaves requirement or acceptance compliance, review categories, severity
  scales, integrity non-leniency, binding-content rules, advisory guidance,
  verification steps, whole-artifact audits, and prose style outside this
  guide's scope.
- Requires zero file edits, zero applied patches or test runs fixing code, and
  zero external reads.

## Model grounding

Ground three dimensions from repository context—refining any inherited
`model`—before evaluating findings:

- **Runtime execution model**: single-threaded CLI, async event loop,
  multi-threaded server, or isolated worker.
- **Threat model**: single-user local tool versus multi-tenant service or
  untrusted-network boundary.
- **Controlled-source trust boundaries**: user-, project-, or plugin-controlled
  source trees, install paths, and local configs carry realistic values, never
  adversarial or contrived ones, in every category.

## Stated contracts

Judge **Material harm** and the **Reachable, plausible trigger** exceptions
against stated contracts: behavior these sources already state, never inferred
anew:

- Requirements, governing wherever they change another source.
- The **baseline**: behavior before the reviewed work.
- Public interfaces and docs present before the reviewed work.

Tests and helpers the reviewed work added prove contracts. They, like findings,
reviews, and verdicts, never state a contract or invariant.

## Admission gates

Admit a blocking defect solely when direct source evidence or isolated local
_read-only_ checks pass all three gates—never applying fixes, probing live
systems, or developing weaponized exploits:

- **Reachable, plausible trigger**: concrete realistic input or state traceable
  from a real caller or public entry point within the grounded `model`:
  - **Plausible input**: ordinary use for the project's audience, configuration,
    and environment, ordinary concurrency (completions reordering as natural
    durations allow, and state changing across an `await` or callback), and
    host-lifecycle-reachable states.
  - **Fails the gate**:
    - Hypothetical callers on internal helpers outside declared public APIs.
    - Contrived inputs or harnesses, and crafted paths or layouts absent from
      the project.
    - **Stacked rare preconditions**: two or more individually plausible
      conditions whose combination practically never arises in ordinary use
      (unless a stated contract names that combination).
    - Unnatural timing schedules: work held past natural duration, clocks pinned
      to boundary instants, or unrelated host mutations stacked mid-flight
      (unless a stated contract names that sequence).
    - Host-lifecycle-impossible states: work the host cancels or a mode it never
      reaches holding that state, even when a harness forces it.
    - Adversarial host bypasses: forging internal state to spoof provenance,
      mutating private state out-of-band, or suppressing or reordering host
      events outside realistic host behavior.
    - Threats outside the `model` (for example, local multi-tenant race attacks
      on single-user CLI tools), or unconfirmed premises (unverified symbols,
      APIs, flags, contracts, or runtime behaviors).
  - **Synthetic reproduction**: source evidence, isolated local checks, fixture
    processes, crafted paths, or test harnesses prove mechanism, never
    plausibility—the sequence itself must arise in ordinary use within the
    `model`.
- **Material harm**: a broken stated contract—a regression from the baseline
  included—or a broken invariant, each causing a user-observable crash, wrong
  output, corrupted output, data loss, or security exposure within the `model`.
  Assess _exploitability_ solely for security findings within the `model`,
  judging other defects by observable failure and impact:
  - **Immaterial effects** (fail the gate): replacements yielding identical
    output, ordering differences within fallback or degraded paths, and
    short-lived-process handles reclaimed on exit without user-observable harm.
  - **Low-impact transient effects** (non-blocking regardless of fix size):
    glitches that self-recover, clear on rerun or restart, or affect solely
    fallback or degraded paths without data loss, security exposure, or
    persistent wrong state.
- **Practical, proportional root-cause closure**: confirm _read-only_ from
  repository files, manifests, type definitions, and declared tooling (never
  applying or running fixes) that a minimal root-cause closure—never an
  integrity or symptom-site workaround (masking guard, retry, timeout,
  catch-all, diagnostic suppression, type weakening, config workaround, or test
  weakening)—exists within declared scope, exclusions, declared tooling and
  dependencies, public contracts, and confirmed in-scope observable boundaries
  (public fields, events, signals, or return contracts).
  - **Fails the gate** when closing the root cause requires out-of-scope or
    excluded edits, architectural redesign, breaking a public contract, an
    unobservable host discriminator, private internals, unavailable tooling or
    dependencies, disproportionate `KISS`/`YAGNI` machinery (state, timers,
    protocols, infrastructure, or defensive complexity) relative to likelihood
    and impact, or an integrity or symptom-site workaround as its sole in-scope
    closure.

## Causal tracing and sibling collapse

- Trace every non-trivial failure backward, _read-only_, to the earliest defect
  in its causal chain (skipping pure prose, cleanup, or recording gaps).
- Scan the review surface for sibling sites repeating that defect, collapsing
  in-scope siblings into one finding at the earliest causal site (naming sibling
  sites, upstream causes outside the surface, or both a workaround site and its
  masked upstream defect), and cross-reference shared root causes across
  distinct findings.

## Host verdict mapping

- **Precision over recall**: route ambiguous intent, unconfirmed hypotheses, and
  failed-gate items out of blocking verdicts, recording the exact failed gate or
  exclusion basis (never a vague rationale).
- Each host skill maps three outcomes under its verdict model and keeps its own
  non-leniency rules (such as confirmed integrity violations or explicit
  requirement and acceptance misses):
  - **Admitted blocking defects**: candidates passing all three gates outside
    both non-blocking tiers.
  - **Low-impact transient effects** (passing trigger and closure gates):
    non-blocking outcomes regardless of fix size.
  - **Relegated candidates**: **Immaterial effects**, failed-gate items,
    ambiguous intent, and unconfirmed hypotheses, with exact failed-gate or
    exclusion basis recorded.

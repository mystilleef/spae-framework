# Outcome guide

## Purpose

State _what_ to achieve and _why_ as binding content, and offer _how_ as
advisory `Guidance`. Acceptance and verification hold every consumer
accountable, while `Guidance` binds no one.

## Keep what-content

- **Outcome**: observable behavior the work produces.
- **Contract**: behavior observable across a boundary—public API or CLI
  signatures, HTTP status and body shapes, file formats, config keys, schemas,
  persisted data, UI output. Literal values and closed member lists belong.
- **Constraint**: behavior to preserve, a change boundary, or an `AGENTS.md`
  rule.
- **Decision**: a settled choice citing its source—a proposal decision, an
  `AGENTS.md` rule, or a codebase constraint—with its rationale.
- **Non-derivable fact**: rationale, rejected approaches, hazards found while
  authoring, cross-task contracts, external facts.

## Route how-content

- Move to `Guidance`:
  - Approaches and edit lists.
  - Internal mechanism: call paths, helper names, declaration placement.
  - Symbol inventories.
  - Test design: files, fixture construction, case layout, mocks, test
    structure.
- Cut:
  - Command invocation mechanics: wrappers, timeouts, redirects, environment
    flags, log paths.
  - Engineering standards consumers already carry.

## Guidance

An optional, advisory field beside a unit's binding content, holding any of
these kinds:

- **Pattern**: an existing exemplar to mirror—`path:line` and symbol.
- **Solution**: a recommended solution sketch naming key sites and steps. Admit
  a snippet of a few lines solely to pin a subtle API or idiom—never a diff or
  full patch.
- **Avoid**: a tempting wrong approach no settled decision rejects, with its
  defect.
- **Tests**: a test file to extend, fixtures to reuse, notable cases.

Write it by these rules:

- **Advisory**: consumers weigh it on its merits, never following it
  uncritically, then accept, partially accept, or ignore it for a better
  solution meeting the same outcomes. No judgment grades adherence.
- **Grounded**: trace every hint to source read while authoring, naming no
  unverified symbol.
- **Subordinate**: binding content and the repository win on conflict. State no
  outcome, constraint, or decision—binding content holds every one.
- **Self-contained**: rely on another unit solely through its binding outcomes,
  never its `Guidance`.
- **Proportional**: omit `Guidance` from a unit needing none.

## Rules

- **Substitution test**: keep a binding line solely when it holds under every
  approach meeting the outcomes, or cites the decision fixing it. Restate any
  other line as the outcome or constraint it protects and move its method to
  `Guidance`, else cut it.
- **Closure test**: keep a binding line solely when closed—every class it
  quantifies over names its members, an input set, or a cited decision bounding
  it—so a consumer decides it met with finite evidence.
  - An open qualifier admits unnamed members: `routine`, `such as`, an
    unterminated `including`, `any form`, `applicable`, `safe`, `where known`,
    an unbounded universal trigger quantifier (`any <event>`, `every <trigger>`,
    `all <mechanism>`) lacking enumerated triggers or a cited decision, an
    ordering or history qualifier (`late`, `stale`, `obsolete`, `newer`,
    `older`, `out of order`) lacking a named ordering key, or a prohibition over
    unnamed alternatives (`alone does not`, `no other`, `cannot stand in`) in
    place of the evidence or state the line accepts.
  - **Implicit domain**: an outcome reacting to a host or runtime action spans
    every host state the action occurs in—modes, options, user hooks, focus,
    versions—though its text names none. A line silent on a state dimension
    whose variation changes the outcome stays open.
  - Every classifying, branching, or enum-valued outcome closes both its output
    set and its **input partition**—the observable condition mapping inputs or
    runtime states to each named output value.
  - Restate an open line as its named members, input partition, or triggers,
    drawn from what the unit's **source**—the input it derives from—names or its
    stated model directly implies, and file unnamed, unmapped, or ambiguous
    cases and host bypasses as residual risks among the unit's exclusions:
    - **Default outcome**: close the rest of a partition with one named
      outcome—`every other <input> → <outcome>`—that meets the source's intent,
      typically a no-op or fail-closed result, filing its worst case as a
      residual risk. Code implementing a named default never counts as
      symptom-site masking.
    - Restate a prohibition as the positive evidence or state the line accepts.
    - Close asynchronous or concurrent behavior per named event and key—what
      each event does to the state its key names—never as an invariant over
      every interleaving, settle order, or history.
    - Re-keying a rule onto another key or scope, or binding obligations across
      keys the source keeps separate, adds scope, never closure.
    - State, ordering, and failure handling confined to one source-named key and
      its events stay allowed.
  - A closed member list counts as contract content—named values, encodings,
    cases—never a case matrix, and test wiring around it stays `Guidance`.
- **Derivation test**: keep a binding context fact solely when the consumer
  can't recover it from the repository or its own instructions. Entry-point
  paths pass as pointers. `Guidance` may point at derivable facts.
- **Premise test**: keep a binding claim of current fact—behavior, symbols,
  paths, interfaces, tooling, external systems—solely when repository files or
  command output read while authoring confirm it. The test spares the target
  state a demand—outcome, constraint, decision—prescribes and every normative
  boundary, never a current fact it cites, a contrast clause it holds, or the
  change premise it implies.
  - **Normative boundary**: a prohibition on the work's own choices, such as
    `never re-render` or `no new dependency`.
  - **Implied premise**: a decision or accepted limit cites every current fact
    its rationale needs, unstated ones included. State each such fact, and apply
    the test to it.
  - **Contrast clause**: a binding clause excluding an alternative the host,
    runtime, or repository would produce—an event firing, a request completing,
    a path yielding output—typically marked by `rather than`, `instead of`,
    `superseded`, or `stale`. It implies the excluded alternative occurs on
    realistic input: state that premise, and apply the test to it.
  - **Change premise**: an outcome a binding line requires the work to produce
    implies the baseline—existing source and its host—lacks it on realistic
    input:
    - When repository files or command output show the baseline producing that
      outcome on realistic input, the premise fails: restate the line as a
      preservation constraint—the work leaves it intact, proven by a test
      passing before and after the change, never by work reproducing it.
    - Absent such evidence, the line stays a change.
  - **Confirmation scope**: evidence confirms a current-fact claim solely over
    the inputs and environment it observed—input values, host, version, and
    harness. Restate a claim wider than its evidence to name the observed inputs
    and environment, or confirm each wider member separately.
  - Restate a claim the evidence contradicts to match it.
  - Never rest a binding line on a claim no evidence settles: cut the claim—or
    the contrast clause implying it—and file it as a residual risk among the
    unit's exclusions.
- **Observability test**: keep a binding outcome that partitions runtime states
  or reacts to host or external events solely when repository files, host APIs,
  runtime APIs, or command output confirm an in-scope **observable
  discriminator**—a public field, event, signal, or return contract—or an
  explicitly specified mechanism separating those states or observing that
  trigger without ungrounded host assumptions or private internals.
  - The discriminator holds in every host state the line covers: prefer a public
    end state read after the host acts—resulting text, position, return
    value—over correlating host event sequences. A mechanism predicting or
    replicating the host's per-state internal behavior fails the test.
  - Narrow a line lacking one to the closest confirmed observable boundary, and
    file the unobservable distinction as a residual risk among the unit's
    exclusions.
  - The test spares pure internal logic whose discriminator the unit creates and
    controls.
- **Consumer bound**: a unit producing state, events, or a handoff for other
  units obliges itself solely to the inputs and fields some consumer's binding
  outcome acts on, routing the rest to a named **Default outcome**.
- **Realistic input**: input or state the originating request names or ordinary
  use produces—never a theoretical risk, contrived harness, stacked rare
  preconditions, or adversarial host bypass.
  - **Originating request**: the task, issue, or proposal a unit ultimately
    derives from, read in its own text or verbatim quotes of it.
  - Findings, reviews, and verdicts never serve as originating requests. Edited
    copies of real inputs never count as realistic input.
  - Ordinary concurrency counts: completions reordering as natural durations
    allow, and state changing across an `await` or callback.
  - A schedule needing work held past its natural duration, a clock pinned to a
    boundary instant, or unrelated host mutations stacked mid-flight counts
    solely when the originating request names that sequence.
  - Stacked rare preconditions—two or more individually plausible conditions
    whose combination practically never arises in ordinary use—count solely when
    the originating request names that combination.
  - A harness reproduces mechanism, never plausibility: the sequence itself must
    arise in ordinary use.
  - A state the host's own lifecycle rules out—work it cancels, a mode it never
    reaches holding that state—never counts, even when a harness forces it.
- **Examples**: admit a concrete input→output example solely to pin a behavior
  prose leaves ambiguous—never a case matrix.
- **Accountability**: state every outcome as observable, falsifiable, and
  closed, since leaner content demands sharper acceptance. An outcome stays
  falsifiable solely when some realistic defect in the work fails it.
  - **Host-performed behavior**: an outcome a host—browser, operating system,
    runtime, library—produces from inputs the work supplies.
  - **End state**: what a user observes once the host acts—displayed content,
    its rendered size and position, resulting text, a return value.
  - **Proxy**: an intermediate value standing in for an end state—an attribute,
    a selected URL, a flag, an event count.
  - State an outcome for host-performed behavior as its end state. Bind a proxy
    beside it, or alone when no existing test, programmatic seam, or installed
    tool reaches the end state. With a lone proxy, file each end-state dimension
    it leaves unobserved as a residual risk with its worst case.
    - Example: the proxy "`currentSrc` equals a URL its `srcset` lists" misses
      rendered size. Bind the end state: "the shown image matches, in resource
      and rendered size, what native `<picture>` selection shows."
  - **Escape**: an exception list, skip list, or allowlist an implementation
    populates to excuse cases from an outcome's check.
  - **Shared cause**: a cause behind two or more escape entries, where one rule
    at the cause's owning mechanism resolves it without hiding what the check
    proves.
  - An outcome carrying an escape fails this rule while:
    - An implementation can escape every case without breaking a stated
      obligation.
    - Its escape holds a shared cause.
  - Remedy: close the escape as a named member list, or bind a per-entry
    obligation barring shared causes, then resolve each shared cause through its
    one rule at the owning mechanism.
- **Self-contained units**: write each unit a consumer acts on independently to
  stand alone:
  - A fresh, isolated agent holding solely the unit, the repository, and its own
    instructions can act on it and prove it, with its `Guidance` ignored.
  - Its outcomes, constraints, and verification stay jointly satisfiable: some
    reachable sequence of states meets them all at once.
  - Repair a failing unit before writing it. Failure shapes:
    - Two outcomes demanding incompatible states.
    - An outcome requiring a state a constraint forbids.
    - An outcome demanding an unobservable host distinction.
    - Evidence demanded from a state its run constraints forbid.
    - An exception one line carves into another without naming the exact fields,
      values, or slots it covers.
    - Verification producing what it judges.
    - Reliance on another unit's unstated content, another run's report, or
      state that run left outside the project.

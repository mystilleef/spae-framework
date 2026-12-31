# Verification guide

## Purpose

Prove outcomes with automated evidence an agent produces unattended. Never
replicate manual human testing for its own sake.

## Principles

- **Evidence over ritual**: verify each outcome through the most direct
  automated evidence available.
- **Evidence ladder**: prefer, in order:
  1. Existing tests and harnesses.
  2. Programmatic seams in existing test tooling—call arguments, emitted output,
     files the code under test writes.
  3. Available automated tools—headless browsers, emulators, snapshot tooling,
     visual-diff tooling—already declared or installed.
  4. Residual risk, reported explicitly.
- **Prose by reading**: prove prose—text a reader interprets and no program runs
  or parses, such as READMEs, guides, comments, and changelogs—by reading the
  changed text against the outcome, off the ladder.
  - Reading counts as automated evidence: it changes nothing and needs no step,
    so step rules never bind it.
  - Never script assertions over prose wording—they pin phrasing, not meaning.
  - Doc content a program runs or parses—runnable examples, generated
    references, links, frontmatter—climbs the ladder through checks the project
    already runs.
- **Proportionality**: prove each behavior **Realistic tests** covers once, on
  the first rung reaching it:
  - Reserve browser, GUI, emulator, and native-input evidence for outcomes no
    test or programmatic seam reaches.
  - Never re-prove a behavior an existing test already proves, at any rung.
  - **Shared mechanism**: an existing test proving a mechanism's behavior proves
    it for every caller passing inputs the test covers, meeting **Exhaustive**
    and **Proof required** for that behavior. Tests through a new caller's entry
    point prove solely what the caller adds: reaching the mechanism with its
    inputs, plus its own branches, error paths, and boundaries.
- **Realistic tests**: tests prove behavior and requirements—exhaustive within
  relevance, never fake, theoretical, or for their own sake:
  - **Exhaustive**: cover every behavior a binding outcome names, every branch,
    error path, and boundary the change adds, and every preserved behavior the
    change puts at risk.
  - **Relevant**: each test traces to a binding outcome, contract, or preserved
    behavior.
  - **Real**: a test drives realistic input—input or state the originating
    request names or ordinary use produces—through public entry points, on the
    rung **Proportionality** selects, and fails when its behavior breaks.
  - **Banned**: synthetic, contrived, or theoretical input, edited copies of
    real inputs, re-proofs per **Proportionality**, expected values copied from
    the code's own output, and tests pinning test-helper internals.
  - **Apparatus as evidence**: tests, harnesses, normalizers, and fixtures serve
    as evidence, never as the subject, unless the originating request targets
    them:
    - Judge apparatus by one question: does the verdict fail when the product
      breaks?
    - An apparatus flaw leaves its outcome unproven—never a separate outcome or
      harm.
    - A test helper earns tests solely for the distinctions product tests rely
      on.
  - **Proof required**: a behavioral outcome an **Evidence ladder** rung
    preceding residual risk reaches, yet no test proves, fails verification.
    Remedy the code and tests, never the outcome.
  - **Termination proof**: a change to self-triggering code—retries,
    reschedules, or state reconciliation—needs a test that catches a lost stop
    condition:
    - Copy the project to scratch, and remove the line recording progress there,
      never in the project.
    - Confirm a test fails by name. A crash or stalled run proves nothing.
  - **Remedy**: replace a test breaking this rule—removing one tracing to no
    outcome or re-proving a behavior another test proves—plus code serving
    solely it, never hardening its harness or the code under test.
- **Translate, don't transcribe**: convert a manual check into the outcome it
  protects, then climb the ladder. A literal GUI re-enactment seldom qualifies.
- **Feasibility before execution**: settle each step's tooling from concrete
  evidence—declared dependencies, configs, scripts, installed binaries—before
  execution starts.
  - Rely on tooling already declared or installed.
  - Admit new tooling solely when the originating request explicitly demands
    evidence no existing rung reaches. Schedule it as planned work, never an
    execution-time workaround. Otherwise record a residual risk.
  - Treat a step needing pixel coordinates, timing tuning, or machine-specific
    calibration as infeasible, and record its outcome as a residual risk.
- **Isolation**: run apart from the user's live environment—desktop session,
  input devices, personal browser profiles, real accounts, production services.
  - Enough isolation: a headless or private display, a fresh temporary profile
    and data, and mocked or intercepted external services.
  - Never add layers beyond it—network namespaces, capability drops, nested
    sandboxes—unless the originating request demands them.
  - Write run outputs—logs, reports, copies of a prior state—to scratch: a
    private temporary directory outside the project, removed when the run ends.
    A measured result survives solely through **Recorded measurements**.
- **Self-contained runs**: steps finish unaided—non-interactive, no watch mode,
  no open-ended retries or exploratory probing—and yield a machine-decidable
  result.
  - A step needs nothing beyond the project and its stated tooling, never
    another run's report—a returned result, a CI log or status—or state that run
    left outside the project.
  - Timeouts guard against hangs with generous headroom—never judge correctness
    by them.
  - Never hand a human a step—measurement, stat collection, or bookkeeping. An
    outcome needing one lacks practical automated evidence.
- **Observation**: a step observes the state it judges and changes nothing in
  the project on purpose—never creates, regenerates, or overwrites what it
  judges—so every run against unchanged state yields the same verdict.
  - The judged state: the project as the step finds it.
  - Byproducts of the project's own commands, such as formatter rewrites, stay
    incidental, as do outputs a step derives from the judged state without the
    project keeping them—build outputs, scratch packages and installs.
  - Prove a prior state—baselines, before-change behavior—from a recording of it
    the project keeps, or from that state reproduced in scratch under isolation
    reached without changing the code under test. Otherwise, record a residual
    risk.
- **Recorded measurements**: a run measuring a gain, cost, model behavior, or
  host behavior the originating request explicitly demands, outside existing
  checks, executes as planned work, never a verification step, and records its
  result in the project's durable docs—value, baseline, environment (build,
  model, settings), and date.
  - Keep its harness—pinned baselines, local models, one-shot comparisons—in
    scratch, never the project, unless the project's own checks already run it.
  - Verification judges the recording by reading—off the ladder, like
    prose—never by running the measurement. A missing or incomplete recording
    takes its **Worst case**.
- **Honest residuals**: record outcomes lacking practical automated evidence as
  residual risks—never fake a pass or write "attempt, else report unverified"
  fallbacks.
  - **Worst case**: a residual gain, cost, model behavior, or host or
    external-system behavior takes the worst result its cited, documented
    mechanism permits—zero gain and full documented cost for performance or
    cost, a regression for model, host, or external-system behavior—and its
    residual risk states that assumption.
    - An unconfirmed premise's worst case holds at every site the premise
      reaches, never a subset.
  - **Worst-case gate**: keep a change solely when, judged from structure and
    existing evidence, it still pays under its residual worst cases. Otherwise,
    drop the part depending on it. Never defer the decision to a measurement.
    - A part pays solely while the outcomes it serves stay falsifiable: some
      realistic defect in the work fails each one.
  - **Realized residuals**: once outputs the work produces—committed files,
    recordings, test results—contradict a premise a binding line or settled item
    rests on, or realize a residual's worst case, that premise or residual stops
    excusing its part, and the **Worst-case gate** judges the part against the
    realized state.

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
- **Proportionality**: prove each outcome once, on the first rung reaching it:
  - Reserve browser, GUI, emulator, and native-input evidence for outcomes no
    test or programmatic seam reaches.
  - Never re-prove logic unit or contract tests already cover.
- **Realistic tests**: a test drives `outcome-guide.md` **Realistic input**
  through public entry points. Replace a failing test driving other input, and
  code serving only that input, rather than hardening its harness.
- **Translate, don't transcribe**: convert a manual check into the outcome it
  protects, then climb the ladder. A literal GUI re-enactment rarely qualifies.
- **Feasibility before execution**: settle each step's tooling from concrete
  evidence—declared dependencies, configs, scripts, installed binaries—before
  execution starts.
  - Rely on tooling already declared or installed.
  - Admit new tooling only when the originating request explicitly demands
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
    A measured result survives only through **Recorded measurements**.
- **Self-contained runs**: steps finish unaided—non-interactive, no watch mode,
  no open-ended retries or exploratory probing—and yield a machine-decidable
  result.
  - A step needs only the project and its stated tooling, never another run's
    report—a returned result, a CI log or status—or state that run left outside
    the project.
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
  - **Worst case**: a residual gain, cost, model behavior, or host behavior
    takes the worst result its cited, documented mechanism permits—zero gain and
    full documented cost for performance or cost, a regression for model or host
    behavior—and its residual risk states that assumption.
  - **Worst-case gate**: keep a change only when, judged from structure and
    existing evidence, it still pays under its residual worst cases; otherwise,
    drop the part depending on it. Never defer the decision to a measurement.

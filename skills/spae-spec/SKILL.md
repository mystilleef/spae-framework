---
name: spae-spec
description:
  Smart Entry & Requirements for the `SPAE` framework. Distills a proposal or
  task into testable requirements in `SPEC.md`, anchored to a fixed origin, and
  revises them from `VERIFY.md` hard blocks without adding scope.
user-invocable: true
argument-hint: "[optional-workstream-name] [optional-task]"
---

# Spec (`SPAE`)

## When to use

- Initialize a new `SPAE workstream`.
- Finish an interrupted draft (`phase: spec`, `status: active`).
- Revise `SPEC.md` when `/verify` routes back (`phase: spec`,
  `status: revision_required`).

## Goal

- Distill a proposal or task and codebase context into concise, testable
  requirements anchored to a fixed `## Origin`, correcting proven proposal
  defects, while preserving `SPAE` phase boundaries.
- On revision, carry `SPEC.md` forward, amend its spec defects, and focus the
  next plan on every hard block, never adding scope.
- Generate `.spae/[workstream]/SPEC.md` and advance `STATE.json` to
  `phase: plan`.

## Input

Resolve target `workstream` by first matching rule:

- **Explicit**: `workstream` name argument → `.spae/[name]/`.
- **Implicit active**: no name, no proposal → `.spae/current` target.
- **Implicit new**: no name, proposal → the `.spae/current` target when the link
  exists and its target lacks `STATE.json` or reads `phase: spec`,
  `status: active`, else—`.spae/current` missing included—a new kebab-case slug
  unused under `.spae/`.

Sources:

- `Draft`: proposal or task argument.
- `Revision`: `.spae/[workstream]/SPEC.md` and `.spae/[workstream]/VERIFY.md`,
  with structure in `references/SPEC.md` and `references/VERIFY.md`.
- Both:
  - `AGENTS.md` at project root, plus the codebase.
  - Project-root testing guides (`TESTING*.md`) covering the files under test,
    when present, for test commands and prerequisites: `TESTING.md` covers the
    main language, `TESTING-<LANG>.md` the named one (`TESTING-LUA.md` for
    `*.lua`).
- `.spae/[workstream]/STATE.json` when present, with field reference,
  directives, and snapshots in `references/STATE.md`.

## Workflow

Select path by target state:

- **`Draft`**: target directory absent, lacks `STATE.json`, or `STATE.json`
  reads `phase: spec`, `status: active`.
- **`Revision`**: `STATE.json` reads `phase: spec`, `status: revision_required`.

1. **GATE**—Make no writes:
   - Parse `STATE.json` when present and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), and `status`
     (`"active"`)—except when `phase` reads `spec`, `status` sits omitted, and
     `VERIFY.md` exists, which halts without self-healing. `PERSIST` writes the
     healed fields.
   - Select `Draft` or `Revision`.
   - `Revision`: confirm `SPEC.md` and `VERIFY.md` exist, hold content, and
     parse cleanly: `SPEC.md` holds `## Origin` and at least one `R-NNN`, and
     `VERIFY.md` holds `## Hard blocks`, every hard block carrying a valid
     `Kind`, `File`, `Expected`, `Actual`, and `Evidence`.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal and path in one sentence:
   - Source code and `SPAE` artifacts stay unmodified until `PERSIST`.
   - Read `AGENTS.md` at project root in full when present.
   - `Revision`: read `SPEC.md` and `VERIFY.md` in full.
3. **PLAN**—Read testing guides and identify codebase sections:
   - `Draft`: sections the proposal touches, each changed concern's owning
     mechanism, plus direct dependents—callers, importers, configs, tests, and
     docs—of each interface or behavior it changes.
   - `Revision`: source files each hard block names, plus each hard block's
     cause and its owning mechanism.
   - Both:
     - Host or runtime API surfaces backing any runtime-state partition or
       event-reactive behavior, to confirm observable discriminators and the
       host states each behavior spans.
     - The tooling evidence—declared dependencies, configs, scripts, installed
       binaries—behind each candidate `Testing strategy` rung.
     - Read each project-root `TESTING*.md` covering the files under test, when
       present.
4. **ACT**—Draft `SPEC.md` content:
   - Read codebase sections narrowly, widening on uncertainty alone.
   - `Draft`:
     - Write `## Origin` first: quote the request's goal, settled items, and
       named inputs, and record the baseline with _read-only_
       `git rev-parse HEAD` and `git status --porcelain`. A resumed draft keeps
       an existing `## Origin` verbatim.
     - Per `references/aspect-sweep.md`, seed the aspect ledger from an existing
       `SPEC.md` when present, sweep the proposal, then audit the ledger.
       Resolve each defect per **Proposal fidelity**.
     - Derive goal, requirements, testing strategy, out-of-scope boundaries,
       assumptions, and guidance from the ledger, numbering requirements
       contiguously from `R-001`.
   - `Revision`—carry `SPEC.md` forward, never rewriting it:
     - Copy `## Origin` verbatim. Copy `Goal`, every `R-NNN`,
       `Testing strategy`, `Out of scope`, and `Assumptions` unchanged, save
       spec-defect amendments and the **Contradictions** self-heals they
       trigger. Keep every ID: a retired ID leaves a gap, never a renumbering.
     - Apply each `Kind: spec defect` hard block to the line its `File` names,
       never adding a requirement, and cite its evidence—source, `## Origin`, or
       the outputs it names—on the amended line or its `Out of scope` entry:
       - Narrow the line to the closest confirmed, observable, provable
         boundary, correct it to source reality or close it per the
         `references/outcome-guide.md` closure test, or retire it to
         `Out of scope` as a residual risk, stating a retired empirical claim's
         worst case per `references/verification-guide.md` **Honest residuals**.
       - For a **Realized residuals** defect, judge the part the line governs by
         the **Worst-case gate** against the realized state, retiring the part
         and its lines to `Out of scope` when it no longer pays.
       - Conform each binding line resting on the amended one—its `Mapping` row,
         a `Goal` success criterion—to the amendment.
     - Write `## Revision focus`, replacing any prior one: one `F-NNN` entry per
       hard block, numbered from `F-001`, merging hard blocks whose causal
       chains reach one earliest cause, as `VERIFY.md` cross-references or
       source confirms. Each entry names its target, with its hard blocks'
       `Actual` and `Evidence` inline, carrying the outcome a case list
       protects, never the list:
       - `requirement miss` or `measurement miss`: its `R-NNN`, met as written.
       - `harm`, `integrity`, or `check failure`: the outcome its `Expected`
         names, at its `File` site.
       - `spec defect`: the amended line, both met and proven as amended. A
         retired line or narrowed-away clause targets its hard block's sibling
         sites: tests tracing solely to it plus code serving solely them, per
         `references/verification-guide.md` **Realistic tests** **Remedy**, and
         any part the **Worst-case gate** retires.
     - Rewrite `## Guidance` keyed by `F-NNN`, dropping prior entries: carry
       each hard block's `Guidance` per **Directives**, aimed at the root cause
       per `references/holistic-change-guide.md`—amending the `workstream`'s
       earlier change, never layering compensation over it. A merged entry's
       hint names its one cause and owning mechanism.
     - Read `## Soft findings` and `## Observations` as context alone: findings
       never add scope or focus.
   - Apply **Directives** and **Constraints**, following `references/SPEC.md`
     structure.
5. **VERIFY**—Loop over **Verification** criteria for `SPEC.md` (`Draft` and
   `Revision`):
   - Audit the complete `SPEC.md` draft per `references/artifact-audit-guide.md`
     for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies,
     and contradictions—return to `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, fix, then re-enter `VERIFY`.
   - Exit once every criterion passes.
   - Halt on a **Halt conditions** entry alone.
6. **PERSIST**—Write in order:
   - Create `.spae/[workstream]/` when absent.
   - Write `SPEC.md`, replacing any prior version.
   - Write `STATE.json` per `references/STATE.md` exit snapshot.
   - Point `.spae/current` symlink to `.spae/[workstream]`.
   - Re-read `STATE.json` and `.spae/current`. On a mismatch against
     **Verification** state criteria, rewrite and re-read before `REPORT`.
7. **REPORT**—Emit result following result directives and using result template.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Align with existing codebase patterns and avoid speculative design.
- Filter all requirements against `YAGNI`, discarding _unrequested_ scope,
  speculative design, or theoretical complexity:
  - An audit-proven gap or closure-test fix counts as grounded solely when it
    rests on `references/outcome-guide.md` **Realistic input**, with `## Origin`
    as the originating request, and its rules avoid disproportionate
    `KISS`/`YAGNI` machinery for a rare or fallback path.
  - File `YAGNI`-discarded or disproportionate ledger aspects under
    `Out of scope` with a one-line rationale, never a silent drop.
  - Carry a proposal's verification request as the outcomes it protects over the
    same input set—never its recipe, rig, case list, or case matrix, and never a
    wider class.
- Write observable, testable, closed, and implementation-neutral requirements,
  each tagged with a unique `R-NNN` identifier, with no duplicates or
  overlapping requirements:
  - Apply the `references/outcome-guide.md` **Accountability** rule and its
    substitution, closure, observability, and premise tests across every binding
    section (`Goal`, `Requirements`, `Testing strategy`, `Out of scope`,
    `Assumptions`), sparing settled items per **Proposal fidelity**.
  - Close unmapped proposal enums, unbounded trigger or ordering quantifiers,
    implicit host-state domains, and unconfirmed host discriminators during
    `/spec`—never deferring them to `/plan`—from codebase, host API, and
    settled-decision evidence, per those tests. File what they cut under
    `Out of scope` as residual risks.
  - Carry a proposal's design claim from outside its `## Guidance` as the
    contract or outcome it delivers—a restatement, not a correction—at the
    granularity its keys, counts, cadences, and events supply, never as an open
    property (`never replaces newer data`) whose closure needs new rules. Route
    its mechanism to `## Guidance`. A mechanism binds through a settled decision
    or `AGENTS.md` alone.
- Write `## Guidance` per `references/outcome-guide.md` `## Guidance` and
  premise test, keyed per `references/SPEC.md`:
  - Confirm every cited symbol, API, flag, contract, exemplar `path:line`, and
    declared test file, fixture, or tooling from repository files, manifests,
    type definitions, or isolated _read-only_ checks.
  - Drop or replace a proposal or `VERIFY.md` hint left unconfirmed or proposing
    a symptom-site workaround. Keep a confirmed one unless evidence shows it
    fails a binding line.
- Match level of detail to task size, avoiding process bloat:
  - Name failure modes and edge cases solely where
    `references/verification-guide.md` **Realistic tests** **Exhaustive**
    demands them.
  - Set `Assumptions` to `None` when absent, including on single-behavior specs
    lacking explicit constraints.
  - Never invent exclusions or assumptions absent evidence—an audit-proven gap
    on realistic input supplies evidence. Keep section headers intact.
- Map each `R-NNN` in `Testing strategy` `Mapping` to the cheapest evidence
  proving it per `references/verification-guide.md`—a test for each behavioral
  `R-NNN` an **Evidence ladder** rung reaches (**Realistic tests** **Proof
  required**), else a prose reading or durable recording—plus a runnable command
  when applicable (honoring project-root `TESTING*.md` when present):
  - Translate manual checks and proposal verification recipes into the outcomes
    they protect, routing each proposal item marked unverified, untested, or
    open to its cheapest proof, never widening it.
  - Admit new tooling solely per **Feasibility before execution**.
  - Record outcomes lacking practical automated evidence as `Out of scope`
    residual risks, stating the worst case **Honest residuals** assigns.
  - Carry a measurement the proposal or task demands as an `R-NNN` proven by
    reading its durable recording per **Recorded measurements**—never as a
    measurement verification step or human-handed step. Never create a measured
    `R-NNN` to settle whether a part ships.
  - Drop a part failing the **Worst-case gate** to `Out of scope`, citing its
    worst case.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`,
  `references/holistic-change-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `SPEC.md`.
- Refine and optimize `SPEC.md` for agent consumption: agents read it for varied
  purposes, with no memory of this run. Keep it self-contained, explicit, and
  token-dense.
- Run the aspect sweep and ledger audit on `Draft` alone, per
  `references/aspect-sweep.md`. Reference `PHASE_COUNT` by name, never by value.
- Surface run counts in the result `Actions` list, and list each correction or
  amendment under `Findings`: claim, defect, disposition.
  - `Draft`: aspect-sweep phases run and ledger-audit counts by defect class
    (for example, `aspect sweep: 9/9 phases, 12/12 sections mapped` and
    `ledger audit: 1 contradiction, 1 premise, 2 gaps`).
  - `Revision`: carried, amended, and retired `R-NNN` counts, plus focus entries
    (for example, `carried 12, amended 1, retired 0; focus: 3 entries`).
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **`AGENTS.md` authority**: when `AGENTS.md` exists at project root, its
  constraints, conventions, and gates bind all spec requirements, and
  contradictions count as spec defects.
- **Write scope**: restrict writes to the `.spae/current` symlink,
  `.spae/[workstream]/` directory, `SPEC.md`, and `STATE.json`. Forbid all other
  writes. Write incidental run outputs—logs, reports, experiment files—to
  scratch: a private temporary directory outside the project, removed when the
  run ends. Scratch writes and byproducts of a command run for evidence, such as
  formatter rewrites, never count as this phase's writes. Never run a command
  for its write effect outside this scope. Limit source reads to grounding
  requirements and confirming fit.
- **Phase boundary**: hand off work to `/plan` without decomposing tasks.
- **Version control and release**: never author requirements for version control
  (git staging, commits, branches, tags) or release operations (package
  publishing, deployments). Place them under `Out of scope` with the template's
  standard rationale. Never stage or commit `.spae/` or execute git mutations.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never author a spec item, testing strategy, or
  assumption presuming human execution, an attended or interactive terminal, or
  human presence. Treat such a need as a scope defect and resolve before
  `PERSIST`.
- **Ambiguity**: resolve an ambiguous demand from codebase evidence first. Fall
  back to a documented conservative assumption solely when evidence proves
  insufficient, and record it under **Assumptions** in `SPEC.md`. A claim of
  current fact or a host or runtime discriminator never takes this fallback: the
  `references/outcome-guide.md` premise and observability tests settle it.
- **Proposal fidelity** (`Draft`): the qualified goal—the `## Origin` request as
  its settled items narrow it—binds, and every other claim serves it.
  - Settled items: decisions, rejected alternatives, accepted limits, and
    explicit exclusions, under any heading. Each binds unless a proven defect
    unbinds it:
    - Source code or host APIs falsify its premise or observability.
    - It leaves the goal unreachable.
    - It conflicts with `AGENTS.md`.
    - `references/verification-guide.md` disqualifies it as a human-handed step.
  - **Accountability**, closure, and substitution sharpen `/spec`'s own lines,
    never narrowing or reopening a settled item. The proposal already decided
    shipping, so the **Worst-case gate** never unbinds a settled item either.
  - Carry a claim passing each `references/outcome-guide.md` `## Rules` item in
    its source words. Restate solely a line failing one, by the smallest change
    passing it, adding no algorithm, resolution, validation, or tracking state
    its source term lacks.
  - Correct a claim solely on a defect the ledger audit proves. Leave merely
    suboptimal design as written, never redesigning it.
  - Resolve by precedence, highest first: `AGENTS.md`, source code, the
    qualified goal, other claims, own judgment. Between peers, the claim serving
    the qualified goal wins. Otherwise, apply the **Ambiguity** fallback.
  - Apply the smallest correction and cite its evidence.
  - Keep each source rule on the key, event, and scope the source attaches it
    to—never re-keying it onto another key or scope (for example, a
    per-directory lookup failure into a per-root invalidation).
  - Resolve a gap whose sole closure revives a rejected alternative, reopens a
    closed list, demands an open class, re-keys a source rule, fails the
    observability test, or adds disproportionate `KISS`/`YAGNI` machinery for a
    rare or fallback path as an `Out of scope` residual risk, or as the
    narrowest closed, observable requirement meeting the qualified goal, citing
    the settled item it preserves.
  - Keep a settled enumeration—accepted limits, listed differences, fixed
    texts—closed: extend it solely by naming each new member with its evidence,
    never by reference to another requirement.
  - On a premise-void proposal—source falsifies the goal's premise, or the
    codebase already meets the goal—specify any remaining actionable goal
    outcome against source reality, file falsified claims under `Out of scope`,
    and lead `Findings` with the void premise. When zero actionable requirements
    remain, halt per **Halt conditions**.
  - Never halt on a repairable proposal defect leaving at least one actionable
    requirement.
- **Contradictions**: audit `SPEC.md` as one self-contained unit per
  `references/outcome-guide.md`.
  - Conflicts:
    - Mutually exclusive requirements, or requirements contradicting `Goal`,
      `AGENTS.md`, `Out of scope`, `Assumptions`, or `Testing strategy`.
    - `Out of scope` contradicting `Assumptions` or `Goal`, or
      `Testing strategy` `Mapping` omitting or contradicting `Requirements` or
      `Approach`.
    - A binding line contradicting `## Origin` absent a cited **Proposal
      fidelity** correction or spec-defect amendment.
    - `## Guidance` hints contradicting binding lines, exclusions,
      `TESTING*.md`, or repository facts.
    - An exception one binding line carves into another without naming the exact
      fields, values, or slots it covers.
    - Evidence demanded from a repository state whose runs breach
      `Testing strategy` or `references/verification-guide.md`.
  - Self-heal by precedence:
    - `AGENTS.md` overrides all sections.
    - Between mutually exclusive requirements, the one aligned with `## Origin`
      and `Goal` wins. The other narrows to spare it, else retires to
      `Out of scope` as superseded with a one-line rationale.
    - A binding line contradicting `## Origin` absent cited evidence conforms to
      `## Origin`.
    - Requirements override `Out of scope`, except version control, release,
      human-presence, settled-item exclusions, and premise-, observability-,
      closure-, or **Worst-case-gate**-disqualified residual risks.
    - Requirements override `Assumptions` and `Testing strategy`. When
      `Out of scope` conflicts with `Assumptions`, protected exclusions override
      `Assumptions`, else `Goal`-aligned scope wins.
    - `Goal` conforms to `AGENTS.md`, source reality, surviving requirements,
      and protected exclusions.
    - Any `## Guidance` hint contradicting binding lines, exclusions,
      `TESTING*.md`, or repository facts corrects from _read-only_ source
      evidence, else drops.
    - An unbounded exception names its exact fields, values, or slots, else
      drops.
    - `references/verification-guide.md` settles a state-bound evidence
      conflict. Record an outcome it leaves unprovable as an `Out of scope`
      residual risk.
    - Otherwise apply the **Ambiguity** fallback, halting on a **Halt
      conditions** entry alone.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt without writing and report `Failed` with a
  diagnostic under `Findings`:
  - `.spae/current` missing or dangling under **Implicit active** resolution.
  - `STATE.json` holds unparseable JSON syntax.
  - `STATE.json` reads `phase: spec` with `status` omitted while `VERIFY.md`
    exists (ambiguous between `Draft` and `Revision`).
  - Target state matches neither path.
  - `Draft` without a proposal or task.
  - `Revision` with `SPEC.md` missing, empty, lacking `## Origin`, or holding
    zero `R-NNN`.
  - `Revision` without `VERIFY.md`, or `VERIFY.md` empty or malformed (missing
    `## Hard blocks` or any hard block missing `File`, `Expected`, `Actual`, or
    `Evidence`, or missing or invalid `Kind`).
  - Zero actionable `R-NNN` requirements remain (a premise-void proposal, or
    spec defects retiring every `R-NNN`).

## Verification

- Ensure `.spae/[workstream]/SPEC.md` matches `references/SPEC.md` structure in
  full—`## Revision focus` present on `Revision` alone—and complies with
  `references/prose-protocol.md` (zero copular verb forms, terse lists,
  idiomatic markdown).
- Confirm `SPEC.md` stays self-contained: non-standard terms carry definitions
  on first use, and zero references to conversation context, prior runs,
  ephemeral proposal paths, or `VERIFY.md` survive.
- Confirm `## Origin` quotes the request's goal, settled items, and named
  inputs, and records the baseline commit and paths dirty at start per
  `references/SPEC.md`. A resumed `Draft` keeps an existing `## Origin`, and
  `Revision` copies it byte for byte.
- Confirm `SPEC.md` holds at least one `R-NNN`, with no duplicate or overlapping
  requirements: `Draft` numbers IDs contiguously from `R-001`, and `Revision`
  keeps every prior ID, adds none, and leaves a gap for each retired one.
- Confirm every binding section (`Goal`, `Requirements`, `Testing strategy`,
  `Out of scope`, `Assumptions`) passes the `references/outcome-guide.md`
  **Accountability** rule and its substitution, closure, observability, and
  premise tests, sparing settled items per **Proposal fidelity**, and every
  exception carved into another binding line names its exact fields, values, or
  slots.
- Confirm `## Guidance` follows **Directives** and keys no undefined `R-NNN` or
  `F-NNN` ID.
- Confirm no **Contradictions** finding survives in `SPEC.md`.
- Complete `SPEC.md` draft passes `references/artifact-audit-guide.md` with zero
  gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
- Confirm zero requirements mandate git operations, package publishing, or
  release deployments.
- Confirm no spec item, testing strategy, or assumption in `SPEC.md` presumes
  human execution, an attended or interactive terminal, or human presence.
- Confirm `Testing strategy`:
  - Uses `references/SPEC.md` `Approach` values and covers expected behavior.
  - Names failure modes and edge cases solely where **Directives** admit them.
  - Allows single-target verification on single-behavior specs.
  - Pairs each `R-NNN` in `Mapping` with its cheapest proof per **Directives**,
    honoring project-root `TESTING*.md` when present and keeping no step
    `references/verification-guide.md` bars.
- Confirm every `Out of scope` gain, cost, model behavior, or host behavior
  residual states its worst case, every measurement an explicit request demands
  maps to an `R-NNN` proven by reading its durable recording per **Recorded
  measurements**, no `R-NNN` exists solely to settle whether a part ships, and
  no kept requirement outside the proposal's settled items fails the
  `references/verification-guide.md` **Worst-case gate**.
- Confirm section depth matches task size, `Assumptions` writes `None` when
  absent, and no exclusion or assumption appears absent evidence.
- Confirm every `Draft` aspect-ledger entry resolves to an `R-NNN`,
  `Out of scope`, `Assumption`, `Testing strategy` element, `Guidance` entry, or
  `Goal` success criterion—no orphaned aspect.
- Confirm every proposal `section-ref` maps to a ledger signature or carries
  `no claim`, per `references/aspect-sweep.md`.
- Confirm every `Draft` ledger-audit defect resolves per
  `references/aspect-sweep.md` **Ledger audit** dispositions, citing evidence:
  - No settled item yields absent a ground **Proposal fidelity** names, cited
    with its evidence.
  - No requirement breaks a **Proposal fidelity** or **Directives** rule, and no
    gap or closure-test fix rests on unrealistic input.
- Confirm `Revision`:
  - Ran no aspect sweep or ledger audit.
  - Carried every binding line forward unchanged except spec-defect amendments
    and the self-heals they trigger, each narrowing, correcting, or retiring a
    line, citing evidence, and widening nothing.
  - Wrote one `F-NNN` focus entry per hard block or merged cause group, each
    naming its target per `ACT` with evidence inline and the outcome a case list
    protects rather than the list.
  - Added no scope or focus from soft findings or observations.
- Ensure `.spae/[workstream]/STATE.json` specifies `phase: "plan"`,
  `status: "active"`, `cursor: {}`, and `tasks: {}`, and `.spae/current` links
  to `.spae/[workstream]`, both confirmed by fresh read.
- Verify invocations without a `workstream` name, with a proposal, resolve per
  **Input** rules.
- This phase wrote no file outside **Write scope**.

## Result directives

- **Minimum** words. **Maximum** signal.
- Keep prose terse while ensuring clarity.
- Optimize prose for agent, token, and context efficiency.
- Split actions, findings, and summaries into terse bullet points.
- Use lists and sub-lists for long sentences and dense paragraphs.
- **Result contract**: orchestrating agents parse `Result`, so a missing,
  altered, or inconsistent result breaks orchestration.
- End every run—completion, short-circuit, mid-run stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to a single template literal, verbatim. Report a mid-run stop or
  halt lacking its own literal as `Failed`, with the reason under `Findings`.
- Emit the result template as live markdown—never in a code fence.
- Output nothing outside the template.
- Source every `SPAE Status` value from confirmed re-read, never from working
  memory of intent.

### Result template

<!-- prettier-ignore-start -->
```md
### Execution Summary

- **Actions**:
  - [Terse list of actions taken]
- **Files**:
  - [Terse list of affected files]
- **Findings**:
  - [Terse list of notable findings]
- **Summary**:
  - [Terse list of summary of changes]

> **`SPAE` Status** • `[workstream-name]`
> **Result**: [Spec Complete | Revision Complete | Failed]
> **Next Phase**: `/plan`  _(unless failed)_
> **Impact**: [Terse impact statement]
>
> _Run `/plan` to decompose `SPEC.md` into atomic tasks._  _(unless failed)_
```
<!-- prettier-ignore-end -->

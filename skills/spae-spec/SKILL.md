---
name: spae-spec
description:
  Smart Entry & Requirements for the `SPAE` framework. Distills a proposal,
  task, or `VERIFY.md` findings into testable requirements in `SPEC.md`.
user-invocable: true
argument-hint: "[optional-workstream-name] [optional-task]"
---

# Spec (`SPAE`)

## When to use

- Initialize a new `SPAE workstream`.
- Finish an interrupted draft (`phase: spec`, `status: active`).
- Rewrite requirements from scratch when `/verify` routes back (`phase: spec`,
  `status: revision_required`).

## Goal

- Distill user requests, verification findings, and codebase context into
  concise, testable requirements, correcting proven proposal defects, while
  preserving `SPAE` phase boundaries.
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
- `Revision`: `.spae/[workstream]/VERIFY.md`.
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
   - `Revision`: confirm `VERIFY.md` exists, holds content, and parses cleanly
     (`## Hard blocks` present, every hard block carrying a valid `Kind`,
     `File`, `Expected`, `Actual`, and `Evidence`).
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal and path in one sentence:
   - Source code and `SPAE` artifacts stay unmodified until `PERSIST`.
   - Read `AGENTS.md` at project root in full when present.
   - `Revision`: read `VERIFY.md` in full.
3. **PLAN**—Identify codebase sections to read:
   - `Draft`: sections the proposal touches, plus direct dependents—callers,
     importers, configs, tests, and docs—of each interface or behavior it
     changes.
   - `Revision`: source files each `VERIFY.md` finding names.
   - Both:
     - Host or runtime API surfaces backing any runtime-state partition or
       event-reactive behavior, to confirm observable discriminators and the
       host states each behavior spans.
     - The tooling evidence—declared dependencies, configs, scripts, installed
       binaries—behind each candidate `Testing strategy` rung.
4. **ACT**—Draft `SPEC.md` content:
   - Read codebase sections narrowly, widening only on uncertainty.
   - `Draft`:
     - Per `references/aspect-sweep.md`, seed the aspect ledger from an existing
       `SPEC.md` when present, sweep the proposal, then audit the ledger.
       Resolve each defect per **Proposal fidelity**.
     - Derive goal, requirements, testing strategy, out-of-scope boundaries,
       assumptions, and guidance from the ledger.
   - `Revision`:
     - Carry applicable `VERIFY.md` `## Context` boundaries (settled exclusions
       and assumptions) into `Out of scope` and `Assumptions`, dropping any that
       source evidence falsifies.
     - Convert each hard block whose `Kind` reads `requirement miss`, `harm`,
       `integrity`, `check failure`, or `measurement miss` into a spec item,
       carrying its `Guidance` into `## Guidance` under that item only after it
       passes the `references/outcome-guide.md` premise test and targets a root
       cause rather than a symptom-site workaround (stripping or replacing
       unconfirmed or superficial hints).
     - For a hard block whose `Kind` reads `spec defect` (an `R-NNN` lacking
       practical automated evidence or a confirmed observable host
       discriminator, or failing the premise test), narrow it to the closest
       confirmed observable, provable boundary or retire it to `Out of scope` as
       a residual risk—never carry an infeasible `R-NNN` forward. For a retired
       empirical claim, state its worst case and apply the
       `references/verification-guide.md` **Worst-case gate**.
     - Assess soft findings against `YAGNI`, discarding those adding
       _unrequested_ scope or theoretical complexity.
     - Treat observations as context, not spec items:
       - Re-classify an observation as a hard block only when the observation
         itself cites an explicit requirement deviation, then convert it.
       - Convert an observation to a spec item only when it names actionable
         scope reduction—simplify or remove an existing element—never to
         formalize or expand _unrequested_ scope.
       - Otherwise, drop after noting context.
     - Inspect source files to ground new requirements.
     - Write from scratch with fresh, contiguous `R-NNN` identifiers starting at
       `R-001`, never reusing the prior `SPEC.md`.
   - Apply **Directives** and **Constraints**, following `references/SPEC.md`
     structure.
5. **VERIFY**—Loop over **Verification** criteria for `SPEC.md` (`Draft` and
   `Revision`):
   - Audit the complete `SPEC.md` draft per `references/artifact-audit-guide.md`
     for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies,
     and contradictions; return to `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, fix, then re-enter `VERIFY`.
   - Exit only when every criterion passes.
   - Halt only on a **Halt conditions** entry.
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
- Filter all requirements and incoming findings against `YAGNI`, discarding
  _unrequested_ scope, speculative design, or theoretical complexity:
  - An audit-proven gap or closure-test fix counts as grounded only when it
    rests on realistic input—per `references/outcome-guide.md` **Realistic
    input**, with the proposal, task, or `VERIFY.md` as its source—and its rules
    avoid disproportionate `KISS`/`YAGNI` machinery for a rare or fallback-only
    path.
  - File `YAGNI`-discarded or disproportionate ledger aspects under
    `Out of scope` with a one-line rationale, never a silent drop.
  - Filter verification breadth too: carry a proposal's verification request as
    the outcomes it protects over the same input set—never its recipe, rig, or
    case matrix, and never a wider class.
- Write observable, testable, closed, and implementation-neutral requirements,
  tagging each with a unique, contiguous `R-NNN` identifier starting at `R-001`
  with no duplicates or overlapping requirements:
  - Apply the `references/outcome-guide.md` substitution, closure,
    observability, and premise tests across every binding section (`Goal`,
    `Requirements`, `Testing strategy`, `Out of scope`, `Assumptions`), naming
    the exact fields, values, or slots on every exception carved into another
    binding line. Resolve unmapped proposal enums, unbounded trigger or ordering
    quantifiers, implicit host-state domains, and unconfirmed host
    discriminators during `/spec`—never deferring them to `/plan`—from codebase,
    host API, and settled decision evidence, closing each with the source's own
    members, keys, and events plus a named **Default outcome** for any
    remainder. Narrow unobservable distinctions to the confirmed observable
    boundary, and file unnamed, unmapped, or ambiguous cases, host bypasses, and
    cut distinctions under `Out of scope` as residual risks.
  - Carry a proposal's design claim as the contract or outcome it delivers—a
    restatement, not a correction—at the granularity its keys, counts, cadences,
    and events supply, never as an open property (`never replaces newer data`)
    whose closure needs new rules. Route its mechanism to `## Guidance`. A
    mechanism binds only through a settled decision or `AGENTS.md`.
- Write `## Guidance` keyed by `R-NNN`, per `references/outcome-guide.md`
  `## Guidance` and premise test: confirm every cited symbol, API, flag,
  contract, exemplar `path:line`, and declared test file/fixture/tooling from
  repository files, manifests, type definitions, or isolated read-only
  checks—dropping or replacing any unconfirmed or workaround-only proposal or
  `VERIFY.md` hint, keeping a confirmed one unless evidence shows it fails a
  binding line, and ensuring no hint contradicts binding lines, exclusions, or
  repository facts.
- Match level of detail to task size, avoiding process bloat:
  - Require failure modes and edge cases only when the proposal, task, or
    `VERIFY.md` names them, or a branch, error path, or boundary the specified
    change introduces requires them on realistic input.
  - Set `Assumptions` to `None` when absent, including on single-behavior specs
    lacking explicit constraints.
  - Never invent exclusions or assumptions absent evidence—an audit-proven gap
    on realistic input supplies evidence. Keep section headers intact.
- Consult `references/verification-guide.md` and decide the cheapest evidence
  proving each spec item, pairing each `R-NNN` in `Testing strategy` `Mapping`
  with its proving rung, prose reading, or durable recording (plus runnable
  command when applicable):
  - Translate manual checks and proposal verification recipes into the outcomes
    they protect.
  - Route each proposal item marked unverified, untested, or open to the
    cheapest evidence proving it, never widening it into broader verification.
  - An explicit request admits new tooling only for outcomes no existing rung
    reaches and never overrides proportionality or the calibration rule.
  - Record outcomes lacking calibration-free evidence the guide admits as
    `Out of scope` residual risks, stating the worst case per **Honest
    residuals** for any unmeasured gain, cost, model behavior, or host behavior.
  - Carry a measurement an explicit request—task, proposal, or `VERIFY.md`
    finding—demands as an `R-NNN` whose `Testing strategy` proves it by reading
    its durable recording per **Recorded measurements**—never as a measurement
    verification step or human-handed step. Never create a measured `R-NNN` to
    settle whether a part ships.
  - A claim failing the guide's **Worst-case gate**: drop the part depending on
    it to `Out of scope`, citing its worst case.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `SPEC.md`.
- Refine and optimize `SPEC.md` for agent consumption: agents read it for varied
  purposes, with no memory of this run. Keep it self-contained, explicit, and
  token-dense.
- Run the aspect sweep and ledger audit on `Draft` only, per
  `references/aspect-sweep.md`. `Revision` consumes `VERIFY.md` findings
  directly. Reference `PHASE_COUNT` by name only.
- Surface aspect-sweep phases run and ledger-audit counts by defect class in the
  result `Actions` list (for example,
  `aspect sweep: 9/9 phases, 12/12 sections mapped` and
  `ledger audit: 1 contradiction, 1 premise, 2 gaps`). List each correction
  under `Findings`: claim, defect, disposition.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **`AGENTS.md` authority**: when `AGENTS.md` exists at project root, its
  constraints, conventions, and gates bind all spec requirements, and
  contradictions count as spec defects.
- **Write scope**: write only `.spae/current` symlink, `.spae/[workstream]/`
  directory, `SPEC.md`, and `STATE.json`. Forbid all other writes. Write
  incidental run outputs—logs, reports, experiment files—to scratch: a private
  temporary directory outside the project, removed when the run ends. Scratch
  writes and byproducts of a command run for evidence, such as formatter
  rewrites, never count as this phase's writes. Never run a command for its
  write effect outside this scope. Inspect source code only to ground
  requirements and confirm fit.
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
  back to a documented conservative assumption only when evidence proves
  insufficient, and record it under **Assumptions** in `SPEC.md`. A claim of
  current fact or a host/runtime discriminator never takes this fallback: the
  `references/outcome-guide.md` premise and observability tests settle it.
- **Proposal fidelity** (`Draft`): the qualified goal—the proposal goal as its
  settled items narrow it—binds, and every other claim serves it.
  - Settled items: decisions, rejected alternatives, accepted limits, and
    explicit exclusions, under any heading. Each binds unless source code, host
    APIs, or `AGENTS.md` falsifies its premise or observability, proves it
    leaves the goal unreachable, or `references/verification-guide.md`
    disqualifies it as a human-handed step. The proposal already decided
    shipping, so the **Worst-case gate** never unbinds a settled item.
  - Correct a claim only on a defect the ledger audit proves. Leave merely
    suboptimal design as written, never redesigning it.
  - Resolve by precedence, highest first: `AGENTS.md`, source code, the
    qualified goal, other claims, own judgment. Between peers, the claim serving
    the qualified goal wins. Otherwise, apply the **Ambiguity** fallback.
  - Apply the smallest correction and cite its evidence.
  - Keep each source rule on the key, event, and scope the source attaches it
    to—never re-keying it onto another key or scope (for example, a
    per-directory lookup failure into a per-root invalidation).
  - Resolve a gap whose only closure revives a rejected alternative, reopens a
    closed list, demands an open class, re-keys a source rule, fails the
    observability test, or adds disproportionate `KISS`/`YAGNI` machinery for a
    rare or fallback-only path as an `Out of scope` residual risk, or as the
    narrowest closed, observable requirement meeting the qualified goal, citing
    the settled item it preserves.
  - Keep a settled enumeration—accepted limits, listed differences, fixed
    texts—closed: extend it only by naming each new member with its evidence,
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
    - `## Guidance` hints contradicting binding lines, exclusions, or repository
      facts.
    - An exception one binding line carves into another without naming the exact
      fields, values, or slots it covers.
    - Evidence demanded from a repository state whose runs breach
      `Testing strategy` or `references/verification-guide.md`.
  - Self-heal by precedence:
    - `AGENTS.md` overrides all sections.
    - Between mutually exclusive `Revision` requirements, the requirement
      aligned with `Goal` wins, and the other moves to `Out of scope` as
      superseded with a one-line rationale.
    - Requirements override `Out of scope`, except version control, release,
      human-presence, settled-item exclusions, and premise-, observability-,
      closure-, or **Worst-case-gate**-disqualified residual risks.
    - Requirements override `Assumptions` and `Testing strategy`. When
      `Out of scope` conflicts with `Assumptions`, protected exclusions override
      `Assumptions`, else `Goal`-aligned scope wins.
    - `Goal` conforms to `AGENTS.md`, source reality, surviving requirements,
      and protected exclusions.
    - Any `## Guidance` hint contradicting binding lines, exclusions, or
      repository facts corrects from read-only source evidence, else drops.
    - An unbounded exception names its exact fields, values, or slots, else
      drops.
    - `references/verification-guide.md` settles a state-bound evidence
      conflict. Record an outcome it leaves unprovable as an `Out of scope`
      residual risk.
    - Otherwise apply the **Ambiguity** fallback, halting only on a **Halt
      conditions** entry.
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
  - `Revision` without `VERIFY.md`, or `VERIFY.md` empty or malformed (missing
    `## Hard blocks` or any hard block missing `File`, `Expected`, `Actual`, or
    `Evidence`, or missing or invalid `Kind`).
  - Zero actionable `R-NNN` requirements remain (for example, from a
    premise-void proposal or retiring every hard block).

## Verification

- Ensure `.spae/[workstream]/SPEC.md` matches `references/SPEC.md` structure
  exactly and complies with `references/prose-protocol.md` (zero copular verb
  forms, terse lists, idiomatic markdown).
- Confirm `SPEC.md` stays self-contained: non-standard terms carry definitions
  on first use, and zero references to conversation context, prior runs,
  ephemeral proposal paths, or `VERIFY.md` survive.
- Confirm `SPEC.md` holds at least one `R-NNN` requirement, with IDs running
  contiguously from `R-001` without duplicates or overlapping requirements.
- Confirm every binding section (`Goal`, `Requirements`, `Testing strategy`,
  `Out of scope`, `Assumptions`) passes the `references/outcome-guide.md`
  substitution, closure, observability, and premise tests, and every exception
  carved into another binding line names its exact fields, values, or slots.
- Confirm `## Guidance` follows `references/outcome-guide.md` `## Guidance` and
  its premise test, keys only defined `R-NNN` IDs, and holds no hint that
  proposes a symptom-site workaround or contradicts binding lines, exclusions,
  or repository facts, and replaces no confirmed proposal hint absent evidence
  it fails a binding line.
- Confirm no **Contradictions** finding survives in `SPEC.md`.
- Complete `SPEC.md` draft passes `references/artifact-audit-guide.md` with
  zero gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
- Confirm zero requirements mandate git operations, package publishing, or
  release deployments.
- Confirm no spec item, testing strategy, or assumption in `SPEC.md` presumes
  human execution, an attended or interactive terminal, or human presence.
- Confirm `Testing strategy`:
  - Uses `references/SPEC.md` `Approach` values and covers expected behavior.
  - Names failure modes and edge cases only where **Directives** admit them.
  - Allows single-target verification on single-behavior specs.
  - Pairs each `R-NNN` in `Mapping` with its cheapest proving rung, prose
    reading, or durable recording (plus runnable command when applicable) per
    `references/verification-guide.md`. No rig, recipe, coordinate, calibration
    step, inadmissible tooling, scripted assertion over prose wording, re-proof
    of logic cheaper evidence covers, measurement run as a verification step,
    human-handed step, or evidence producing what it judges or relying on
    another run's report or on state that run left outside the project survives.
- Confirm every `Out of scope` gain, cost, model behavior, or host behavior
  residual states its worst case, every measurement an explicit request
  demands maps to an `R-NNN` proven by reading its durable recording per
  **Recorded measurements**, no `R-NNN` exists solely to settle whether a part
  ships, and no kept requirement outside the proposal's settled items fails the
  guide's **Worst-case gate**.
- Confirm section depth matches task size, `Assumptions` writes `None` when
  absent, and no exclusion or assumption appears absent evidence.
- Confirm every `Draft` aspect-ledger entry resolves to an `R-NNN`,
  `Out of scope`, `Assumption`, `Testing strategy` element, `Guidance` entry, or
  `Goal` success criterion—no orphaned aspect.
- Confirm every proposal `section-ref` maps to a ledger signature or carries
  `no claim`, per `references/aspect-sweep.md`.
- Confirm every `Draft` ledger-audit defect resolves per
  `references/aspect-sweep.md` **Ledger audit** dispositions, citing evidence:
  - No settled item yields without the source, host API, or `AGENTS.md` evidence
    **Proposal fidelity** demands.
  - No requirement revives a rejected alternative, reopens a closed list,
    re-keys a source rule onto another key or scope, restates a closed source
    mechanism as an open property, demands an unobservable host distinction, or
    imposes disproportionate machinery on a rare or fallback-only path, and no
    gap or closure-test fix rests on unrealistic input.
- Confirm `Revision` runs no aspect sweep or ledger audit, preserves applicable
  `VERIFY.md` `## Context` boundaries, resolves every `VERIFY.md` hard block,
  soft finding, and converted observation—narrowing or retiring
  `Kind: spec defect` hard blocks instead of emitting infeasible `R-NNN`s, and
  upgrading an observation only when it cites an explicit requirement
  deviation—and maps each remaining converted item directly to a spec item.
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
- End every run—completion, short-circuit, early stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to exactly one template literal, verbatim. Report an early stop
  or halt lacking its own literal as `Failed`, with the reason under `Findings`.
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

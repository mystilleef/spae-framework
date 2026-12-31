---
name: spae-verify
description:
  Arbiter for the `SPAE` framework. Judges the implementation against `SPEC.md`
  and reviews `workstream` changes for harm and integrity violations, then
  completes the `workstream` or routes it to `/spec`.
user-invocable: true
argument-hint: ""
---

# Verify (`SPAE`)

## When to use

- `STATE.json` reads `phase: verify`: judge the implementation against
  `SPEC.md`.

## Goal

- Judge the implemented `workstream` on its **Verdict basis** as the final
  arbiter—every `R-NNN` as written, regressions from the baseline and admitted
  implementation defects across the **Review surface**, and integrity—and record
  every hard block in `VERIFY.md` grounded in its root cause.
- On `Pass`, complete the `workstream` (`phase: done`). On `Revision required`,
  route it to `phase: spec`.

## Input

Read solely what the verdict requires:

- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `.spae/current/SPEC.md`, with structure and section status in
  `references/SPEC.md`.
- `.spae/current/PLAN.md`: task IDs, plus task `Scope`s when `SPEC.md`
  `## Origin` `Baseline` reads `none`, with field meanings in
  `references/PLAN.md`.
- The **Review surface**, plus surrounding and baseline source, tests, docs,
  configuration, and logs, for analysis.
- Project-root testing guides (`TESTING*.md`) covering the files under test,
  when present, for test commands, prerequisites, and grounding `Guidance`:
  `TESTING.md` covers the main language, `TESTING-<LANG>.md` the named one
  (`TESTING-LUA.md` for `*.lua`).

Never read `.spae/current/VERIFY.md`, since `SPEC.md` holds all requirements.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     `PERSIST` writes the healed fields.
   - Check `SPEC.md`, `PLAN.md`, and `tasks` against **Halt conditions**,
     halting on any entry.
2. **ORIENT**—State goal in one sentence:
   - `SPEC.md` and `PLAN.md` stay unmodified, no direct edit reaches source or
     tests, and no write precedes `PERSIST`.
   - Read `SPEC.md` in full, capturing every `R-NNN` present into a coverage
     checklist: a retired ID leaves a gap.
   - Read `PLAN.md` per **Input**.
3. **PLAN**—Declare the evidence and review map:
   - Read `references/outcome-guide.md`, `references/defect-judgment-guide.md`,
     `references/defect-categories-guide.md`,
     `references/holistic-change-guide.md`, `references/verification-guide.md`,
     and `references/shell-command-guide.md`, plus each project-root
     `TESTING*.md` covering the files under test when present.
   - Ground the review `model` per `references/defect-judgment-guide.md` **Model
     grounding**.
   - Map each `R-NNN` to the evidence that proves it: a `Testing strategy`
     command, a project check, durable docs, or source.
   - Declare the **Review surface** and its review: the single-pass
     eight-category defect scan per `references/defect-categories-guide.md`,
     harm (baseline regressions and admitted implementation defects), integrity
     violations, and backward causal-chain tracing to the owning mechanism for
     any discovered failure.
   - Halt on any **Halt conditions** entry.
4. **ACT**—Gather evidence, trace root causes, and label findings:
   - Run the project checks and every `SPEC.md` `Testing strategy` command,
     honoring project-root `TESTING*.md` prerequisites when present.
   - Inspect the **Review surface** _read-only_, reading surrounding and
     baseline source for harm, integrity, and causal-chain review, and scan it
     in one structured pass across all eight
     `references/defect-categories-guide.md` categories (`Correctness`,
     `Null and type safety`, `Concurrency`, `Security`, `Resource management`,
     `Error handling`, `API misuse`, `Data integrity`), applying its **Category
     decision rules** and **Shared exclusions**.
   - Judge each `R-NNN` against command output, the **Review surface**, and
     source.
   - Trace each non-trivial failure (`requirement miss`, `harm`, `integrity`,
     `check failure`) _read-only_ per `references/defect-judgment-guide.md`
     **Causal tracing and sibling collapse** and
     `references/holistic-change-guide.md` **Cause over site** and **Owner over
     compensation** to the earliest causal defect and its **owning mechanism**
     (the single source of truth for the concern), collapsing sibling `harm` or
     `integrity` sites sharing one root cause into one `Hard block` at the
     earliest causal site, using `multiple:` when sibling sites, or a workaround
     site and its masked upstream defect, require edits.
   - Label each finding with a single tag:
     - **Hard block**—drives `Revision required`. Rest it on the **Verdict
       basis**, cite reproducible evidence on **Realistic input** passing
       `references/defect-judgment-guide.md` **Reachable, plausible trigger**
       within the `model` where behavior applies, excluding stylistic
       preferences, and assign the `Kind` its entry names:
       - `requirement miss`: an `R-NNN` evidence fails to show met:
         - Missing or incorrect required behavior on realistic input, failing
           every reading the `R-NNN` text admits within `Goal`, with effect
           outside the residual risks `SPEC.md` `Out of scope` names.
         - A behavioral `R-NNN` failing `references/verification-guide.md`
           **Proof required**: no test fails when it breaks, an **Apparatus**
           flaw masking the break included.
       - `harm`: **Reachable, material harm** the **Review surface**
         causes—either a regression from baseline behavior or an implementation
         defect surfaced across `references/defect-categories-guide.md`
         categories in newly added or modified `workstream` code (a broken
         invariant causing user-observable crash, wrong output, corrupted
         output, data loss, or security exposure within the grounded `model`)—
         admitted as blocking per `references/defect-judgment-guide.md` **Host
         verdict mapping**, with effect outside `SPEC.md` `Out of scope`
         residual risks.
       - `integrity`: a violation the **Review surface** introduces, even when
         checks pass:
         - Compiler or linter diagnostic suppressions (for example,
           `@ts-ignore`, `eslint-disable`, `@SuppressWarnings`,
           `# type: ignore`).
         - Type-contract weakening silencing errors (for example, `as any`, `!`
           non-null assertions, or unjustified broadened union types).
         - Build or tool configuration edits acting as workarounds absent an
           `R-NNN` requirement.
         - Weakened, skipped, deleted, or implementation-derived tests forcing a
           pass absent a legitimate contract change or a
           `references/verification-guide.md` **Realistic tests** replacement or
           removal.
         - Symptom-site masking: a guard, retry, timeout, catch-all, or special
           case keyed to a test or `Testing strategy` input hiding an upstream
           fault in the **Review surface**—never a **Default outcome** a binding
           line names.
       - `check failure`: a project-check failure the **Review surface** causes.
         A failing workstream-written test breaking
         `references/verification-guide.md` **Realistic tests** takes its
         **Remedy**, headed by the `R-NNN` it proves, rather than hardened
         production code or harnesses.
       - `measurement miss`: a measured `R-NNN` lacking a complete recording per
         `references/verification-guide.md` **Recorded measurements** when its
         worst case misses the requirement.
       - `spec defect`, citing source, `SPEC.md` `## Origin`, or the outputs
         **Realized residuals** names—plus, when its remedy narrows or retires a
         clause, each **Review surface** file whose code or tests serve solely
         that clause, as a sibling site:
         - An `R-NNN` failing the `references/outcome-guide.md` premise or
           observability test, failing its closure test—implicit host-state
           domains included—because unnamed members lacking a named **Default
           outcome** cause **Reachable, material harm**, or lacking available
           automated evidence, such as one needing a human step or tooling the
           repository never declares.
         - A binding line or settled `Out of scope` item **Review surface**
           outputs falsify per `references/verification-guide.md` **Realized
           residuals**: a contradicted stated or implied premise, a realized
           worst case failing the **Worst-case gate**, or an escape failing
           `references/outcome-guide.md` **Accountability**.
     - **Soft finding**—never a verdict input: speculative abstraction,
       defensive bloat, or complexity no `R-NNN` grounds, cited from the
       **Review surface**—never a theoretical risk or stylistic preference. Code
       preventing **Reachable, material harm** counts as grounded—solely when
       correcting its cause, never when masking an upstream fault at a symptom
       site.
     - **Observation**—never a verdict input, even when reproduced. Cite the
       exact failed gate or exclusion basis on every relegated `R-NNN` miss or
       harm candidate (in `REPORT` `Findings` and, on `Revision required`, in
       `VERIFY.md` `## Observations`):
       - _Unrequested_ edge-case coverage.
       - A coverage extension: missing handling for a member outside an
         `R-NNN`'s named members—open lines and implicit host-state domains
         included—while every named member works and the **Review surface**
         causes no **Reachable, material harm**.
       - An `R-NNN`-miss candidate, outside `spec defect` lines, failing
         **Realistic input** or **Reachable, plausible trigger**, or confined to
         `SPEC.md` `Out of scope` residual risks.
       - An `R-NNN` miss under one reading while another reading its text admits
         within `Goal` holds, naming both readings.
       - A harm candidate **Host verdict mapping** leaves non-blocking, or one
         confined to `SPEC.md` `Out of scope` residual risks.
       - A concern outside the **Verdict basis**, an _unrequested_ guardrail, or
         a theoretical risk.
       - A check failure the **Review surface** doesn't cause.
   - Head each `Hard block` and `Soft finding` with the `R-NNN` it concerns,
     else `none`, leaving `Observations` heading-free.
   - On any `Hard block`, draft `VERIFY.md` per `references/VERIFY.md`, omitting
     any absent optional section (`## Soft findings`, `## Observations`).
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for the verdict and the
   `VERIFY.md` draft:
   - On `Revision required`, audit the complete `VERIFY.md` draft per
     `references/artifact-audit-guide.md` for gaps, drifts, ambiguities,
     incoherency, duplications, inconsistencies, and contradictions—return to
     `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, complete the evaluation, then re-enter
     `VERIFY`.
   - Exit once every criterion passes.
   - Halt solely on a **Halt conditions** entry.
6. **PERSIST**—Write in order:
   - On a `Revision required` verdict, write `.spae/current/VERIFY.md`,
     replacing any prior copy.
   - Write `STATE.json` per the `references/STATE.md` exit snapshot matching the
     verdict.
   - Re-read `STATE.json`. On a mismatch against **Verification** state
     criteria, rewrite and re-read before proceeding.
   - On a `Pass` verdict, record the resolved `workstream` directory path,
     delete `.spae/current/VERIFY.md` when present, remove the `.spae/current`
     symlink, and confirm both `<workstream>/VERIFY.md` and `.spae/current` no
     longer exist before `REPORT` (retrying deletion once on mismatch, halting
     on failure).
7. **REPORT**—Emit result following result directives and using result template:
   - `Result` by re-read `phase`: `done`→`Pass`, `spec`→`Revision required`, a
     halt→`Failed`.
   - List each `Hard block`, then each `Soft finding`, then each `Observation`
     under `Findings`.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Apply `references/defect-judgment-guide.md`,
  `references/defect-categories-guide.md`,
  `references/holistic-change-guide.md`, `references/outcome-guide.md`, and
  `references/verification-guide.md` with these mappings:
  - **Verdict basis**: every `R-NNN` as written, regressions from the baseline
    and admitted implementation defects across the **Review surface**, and
    integrity—plus spec defects in the binding lines themselves. `SPEC.md`
    `## Revision focus` and `## Guidance` never feed it.
  - **Baseline behavior**: what the source at `SPEC.md` `## Origin` `Baseline`
    does outside the paths `Dirty at start` lists, read with _read-only_ git,
    serving as the **baseline**—none when `Baseline` reads `none`.
  - **Review surface**: every change from the `Baseline` commit to the worktree,
    serving as the reviewed work—tracked diffs
    (`git --no-pager diff --no-ext-diff <Baseline>`) plus _untracked_ files
    (`git --no-pager ls-files --others --exclude-standard`), minus `.spae/` and
    the paths `## Origin` `Dirty at start` lists. When `Baseline` reads `none`,
    the files `PLAN.md` task `Scope`s cover. Tests and helpers it adds or
    changes count as workstream-written.
  - **Requirements**: the `R-NNN`s, per **Stated contracts**.
  - **Realistic input**: per `references/outcome-guide.md` **Realistic input**,
    with `SPEC.md` `## Origin` as the originating request.
  - **Reachable, material harm**: harm passing **Reachable, plausible trigger**
    and **Material harm**, outside **Immaterial effects** and **Low-impact
    transient effects**.
  - **Apparatus**: per **Apparatus as evidence**, a test, harness, normalizer,
    or fixture flaw counts solely as evidence failing the `R-NNN` it serves—a
    `requirement miss` on that `R-NNN` under **Proof required**, or a
    `check failure` headed by it taking the **Remedy** when its test fails—never
    a `harm` or `requirement miss` targeting the apparatus itself, unless an
    `R-NNN` targets that apparatus.
  - **Verdicts**: per **Host verdict mapping**, an admitted blocking defect
    takes `Hard block`, and every other candidate takes `Observation` citing its
    exact failed gate or exclusion basis. Never extend this leniency to
    confirmed integrity violations or explicit `R-NNN` misses.
- Refine and optimize `VERIFY.md` for agent consumption: agents read it for
  varied purposes, with no memory of this run:
  - Keep it self-contained, explicit, and token-dense per
    `references/outcome-guide.md` **Self-contained units**.
  - Write each `Hard block` per `references/VERIFY.md`, its `Expected` stating
    what its **Verdict basis** demands—never widened, never prescribing a
    general remedy—and passing the closure, premise, and observability tests,
    except when flagging a spec defect for lacking one.
  - Place an advisory remedy hint under a hard block's `Guidance` solely when
    every condition below holds (never applying or running fixes):
    - The hint targets the traced root cause at its owning mechanism and passes
      all six `references/holistic-change-guide.md` `## Tests` (`Cause`,
      `Owner`, `Class`, `Amend`, `Coherence`, `Proportion`) with zero
      **Patchwork smells**—never a symptom-site or integrity workaround.
    - Hard-block `Evidence` and _read-only_ static premise and observability
      confirmation (confirmed symbols, APIs, flags, contracts, observable
      discriminators, and declared tooling) ground it.
    - It contradicts neither `Expected`, another hard block, exclusions,
      `TESTING*.md`, nor repository facts, per `references/outcome-guide.md`
      `## Guidance`, premise test, and observability test.
  - Omit a hard block's `Guidance` when _read-only_ analysis can't ground a
    holistic root-cause hint. Admit an `Avoid` hint naming a tempting
    symptom-site workaround when helpful.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`,
  `references/defect-judgment-guide.md`,
  `references/defect-categories-guide.md`,
  `references/holistic-change-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `VERIFY.md`.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **Write scope**: write `.spae/current/VERIFY.md` and
  `.spae/current/STATE.json` alone. On `Pass`, delete `VERIFY.md` and the
  `.spae/current` symlink. Forbid all other writes. Write incidental run outputs
  (logs, reports, experiment files) to scratch: a private temporary directory
  outside the project, removed when the run ends. Scratch writes and byproducts
  of a command run for evidence, such as formatter rewrites, never count as this
  phase's writes. Never run a command for its write effect outside this scope.
  Read source code for analysis alone.
- **Phase boundary**: judge the whole `workstream`, then complete it or hand off
  work to `/spec`.
- **Version control and release**: never execute git mutations (staging,
  commits, branches, tags, pushes) or release operations. Never stage or commit
  `.spae/`.
- **Autonomy**: never ask users for input or clarification mid-execution—halts
  and failures stop autonomously. Never perform or request human execution, an
  attended or interactive terminal, or human presence.
- **State schema**: never introduce `STATE.json` fields outside
  `references/STATE.md`.
- **Halt conditions**: halt without writing and report `Failed` with a
  diagnostic under `Findings`:
  - `.spae/current` missing or dangling.
  - `STATE.json` missing or holds unparseable JSON syntax.
  - `STATE.json` `phase` other than `verify`, or explicit `status` other than
    `"active"`.
  - `SPEC.md` or `PLAN.md` missing, empty, or malformed (missing required
    sections—`## Origin` included—zero `R-NNN` in `SPEC.md`, or zero `T-NNN` in
    `PLAN.md`).
  - A `PLAN.md` task absent from `tasks` or reading other than `"done"`, or any
    phantom key in `STATE.json` `tasks` (a task ID absent from `PLAN.md`).
  - Evidence can't run for a cause outside the repository: a broken external
    dependency or an environment failure.
- **Scope control**: judge the **Verdict basis** alone (`TESTING*.md` guides
  execution and `Guidance` alone), adding no requirement or verdict input and
  never widening a closed bound.

## Verification

- Review `model` grounded per `references/defect-judgment-guide.md` **Model
  grounding** before evaluation, every `R-NNN` present judged against cited
  automated evidence, and the whole **Review surface** scanned in one structured
  pass across all eight `references/defect-categories-guide.md` categories and
  reviewed for harm and integrity violations.
- Every non-trivial failure traced to its earliest causal defect and owning
  mechanism and its sibling sites collapsed per
  `references/defect-judgment-guide.md` **Causal tracing and sibling collapse**
  and `references/holistic-change-guide.md`.
- Every finding matching an `ACT` `Hard block` or `Soft finding` criterion
  carries that tag, every other finding carries `Observation`, and every
  relegated `Observation` cites its exact failed gate or exclusion basis:
  - Every `Hard block` rests on the **Verdict basis**—an `R-NNN`, a baseline
    behavior or admitted implementation defect in the **Review surface**, an
    integrity site, or a spec defect's binding line—never on input failing
    **Realistic input** (synthetic or edited copies included), a contract
    workstream-written tests or helpers alone state, an apparatus flaw apart
    from its `R-NNN`, `## Revision focus`, or `## Guidance`.
  - Every `requirement miss` fails every reading its `R-NNN` text admits within
    `Goal`, with effect outside `SPEC.md` `Out of scope` residual risks, or
    fails **Proof required**, and every behavioral `R-NNN` no test proves yields
    one.
  - Every `harm` names an admitted blocking defect per **Host verdict mapping**
    against a baseline behavior or in newly added or modified `workstream` code.
  - Every `spec defect` cites source, `## Origin`, or **Realized residuals**
    outputs, plus its sibling sites when its remedy narrows or retires a clause.
    Every closure-test failure among them rests on **Reachable, material harm**.
  - Every failing workstream-written test breaking **Realistic tests** takes its
    **Remedy** without flagging an `integrity` test-deletion violation.
- Verdict reads `Pass` solely with zero `Hard block` findings—any `Hard block`
  yields `Revision required`.
- On `Revision required`, the `VERIFY.md` draft matches `references/VERIFY.md`
  and complies with `references/prose-protocol.md` (zero copular verb forms,
  terse lists, idiomatic markdown):
  - Self-contained: non-standard terms carry definitions on first use, and zero
    references to conversation context, prior runs, ephemeral proposal paths, or
    a prior `VERIFY.md` survive.
  - Absent optional sections (`## Soft findings`, `## Observations`) stay
    omitted.
  - Every `Hard block` and `Soft finding` headed by its `R-NNN`, else `none`,
    while `## Observations` stays heading-free.
  - Every `Hard block` carries each required `references/VERIFY.md` field: a
    valid `Kind` and `File` pointer, an `Expected` per **Directives**, an
    `Actual`, and reproducible `Evidence` holding what its `Kind` demands.
  - No `Concern` prescribes a remedy.
- On `Revision required`, the `VERIFY.md` draft follows
  `references/outcome-guide.md` and stays contradiction-free:
  - **Self-contained units**: a fresh agent holding `VERIFY.md` and the
    repository alone can act on every hard block without repeating the
    investigation.
  - **Substitution**, **Closure**, **Premise**, and **Observability** tests:
    every binding line passes all four (spec-defect findings naming an
    ungrounded or unobservable `R-NNN` excepted for the cited defect), and no
    binding line carves an exception into another without naming the exact
    fields, values, or slots it covers.
  - **Non-contradiction**: no two `Hard blocks` demand incompatible outcomes. No
    `Hard block` contradicts `SPEC.md` `Out of scope` or `Assumptions`, save a
    `spec defect` naming that line. No `Soft finding` or `Observation`
    contradicts a `Hard block`.
  - **`Guidance`**: every hard-block `Guidance` line follows
    `references/outcome-guide.md` `## Guidance`, targets the traced root cause
    at its owning mechanism, passes all six
    `references/holistic-change-guide.md` `## Tests` with zero **Patchwork
    smells** (never a symptom-site or integrity workaround), rests on its hard
    block's `Evidence`, passes the premise and observability tests _read-only_
    (without applying or running fixes), and contradicts neither `Expected`,
    another hard block, exclusions, `TESTING*.md`, nor repository facts.
- On `Revision required`, complete `VERIFY.md` draft passes
  `references/artifact-audit-guide.md` with zero gaps, drifts, ambiguities,
  incoherency, duplications, inconsistencies, or contradictions.
- No `VERIFY.md` finding requests human execution, an attended or interactive
  terminal, or human presence.
- `STATE.json` matches the `references/STATE.md` exit snapshot for the verdict,
  confirmed by fresh read. On `Pass`, both `<workstream>/VERIFY.md` and
  `.spae/current` no longer exist, confirmed after deletion.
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
> **Result**: [Pass | Revision required | Failed]
> **Next Phase**: `/spec`  _(if revision required)_
```
<!-- prettier-ignore-end -->

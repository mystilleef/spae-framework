---
name: spae-check
description:
  Task Verification Gate for the `SPAE` framework. Judges the active `PLAN.md`
  task's `Intent`, `Acceptance`, and `Verification` against repository evidence
  and reviews its changed code for implementation defects and integrity
  violations, then routes gaps to `/fix` or advances the task.
user-invocable: true
argument-hint: ""
---

# Check (`SPAE`)

## When to use

- `STATE.json` reads `phase: check`: verify the active `PLAN.md` task against
  repository evidence and review its changed code.

## Goal

- Judge the active task's implementation against its `Intent`, `Acceptance`, and
  `Verification`, review its changed code for reachable, material defects and
  integrity violations, and record every gap in `FIX.md` grounded in its root
  cause.
- Advance the `workstream` to `phase: fix` on a gap. Otherwise, mark the task
  `done` and advance to `phase: build` or `phase: verify`.

## Input

Read only what the check requires:

- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `.spae/current/PLAN.md`: the active task in full, plus task titles and order.
- Repository source, tests, docs, configuration, and logs the active task
  touches, for analysis.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     Halt on explicit `status` outside `"active"`. `PERSIST` writes the healed
     fields.
   - Self-heal state drift: treat a `"todo"` or missing `tasks[active_task_id]`
     as `"in_progress"` until `PERSIST`.
   - Confirm `.spae/current/PLAN.md` exists, holds content, defines every
     `STATE.json` `tasks` key (zero phantom keys) plus `cursor.active_task_id`,
     and every non-active `PLAN.md` task appears in `tasks` reading `"todo"` or
     `"done"`.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - `PLAN.md` stays unmodified, no direct edit reaches source or tests, and no
     write precedes `PERSIST`.
   - Read the active task in full, plus `PLAN.md` task titles and order.
3. **PLAN**—Declare the evidence and review map:
   - Read `references/verification-guide.md`, `references/cleanup-guide.md`, and
     `references/shell-command-guide.md`.
   - Ground the review `model` from repository context:
     - Runtime execution model (for example, single-threaded CLI vs concurrent
       server).
     - Trust boundaries: sources the user, project, or plugin controls (source
       tree, install paths, local configs) carry realistic values, never
       adversarial or contrived ones.
   - Map each `Acceptance` outcome, each `Verification` step, and the `Intent`
     to the evidence that proves it.
   - Declare the diff review surface within task `Scope`: tracked diffs and
     scoped _untracked_ task files per `references/cleanup-guide.md`,
     implementation defects, integrity rules, cleanup checks, and backward
     causal-chain tracing for any discovered failure.
   - Halt on any **Halt conditions** entry.
4. **ACT**—Gather evidence, trace root causes, and label findings:
   - Run every task `Verification` step and the project checks per
     `references/verification-guide.md`.
   - Inspect tracked diffs and scoped _untracked_ task files per
     `references/cleanup-guide.md`, reading contextual diffs and surrounding
     source for defect, integrity, and causal-chain review.
   - Judge each `Acceptance` outcome and the `Intent` against step output, the
     diff, and source, and review changed code for defects and integrity
     violations.
   - Trace each non-trivial failure (`Acceptance`, `Verification`, `Intent`,
     `Check`, `Defect`, `Integrity`) backward, read-only, to the earliest defect
     in its causal chain—skipping tracing for pure cleanup or prose gaps—and
     scan the task diff for sibling sites repeating that defect:
     - Halt per **Halt conditions** when root-cause closure of an `Acceptance`,
       `Verification`, `Intent`, or `Check` gap requires edits outside task
       `Scope` or in an area `Context` excludes, or when a gap or defect on
       realistic input falls among an open line's unnamed members no named
       **Default outcome** covers.
     - Collapse sibling `Defect` or `Integrity` sites sharing one root cause
       into one `Gap` anchored at the earliest causal site (using `multiple:`
       when sibling sites or both a workaround site and its masked upstream
       defect require edits). Cross-reference shared root causes across distinct
       source gaps so `Guidance` stays coherent.
   - Label each finding with exactly one tag:
     - **Gap**—blocks a clear verdict. Cite reproducible evidence on realistic
       input—per `references/outcome-guide.md` **Realistic input**, with the
       task as its source, within the `model`—where behavior applies. Exclude
       crafted paths or layouts absent from the project, adversarial host
       bypasses (for example, forging internal state to spoof provenance or
       suppressing host events outside named cases), and stylistic preferences:
       - An unmet `Acceptance` outcome on realistic input, failing every reading
         its text admits within `Intent` and `Context`, with effect outside the
         task-bound exclusions `Context` names.
       - An implementation defect—harm the task diff (fix-round edits included)
         causes within the task `Scope`—passing every admission gate:
         - **Reachable trigger**: concrete realistic input or state traceable
           from a real caller or public entry point within the `model`, never a
           hypothetical caller on an internal helper or an unconfirmed premise.
         - **Material harm**: cite the broken contract, invariant, or regression
           with user-observable effect outside the task-bound exclusions
           `Context` names:
           - A crash, or wrong or corrupted output.
           - A regression of a preserved behavior.
           - A broken contract with material effect—one the code, tests, docs,
             or task already state, never one inferred anew.
           - An `Intent` violation: the change defeats the task's goal for named
             behavior. `Intent` never widens a closed bound.
         - **Practical, proportional root-cause closure**: confirm read-only
           from repository and manifest evidence (never applying or running
           fixes) that a minimal root-cause closure—never an `Integrity`
           workaround below—exists within task `Scope`, exclusions, declared
           tooling and dependencies, public contracts, and confirmed observable
           boundaries, without architectural redesign or disproportionate
           `KISS`/`YAGNI` machinery relative to likelihood and impact.
       - An **Integrity** violation the task diff introduces, even when checks
         pass:
         - Compiler or linter diagnostic suppressions (for example,
           `@ts-ignore`, `eslint-disable`, `@SuppressWarnings`,
           `# type: ignore`).
         - Type-contract weakening silencing errors (for example, `as any`, `!`
           non-null assertions, or unjustified broadened union types).
         - Build or tool configuration edits acting as workarounds absent an
           `Acceptance` criterion.
         - Weakened, skipped, deleted, or implementation-derived tests forcing a
           pass absent a legitimate contract change.
         - Symptom-site masking: a guard, retry, timeout, catch-all, or special
           case keyed to a test, `Verification`, or `Evidence` input hiding an
           upstream fault in the task diff—never a **Default outcome** a binding
           line names.
       - A `Verification` step that fails or can't run for a cause inside the
         task diff (such as missing isolation). A failing task-written test
         driving input `references/verification-guide.md` **Realistic tests**
         rules out counts instead as the guide breach below, closed by replacing
         that test, never by hardening its harness.
       - A project-check failure the task diff causes.
       - Speculative abstraction, _unrequested_ complexity, or defensive bloat
         the diff adds beyond what the task `Intent` and `Acceptance` require,
         or edits outside its `Scope` surface. Code preventing a reachable,
         material defect on realistic input within the `model` counts as
         required, never bloat—only when correcting its cause, never when
         masking an upstream fault at a symptom site.
       - A task-written test breaking `references/verification-guide.md`.
       - A measured `Acceptance` outcome lacking a complete recording per
         `references/verification-guide.md` **Recorded measurements** when its
         worst case misses the outcome, or a measurement harness the task diff
         leaves in the project outside the project's own checks.
       - **Gap** covers only task-introduced violations within the active task's
         declared scope: debug output, dead code, an orphan file, a
         commented-out block, a superseded duplicate, an unused dependency, or
         stray build/cache output this task's own diff introduces and leaves
         behind. Never flag pre-existing uncommitted files outside task scope as
         gaps.
     - **Observation**—never a verdict input, even when reproduced:
       - A concern outside task scope.
       - _Unrequested_ edge-case coverage.
       - A coverage extension: handling missing for a member outside a line's
         named members—whether the line closes its class or leaves it open, host
         states an implicit domain leaves unnamed included—while every named
         member works and the change causes no harm.
       - Harm or an `Acceptance` miss confined to contrived input, crafted paths
         or layouts absent from the project, hypothetical callers on internal
         helpers, threats outside the `model`, adversarial host bypasses, or
         effects inside the task-bound exclusions `Context` names.
       - An `Acceptance` miss under one reading while another reading its text
         admits within `Intent` and `Context` holds, naming both readings.
       - A defensive-code suggestion, theoretical risk, unconfirmed hypothesis,
         or ambiguous intent lacking a confirmed defect or integrity violation.
       - A non-`Acceptance` defect whose root-cause closure requires:
         - Out-of-scope or excluded edits, an architectural redesign, or
           breaking a public contract.
         - An unobservable host discriminator, private internals, or unavailable
           tooling or dependencies.
         - Disproportionate `KISS`/`YAGNI` machinery (state, timers, protocols,
           infrastructure, defensive complexity) relative to likelihood and
           impact—including rare, fallback-only, or low-impact paths—or an
           `Integrity` workaround as its only in-scope closure.
       - An approach diverging from the task `Guidance`, or from one `Context`
         or `Scope` suggests, yet breaking no outcome, boundary, or decision.
   - On any `Gap`, draft `FIX.md` per `references/FIX.md`, heading each gap with
     its closed `[source]` tag (`Acceptance`, `Verification`, `Intent`, `Scope`,
     `Defect`, `Integrity`, `Check`, `Verification guide`, or `Cleanup`).
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for the verdict and the
   `FIX.md` draft:
   - On a `Gap` verdict, audit the complete `FIX.md` draft per
     `references/artifact-audit-guide.md` for gaps, drifts, ambiguities,
     incoherency, duplications, inconsistencies, and contradictions; return to
     `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, complete the evaluation, then re-enter
     `VERIFY`.
   - Exit only when every criterion passes.
   - Halt only on a **Halt conditions** entry.
6. **PERSIST**—Write in order:
   - On a `Gap` verdict, write `.spae/current/FIX.md`, replacing any prior copy.
   - Write `STATE.json` per the `references/STATE.md` exit snapshot matching the
     verdict (confirming full `PLAN.md`-to-`tasks` parity, zero phantom keys,
     and every other `PLAN.md` task reading `"done"` before routing to
     `verify`).
   - Re-read `STATE.json`. On a mismatch against **Verification** state
     criteria, rewrite and re-read before proceeding.
   - On a `Clear` verdict, delete any stale `.spae/current/FIX.md` when present
     and confirm its absence before `REPORT` (retrying deletion once on
     mismatch, halting on failure).
7. **REPORT**—Emit result following result directives and using result template:
   - Status block by re-read `phase`: `fix`→`Gap found`,
     `build`→`Clear, tasks remain`, `verify`→`Clear, final task`, a
     halt→`Failed`.
   - List each `Gap`, then each `Observation`, under `Findings`.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Favor precision over recall during defect review: when evidence leaves intent
  or defect status ambiguous, route the item to `Observation` rather than
  assuming a defect. Never apply this leniency to confirmed `Integrity`
  violations.
- Refine and optimize `FIX.md` for agent consumption: agents read it for varied
  purposes, with no memory of this run. Keep it self-contained, explicit, and
  token-dense, and make each gap closable without `PLAN.md`: what its source
  demands, with evidence—never widened, never the edit closing it.
- Write `FIX.md` `Guidance` per `references/outcome-guide.md` `## Guidance` and
  premise test:
  - Copy task `PLAN.md` `Guidance` bearing on the gaps into `## Guidance`
    verbatim, dropping any hint that gap `Evidence`, current source, binding
    lines, exclusions, the premise test, or a traced root cause
    contradicts—including a hint whose adoption caused a gap or invites a
    symptom-site workaround.
  - Add a closure hint to a gap's `Guidance` only when every condition below
    holds (never applying or running fixes):
    - The hint targets the traced root cause—never an `Integrity` workaround.
    - Gap `Evidence` and read-only static premise confirmation (confirmed
      symbols, APIs, flags, contracts, and declared tooling) ground it.
    - It contradicts neither `## Guidance`, any `Expected`, binding lines,
      exclusions, nor repository facts.
  - Omit a gap's `Guidance` when read-only analysis can't ground a root-cause
    hint. Admit an `Avoid` hint naming a tempting workaround or a failed
    `PLAN.md` approach when helpful.
- Keep `FIX.md` self-contained and isolated per `references/outcome-guide.md`
  **Self-contained units**: a fresh, isolated agent holding only its text and
  the repository can close and prove every gap. Write `## Context` to supply
  every task constraint, exclusion the task `Context` names, decision, and fact
  the agent needs and can't derive, including facts surfaced only while
  checking.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `FIX.md`.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **Write scope**: write only `.spae/current/FIX.md` and
  `.spae/current/STATE.json`. On `Clear`, delete any stale
  `.spae/current/FIX.md` when present. Forbid all other writes. Write incidental
  run outputs (logs, reports, experiment files) to scratch: a private temporary
  directory outside the project, removed when the run ends. Scratch writes and
  byproducts of a command run for evidence, such as formatter rewrites, never
  count as this phase's writes. Never run a command for its write effect outside
  this scope. Read source code only for analysis.
- **Phase boundary**: judge exactly one task, then hand off work to `/fix`,
  `/build`, or `/verify`.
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
  - `STATE.json` `phase` other than `check`, or explicit `status` other than
    `"active"`.
  - `PLAN.md` missing, empty, or malformed, `cursor.active_task_id` missing, or
    the active task absent from `PLAN.md`.
  - Any phantom key in `STATE.json` `tasks` (a task ID absent from `PLAN.md`),
    or a non-active `PLAN.md` task absent from `tasks` or reading other than
    `"todo"`/`"done"`.
  - `tasks[active_task_id]` reads `"done"`.
  - An internally contradictory `PLAN.md` task: two `Acceptance` lines demanding
    incompatible outcomes, or an `Acceptance` line contradicting `Intent`,
    `Scope`, `Context` exclusions, or `Verification`.
  - A planned `Verification` step can't run for a cause outside the task
    diff—such as missing tooling, a broken external dependency, a step producing
    what it judges, or a need for human presence.
  - An infeasible `Acceptance` line—failing the `references/outcome-guide.md`
    premise or observability test, or requiring unavailable tooling or
    dependencies, ungrounded host assumptions, or private-API access.
  - An open `Acceptance` line—failing the closure test, implicit domains
    included—whose unnamed members show a gap or defect on realistic input no
    named **Default outcome** covers: settling its domain takes a plan decision.
    Name the line, its open dimension, and the reached member under `Findings`.
  - An `Acceptance`, `Verification`, `Intent`, or `Check` gap whose root-cause
    closure requires edits outside task `Scope` or in an area `Context`
    excludes.
- **Scope control**: judge only against the gap sources—the active task's
  `Intent`, `Acceptance`, `Verification`, and `Scope`, implementation defects
  and `Integrity` violations in the task diff, project checks,
  `references/verification-guide.md`, and the `references/cleanup-guide.md`
  checklist. Derive no new required outcome, and never widen a closed bound,
  even from the `Intent`. Task `Guidance` never acts as a gap source. Ignore
  pre-existing uncommitted files and modifications outside the active task's
  declared scope—they yield no finding.

## Verification

- Review `model` grounded before evaluation, every `Acceptance` outcome,
  `Verification` step, and the `Intent` judged against cited evidence, and both
  tracked diffs and scoped _untracked_ task files reviewed for implementation
  defects, `Integrity` violations, and cleanup issues.
- Every non-trivial failure traced read-only to its earliest causal defect,
  sibling diff sites checked, out-of-scope or excluded root causes and uncovered
  open-line failures halted per **Halt conditions**, and sibling `Defect` or
  `Integrity` instances sharing one root cause collapsed into one `Gap`.
- Every finding matching an `ACT` `Gap` criterion carries `Gap`, every other
  finding carries `Observation`, every implementation-defect `Gap` passes all
  three admission gates (**Reachable trigger**, **Material harm**, and read-only
  **Practical, proportional root-cause closure**), and every `Acceptance` `Gap`
  fails every reading its text admits within `Intent` and `Context`, with effect
  outside the task-bound exclusions `Context` names.
- Verdict reads clear only with zero `Gap` findings.
- On a `Gap` verdict, the `FIX.md` draft matches `references/FIX.md` and
  complies with `references/prose-protocol.md` (zero copular verb forms, terse
  lists, idiomatic markdown):
  - Self-contained: non-standard terms carry definitions on first use, and zero
    references to conversation context, prior runs, ephemeral proposal paths, or
    `VERIFY.md` survive.
  - `## Intent` and `## Scope` verbatim from `PLAN.md`.
  - Every `Gap` headed by one of the nine `references/FIX.md` `[source]` tags
    (`Acceptance`, `Verification`, `Intent`, `Scope`, `Defect`, `Integrity`,
    `Check`, `Verification guide`, `Cleanup`), with valid `File` pointer
    (`path:line`, `path`, `multiple: path1, path2`, or `none (missing: path)`),
    `Expected`, `Actual`, and reproducible `Evidence` (for non-trivial
    gaps—behavior, check, defect, or integrity—including concrete realistic
    trigger where behavior applies, reachable path, causal chain to the earliest
    defect, and sibling diff sites).
  - Every `Expected` restates what its source demands (on realistic input where
    behavior applies, or integrity compliance without a workaround)—never
    widened, never an edit.
  - `## Context` preserves every task constraint, task-bound exclusion,
    decision, and non-derivable fact the gap closures depend on (omitting
    `## Context` only when none apply).
  - No `Observation`.
- On a `Gap` verdict, the `FIX.md` draft follows `references/outcome-guide.md`
  and stays contradiction-free:
  - **Self-contained units**: a fresh agent holding only its text and the
    repository can close and prove every gap.
  - **Substitution**, **Closure**, **Premise**, and **Observability** tests:
    every binding line passes all four, and no binding line carves an exception
    into another without naming the exact fields, values, or slots it covers.
  - **Non-contradiction**: no two gaps demand incompatible outcomes, and no gap
    contradicts `## Intent`, `## Scope`, or `## Context` (including task-bound
    exclusions).
  - **`## Guidance`**: copies only task `PLAN.md` `Guidance` bearing on the gaps
    (minus contradicted or workaround-inviting hints). Every gap `Guidance`
    targets the traced root cause (never an `Integrity` workaround), rests on
    that gap's `Evidence`, passes the premise test read-only, and contradicts no
    binding line, exclusion, `## Guidance`, or repository fact.
  - **Derivation test**: `## Context` holds no derivable fact beyond entry-point
    paths and task-bound exclusions.
- On a `Gap` verdict, complete `FIX.md` draft passes
  `references/artifact-audit-guide.md` with zero gaps, drifts, ambiguities,
  incoherency, duplications, inconsistencies, or contradictions.
- No `FIX.md` gap, `Expected`, `Evidence`, or `Guidance` presumes human
  execution, an attended or interactive terminal, or human presence.
- `STATE.json` matches the `references/STATE.md` exit snapshot for the verdict
  (with full `PLAN.md`-to-`tasks` parity, zero phantom keys, and—before routing
  to `verify`—every other `PLAN.md` task reading `"done"`), confirmed by fresh
  read. On `Clear`, no stale `.spae/current/FIX.md` remains.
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
  - [Terse list of checks and verdict work]
- **Files**:
  - [Terse list of affected SPAE artifacts]
- **Findings**:
  - [Gaps or observations]
- **Summary**:
  - [Terse task outcome]
```
<!-- prettier-ignore-end -->

Emit exactly one status block below, matching the outcome.

### Gap found

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Gaps found, `FIX.md` written
> **Active Task**: `T-XXX` - [Task title]
>
> _Run `/fix` to close the gaps._
```
<!-- prettier-ignore-end -->

### Clear, tasks remain

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Clear, tasks remain
> **Progress**: Task [X] of [Y] ([Z] remaining)
> **Completed**: `T-XXX` - [Task title]
> **Next Task**: `T-YYY` - [Next task title]
>
> _Run `/build` to execute the next task._
```
<!-- prettier-ignore-end -->

### Clear, final task

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Clear, final task
> **Progress**: All [X] tasks completed
> **Completed**: `T-001` through `T-XXX`
> **Next Phase**: `/verify`
>
> _Run `/verify` to validate the implementation against the specification._
```
<!-- prettier-ignore-end -->

### Failed

<!-- prettier-ignore-start -->
```md
> **`SPAE` Status** • `[workstream-name]`
> **Result**: Failed
> **Active Task**: `T-XXX` - [Task title]
```
<!-- prettier-ignore-end -->

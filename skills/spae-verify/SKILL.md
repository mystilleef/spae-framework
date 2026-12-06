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

- Judge the implemented `workstream` against every `SPEC.md` `R-NNN` as the
  final arbiter, review `workstream` changes for reachable, material harm and
  integrity violations, and record every hard block in `VERIFY.md` grounded in
  its root cause.
- On `Pass`, complete the `workstream` (`phase: done`). On `Revision required`,
  route it to `phase: spec`.

## Input

Read only what the verdict requires:

- `.spae/current/STATE.json`, with field reference, directives, and snapshots in
  `references/STATE.md`.
- `.spae/current/SPEC.md`.
- `.spae/current/PLAN.md`: task IDs and `Scope` fields.
- Repository source, tests, docs, configuration, and logs the `workstream`
  changed, for analysis.

Never read `.spae/current/VERIFY.md`, since `SPEC.md` holds all requirements.

## Workflow

1. **GATE**—Make no writes:
   - Parse `.spae/current/STATE.json` and self-heal omitted metadata: `version`
     (`"1.0"`), `workstream` (target directory name), `status` (`"active"`).
     Halt on explicit `status` outside `"active"`. `PERSIST` writes the healed
     fields.
   - Confirm `.spae/current/SPEC.md` and `.spae/current/PLAN.md` exist, hold
     content, parse cleanly (at least one `R-NNN` and one `T-NNN`), and every
     `PLAN.md` task reads `"done"` in `tasks` with zero phantom keys.
   - Halt on any **Halt conditions** entry.
2. **ORIENT**—State goal in one sentence:
   - `SPEC.md` and `PLAN.md` stay unmodified, no direct edit reaches source or
     tests, and no write precedes `PERSIST`.
   - Read `SPEC.md` in full, capturing every `R-NNN` into a coverage checklist.
   - Read `PLAN.md` task `Scope` fields to bound `workstream` changes.
3. **PLAN**—Declare the evidence and review map:
   - Read `references/verification-guide.md` and
     `references/shell-command-guide.md`.
   - Ground the review `model` from repository context:
     - Runtime execution model (for example, single-threaded CLI vs concurrent
       server).
     - Trust boundaries: sources the user, project, or plugin controls (source
       tree, install paths, local configs) carry realistic values, never
       adversarial or contrived ones.
   - Map each `R-NNN` to the evidence that proves it: a `Testing strategy`
     command, a project check, durable docs, or source.
   - Declare the `workstream` change review surface across `PLAN.md` task
     `Scope`s: tracked diffs and scoped _untracked_ files (read-only),
     `workstream`-caused harm, integrity violations, and backward causal-chain
     tracing for any discovered failure.
   - Halt on any **Halt conditions** entry.
4. **ACT**—Gather evidence, trace root causes, and label findings:
   - Run the project checks and every `SPEC.md` `Testing strategy` command.
   - Inspect `workstream` changes across `PLAN.md` task `Scope`s using scoped,
     read-only tracked diffs (`git --no-pager diff --no-ext-diff -- <paths>`)
     and _untracked_-file discovery
     (`git --no-pager ls-files --others --exclude-standard -- <paths>`), reading
     surrounding source for harm, integrity, and causal-chain review while
     ignoring pre-existing uncommitted files outside `workstream` scope.
   - Judge each `R-NNN` against command output, `workstream` changes, and
     source, and review changed code for harm and integrity violations.
   - Trace each non-trivial failure (`requirement miss`, `harm`, `integrity`,
     `check failure`) backward, read-only, to the earliest defect in its causal
     chain—skipping tracing for pure prose or recording gaps—and scan
     `workstream` changes for sibling sites repeating that defect:
     - Collapse sibling `harm` or `integrity` sites sharing one root cause into
       one `Hard block` anchored at the earliest causal site (using `multiple:`
       when sibling sites or both a workaround site and its masked upstream
       defect require edits). Cross-reference shared root causes across distinct
       hard blocks so `Guidance` stays coherent.
   - Label each finding with exactly one tag:
     - **Hard block**—drives `Revision required`. Cite reproducible evidence on
       realistic input—per `references/outcome-guide.md` **Realistic input**,
       with `SPEC.md` as its source, within the `model`—where behavior applies.
       Exclude crafted paths or layouts absent from the project, adversarial
       host bypasses (for example, forging internal state to spoof provenance or
       suppressing host events outside named cases), and stylistic preferences:
       - Missing or incorrect required behavior on realistic input, failing
         every reading the `R-NNN` text admits within `Goal`, with effect
         outside the residual risks `SPEC.md` `Out of scope` names.
       - Harm the `workstream` changes cause, passing every admission gate:
         - **Reachable trigger**: concrete realistic input or state traceable
           from a real caller or public entry point within the `model`, never a
           hypothetical caller on an internal helper or an unconfirmed premise.
         - **Material harm**: cite the broken contract, invariant, or regression
           with user-observable effect outside the residual risks `SPEC.md`
           `Out of scope` names:
           - A crash, or wrong or corrupted output.
           - A regression.
           - A broken contract with material effect—one the code, tests, docs,
             or `SPEC.md` already state, never one inferred anew.
         - **Practical, proportional root-cause closure**: confirm read-only
           from repository and manifest evidence (never applying or running
           fixes) that a minimal root-cause closure—never an integrity
           workaround below—exists within stated scope, declared tooling and
           dependencies, public contracts, and confirmed observable boundaries,
           without architectural redesign or disproportionate `KISS`/`YAGNI`
           machinery relative to likelihood and impact.
       - An **Integrity violation** the `workstream` changes introduce, even
         when checks pass:
         - Compiler or linter diagnostic suppressions (for example,
           `@ts-ignore`, `eslint-disable`, `@SuppressWarnings`,
           `# type: ignore`).
         - Type-contract weakening silencing errors (for example, `as any`, `!`
           non-null assertions, or unjustified broadened union types).
         - Build or tool configuration edits acting as workarounds absent an
           `R-NNN` requirement.
         - Weakened, skipped, deleted, or implementation-derived tests forcing a
           pass absent a legitimate contract change.
         - Symptom-site masking: a guard, retry, timeout, catch-all, or special
           case keyed to a test or `Testing strategy` input hiding an upstream
           fault in `workstream` changes—never a **Default outcome** a binding
           line names.
       - A project-check failure the `workstream` causes.
       - A measured `R-NNN` lacking a complete recording per
         `references/verification-guide.md` **Recorded measurements** when its
         worst case misses the requirement.
       - A spec defect: an `R-NNN` failing the `references/outcome-guide.md`
         premise or observability test, failing its closure test with harm or a
         miss on realistic input among unnamed members no named **Default
         outcome** covers, or lacking available automated evidence—such as one
         needing a human step or tooling the repository never declares.
     - **Soft finding**—never a verdict input:
       - Absent test coverage of explicit required behavior.
       - Speculative abstraction, defensive bloat, or complexity no `R-NNN`
         grounds, cited from `workstream` changes—never a theoretical risk or
         stylistic preference. Code preventing a reachable, material defect on
         realistic input within the `model` counts as grounded—only when
         correcting its cause, never when masking an upstream fault at a symptom
         site.
     - **Observation**—never a verdict input, even when reproduced:
       - Thin edge-case coverage.
       - A coverage extension: handling missing for a member outside an
         `R-NNN`'s named members—host states an implicit domain leaves unnamed
         included—while every named member works and the changes cause no harm.
       - Harm or an `R-NNN` miss surfacing only under contrived input, crafted
         paths or layouts absent from the project, hypothetical callers on
         internal helpers, threats outside the `model`, or adversarial host
         bypasses.
       - An ambiguous `R-NNN`, or a minor deviation outside `SPEC.md` scope.
       - An _unrequested_ guardrail, theoretical risk, unconfirmed hypothesis,
         ambiguous intent lacking a confirmed defect or integrity violation, or
         `Out of scope` residual risk.
       - Non-`R-NNN` harm whose root-cause closure requires:
         - Out-of-scope edits, an architectural redesign, or breaking a public
           contract.
         - An unobservable host discriminator, private internals, or unavailable
           tooling or dependencies.
         - Disproportionate `KISS`/`YAGNI` machinery (state, timers, protocols,
           infrastructure, defensive complexity) relative to likelihood and
           impact—including rare, fallback-only, or low-impact paths—or an
           integrity workaround as its only in-scope closure.
       - A check failure the `workstream` doesn't cause.
   - Head each `Hard block` and `Soft finding` with the `R-NNN` it concerns,
     else `none` (leaving `Observations` heading-free), and assign each
     `Hard block` one `Kind`: `requirement miss`, `harm`, `integrity`,
     `check failure`, `measurement miss`, or `spec defect`.
   - On any `Hard block`, draft `VERIFY.md` per `references/VERIFY.md`,
     populating `## Context` whenever bounding `SPEC.md` settled exclusions or
     assumptions exist and omitting any absent optional section (`## Context`,
     `## Soft findings`, `## Observations`).
   - Apply **Directives** and **Constraints**.
5. **VERIFY**—Loop over **Verification** criteria for the verdict and the
   `VERIFY.md` draft:
   - On `Revision required`, audit the complete `VERIFY.md` draft per
     `references/artifact-audit-guide.md` for gaps, drifts, ambiguities,
     incoherency, duplications, inconsistencies, and contradictions; return to
     `ACT` to fix every finding before proceeding.
   - For each failure: return to `ACT`, complete the evaluation, then re-enter
     `VERIFY`.
   - Exit only when every criterion passes.
   - Halt only on a **Halt conditions** entry.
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
- Favor precision over recall when judging harm: when evidence leaves intent or
  defect status ambiguous, route the item to `Observation` rather than assuming
  a defect. Never apply this leniency to confirmed integrity violations.
- Refine and optimize `VERIFY.md` for agent consumption: agents read it for
  varied purposes, with no memory of this run:
  - Keep it self-contained, explicit, and token-dense per
    `references/outcome-guide.md` **Self-contained units**, populating
    `## Context` whenever bounding `SPEC.md` settled exclusions or assumptions
    exist.
  - State each `Hard block` with mandatory `Kind` (`requirement miss`, `harm`,
    `integrity`, `check failure`, `measurement miss`, or `spec defect`) and
    write `Expected` as the unmet `R-NNN` outcome or broken contract (on
    realistic input where behavior applies), or integrity compliance without a
    workaround—never widened, never prescribing a remedy—passing the closure,
    premise, and observability tests (except when flagging a spec defect for
    lacking one).
  - Place an advisory remedy hint under a hard block's `Guidance` only when
    every condition below holds (never applying or running fixes):
    - The hint targets the traced root cause—never an integrity workaround.
    - Hard-block `Evidence` and read-only static premise confirmation (confirmed
      symbols, APIs, flags, contracts, and declared tooling) ground it.
    - It contradicts neither `Expected`, another hard block, exclusions, nor
      repository facts, per `references/outcome-guide.md` `## Guidance` and
      premise test.
  - Omit a hard block's `Guidance` when read-only analysis can't ground a
    root-cause hint. Admit an `Avoid` hint naming a tempting workaround when
    helpful.
- Consult `references/prose-protocol.md`, `references/outcome-guide.md`, and
  `references/artifact-audit-guide.md` before drafting and auditing `VERIFY.md`.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- **Write scope**: write only `.spae/current/VERIFY.md` and
  `.spae/current/STATE.json`. On `Pass`, delete `VERIFY.md` and the
  `.spae/current` symlink. Forbid all other writes. Write incidental run outputs
  (logs, reports, experiment files) to scratch: a private temporary directory
  outside the project, removed when the run ends. Scratch writes and byproducts
  of a command run for evidence, such as formatter rewrites, never count as this
  phase's writes. Never run a command for its write effect outside this scope.
  Read source code only for analysis.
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
    sections, zero `R-NNN` in `SPEC.md`, or zero `T-NNN` in `PLAN.md`).
  - A `PLAN.md` task absent from `tasks` or reading other than `"done"`, or any
    phantom key in `STATE.json` `tasks` (a task ID absent from `PLAN.md`).
  - Evidence can't run for a cause outside the repository: a broken external
    dependency or an environment failure.
- **Scope control**: judge only `SPEC.md` requirements and `workstream`-caused
  regressions, harm, and integrity violations, adding no requirements or verdict
  inputs beyond them, and never widening a closed bound. `SPEC.md` `## Guidance`
  never acts as a verdict input.

## Verification

- Review `model` grounded before evaluation, every `R-NNN` judged against cited
  automated evidence, and both tracked diffs and scoped _untracked_ files across
  `PLAN.md` task `Scope`s reviewed for `workstream`-caused harm and integrity
  violations.
- Every non-trivial failure traced read-only to its earliest causal defect,
  sibling `workstream` sites checked, and sibling `harm` or `integrity`
  instances sharing one root cause collapsed into one `Hard block`.
- Every finding matching an `ACT` `Hard block` or `Soft finding` criterion
  carries that tag, every other finding carries `Observation`, every `harm`
  `Hard block` passes all three admission gates (**Reachable trigger**,
  **Material harm**, and read-only **Practical, proportional root-cause
  closure**), and every requirement-miss `Hard block` fails every reading its
  `R-NNN` text admits within `Goal`, with effect outside the residual risks
  `SPEC.md` `Out of scope` names.
- Verdict reads `Pass` only with zero `Hard block` findings—any `Hard block`
  yields `Revision required`.
- On `Revision required`, the `VERIFY.md` draft matches `references/VERIFY.md`
  and complies with `references/prose-protocol.md` (zero copular verb forms,
  terse lists, idiomatic markdown):
  - Self-contained: non-standard terms carry definitions on first use, and zero
    references to conversation context, prior runs, ephemeral proposal paths, or
    a prior `VERIFY.md` survive.
  - `## Context` carries bounding `SPEC.md` settled exclusions and assumptions
    whenever present, and absent optional sections (`## Context`,
    `## Soft findings`, `## Observations`) stay omitted.
  - Every `Hard block` and `Soft finding` headed by its `R-NNN`, else `none`,
    while `## Observations` stays heading-free.
  - Every `Hard block` carries mandatory `Kind` (`requirement miss`, `harm`,
    `integrity`, `check failure`, `measurement miss`, or `spec defect`), valid
    `File` pointer (`path:line`, `path`, `multiple: path1, path2`,
    `SPEC.md#R-NNN`, or `none (missing: path)`), `Expected`, `Actual`, and
    reproducible `Evidence` (for `requirement miss`, `harm`, `integrity`, and
    `check failure` blocks, including concrete realistic trigger where behavior
    applies, reachable path, causal chain to the earliest defect, and sibling
    `workstream` sites).
  - Every `Expected` restates the unmet `R-NNN` outcome or broken contract (on
    realistic input where behavior applies), or integrity compliance without a
    workaround—never widened, never a remedy—and no `Concern` prescribes a
    remedy.
- On `Revision required`, the `VERIFY.md` draft follows
  `references/outcome-guide.md` and stays contradiction-free:
  - **Self-contained units**: a fresh agent holding only `VERIFY.md` and the
    repository can act on every hard block without repeating the investigation.
  - **Substitution**, **Closure**, **Premise**, and **Observability** tests:
    every binding line passes all four (spec-defect findings naming an
    ungrounded or unobservable `R-NNN` excepted for the cited defect), and no
    binding line carves an exception into another without naming the exact
    fields, values, or slots it covers.
  - **Non-contradiction**: no two `Hard blocks` demand incompatible outcomes. No
    `Hard block` contradicts `SPEC.md` settled exclusions, `Assumptions`, or
    `## Context`. No `Soft finding` or `Observation` contradicts a `Hard block`.
  - **`Guidance`**: every hard-block `Guidance` line targets the traced root
    cause (never an integrity workaround), follows its rules, rests on its hard
    block's `Evidence`, passes the premise test read-only (without applying or
    running fixes), and contradicts neither `Expected`, another hard block,
    exclusions, nor repository facts.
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
> **Result**: [Pass | Revision required | Failed]
> **Next Phase**: `/spec`  _(if revision required)_
```
<!-- prettier-ignore-end -->

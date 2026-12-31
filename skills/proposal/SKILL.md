---
name: proposal
description:
  Investigates a task and writes a decision-complete, minimally scoped proposal
  to `<slug>-proposal.md` in the current folder, or refines an existing proposal
  in place, for review. Use before planning or implementation when a task needs
  its design, decisions, rejected alternatives, accepted limits, and
  proportional verification settled first.
user-invocable: true
argument-hint: "<task statement | path/to/proposal.md>"
---

# Proposal

Settle design, decisions, and limits from confirmed findings with zero open
questions, then write the target proposal (`Draft`: new `./<slug>-proposal.md`,
`Refine`: supplied proposal in place) for review and change nothing else.

## Input

- `Draft`: task statement from the argument, conversation, or a file holding the
  task statement alone.
- `Refine`: path to an existing proposal file.
- Project instruction and architecture docs when present (for example,
  `AGENTS.md`, `CONTRIBUTING.md`, `README.md`) and codebase sections touched.
- Primary sources for consequential decisions, per step 2.

## Steps

1. **Check preconditions** (zero writes):
   - Resolve mode and target per `## Input`, reading any existing file argument
     in full to distinguish a proposal (`Refine`) from a task statement
     (`Draft`). On `Draft`, confirm a task exists, derive a kebab-case `<slug>`
     from it, target `./<slug>-proposal.md`, and confirm it doesn't exist. On
     `Refine`, target the supplied file and derive `<slug>` from its filename.
   - Halt (`Failed`) on any **Halt conditions** entry.
   - Inside a git repository, record `git --no-pager status --porcelain` as
     baseline (per **Command safety**).
   - Read project instruction and architecture docs in full when present.
2. **Plan and investigate**:
   - `Refine`: build a claim ledger listing every claim in the target with its
     rationale and section.
   - List investigation questions: unknowns (`Draft`), open questions and claims
     needing source confirmation (`Refine`), and for both, the violated need,
     confirmed cause and owning mechanism, sibling sites, and established rules
     and decisions touched.
   - Flag each consequential decision the questions raise—one fixing a public
     contract, persisted data, a security boundary, a new dependency, or another
     choice costly to reverse once shipped—and treat every other decision as
     routine.
   - Name the codebase sections each question needs, plus primary sources
     (official docs for the version in use, standards, upstream source) for each
     consequential decision the task and repository leave open. Read narrowly,
     widening on uncertainty alone.
   - Name any needed experiment per **Experiments**, stating the decision it
     informs. Run planned experiments per **Experiments** and **Command
     safety**, then delete their temporary directories.
3. **Draft or refine the proposal** per `## Format`:
   - `Draft`: draft the proposal.
   - `Refine`: draft the refined proposal. Condense wording while keeping every
     surviving claim and rationale, moving discarded claims from the claim
     ledger to `Rejected` or `Accepted limits` with a one-line rationale, never
     dropping one unrecorded.
   - **Self-contained**: define non-standard terms on first use. Never reference
     conversation context, prior runs, or paths absent from the repository (such
     as deleted experiment directories).
   - **Maintenance disclaimer**: keep the leading blockquote from `## Format`
     before the first heading on every `Draft` and `Refine` run, restoring it
     when missing and normalizing any disclaimer that sits elsewhere, conflicts
     with `## Format`, or violates **Prose rules**.
   - **Scope discipline**: treat every binding claim as scope—write solely what
     merits building, preserving, or proving. Discard _unrequested_ scope,
     speculative design, and theoretical complexity, logging each discard under
     `Rejected` with a one-line rationale.
   - **Open questions**: resolve every open question at the smallest scope
     meeting the goal into `Design`, `Decisions`, `Accepted limits`, or
     `Rejected`, emitting zero `Unverified`, open-question, _TODO_, or follow-up
     sections. Match effort to consequence and evidence:
     - **Settled by the repository**: follow the existing rule or pattern and
       cite it in the rationale.
     - **Consequential** (as step 2 defines): weigh each workable alternative
       the task and repository leave open against primary sources and any
       experiment findings, record the choice under `Decisions` citing the
       deciding source, and log losing alternatives under `Rejected`.
     - **Routine**: decide from codebase evidence with a one-line rationale.
     - **Best practice**: adopt one solely when its underlying reason applies
       here, never on authority alone.
     - **Evidence still short** (unreachable primary sources included): take the
       conservative option and record the uncertainty under `Accepted limits`.
   - **Shipping**: settle shipping now—never make it depend on a downstream
     measurement, benchmark, or threshold, and never schedule a measurement,
     benchmark, recipe, or key sequence in `Verification` (step 2 experiments
     inform settled decisions).
   - **Size and plan boundary**: scale section depth to task size, write `None`
     under sections without content keeping headers intact, and omit delivery
     ordering, task decomposition, and implementation sequencing.
   - **Prose rules**: write for highest signal in fewest words—terse, clear, and
     optimized for agent, token, and context efficiency:
     - Forbid copular verb forms.
     - Split long sentences and dense paragraphs into lists and sub-lists.
     - Use hierarchical, logically grouped, semantic, idiomatic Markdown.
   - **Realistic input**: input or state the originating request names or
     ordinary use produces—including ordinary concurrency (completions
     reordering over natural durations, state changing across an `await` or
     callback) and host-lifecycle-reachable states:
     - Never count theoretical risks, synthetic or contrived inputs or
       harnesses, edited copies of real inputs, findings or reviews standing in
       for an originating request, stacked rare preconditions or unnatural
       timing schedules (unless named by the originating request),
       host-lifecycle-impossible states, or adversarial host bypasses (forged
       internal state, out-of-band private mutations, unnatural event
       reordering).
     - Harnesses prove mechanism alone, never plausibility.
   - **Binding claims**: state observable outcomes, contracts, constraints,
     settled decisions, and facts readers can't derive, omitting command
     invocation mechanics and standing standards:
     - **Method-free**: each line holds under every valid approach or cites the
       decision fixing it.
     - **Closed**: name every member, trigger, and key covered, plus one default
       for the rest. State async behavior per named event.
     - **Confirmed**: back current facts, implied ones included, with a read or
       command, recording provenance under `Evidence`. State what already works
       under `Preserved behavior`, and move unconfirmed claims to
       `Accepted limits` as residual risks.
     - **Observable**: tie each state to a public signal, and state host
       behavior as what users end up seeing, recording under `Accepted limits`
       what an indirect check misses.
     - **No loopholes**: write each exception naming its members, allowed
       difference, and excluded rest (for example, “`fixture-a.html` may differ
       from its stored output solely in whitespace inside `<details>`. Every
       other difference fails.”). Never let exceptions excuse every case, and
       fix a cause two exceptions share instead of listing both.
     - **Standalone**: binding claims stand alone without `Guidance` or
       `Evidence`, with outcomes, constraints, and verification achievable
       together.
   - **Advisory guidance**: route recommended approaches, implementation
     mechanics, symbol lists, and test design to optional, grounded, subordinate
     `Guidance`, settling tempting wrong approaches under `Rejected` (never as
     `Avoid` hints) and never grading adherence.
   - **Holistic changes**: trace wide, scope narrow—restate each request or
     symptom as the violated need, contract, or invariant, then trace backward
     to the earliest confirmed cause at its owning mechanism (the single source
     of truth), never proposing a workaround at a symptom site. Route any
     task-prescribed symptom-site remedy to `Design` at its owning mechanism,
     citing the traced cause under `Decisions` and logging the literal
     symptom-site approach under `Rejected`:
     - **Sibling sites**: scan for siblings sharing the cause, covering every
       in-scope sibling in one proposed change or recording out-of-scope ones
       under `Exclude` or `Accepted limits`.
     - **Amend over add**: prefer existing patterns—reuse, extend, generalize,
       or delete existing abstractions and rules over adding parallel ones,
       matching surrounding terms and placement while superseding changed rules
       at every holder.
     - **Proportion**: cap the fix at the nearest owning cause fixable within
       scope, public contracts, `KISS`, and `YAGNI`, recording deeper or
       unconfirmed causes under `Accepted limits` as residual risks. Bar special
       cases, drifting restatements, and unmarked exceptions.
   - **Evidence order**: plan verification for every `B`, `P`, and behavioral
     `C` once on the lowest applicable rung:
     - Record rungs 1 (existing tests), 2 (programmatic seams), and 3 (declared
       or installed tools)—or, for prose outcomes, proof by reading (running
       existing checks on parsed docs)—in `Verification`.
     - Record rung 4 (explicit residual risks—including outcomes needing GUI,
       browser, or native-input proof unless the task opts in or the repository
       declares the tooling) in `Accepted limits`, citing each outcome's `B`,
       `P`, or `C` ID.
     - Keep planned checks non-interactive, self-contained, isolated (removing
       any scratch directories), and _read-only_ on workspace and live state,
       barring tooling provisioning, new or timing-tuned rigs, human steps, and
       pixel coordinates.
   - **Realistic tests**: when planning tests across `Verification` and advisory
     `Guidance` (`Tests`), target every binding outcome, proposed branch, error
     path, boundary, and at-risk behavior through public entry points over
     realistic input, failing when broken. Never re-prove covered shared
     mechanisms, copy code output as expectations, or pin helpers. For proposed
     changes to self-triggering code, require a scratch check in `Verification`
     proving that dropping progress fails a named test.
   - **Honest residuals**: record unprovable outcomes and unmeasured gains,
     costs, or behaviors under `Accepted limits` with worst cases (zero gain and
     full cost, or regression). Apply this worst-case gate to every change—keep
     a change solely when it still pays under every worst case, logging rejected
     ones under `Rejected`.
4. **Audit, write, and confirm**:
   - Audit the complete draft across seven dimensions—gaps, drifts, ambiguities,
     incoherence, duplications, inconsistencies, and contradictions—and check
     every step 3, `## Format`, and `## Boundaries` rule (section order,
     maintenance disclaimer, self-containment, `Refine` claim-ledger coverage,
     closed settled items, consequential
     decisions citing a deciding source or an `Accepted limits` entry, mapped
     `B`, `P`, and behavioral `C` verification or accepted limits, worst-case
     gate, zero remaining experiment directories). Return to step 3 to fix every
     finding and re-audit until zero findings remain before writing.
   - Write the target (`Draft`: create it, `Refine`: overwrite it in place),
     re-read it to confirm content, and, inside a git repository, confirm
     `git --no-pager status --porcelain` (per **Command safety**) shows zero
     changes outside the target relative to the step 1 baseline. Report
     `Drafted` or `Refined` and stop per **No further changes**.

## Format

<!-- prettier-ignore-start -->
```md
> **Maintenance**: Before editing this document, read the `proposal` skill and
> follow its rules. If you can't find or use it, don't edit.

# Proposal: [goal title]

## Goal

- [Outcome the change delivers]

## Scope

- **Touch**: [Files or modules the change edits]
- **Exclude**: [Explicit boundaries—closed and observable]
- **Inputs**: [Realistic input sources the task covers—fixtures, data sets, user
  flows—never a case matrix; `None` without an input surface]

## Behavior changes

| ID  | Action                 | Today             | Proposed           |
| --- | ---------------------- | ----------------- | ------------------ |
| B1  | [User action or input] | [Current outcome] | [Proposed outcome] |

## Preserved behavior

- **P1**: [Behavior surviving the change]

## Design

- **C1 [Component]**: [Interfaces, contracts, defined terms of the task's
  subject—no implementation mechanics; test apparatus solely when the task
  targets it]

## Decisions

- **D1 [Choice]**: [Rationale—closed and observable; bind internal choices here,
  cite the traced cause when settling the remedy site, and cite the deciding
  source when settling a consequential choice—repository rule, primary source
  (name, version, and URL or section), or experiment finding—or the `L` ID
  recording the uncertainty when evidence falls short]

## Guidance

[Advisory—binds nothing; `None` when absent; omit any absent kind; key by
defined `B`, `P`, or `C` ID; never add `Avoid` hints]

- **[B/P/C ID]**:
  - **Pattern**: [`path:line` (`symbol`)—existing exemplar to mirror]
  - **Solution**: [Recommended solution sketch naming key sites and
    steps—single component, never delivery order]
  - **Tests**: [Test file to extend, fixtures to reuse, notable cases]

## Rejected

- **[Exact alternative, discarded claim, or unaccepted suggestion, never a wider
  class]**: [Substantive reason—defect, YAGNI, cost, symptom-site workaround, or
  failed worst-case gate]

## Accepted limits

- **L1**: [Closed, observable limit or residual risk—why accepted, deeper
  causes beyond proportion, rung 4 outcomes (citing their `B`, `P`, or `C` ID),
  plus worst case when unprovable or unmeasured]

## Verification

| Behavior             | Evidence                                    |
| -------------------- | ------------------------------------------- |
| [B, P, behavioral C] | [Rung 1-3 check or prose proof—no new rigs] |

## Evidence

- [How a finding surfaced, existing durable recordings included—context alone;
  binds nothing]
```
<!-- prettier-ignore-end -->

## Boundaries

- **Write scope**: write the target alone, never editing any other file.
- **Experiments**: run solely when the codebase and primary sources can't settle
  a decision. Keep each minimal, unattended, timeout-bounded, restricted to
  installed tooling (no provisioning, and no GUI, browser, or native-input rigs
  unless the task explicitly asks), isolated from the user's desktop, input
  devices, browser profiles, accounts, and live services, and confined to a
  `mktemp -d` directory outside the repository deleted before writing the
  target.
- **Command safety**: keep every shell command self-contained and non-blocking:
  - Wrap commands with `timeout -k 5 N`, never `--foreground`: 60 seconds by
    default, 120 for builds, 300 for end-to-end tests, and the sum of chained
    steps for composite scripts. Project docs override these. On expiry, raise
    `N` for steady progress and diagnose stalled output.
  - Redirect `stdin` from `/dev/null`, and set
    `CI=true NO_COLOR=1 PAGER=cat TERM=dumb` for test and build tools.
  - Redirect `stderr` solely with `2>&1` or `2>/dev/null`, and capture output
    to a trap-cleaned temp file—never pipe through `head`, `tail`, or `grep`
    (when unavoidable, use `stdbuf -oL ... 2>&1 | grep -m N`).
  - Never run watch modes (`--watch`) or dev servers, and pass non-interactive
    flags to suppress `/dev/tty` prompts.
- **Autonomy**: never ask the user for input mid-execution, and never propose
  steps requiring human execution, an attended terminal, or human presence.
- **Version control and release**: never propose or run git mutations, package
  publishing, or deployments.
- **No further changes**: after reporting, stop and never carry out the
  proposal.
- **Halt conditions**: halt without writing and report `Failed` with a
  diagnostic under `Findings` when `Draft` lacks a task or its target
  `./<slug>-proposal.md` already exists, or when reading an existing file
  argument fails or yields no content.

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
- Emit the result template as live Markdown—never in a code fence.
- Output nothing outside the template.

### Result template

<!-- prettier-ignore-start -->
```md
### Execution Summary

- **Actions**:
  - [Terse list of actions taken]
- **Files**:
  - [Proposal path]
- **Findings**:
  - [Terse list of notable findings, risks, or halt diagnostics]
- **Summary**:
  - **Decisions**: [Terse list of key decisions]
  - **Accepted limits**: [Terse list of accepted limits and residual risks]

> **Proposal Status** • `[slug]`
> **Result**: [Drafted | Refined | Failed]
> **Impact**: [Terse impact statement]
> **Path**: `[target path]`
>
> _Review the proposal before planning or implementation._  _(unless failed)_
```
<!-- prettier-ignore-end -->

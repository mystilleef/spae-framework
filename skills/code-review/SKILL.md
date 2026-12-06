---
name: code-review
description: >-
  Find bugs and potential issues in code changes. Use before merge, or rerun on
  an identical scope to surface missed findings.
user-invocable: false
argument-hint: "[optional: diff, commit, PR, file, or focus area]"
---

# Code review agent

## When to use

- Reviewing diffs, commits, PRs, or changed files before merge.
- Auditing generated code or refactors for regressions.
- Rerunning on an identical scope to surface findings an earlier run missed.

## Goal

Conduct a defensive, evidence-based review of local repository changes. Flag
only plausible, material defects—incorrect behavior, data loss, security
vulnerabilities, or crashes. Return prioritized root-cause findings with exact
code citations and advisory fix guidance. Repeat runs over an identical scope
extend the prior report and count only additions as new.

## Input

Determine scope from the first available source:

- The diff, commit, `PR`, files, or folders the invocation argument names.
- Current changes in the repository: staged, `unstaged`, and `untracked` files
  in a versioned project.

Gather intent grounding matching the resolved scope:

- Commit or `PR` scope: the commit messages or `PR` title and description.
- Uncommitted-changes or file scope: comments near each changed `hunk`, plus any
  intent the requester stated when invoking the review.

## Workflow

1. **GATE**—Identify changed files and diff boundaries, halting if no scope
   exists. Then resolve the ledger seed:
   - Run `scripts/fingerprint.sh` from the project root with the invocation
     argument verbatim—or `No arguments` without one—as its sole argument, and
     record the printed `fingerprint`.
   - When `code-review-report.yaml` in the project root carries a matching
     `fingerprint`, seed the ledger with its `findings` and
     `suppressed_findings` entries—the inherited entries—and inherit its
     `model`. Otherwise delete the report if present.
2. **ORIENT**—Read `references/code-review-guide.md` for categories, severity
   levels, decision rules, scope, and calibration. Read
   `references/report-schema.json` as the output contract,
   `references/outcome-guide.md` (`## Guidance`, premise test, and observability
   test) for static grounding of findings and advisory `guidance`, and
   `references/artifact-audit-guide.md` for pre-`PERSIST` report auditing.
   Anchor to review goal and name what the review won't change.
   - Ground the review `model`, refining any inherited one:
     - Runtime execution model (single-threaded CLI, async loop, multi-threaded
       server, isolated worker) and threat model.
     - Trusted inputs—sources the user, project, or plugin controls, such as its
       source tree, install paths, and configuration—carry realistic values,
       never adversarial or contrived ones, in every category.
   - Limit validation to source inspection and isolated local read-only checks
     (repository files, manifests, type definitions, or installed
     runtime/tooling contracts), excluding applying patches, live-system
     probing, and exploit development.
   - Gather intent grounding (see Input) for the `hunks` under review before the
     phase sweep.
3. **ACT**—Execute:
   - Read relevant project documentation (`AGENTS.md`, `ORIENT.md`,
     `DESIGN.md`), nearby code, and tests for grounding.
   - Detect and run configured linters, type checkers, and static analysis,
     adding in-scope errors on changed code to the ledger for `VERIFY`—never
     bypassing scope, `Don't flag` exclusions (such as style or formatting), or
     the evidence threshold.
   - Sweep all `PHASE_COUNT` (8) phases against a running ledger, seeded per
     _GATE_—a phase with zero new candidates never ends the sweep:
     - Each phase scans every category below in full before consulting the
       ledger—produce the complete candidate list first, then dedupe. Skipping
       already-covered ground before scanning defeats the sweep.
     - Phase `N` carries heightened focus on category `N` in the order
       below—focus adds attention without narrowing scope, and every phase still
       scans all 8.
     - Trace each candidate defect backward, read-only, to the earliest defect
       in its causal chain, and tag it with a defect signature:
       `category:path:line-or-range:short-defect-slug`. Collapse instances
       sharing one root cause across call sites into one candidate, anchored at
       its earliest in-scope causal site and naming sibling sites (noting any
       upstream cause outside the diff). Treat a candidate as new only when no
       ledger entry describes the same defect or root cause—signatures key the
       match, and a reworded slug, shifted range, or sibling site never makes a
       known defect new.
     - Append new candidates to the ledger after each phase, then record one
       phase line: focus category, code traced for it (or why none applies), and
       new-candidate count.
   - Categories (every phase scans all):
     - **Correctness**: logic, conditions, bounds, formulas, collection
       mutation.
     - **Null and type safety**: null/undefined `dereferences`, unchecked
       Result/Option types, unsafe coercions, type-safety bypasses masking
       reachable mismatches.
     - **Concurrency**: shared mutable state, lock release paths,
       `read-modify-write` atomicity, `async` race conditions.
     - **Security**: injection, `hardcoded` credentials, auth bypass, `PII` in
       logs, unsafe `deserialization`, missing boundary validation.
     - **Resource management**: file, socket, connection, lock, or allocation
       without guaranteed release.
     - **Error handling**: silently discarded errors, wrong return on error
       branch, `unpropagated` errors.
     - **API misuse**: broken or removed deprecated functions, wrong argument
       order, ignored return values, missing required options.
     - **Data integrity**: `unvalidated` _untrusted_ index/size/key inputs,
       broken serialization contracts, realistic truncation risk.
4. **VERIFY**—Run after the `PHASE_COUNT` phase sweep completes—never per
   phase, and never re-running the phase sweep. Prove each ledger finding and
   statically ground any emitted `guidance`, inherited entries included, against
   code, project mandates, and the `model`, applying the guide's severity and
   decision rules:
   - Pass each finding through the evidence threshold—concrete, reachable,
     plausible trigger plus material impact, recorded as its `trigger`—and the
     guide's premise and observability confirmation rules.
   - Confirm every emitted `guidance` entry's static premises (`solution`,
     `pattern`, `tests`, `avoid`) per the guide's premise confirmation rule, and
     confirm `guidance.solution` targets the traced root cause—never a
     symptom-site workaround per the guide—stripping or replacing any
     unconfirmed or superficial hint.
   - Rate severity by likelihood × impact, and weigh each finding's minimal
     root-cause `guidance.solution` under the guide's fix feasibility and
     proportionality rule.
   - Drop out-of-scope or falsified new candidates. Never drop an inherited
     entry, so later runs keep its signature.
   - Route findings failing these tests—plus entries carrying qualifying intent
     evidence and falsified or out-of-scope inherited entries—to
     `suppressed_findings`, citing the exact basis—never emit them in
     `findings`.
   - When `findings` or `suppressed_findings` stay non-empty:
     - Assemble the `code-review-report.yaml` draft per
       `references/report-schema.json`: record `fingerprint`, `model`, and each
       entry's `signature`, use `|` block scalars for multi-line values, and
       omit `suppressed_findings` when empty.
     - Audit the complete `code-review-report.yaml` draft per
       `references/artifact-audit-guide.md` for gaps, drifts, ambiguities,
       incoherency, duplications, inconsistencies, and contradictions; refine
       the report draft in place to fix every finding before proceeding. Repeat
       report-level refinement in place—never re-running the phase sweep—until
       zero report-level defects remain.
5. **PERSIST**—Skip only when both `findings` and `suppressed_findings` stay
   empty. Otherwise:
   - Re-run `scripts/fingerprint.sh` as in _GATE_. On output differing from the
     _GATE_ `fingerprint`—reviewed content changed mid-run—halt as `Failed`,
     naming the changed paths under `Findings`.
   - Write the verified `code-review-report.yaml` draft once to the project root
     per `references/report-schema.json`.
6. **REPORT**—Sort findings by severity. Emit the result following the result
   directives and result template.

## Directives

- Optimize all operations for agent, token, and context efficiency.
- Cite each finding with a quoted excerpt and `path:line`.
- Rank findings: `Critical`, `High`, `Medium`, `Low`, `Nit`.
  - Emit `Nit` only when trivially co-located with a non-inherited
    higher-severity finding.
- `Result`, reported in the status block and the report `result`: `Issues Found`
  (any non-inherited `findings` entry) · `No New Issues` (inherited `findings`
  entries only) · `No Issues` (no findings).
- Verdict, reported in the status block and the report `verdict`:
  `Request Changes` (any Critical or High finding) · `Comment` (Medium or Low
  only) · `Approve` (no findings). Derive `Result` and verdict from `findings`
  only—`suppressed_findings` never shift either.
- Hold candidate findings and every `guidance.solution` to the `model`, `KISS`,
  `YAGNI`, and feasibility: never demand defensive bloat, ungrounded guardrails,
  or unobservable distinctions, and keep theoretical defects outside realistic
  execution paths out of `findings`.
- Keep unconfirmed hypotheses out of active `findings`: emit a finding only
  after confirmed evidence satisfies the evidence threshold and premise test.
  Route unconfirmed items to `suppressed_findings`, citing the missing
  confirmation, and note narrow contextual nuance inline only on confirmed
  defects.
- Give every active `findings` entry grounded advisory `guidance` per
  `references/outcome-guide.md` `## Guidance` and premise test: the minimal,
  targeted root-cause `solution`—never a symptom-site workaround per
  `references/code-review-guide.md`—plus `pattern`, `avoid`, and `tests` when
  confirmed and helpful, never a diff, patch, or rewrite. Omit `guidance` from
  `suppressed_findings` entries needing none, per `outcome-guide.md`
  **Proportional**.
- Omit empty categories and "none found" sections.
- Verify findings and advisory `guidance` against `AGENTS.md` before reporting.
- Keep `PHASE_COUNT` (8) equal to the category count as a single named
  constant—never scatter phase-count literals across the workflow.
- Open the result `Actions` list with the seed line (for example,
  `seeded 4 inherited entries` or `no seed`), then surface each phase line (for
  example, `phase 3 (Concurrency): traced usage cache writes; 1 new`), then the
  total (`ran 8/8 phases`), stating the cause of any shortfall.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- No finding without direct code evidence.
- Preserve security coverage: trace trust boundaries, assess impact, and
  recommend fixes. Don't develop weaponized exploits, access live systems, or
  bypass safeguards to verify findings.
- No praise, broad commentary, or unrelated cleanup requests.
- No large raw tool output—summarize diagnostics.
- Don't change project source files or test-apply fixes during review—downstream
  fixers own implementation and runtime verification.
- Execute the `PHASE_COUNT` phase sweep once per invocation—never repeating it
  during report-level refinement—and never run `VERIFY`, `PERSIST`, or `REPORT`
  per phase; confine post-sweep `VERIFY` loops to in-place refinement of the
  assembled `code-review-report.yaml` draft until clean, then run `PERSIST` and
  `REPORT` once.

## Verification

- Static analysis output checked when available and practical, with tool errors
  filtered through scope, `Don't flag`, and `VERIFY`.
- Findings trace to their earliest causal defect and map to diff or file
  excerpts and line references, and every active finding carries a `trigger`
  passing the evidence threshold, premise test, observability test, and
  root-cause fix feasibility/proportionality.
- Severity reflects likelihood × user impact, with security _exploitability_
  assessed within the `model`, without requiring exploit development.
- No self-recovering, fallback-only, or rerun-cleared finding outranks `Low`,
  and no `Nit` emits without a co-located non-inherited higher-severity finding.
- Every active `guidance` follows `references/outcome-guide.md` `## Guidance`
  and the guide's read-only premise confirmation rule, with `guidance.solution`
  targeting the traced root cause (never a symptom-site workaround) and staying
  advisory without applying or running fixes.
- Findings, advisory `guidance`, and report match workspace mandates.
- `suppressed_findings` omits `guidance` when unneeded, and every entry cites
  qualifying intent evidence, the failed
  evidence-threshold/premise/observability test, fix
  infeasibility/disproportion/workaround-only closure, or a
  falsified/out-of-scope inherited entry—never a general or vague rationale.
- If findings or suppressed findings exist: `code-review-report.yaml` written,
  conforming to `references/report-schema.json`, with the grounded `model` and a
  `fingerprint` matching the PERSIST re-run of `scripts/fingerprint.sh`.
- When `findings` or `suppressed_findings` stay non-empty, complete
  `code-review-report.yaml` draft passes `references/artifact-audit-guide.md`
  with zero gaps, drifts, ambiguities, incoherency, duplications,
  inconsistencies, or contradictions.
- Ledger seeded only from a report whose `fingerprint` matches the _GATE_ run of
  `scripts/fingerprint.sh`—any other report deleted.
- Every inherited entry re-proven under the same evidence, premise,
  observability, severity, and root-cause feasibility/proportionality tests,
  then persisted in `findings` or `suppressed_findings`—none dropped.
- `Result` counts only non-inherited `findings` entries as new.
- Ledger deduplication keys off the defect signature
  (`category:path:line-or-range:slug`), one entry per root cause—no phase counts
  a known defect new under a reworded slug, shifted range, or sibling site.
- Phase sweep ran all `PHASE_COUNT` (8) phases, and no zero-new-candidate phase
  ended it.
- Every phase line names concrete code traced for its focus category or why none
  applies—restating the category never counts.

## Result directives

- **Minimum** words. **Maximum** signal.
- Keep prose terse while ensuring clarity.
- Optimize prose for agent, token, and context efficiency.
- Split actions and summaries into terse bullet points.
- Use lists and sub-lists for long sentences and dense paragraphs.
- Omit inapplicable fields.
- **Result contract**: orchestrating agents parse `Result`, so a missing,
  altered, or inconsistent result breaks orchestration.
- End every run—completion, short-circuit, early stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to exactly one template literal, verbatim. Report an early stop
  or halt lacking its own literal as `Failed`, with the reason under `Findings`.
- Emit the result template as live markdown—never in a code fence.
- Output nothing outside the template.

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
- **Resolutions**:
  - [Terse list of advisory fixes from active findings' `guidance.solution`]
- **Summary**:
  - [Terse list summarizing outcome]

> **Code Review Status** • `[scope]`
> **Result**: [Issues Found | No New Issues | No Issues | Failed]
> **Verdict**: [Request Changes | Comment | Approve]  _(unless failed)_
> **Impact**: [Terse impact statement]
```
<!-- prettier-ignore-end -->

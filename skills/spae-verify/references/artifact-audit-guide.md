# Artifact audit guide

## Purpose

Self-contained whole-artifact integrity audit for downstream artifact-producing
skills before `PERSIST`:

- **Downstream artifact-producing skill**: a worker skill writing a persistent
  document or structured report consumed by later agents, stages, or runs
  holding zero memory of the authoring run.
- **Whole-artifact audit**: one end-to-end review of the complete assembled
  artifact draft—every section, cross-reference, ID, and companion file—after
  drafting or editing finishes.
- **Sibling coupling**: invoking another skill or reading files outside a
  skill's own directory. Bundling this local guide eliminates sibling coupling.

## Boundaries

- Owns whole-artifact integrity across the seven dimensions below alone.
- Leaves prose style to `prose-protocol.md`, binding-content rules to
  `outcome-guide.md`, and evidence selection to `verification-guide.md` where
  bundled by the host skill.
- Requires zero sibling skill invocation and zero reads outside the skill
  directory.

## Timing

- Assemble the complete artifact draft in `ACT` (or after ledger filtering in
  post-sweep report skills such as `code-review`).
- Run this audit as the final pre-`PERSIST` check inside `VERIFY`; defer atomic
  writes in `PERSIST` until a clean pass.
- Conditional artifact producers skip this audit when emitting no artifact.

## Seven-dimension checklist

Inspect the complete assembled draft—beyond edited lines, across sections,
entries, IDs, and companion files—covering Markdown docs, structured reports,
and multi-file skill bundles:

- **Gaps**: omitted fields, sections, prerequisites, cross-references, or
  unmapped IDs implied by the artifact's claims or downstream consumer contract.
- **Drifts**: stale or superseded text surviving edits, claims diverging from
  observed source, baseline, or inputs, or structure and terminology straying
  from the artifact's contract.
- **Ambiguities**: vague qualifiers, multi-reading clauses, undefined
  non-standard terms, or unnamed baselines, scopes, or owners.
- **Incoherency**: broken logical flow, misplaced statements outside their
  owning section, bolted-on edits, or summary, count, or verdict mismatches
  against body entries.
- **Duplications**: statements, rules, findings, constraints, or guidance
  repeated across sections, entries, or companion files instead of living in one
  canonical owner.
- **Inconsistencies**: conflicting names, IDs, symbols, paths, counts,
  severities, or conventions across sections or entries.
- **Contradictions**: mutually incompatible claims, outcomes, constraints,
  exclusions, or advisory `Guidance` clashing with binding lines, source facts,
  or other entries.

## Remediation and precedence

- Repair every finding at its owning section—moving misplaced statements,
  merging duplicates into one owner, rewriting or cutting superseded text,
  sharpening vague clauses, and resolving conflicts—then re-audit the whole
  draft until a full sweep reports zero defects.
- Apply the host skill's declared precedence on conflicts; otherwise default to:
  `AGENTS.md` (when present) > repository source facts > binding inputs and
  artifact contract > earlier or owning section > advisory `Guidance`.
- Limit halts per the host skill's halt conditions to unresolvable upstream
  conflicts—never halt on repairable draft defects.
- Preserve scope: add zero speculative scope (`YAGNI`) and drop zero grounded
  claims without recorded rationale.

## Canonical VERIFY sub-step

Embed verbatim in `VERIFY` (replacing `<artifact>` and prefixing conditional
producers with their existing artifact-creation guard).

Standard worker form:

```markdown
- Audit the complete <artifact> draft per `references/artifact-audit-guide.md`
  for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, and
  contradictions; return to `ACT` to fix every finding before proceeding.
```

Post-sweep report variant (for example, `code-review`):

```markdown
- Audit the complete <artifact> draft per `references/artifact-audit-guide.md`
  for gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, and
  contradictions; refine the report draft in place to fix every finding before
  proceeding.
```

## Canonical Verification criterion

Embed verbatim in `## Verification` (replacing `<artifact>` and prefixing
conditional producers with their existing artifact-creation guard):

```markdown
- Complete <artifact> draft passes `references/artifact-audit-guide.md` with
  zero gaps, drifts, ambiguities, incoherency, duplications, inconsistencies, or
  contradictions.
```

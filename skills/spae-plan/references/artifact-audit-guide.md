# Artifact audit guide

## Purpose

End-to-end integrity audit of a persistent artifact before writing it:

- **Persistent artifact**: a document, structured report, or multi-file bundle
  consumed by later agents, stages, or runs holding zero memory of the authoring
  run.
- **Artifact contract**: the structure, fields, IDs, and conventions the
  artifact's consumers rely on—declared by the host or implied by the artifact's
  format.
- **Host**: the agent, skill, or workflow producing the artifact and applying
  this audit.

## Scope

- Covers whole-artifact integrity alone, across the seven checklist dimensions.
- Excludes prose style, content selection, and evidence gathering—the host owns
  those.
- Needs no companion guide, tool, or external reference.

## Timing

- Audit once the complete draft exists—after all drafting, editing, and
  filtering finish.
- Write nothing to the artifact's destination until a full pass reports zero
  findings.
- Skip the audit when the run emits no artifact.

## Seven-dimension checklist

Inspect the complete draft—beyond edited lines—across every section, entry, ID,
cross-reference, and companion file:

- **Gaps**: omitted fields, sections, prerequisites, cross-references, or
  unmapped IDs implied by the artifact's claims or contract.
- **Drifts**: stale or superseded text surviving edits, claims diverging from
  observed source, baseline, or inputs, or structure and terminology straying
  from the artifact contract.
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
- **Contradictions**: mutually incompatible claims, outcomes, constraints, or
  exclusions, or advisory guidance clashing with binding requirements, observed
  source facts, or other entries.

## Remediation

- Repair every finding at its owning section:
  - Move misplaced statements to their owner.
  - Merge duplicates into one canonical owner.
  - Rewrite or cut superseded text.
  - Sharpen vague clauses.
  - Resolve conflicts per [Precedence](#precedence).
- Re-audit the whole draft after repairs, repeating until a full pass reports
  zero findings.
- Reserve halts, via the host's halt procedure, for unresolvable upstream
  conflicts among inputs or sources outside the draft—never for repairable draft
  defects.
- Preserve scope: add zero speculative scope (`YAGNI`), and drop zero grounded
  claims without recorded rationale.

## Precedence

Resolve conflicts by the host's declared precedence—otherwise, highest first:

1. Project agent instructions (for example, `AGENTS.md`), when present
2. Observed source facts
3. Binding inputs and the artifact contract
4. Owning section, then earlier section
5. Advisory guidance

````md
# Code review report: [scope]

## Status

- **Fingerprint**:
  `[64-character lowercase hex SHA-256 from scripts/fingerprint.sh]`
- **Model**: [Review model grounded in ORIENT per
  `references/defect-judgment-guide.md`: runtime execution model, threat model,
  and controlled-source trust boundaries—inherited on a fingerprint match]
- **Result**: [Issues Found | No New Issues | No Issues | Failed]
- **Verdict**: [Request Changes | Comment | Approve] _(omit on `Failed`)_
- **Impact**: [One-sentence impact statement—omit on `No Issues`]

## Actions

[Omit section when empty]

- [Terse review action taken]

## Files

[Omit section when empty]

- `[path/to/file]`

## Findings

[Sorted by severity: `Critical` → `High` → `Medium` → `Low` → `Nit`; one entry
per root cause keyed by `signature`
(`category:path:line-or-range:short-defect-slug`) at its earliest in-scope
causal site; write `None` when empty]

### [Critical | High | Medium | Low | Nit] · `[signature]`

- **Location**: `[path:line]` | `[path]` _(omit `:line` when absent)_
- **Excerpt**: _(omit when absent)_
  ```[lang]
  [Quoted code excerpt supporting the finding]
  ```
- **Finding**: [One sentence stating the defect, naming sibling sites of a
  shared root cause]
- **Trigger**: [Concrete, reachable, plausible trigger, causal path through the
  earliest defect, and material harm passing
  `references/defect-judgment-guide.md` admission gates—or qualifying as a
  **Low-impact transient effect** passing trigger and closure gates—plus premise
  and observability confirmation]
- **Guidance**: _(advisory per `references/outcome-guide.md` `## Guidance` and
  premise test; omit absent optional sub-fields)_
  - **Pattern**: [Confirmed existing exemplar—verified `path:line` and symbol
    upholding the needed contract]
  - **Solution**: [Concrete, targeted, feasible root-cause fix sketch naming
    confirmed sites, APIs, and steps—never a symptom-site workaround, diagnostic
    suppression, type weakening, unverified claim, vague advice, diff, or patch]
  - **Avoid**: [Confirmed tempting wrong fix—such as a suppression, masking
    guard, or weakened type—with its verified failure mode]
  - **Tests**: [Regression test hint grounded in declared repo tooling: existing
    test file to extend, fixtures to reuse, triggering case]

## Suppressed findings

[Omit section entirely when empty. Never shift `Result` or `Verdict`]

### [Critical | High | Medium | Low | Nit] · `[signature]`

- **Location**: `[path:line]` | `[path]` _(omit `:line` when absent)_
- **Excerpt**: _(omit when absent)_
  ```[lang]
  [Quoted code excerpt supporting the finding]
  ```
- **Finding**: [One sentence stating the candidate defect, naming sibling sites
  of a shared root cause]
- **Trigger**: [Trigger scenario—omit when suppressed for lacking one]
- **Suppression rationale**: [Quoted intent evidence and its source—commit, PR
  description, comment, or requester statement—`Immaterial effects`, exact
  failed `references/defect-judgment-guide.md` admission gate or
  premise/observability confirmation (missing, unreachable, implausible, or
  synthetic trigger; unconfirmed premise; no in-scope observable discriminator;
  infeasible or disproportionate closure; or closure relying solely on
  workarounds), ambiguous intent, unconfirmed hypothesis, or
  falsified/out-of-scope inherited rationale]
- **Guidance**: _(optional advisory hints per `references/outcome-guide.md`
  `## Guidance` and premise test; omit when unneeded per **Proportional**, and
  omit absent optional sub-fields)_
  - **Pattern**: [Confirmed existing exemplar—verified `path:line` and symbol]
  - **Solution**: [Concrete, targeted, feasible root-cause fix sketch naming
    confirmed sites, APIs, and steps]
  - **Avoid**: [Confirmed tempting wrong fix with its verified failure mode]
  - **Tests**: [Regression test hint grounded in declared repo tooling]
````

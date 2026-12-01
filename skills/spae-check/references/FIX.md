```md
# Fix: T-XXX—[task title]

## Intent

[verbatim from PLAN.md]

## Scope

[verbatim from PLAN.md]

## Context

[Task constraints, exclusions, decisions, and non-derivable facts the gap
closures depend on—omit the section when none apply]

## Gaps

- **[Acceptance | Verification | Intent | Scope | Defect | Integrity | Check |
  Verification guide | Cleanup]—[unmet item]**
  - **File**: `path:line` | `path` | `multiple: path1, path2` |
    `none (missing: path)`
  - **Expected**: [what the source demands—on realistic input where behavior
    applies, or integrity compliance without a workaround—passing the closure,
    premise, and observability tests; never widened, never the edit]
  - **Actual**: [actual result]
  - **Evidence**: [reproducible evidence. For non-trivial gaps (behavior, check,
    defect, or integrity), include the concrete realistic trigger where behavior
    applies, reachable path, causal chain to the earliest defect (noting symptom
    or workaround site when different), and sibling diff sites sharing that root
    cause]
  - **Guidance**: [Advisory root-cause closure hint—never a symptom-site or
    Integrity workaround—grounded in evidence and the premise test,
    contradicting no binding line, exclusion, `## Guidance`, or repository fact.
    May include an `Avoid` hint for tempting workarounds—omit when none]

## Guidance

[Advisory: the task's PLAN.md `Guidance` bearing on the gaps, verbatim, minus
hints that gap evidence, current source, binding lines, exclusions, the premise
test, or a traced root cause contradicts—omit the section when none applies]
```

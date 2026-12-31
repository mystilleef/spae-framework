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
  - **Expected**: [what the source demands (on realistic input where behavior
    applies), integrity compliance without a workaround, or, for a
    `Verification guide` gap, a test proving the unproven outcome
    (`references/verification-guide.md` **Realistic tests** **Proof required**)
    or the **Remedy** for a task-written test breaking that rule, passing the
    closure, premise, and observability tests. Never widened, never a general
    edit]
  - **Actual**: [actual result]
  - **Evidence**: [reproducible evidence. For non-trivial gaps (behavior, check,
    defect, or integrity), include the concrete realistic trigger where behavior
    applies, reachable path, causal chain to the earliest defect and its owning
    mechanism (noting symptom or workaround site when different), and sibling
    diff sites sharing that root cause]
  - **Guidance**: [Advisory holistic root-cause closure hint at the owning
    mechanism—passing `references/holistic-change-guide.md` `## Tests` with zero
    **Patchwork smells**, never a symptom-site or Integrity workaround—grounded
    in evidence and the premise and observability tests, contradicting no
    binding line, exclusion, `## Guidance`, or repository fact. May include an
    `Avoid` hint for tempting symptom-site workarounds or failed `PLAN.md`
    approaches—omit when none]

## Guidance

[Advisory: the task's PLAN.md `Guidance` bearing on the gaps, verbatim, minus
hints that gap evidence, current source, binding lines, exclusions, the premise
test, or a traced root cause contradicts—omit the section when none applies]
```

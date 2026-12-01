```md
# Verify: [workstream—goal title]

## Context

[Bounding `SPEC.md` settled exclusions and assumptions—omit the section when
none apply]

## Hard blocks

- **[R-NNN | none]**
  - **Kind**: `requirement miss` | `harm` | `integrity` | `check failure` |
    `measurement miss` | `spec defect`
  - **File**: `path:line` | `path` | `multiple: path1, path2` | `SPEC.md#R-NNN`
    | `none (missing: path)`
  - **Expected**: [unmet outcome or contract—on realistic input where behavior
    applies—or integrity compliance without a workaround, passing the closure,
    premise, and observability tests unless flagging a spec defect. Never
    widened, never the remedy]
  - **Actual**: [actual result]
  - **Evidence**: [reproducible evidence. For requirement miss, harm, integrity,
    or check failure blocks, include the concrete realistic trigger where
    behavior applies, reachable path, causal chain to the earliest defect
    (noting symptom or workaround site when different), and sibling workstream
    sites sharing that root cause]
  - **Guidance**: [Advisory root-cause remedy hint—never a symptom-site or
    integrity workaround—grounded in evidence and the premise test,
    contradicting no binding line, exclusion, or repository fact. May include an
    `Avoid` hint for tempting workarounds—omit when none]

## Soft findings

[Omit the section when none apply]

- **[R-NNN | none]**
  - **File**: `path:line` | `path` | `multiple: path1, path2` | `SPEC.md#R-NNN`
    | `none (missing: path)`
  - **Concern**: [concern]
  - **Evidence**: [evidence]

## Observations

[Omit the section when none apply]

- [note—no verdict impact]
```

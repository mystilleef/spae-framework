```md
# Verify: [workstream—goal title]

## Hard blocks

- **[R-NNN | none]**
  - **Kind**: `requirement miss` | `harm` | `integrity` | `check failure` |
    `measurement miss` | `spec defect`
  - **File**: `path:line` | `path` | `multiple: path1, path2` | `SPEC.md#R-NNN`
    | `SPEC.md#<section>: "<quoted line>"` | `none (missing: path)`
  - **Expected**: [What the block's basis demands, on realistic input where
    behavior applies: an `R-NNN` outcome as written and its proof, a baseline
    behavior the change broke (a project check it fails included), the invariant
    an admitted implementation defect in newly added or modified `workstream`
    code violates, integrity compliance without a workaround, the
    `references/verification-guide.md` **Realistic tests** **Remedy** for a
    failing workstream-written test, or the spec defect's `File` line passing
    the test it fails. Passes the closure, premise, and observability tests
    unless flagging a spec defect. Never widened, never a general implementation
    remedy]
  - **Actual**: [actual result]
  - **Evidence**: [reproducible evidence. For requirement miss, harm, integrity,
    or check failure blocks, include the concrete realistic trigger where
    behavior applies, reachable path, causal chain to the earliest defect and
    its owning mechanism (noting symptom or workaround site when different), and
    sibling workstream sites sharing that root cause—plus, for
    baseline-regression harm, the baseline source showing the broken behavior,
    and for an `R-NNN` no test proves, why none fails when its behavior breaks.
    For a spec defect, cite source, `SPEC.md` `## Origin`, or the workstream
    outputs falsifying it under `references/verification-guide.md` **Realized
    residuals**—plus, when its remedy narrows or retires a clause, sibling
    workstream sites whose code or tests serve solely that clause]
  - **Guidance**: [Advisory holistic root-cause remedy hint at the owning
    mechanism—passing `references/holistic-change-guide.md` `## Tests` with zero
    **Patchwork smells**, never a symptom-site or integrity workaround—grounded
    in evidence and the premise and observability tests, contradicting no
    binding line, exclusion, or repository fact. May include an `Avoid` hint for
    tempting symptom-site workarounds—omit when none]

## Soft findings

[Omit the section when none apply]

- **[R-NNN | none]**
  - **File**: `path:line` | `path` | `multiple: path1, path2` | `SPEC.md#R-NNN`
    | `none (missing: path)`
  - **Concern**: [concern]
  - **Evidence**: [evidence]

## Observations

[Omit the section when none apply]

- [note—no verdict impact. Cite the exact failed gate or exclusion basis per
  `references/defect-judgment-guide.md` on every relegated `R-NNN` miss or harm
  candidate]
```

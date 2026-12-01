```md
# SPEC: [workstream—goal title]

## Goal

[What the workstream accomplishes and why]

- **Success criteria**: [Measurable completion signal]

## Requirements

- **R-001**: [Required outcome, contract, constraint, or decision—a decision
  cites its source]
- **R-002**: [Additional requirement, if applicable]

## Testing strategy

- **Approach**: [unit | integration | e2e | programmatic seam | automated
  inspection | prose reading | recorded measurement—the cheapest proving each
  requirement, following `verification-guide.md`]
- **Mapping**:
  - `R-001`: [proving rung, prose reading, or durable recording—plus runnable
    command when applicable]
- **Expected behavior**: [What succeeds under valid inputs]
- **Failure modes**: [What fails, errors, or rejects—if applicable]
- **Edge cases**: [Boundary, empty, nil, or zero-value conditions—if applicable]
- **Exclusions**: [What to skip—if applicable]

## Out of scope

- [Excluded item—reason]
- [Outcome lacking practical automated evidence, a confirmed observable
  discriminator, or settled premise evidence—residual risk, with worst case for
  unmeasured gains, costs, model behaviors, or host behaviors]
- Git repository management and release deployments—SPAE governs verified local
  source and test modifications only

## Assumptions

[`None` when absent]

- [Constraining assumption]

## Guidance

[Advisory—binds nothing; `None` when absent; omit any absent kind]

- **R-001**:
  - **Pattern**: [`path:line` (`symbol`)—existing exemplar to mirror]
  - **Solution**: [Recommended solution sketch naming key sites and steps]
  - **Avoid**: [Tempting wrong approach—its defect]
  - **Tests**: [Test file to extend, fixtures to reuse, notable cases]
```

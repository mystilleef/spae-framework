```md
# SPEC: [workstream—goal title]

## Origin

[Fixed—`Draft` writes it once, and every revision copies it verbatim. Records
the request and start state; binding sections carry each item's disposition]

- **Request**: [The proposal or task goal, quoted]
- **Settled items**: [Decisions, rejected alternatives, accepted limits, and
  explicit exclusions, quoted—`None` when absent]
- **Inputs**: [Realistic input sources the request names, quoted—`None` when
  absent]
- **Baseline**: [`git rev-parse HEAD` commit at start—`none` without git or a
  commit]
- **Dirty at start**: [Paths `git status --porcelain` lists at start—`None` when
  clean or without git]

## Goal

[Binding—what the workstream accomplishes and why]

- **Success criteria**: [Measurable completion signal]

## Requirements

[Binding—`Draft` fixes the set. A revision narrows, corrects, or retires a line,
never adding or renumbering one]

- **R-001**: [Required outcome, contract, constraint, or decision—a decision
  cites its source]
- **R-002**: [Additional requirement, if applicable]

## Testing strategy

[Binding]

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

[Binding]

- [Excluded item—reason]
- [Outcome lacking practical automated evidence, a confirmed observable
  discriminator, or settled premise evidence—residual risk, with worst case for
  unmeasured gains, costs, model behaviors, or host behaviors]
- Git repository management and release deployments—SPAE governs verified local
  source and test modifications only

## Assumptions

[Binding—`None` when absent]

- [Constraining assumption]

## Revision focus

[Directive—revisions alone; omit on `Draft`. Directs the next plan, states no
requirement, and never enters a verdict]

- **F-001**: [Target—an `R-NNN` to meet as written, an amended line to meet and
  prove as amended, a retired line's leftovers to remove, or the outcome a
  broken behavior, integrity site, or failing check needs]
  - **Evidence**: [Actual result plus reproducible evidence—`path:line`, and the
    realistic trigger, causal chain to the earliest defect, and sibling sites
    where behavior applies]

## Guidance

[Advisory—binds nothing; keyed by `R-NNN` on `Draft`, `F-NNN` on a revision;
`None` when absent; omit any absent kind]

- **[R-001 | F-001]**:
  - **Pattern**: [`path:line` (`symbol`)—existing exemplar to mirror]
  - **Solution**: [Recommended solution sketch naming key sites and steps]
  - **Avoid**: [Tempting wrong approach—its defect]
  - **Tests**: [Test file to extend, fixtures to reuse, notable cases]
```

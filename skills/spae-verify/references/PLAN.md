````md
# PLAN: [workstream—goal title]

## Goal

[Clear explanation of what the change accomplishes and why]

- **Success criteria**: [Measurable success criteria]

## Assumptions

- **Assumption**: [`SPEC.md` or planning assumption—`None` when absent]
- **Out of scope**: [`SPEC.md` or plan excluded item—note: git staging, commits,
  tags, and releases lie strictly outside the plan]

## Task graph

```mermaid
flowchart TD
  T01[T-001] --> T02[T-002]
```

- T-001: [title]
- T-002: [title] (depends on T-001)

## Tasks

### T-001: [Task title]

- **Dependencies**: [none | T-00N, T-00M]
- **Satisfies**: [Every `SPEC.md` ID its Acceptance implements—`F-NNN`s when
  `SPEC.md` holds `## Revision focus`, else `R-NNN`s—for example R-001, R-003 |
  none (enabling task, see Context)]
- **Intent**: [One line: the goal this task serves and why it matters]
- **Context**: [Entry-point paths, revision-focus evidence, bounding `SPEC.md`
  or plan `Assumptions`, admitted enabling kind and rationale when `Satisfies`
  reads `none`, plus facts a fresh agent can't derive, including facts surfaced
  only while planning this task]
  - [Task-bound exclusion: settled rejection, residual risk, members a closed
    line leaves unnamed, or a plan-added claim or distinction the premise or
    observability test cut, bounding this task's outcomes—if applicable]
- **Scope**:
  - [Change surface—module, behavior, or contract—including direct dependents
    the change breaks; never an edit list]
  - [Non-obvious off-limits area—if applicable]
- **Acceptance**:
  - [Observable outcome or contract under valid inputs—or per-kind enabling
    `Acceptance` when `Satisfies` reads `none`: structural and availability
    assurances (tooling setup), observable contract behaviors (shared foundation
    or contract), or cross-slice outcomes (integration/e2e test gate)]
  - [Preserved behavior at risk—baseline behavior or met `R-NNN`—if applicable]
  - [Failure mode or edge case—if a `Satisfies` line names it, or a branch,
    error path, or boundary the task's own change adds]
- **Verification**:
  - `[project command or existing test target]`—[outcomes it proves]
  - `[build or lint command]`—[outcomes it proves]
- **Guidance** (advisory—omit when obvious; omit any absent kind):
  - **Pattern**: [`path:line` (`symbol`)—existing exemplar to mirror]
  - **Solution**: [Recommended solution sketch naming key sites and steps]
  - **Avoid**: [Tempting wrong approach—its defect]
  - **Tests**: [Test file to extend, fixtures to reuse, notable cases]

## Risk notes

- [Risk or data loss potential]
- [Residual risk carried from `SPEC.md`, or cut from a plan-added line by
  closure, premise, or observability bounds—state worst case for unmeasured
  gains, costs, model behaviors, or host behaviors]
````

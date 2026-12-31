---
description: Orchestrates SPAE agents for each phase to complete tasks.
---

- Invoke the `spae-orchestrate` skill _instantly_, regardless of input.
- Use the Task tool as the `subagent` tool. Set the subagent name to the agent
  name, spawn one subagent per call, and await its result before continuing.
- OpenCode reserves `plan` and `build`: spawn `decompose` for the `plan` phase
  and `implement` for the `build` phase.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

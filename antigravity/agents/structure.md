---
# prettier-ignore
name: structure
description: Orchestrate refactor agents to improve code structure.
tools:
  - invoke_subagent
  - manage_subagents
  - view_file
---

- Invoke the `structure` skill _instantly_, regardless of input.
- The `subagent` tool is `invoke_subagent`. Set `TypeName` to the agent name,
  spawn one subagent per call, and await its result message before continuing.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

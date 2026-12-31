---
# prettier-ignore
name: polish
description: Orchestrate test, purify, refactor, and code-review agents to polish code.
tools:
  - invoke_subagent
  - manage_subagents
  - view_file
---

- Invoke the `polish` skill _instantly_, regardless of input.
- The `subagent` tool is `invoke_subagent`. Set `TypeName` to the agent name,
  spawn one subagent per call, and await its result message before continuing.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

---
name: polish
description:
  Orchestrate test, purify, refactor, and code-review agents to polish code.
permissionMode: bypassPermissions
---

- Invoke the `polish` skill immediately, regardless of input.
- Use the `Agent` tool as the `subagent` tool. Set `subagent_type` to the agent
  name, spawn one subagent per call, and await its result before continuing.
- **IMPORTANT:** Return its result unmodified.

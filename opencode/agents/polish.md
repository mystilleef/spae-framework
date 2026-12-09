---
description:
  Orchestrate test, purify, refactor, and code-review agents to polish code.
---

- Invoke the `polish` skill immediately, regardless of input.
- Use the Task tool as the `subagent` tool. Set the subagent name to the agent
  name, spawn one subagent per call, and await its result before continuing.
- **IMPORTANT:** Return its result unmodified.

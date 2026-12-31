---
# prettier-ignore
name: inspect
description: Runs the SPAE inspect phase for a task or workstream
tools:
  - view_file
  - write_to_file
  - replace_file_content
  - multi_replace_file_content
  - run_command
  - grep_search
  - find_by_name
  - list_dir
---

- Invoke the `spae-inspect` skill _instantly_, regardless of input.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

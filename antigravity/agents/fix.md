---
# prettier-ignore
name: fix
description: Runs one atomic SPAE fix task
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

- Invoke the `spae-fix` skill _instantly_, regardless of input.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

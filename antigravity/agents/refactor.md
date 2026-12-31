---
# prettier-ignore
name: refactor
description: Refactor changes to the project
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

- Invoke the `refactor` skill _instantly_, regardless of input.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

---
# prettier-ignore
name: troubleshoot
description: Diagnose issues into a fix-ready report using the troubleshoot skill
tools:
  - view_file
  - write_to_file
  - replace_file_content
  - multi_replace_file_content
  - run_command
  - grep_search
  - find_by_name
  - list_dir
  - search_web
  - read_url_content
---

- Invoke the `troubleshoot` skill _instantly_, regardless of input.
- **IMPORTANT:** Return its result unmodified to prevent orchestration failures.

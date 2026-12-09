---
name: polish
description: >-
  Orchestrates test, purify, refactor, and code-review agents sequentially for
  post-implementation coverage, cleanup, and review. Use when polishing code
  after implementation completes.
user-invocable: false
argument-hint: "[optional: files or focus area]"
---

# Polish

## When to use

- The user wants autonomous post-implementation coverage, cleanup, and review
  using the `test`, `purify`, `refactor`, and `code-review` agents.

## Goal

- Run `test`, `purify`, `refactor`, and `code-review` subagents sequentially to
  close coverage gaps, clean target code, and surface remaining issues without
  applying review fixes.

## Input

- Accept an optional argument (files, folders, or focus area).

## Workflow

Halt on any **Halt conditions** entry after every spawn.

1. **Testing Loop**:
   - Spawn a `test` subagent with the optional argument, then await its result.
   - `Improved`: repeat step 1.
   - `No Gaps`: proceed to step 2.
2. **Purification Loop**:
   - Spawn a `purify` subagent with the optional argument, then await its
     result.
   - `Complete`: repeat step 2.
   - `No Changes`: proceed to step 3.
3. **Refactoring Loop**:
   - Spawn a `refactor` subagent with the optional argument, then await its
     result.
   - `Complete`: repeat step 3.
   - `No Changes`: proceed to step 4.
4. **Review Loop**:
   - Spawn a `code-review` subagent with the optional argument, then await its
     result.
   - `Issues Found`: repeat step 4.
   - `No New Issues` or `No Issues`: proceed to step 5.
5. **Report**: emit the result per **Result directives**:
   - `Result`: `Completed` when the workflow reaches **Report** without a halt,
     `Halted` when a subagent reports `Failed`, `Failed` on any other **Halt
     conditions** entry.
   - `Verdict`: the final `code-review` subagent result's verdict, omitted
     except on `Completed`.

## Directives

- **Spawn first**: open with the subagent tool and skip all preflight—context
  gathering, environment discovery, path checks, guide or knowledge-base reads,
  and plan reviews.
- Prompt each subagent with the argument verbatim, or `No arguments` without
  one:
  - Never read, list, or expand file-path arguments.
  - Add no context, summaries, or instructions, since each subagent gathers its
    own.
- Route from each subagent's `Result` value alone.
- Re-spawn the same subagent once, with the same argument, on a result missing
  or matching neither that step's literals nor `Failed`, then route from the
  replacement's result and list the retry under `Findings`.
- Limit spawns to the subagents the workflow names.
- **IMPORTANT:** Return the result to the caller.

## Constraints

- Limit tool calls to the subagent tool, running nothing else—no file reads,
  writes, listings, searches, shell or git commands, skill activation, or user
  prompts.
- Never run subagents in parallel or concurrently.
- **Halt conditions**: halt at once and report per **Report**, listing the
  diagnostic under `Findings`:
  - A subagent `Failed` result.
  - A replacement subagent result missing or matching neither that step's
    literals nor `Failed`.
  - A process failure (crash, timeout, `AgentError`).

## Verification

- Subagents ran one at a time, in workflow order.
- Each loop advanced on its exit literal alone (`No Gaps` for `test`,
  `No Changes` for `purify` and `refactor`, `No New Issues` or `No Issues` for
  `code-review`), or ended on a halt.
- Every run, _halted or not_, ended in **Report**.
- Every tool call spawned a subagent.

## Result directives

- **Minimum** words. **Maximum** signal.
- Keep prose terse while ensuring clarity.
- Optimize prose for agent, token, and context efficiency.
- Split actions, findings, resolutions, and summaries into terse bullet points.
- Use lists and sub-lists for long sentences and dense paragraphs.
- **Result contract**: orchestrating agents parse `Result`, so a missing,
  altered, or inconsistent result breaks orchestration.
- End every run—completion, short-circuit, mid-run stop, or halt—with the result
  template as the final message, never on progress narration.
- Set `Result` to a single template literal, verbatim. Report a mid-run stop or
  halt lacking its own literal as `Failed`, with the reason under `Findings`.
- Omit `Resolutions` when absent, and `Verdict` except on `Completed`.
- Emit the result template as live markdown—never in a code fence.
- Output nothing outside the template.

### Result template

<!-- prettier-ignore-start -->
```md
### Execution Summary

- **Actions**:
  - [Terse list of actions from spawned subagents]
- **Files**:
  - [Terse list of files from spawned subagent results]
- **Findings**:
  - [Terse, deduplicated list of findings from spawned subagents]
- **Resolutions**:
  - [Terse, deduplicated list of recommended fixes from `code-review` subagents, when present]
- **Summary**:
  - [Terse list of summary from spawned subagents]

> **Polish Status** • `[scope]`
> **Result**: [Completed | Halted | Failed]
> **Verdict**: [Request Changes | Comment | Approve]  _(on `Completed` only)_
> **Impact**: [Terse impact statement]
```
<!-- prettier-ignore-end -->

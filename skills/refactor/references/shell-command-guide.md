# Shell command guide

## Directives

- Redirect `stderr` solely with the correct forms in the redirect syntax
  table.
- Capture output to a file, per the output capture pattern. **Never** pipe
  through `head`, `tail`, or `grep`—in non-`TTY` mode, both sides block
  waiting for `EOF` that never arrives. For unavoidable pipes, follow
  [Pipelines](#pipelines-unavoidable-only).
- Wrap all commands that spawn processes or produce output with
  `timeout -k 5 N`, per the timeout defaults table.
  - `timeout` moves the command into its own process group, so harnesses
    that signal only their shell's group miss it until `N` expires.
  - `-k 5`—escalates to `SIGKILL` when the command survives `SIGTERM`
    for 5 seconds.
  - Never pass `--foreground`—on expiry it signals only the direct
    child, orphaning grandchildren (for example, the real `bun` behind a
    Volta shim).
- Redirect `stdin` from `/dev/null` (`< /dev/null`) on all
  non-interactive commands.
- Some tools open `/dev/tty` for credentials, bypassing `< /dev/null`—
  suppress with the tool's non-interactive flag or credential
  environment variable.
- Set `CI=true NO_COLOR=1 PAGER=cat TERM=dumb` before invoking test
  runners, build tools, and installers.
- Pass flags per tool docs to exit cleanly: end descendant processes,
  turn off watch mode, set per-step timeouts.
- Never run watch modes (`--watch`) or dev servers in non-interactive
  shells—they never exit, and `CI=true` doesn't turn them off (for
  example, `bun --watch`, `bun test --watch`).
- Write every command self-contained—no environment variables, shell
  options, or state carry over from prior invocations.

## Reference

### Redirect syntax

| Correct             | Wrong           |
| :------------------ | :-------------- |
| `cmd > file 2>&1`   | `cmd &> file`   |
| `cmd 2>&1`          | `cmd 2&>1`      |
| `cmd 2>&1 \| other` | `cmd \|& other` |
| `cmd 2>/dev/null`   | —               |

### Timeout defaults

| Type       | Seconds              |
| :--------- | :------------------- |
| Tests      | 60                   |
| Builds     | 120                  |
| Installs   | 120                  |
| End-to-end | 300                  |
| Composite  | Sum of chained steps |
| Other      | 60                   |

- Composite—one script chaining steps (for example, lint, build,
  and test). Read its definition to find them.
- Durations stated in project docs override these defaults.
- Set the harness's own limit higher than `N`, or run in the background—
  otherwise the harness gives up before `timeout` fires.

`timeout` exits with code `124` on expiry, or `137` when `-k` escalates
to `SIGKILL`—distinguishes a timeout from a real process failure.
On either code, inspect the output:

- Steady progress—raise `N`.
- Stalled output—diagnose the freeze.

### Non-interactive environment variables

| Variable     | Effect                                            |
| :----------- | :------------------------------------------------ |
| `CI=true`    | Disables prompts, progress bars, some watch modes |
| `NO_COLOR=1` | Strips `ANSI` codes                               |
| `TERM=dumb`  | Signals non-interactive terminal                  |
| `PAGER=cat`  | Suppresses pager (for example, `less`) on output  |

## Output capture pattern

Forbidden—blocks on `EOF` in non-`TTY` mode:

```sh
cmd 2>&1 | head -n 20
cmd | grep pattern
```

Approved:

```sh
out=$(mktemp)
trap 'rm -f "${out}"' EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
CI=true NO_COLOR=1 PAGER=cat TERM=dumb timeout -k 5 60 cmd < /dev/null > "${out}" 2>&1
status=$?
tail -n 40 "${out}"
exit "${status}"
```

- `< /dev/null`—prevents tools from blocking on `stdin`
- `trap`—removes `${out}` once on any exit, turning `SIGINT` and
  `SIGTERM` into exits
- `tail -n 40` reads from a file—safe, since pipes block and files don't

## Pipelines (unavoidable only)

Turn off buffering so consumers receive lines as they arrive:

```sh
CI=true NO_COLOR=1 PAGER=cat TERM=dumb timeout -k 5 60 stdbuf -oL cmd < /dev/null 2>&1 | grep -m 10 -E 'error|fail'
```

- `stdbuf -oL`—`GNU/Linux` `coreutils`, or `unbuffer` on `macOS/BSD`
- `2>&1` before the pipe—`stdbuf -oL` covers both streams
- `grep -m N`—exits after N matches, preventing consumer from blocking

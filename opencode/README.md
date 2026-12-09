# State-persistent atomic execution (`SPAE`) for `OpenCode`

Agent definitions and the `/run` command for the
[`OpenCode`](https://opencode.ai) harness.

## Installation

From the repository root, `./install.sh opencode` installs the files this page
documents (see [Installation](../README.md#installation)). On `Windows`, the
script runs only under `WSL`.

### Manual installation

Manual steps follow as fallback.

Copy skills to `~/.agents/skills/`:

```sh
cp -r ../skills/* ~/.agents/skills/
```

Copy agents to `~/.config/opencode/agents/`:

```sh
cp -r agents/* ~/.config/opencode/agents/
```

Copy the `/run` command to `~/.config/opencode/commands/`:

```sh
cp -r commands/* ~/.config/opencode/commands/
```

Requires `OpenCode` with subagent support.

## Usage

Invoke any agent with `/run` `<agent> [argument]`. Only `spec` takes an
argument—a description of the task. `decompose` and `implement` replace `plan`
and `build` because `OpenCode` reserves those names for its native agents.

> **Breaking change**: `prepare` now names the orchestration agent, matching
> other harnesses. Use `decompose` for the plan phase.

| Agent       | Invocation                  |
| ----------- | --------------------------- |
| `spec`      | `/run` `spec <requirement>` |
| `decompose` | `/run` `decompose`          |
| `inspect`   | `/run` `inspect`            |
| `implement` | `/run` `implement`          |
| `check`     | `/run` `check`              |
| `fix`       | `/run` `fix`                |
| `verify`    | `/run` `verify`             |

## Agents

| Agent          | Purpose                                           |
| -------------- | ------------------------------------------------- |
| `spec`         | Gather context and write `SPEC.md`                |
| `decompose`    | Decompose `SPEC.md` into an atomic task graph     |
| `inspect`      | Perform gap analysis and optimize `PLAN.md`       |
| `implement`    | Execute one atomic task from `PLAN.md`            |
| `check`        | Gate completed task against `PLAN.md`             |
| `fix`          | Close gaps identified in `FIX.md`                 |
| `verify`       | Verify implementation against `SPEC.md`           |
| `test`         | Fill test coverage gaps                           |
| `purify`       | Simplify and optimize code                        |
| `refactor`     | Improve structure and clarity                     |
| `code-review`  | Review for correctness and style                  |
| `document`     | Document code                                     |
| `commit`       | Stage and commit the implementation               |
| `work`         | Run ad-hoc tasks in an isolated session           |
| `query`        | Answer questions or research without side effects |
| `troubleshoot` | Diagnose issues into a fix-ready report           |

## Orchestration agents

These agents require nested subagent support. Orchestration on `OpenCode`
remains untested. They spawn `decompose` and `implement` for the `plan` and
`build` phases.

| Agent         | Purpose                                                          |
| ------------- | ---------------------------------------------------------------- |
| `orchestrate` | Run all `SPAE` phases autonomously from current state            |
| `prepare`     | Run preparatory phases only—run spec, plan, inspect              |
| `spawn`       | Run build phase—cycles build, check, and fix per task            |
| `coverage`    | Spawn test agents to address code coverage gaps                  |
| `clean`       | Run `purify` then `refactor` agents sequentially                 |
| `purity`      | Spawn `purify` agents to optimize and simplify code              |
| `structure`   | Spawn `refactor` agents to improve code structure                |
| `review`      | Spawn `code-review` agents until no new issues                   |
| `polish`      | Run `test`, `purify`, `refactor`, and `code-review` sequentially |

## Proposal skill

`proposal` ships as a skill, not an agent. It optionally drafts
`<slug>-proposal.md` for `spec`, `orchestrate`, or `prepare`. Settle
requirements with an agent, then have it use the skill, or ask an agent to use
the skill on a stated requirement. See
[Proposal](../README.md#proposal-optional).

See the [top-level README](../README.md) for the full workflow.

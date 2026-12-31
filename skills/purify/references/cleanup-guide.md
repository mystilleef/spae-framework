# Cleanup guide

## Purpose

Enforce a zero-self-footprint standard: every code-mutating task removes the
artifacts it introduces and no longer needs before finishing, so none accumulate
across task cycles.

## Scope—task diff

- Limit audits to files and lines this task introduces or modifies against its
  pre-task baseline.
- Treat pre-existing uncommitted files and modifications as external baseline.
- Never remove, rewrite, or improve pre-existing code or _untracked_ files
  outside this task's diff, even inside a file the task edits.

## Self-cleanup checklist

Audit for artifacts this task introduces:

- Debug output in production code: `console.*`, `print`, `debugger`, or similar.
- Files outside the task's declared scope, serving no acceptance criterion.
- Dead code: unused imports, variables, or functions an abandoned approach
  leaves behind.
- Commented-out code blocks.
- Superseded or duplicate files, such as an old file left beside its renamed
  successor.
- Dependencies never imported.
- Stray build or cache output in the tree—uncommitted, _untracked_.

## Baseline capture command

Run before the first edit to snapshot the pre-task working tree—tracked and
non-ignored untracked files—through a throwaway index, without staging or
workspace pollution. Record the printed tree ID as `base_tree`:

```sh
tmp=$(mktemp -d)
GIT_INDEX_FILE="${tmp}/index" git add -A &&
  GIT_INDEX_FILE="${tmp}/index" git write-tree
rm -rf "${tmp}"
```

Point `GIT_INDEX_FILE` at a path that doesn't exist yet: `git` rejects an empty
file, such as `mktemp` creates, as an index.

In an unversioned project, skip the snapshot and audit these in place of the
diff:

- Each file's content, captured before this task's first edit to it.
- A record of each file this task creates.

## Audit command

Run after the last edit, before finishing: snapshot the post-edit working tree
the same way, then diff `base_tree` against it, scoped to declared task paths:

```sh
tmp=$(mktemp -d)
GIT_INDEX_FILE="${tmp}/index" git add -A &&
  post_tree=$(GIT_INDEX_FILE="${tmp}/index" git write-tree) &&
  git --no-pager diff --no-ext-diff -U0 \
    <base_tree> "${post_tree}" -- <task-scoped-paths>
rm -rf "${tmp}"
```

Compare two snapshots, never `base_tree` against the working tree directly:

- Two snapshots list task-created files as added and omit untouched pre-existing
  untracked files.
- A direct diff omits new untracked files and reports pre-existing ones as
  deleted.

To catch orphan files and stray output outside declared paths, repeat the
snapshot comparison with `--name-status` in place of `-U0` and no path filter.
Before removing a listed file, confirm this task created it: concurrent work
also appears.

Without a baseline snapshot (for example, in a non-mutating review), scope
checks strictly to declared task paths. Pair the tracked diff with scoped
_untracked_-file discovery so new task files never vanish from review:

```sh
git --no-pager diff --no-ext-diff -U0 -- <task-scoped-paths>
git --no-pager ls-files --others --exclude-standard -- <task-scoped-paths>
```

Match diff context to the review:

- **Line-level cleanup scanning**: use `-U0`.
- **Code, integrity, or causal-chain review**: omit `-U0` and read surrounding
  source alongside each listed _untracked_ file.

Audit limits:

- Never flag orphan files from un-scoped `git status`, `git ls-files`, or
  working-tree `git diff`: without a baseline, they mix in pre-existing changes.
- Never stage files or alter repository commit history with baseline, diff, or
  file-listing commands.

## Acting on findings

- **With edit authority**: remove every artifact the audit finds before
  finishing, then rerun the audit.
- **Without edit authority**: limit reported gaps to checklist artifacts the
  task's own diff introduces and leaves behind within its declared scope. Never
  flag pre-existing uncommitted files outside that scope.

## Verification

- At completion, the task diff against the pre-task baseline carries no artifact
  from the Self-cleanup checklist.
- Pre-existing uncommitted files outside task scope remain unmodified.

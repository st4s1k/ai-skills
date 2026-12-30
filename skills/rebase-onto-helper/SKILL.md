---
name: rebase-onto-helper
description: 'Use for git rebase --onto, soft-reset recovery, moving single commits between bases without --hard: "rebase X onto Y", "move my commit", "fix the wrong base", "recover from amend", "force-push after rebase", dropping commits, rewinding with changes kept, or untangling a confusing reflog.'
allowed-tools: Bash(git rebase *) Bash(git reset *) Bash(git commit *) Bash(git checkout *) Bash(git log *) Bash(git reflog *) Bash(git status *) Bash(git show *) Bash(git diff *) Bash(git branch *) Bash(git push *) Bash(git stash *) Bash(git rm *)
---

## Current state

Before rewriting history, check:
- `git branch --show-current`
- `git log --oneline -10`
- `git reflog | head -10`
- `git status --short`

## `--onto` syntax

```bash
git rebase --onto <new-base> <old-base> [<branch>]
```

Replays commits between `<old-base>` (exclusive) and `<branch>` tip onto `<new-base>`.

## Common scenarios

### Move a single commit between bases

Branch has `OLD_BASE — X — MY_COMMIT` and you want `NEW_BASE — MY_COMMIT`:

```bash
git rebase --onto NEW_BASE MY_COMMIT^
```

### Drop unrelated commits before yours

Branch has unrelated commits between the desired base and your work — drop them:

```bash
git rebase --onto <desired-base> <your-commit>^ <branch>
```

### Move your commit to a different parent entirely (cherry-pick alternative)

When the parent chain is wrong but the tree is right (for example after an accidental amend on the wrong base):

1. `git reset --soft <correct-target>` — moves branch ref, leaves working tree intact, surfaces the delta as staged.
2. `git commit --amend --no-edit` — re-applies the staged delta onto the correct target.

Avoids `rebase --onto` conflict noise.

### Restack dependent branches after amending a lower branch

When stacking one-commit branches (`feature/ABC-101` ← `feature/ABC-102` ← `feature/ABC-103`), amending a lower
commit orphans everything above it. For each branch above the amended one, bottom up, replay its commit onto the new
tip below:

```bash
# amended feature/ABC-101; ABC-102 and ABC-103 still sit on the old ABC-101 tip
git rebase --onto feature/ABC-101 feature/ABC-102^ feature/ABC-102
git rebase --onto feature/ABC-102 feature/ABC-103^ feature/ABC-103
```

`<branch>^` works when each branch is one commit ahead of its base (for multi-commit branches, pass the old parent SHA).
Verify the resulting diff with `git range-diff` before force-pushing with `--force-with-lease=<branch>:<old-sha>`.
Remember the trap: **`git rebase --onto ... <branch>` leaves you checked out on the last `<branch>` argument**, not
where you started.

## Recovery patterns

- **Wrong-base amend** (`HEAD` amended the wrong commit): `git reset --soft <correct-target>` then `git commit --amend --no-edit`.
- **Lost commit after a bad rebase**: check `git reflog` — the original SHA stays reachable for ~30 days. Recover with `git reset --soft <sha>`.
- **Unexpected `reset: moving to HEAD^` in reflog**: often an intentional soft reset (`git reset --soft HEAD^` / `grssh`), not corruption. Inspect intent before "fixing".

## Prefer `--soft` over `--hard`

When rewinding:

- `git reset --soft` preserves work as staged changes instead of destroying uncommitted edits.
- Re-commit or re-amend onto the right target.
- For history rewriting, use `git rebase --onto` and `--force-with-lease` rather than `--hard` and `--force`.

---
name: patch-commits
description: >-
  Fold a fix into an earlier commit on the current branch with git commit
  --fixup and rebase --autosquash, or squash a sequential run at the tip
  with git reset --soft. Use during ongoing work when a change belongs in
  an earlier unmerged commit.
---

# Patch commits

Two ways to change commits that are already on your branch, depending on where they sit.

## Guardrails

- Rewrite commits only on your own unmerged branch. Never rewrite the default branch.
- Never rewrite commits that other people have already pulled.
- If the branch is already on the remote, ask before you update it. Then push with `git push --force-with-lease` only, and only to that branch. Never use `--force`.

## A commit earlier than HEAD~1, or several non-sequential commits

Make a fix commit for each target and let rebase fold it in.

```sh
git add <changes>
git commit --fixup=<target-sha>
git rebase --autosquash <target-sha>~1
```

The fixup commit moves to just after its target and is folded into it. Commits after the target keep their own structure and are replayed on top.

- Several targets: make one `--fixup` commit per target, then rebase once from the earliest target's parent.
- Non-interactive: since Git 2.44, `--autosquash` works without `-i`. On older Git, use `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>`.

## A sequential run of commits at the tip of the branch

If nothing after the run needs its own structure, reset to the start of the run and commit once.

```sh
git reset --soft <first-in-run>~1
git commit -m "<message>"
```

`git reset --soft` keeps the run's changes staged. Use `--mixed` if you want them unstaged. Apply any extra changes before you commit.

If other work is in progress, stash it first with `git stash push -u -m "<tag>"`. After the new commit, find that entry with `git stash list`, apply it by SHA, then drop it. Don't use a bare `git stash pop`. A shared stash stack can hold other entries.

## Checks after either

Record the current tip before you rewrite. `git diff <old-tip> HEAD` should show only the intended change. Run the test suite at each rewritten commit, not just the tip.

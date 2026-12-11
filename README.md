---
title: "Git Training"
author: "Antoine Auger-Maroun"
date: "December 10, 2026"
---

## 1. Squashing

1. Select the branch `exercise/squash`

2. Squash the latest commit into the one below

3. Review the combined commit message, which includes the messages from both commits.

4. Squash all commits of this branch into a single one

## 2. Fixup

1. Select the branch `exercise/fixup`

2. Squash the latest commit into the one below

3. Notice that the commit message from the commit being fixed up is discarded.

4. Squash all commits of this branch into a single one

## 3. Rebasing (instead of merging)

1. Switch to `main`, create and commit a change, then switch to your feature branch: `git switch main`, make and commit a change, then run `git switch <feature-branch>`

2. Rebase it onto the updated base branch: `git rebase main`

3. If there are conflicts, resolve them, stage the changes, and run `git rebase --continue`. Use `git rebase --abort` to cancel the rebase.

4. Compare the resulting history with a merge: rebasing replays your commits on top of `main`, keeping the history linear; merging creates a merge commit and preserves the branch's original history.

5. Avoid rebasing commits that others have already based work on, since rebasing rewrites commit history.

## 4. Random Challenges

1. Create a commit without running commit hooks or changing files: `git commit --allow-empty --no-verify -m "Practice empty commit"`. Check that the commit appears in `git log`.

2. On a disposable branch with at least three commits, run `git rebase -i HEAD~3`. Reorder two `pick` lines, save, and inspect the new order with `git log --oneline --graph`. Avoid rewriting commits that others already use.

3. Choose a commit from another branch and apply it to your current branch with `git cherry-pick <commit-hash>`. Verify the change and the new commit in `git show` and `git log`.

4. Create a patch for a commit with `git format-patch -1 --stdout <commit-hash> > change.patch`. Switch to another branch and apply it with `git am change.patch`, then inspect the resulting commit. Remove `change.patch` when finished.

test

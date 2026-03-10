---
name: create-branch
description: Switch to the repo's default branch (remote HEAD), abort if there are local changes off-default, fast-forward to latest remote, then create a new branch.
disable-model-invocation: true
allowed-tools: Bash(git *)
---

# /create-branch

Optional argument:
- `<baseBranch>`: create the new branch from `<baseBranch>` instead of the remote default branch.

Goal: ensure the repo is on a clean, up-to-date base branch (default: the remote default branch, usually `main` or `master`), then create a new branch off it.

## Rules

- Use **only** `git` commands.
- If the current branch is **not** the chosen base branch and there are **any** working-tree changes (including untracked files), **abort** and clearly warn.
- When updating, prefer **fast-forward only** (no merge commits, no rebase).
- Create a new branch name that is meaningful when possible; otherwise use a random-ish safe fallback.
- Do not overwrite an existing local branch name.

## Procedure

1. **Verify this is a git repo**

   Run:
   - `git rev-parse --is-inside-work-tree`

   If it fails, stop and explain you must run this inside a git repository.

2. **Determine the base branch name**

    If the user provided `<baseBranch>`, then the base branch is `<baseBranch>`.

    Otherwise, determine the remote default branch (remote HEAD) and use that as the base branch:
    - Try: `git symbolic-ref -q refs/remotes/origin/HEAD`
       - If it prints something like `refs/remotes/origin/main`, then the base branch is `main`.
    - If that fails (no `origin` or no remote HEAD), fall back in this order:
       - If `git show-ref --verify --quiet refs/heads/main` succeeds, the base branch is `main`.
       - Else if `git show-ref --verify --quiet refs/heads/master` succeeds, the base branch is `master`.
       - Else, list local branches with `git branch --list` and ask the user which branch should be treated as base; do **not** guess.

3. **Get the current branch**

   Run:
   - `git branch --show-current`

   If it returns an empty string, you’re in a detached HEAD state; treat that as **not** being on main.

4. **If not on the base branch, ensure the working tree is clean**

   Run:
   - `git status --porcelain`

   If the output is non-empty and you are not already on the base branch:
   - Abort.
   - Warn that there are local changes and switching branches could lose context.
   - Suggest next actions (commit, stash, or discard), but do not perform them.

5. **Switch to the base branch (if needed)**

   If already on the base branch, skip.

    Otherwise:
    - First try: `git switch <baseBranch>`
   - If that fails because the branch doesn’t exist locally, try to create a tracking branch:
       - `git switch -t origin/<baseBranch>`
   - If `origin` doesn’t exist, list remotes with `git remote` and:
     - If there’s exactly one remote, use it.
     - If there are multiple, ask which remote to use.

6. **Pull latest from remote (fast-forward only)**

   Prefer `origin` if present.

   Steps:
   - `git fetch --prune <remote>`
   - `git merge --ff-only <remote>/<baseBranch>`

   If there is no remote configured (`git remote` prints nothing), warn and stop (you can’t pull).

7. **Choose a branch name**

   Prefer a short, meaningful name when there is enough context (e.g. from the user’s request):
   - Use lowercase kebab-case.
   - Keep it concise (roughly 3–8 words), drop filler words.
   - Avoid punctuation other than `-`.

   If there is not enough context to form a meaningful name, use a fallback such as:
   - `wip/<baseBranch>-<shortSHA>`

   Where `<shortSHA>` can be obtained with:
   - `git rev-parse --short HEAD`

   Ensure the name does not already exist locally:
   - `git show-ref --verify --quiet refs/heads/<branchName>`
   - If it exists, add a numeric suffix like `-2`, `-3`, etc. and re-check.

8. **Create and switch to the new branch**

   Run:
   - `git switch -c <branchName>`

9. **Confirm final state**

   Print:
   - `git status -sb`
   - `git log -1 --oneline`

   Then say which branch you’re on, whether it was updated, and the newly created branch name.

---
name: ship-pr
description: Commit local changes, push the current branch, create or update a GitHub PR, then schedule a follow-up check for review comments.
allowed-tools: Bash(git *, gh *)
---

# /ship-pr

Optional argument:
- `<baseBranch>`: use this as the PR base branch and as the “default branch” safety check target (instead of auto-detecting the remote default branch).

Goal: safely ship your current work by committing, pushing, ensuring there’s a PR, and scheduling a follow-up review/comment check.

## Rules

- Use **only** `git` and `gh` commands.
- Never `push --force` (or rewrite history) unless the user explicitly asks.
- If the current branch is the base/default branch, **warn loudly** and require explicit user confirmation before continuing.
- If any step fails (auth, remote, push, PR creation), stop and explain what to fix.

## Procedure

1. **Verify this is a git repo**

   Run:
   - `git rev-parse --is-inside-work-tree`

   If it fails, stop and explain you must run inside a git repository.

2. **Determine the base branch**

   If the user provided `<baseBranch>`, use it.

   Otherwise, detect the remote default branch (remote HEAD):
   - Try: `git symbolic-ref -q refs/remotes/origin/HEAD`
     - If it prints something like `refs/remotes/origin/main`, then base branch is `main`.
   - If that fails, fall back in this order:
     - If `git show-ref --verify --quiet refs/heads/main` succeeds, base branch is `main`.
     - Else if `git show-ref --verify --quiet refs/heads/master` succeeds, base branch is `master`.
     - Else, list local branches with `git branch --list` and ask the user which branch should be treated as base; do **not** guess.

3. **Get the current branch (must not be detached)**

   Run:
   - `git branch --show-current`

   If it returns an empty string, stop and explain you’re in a detached HEAD state.

4. **Warn if currently on the base branch**

   If `currentBranch == baseBranch`:
   - Print a warning that committing/pushing/PRs from the default branch is risky.
   - Ask for confirmation:
     - “Type `continue` to proceed, anything else to abort.”
   - If the user does not type `continue`, stop.
    - If the user continues, proceed with commit + push, but **skip PR creation** (a PR cannot have the same base and head branch).

5. **Confirm GitHub CLI auth and repo access**

   Run:
   - `gh auth status`

   If it fails, stop and instruct the user to run `gh auth login`.

6. **Show status and commit changes (if any)**

   Run:
   - `git status -sb`

   Stage everything (including deletions):
   - `git add -A`

   Check if there’s anything staged:
   - `git diff --cached --quiet || echo "STAGED"`

   If nothing is staged, skip commit and continue.

   If something is staged:
   - Ask the user for a commit message.
   - If they provide an empty message, use a safe fallback like `chore: update`.
   - Commit:
     - `git commit -m "<message>"`

7. **Push the branch to the remote**

   Determine which remote to use:
   - Prefer `origin` if it exists (`git remote | grep -x origin`).
   - Otherwise, if there is exactly one remote, use it.
   - Otherwise, ask the user which remote to use and do not guess.

   Push and set upstream:
   - `git push -u <remote> HEAD`

8. **Create or update the PR**

   If `currentBranch == baseBranch`:
   - Explain that PR creation is skipped because base and head would be the same branch.
   - Skip to step 9.

   First, check if a PR already exists for the current branch:
   - `gh pr view --json number,url,baseRefName,headRefName`

   If that succeeds:
   - Capture the PR number and URL and treat it as “update PR” (the push already updated it).

   If it fails (no PR exists yet):
   - Create a PR using commit messages for title/body:
     - `gh pr create --base <baseBranch> --head <currentBranch> --fill`
   - Capture the created PR URL.

   Print the PR URL.

9. **Final confirmation**

   Print:
   - `git status -sb`
   - `git log -1 --oneline`

   Then state:
   - branch name, whether a commit was created, and PR URL (if any).

10. **Classify change size (small/medium/big)**

   Fetch latest refs so diffing against the base branch is accurate:
   - `git fetch --prune <remote>`

   Compute diff stats against the base branch:
   - `filesChanged=$(git diff --name-only <remote>/<baseBranch>...HEAD | wc -l | tr -d ' ')`
   - `linesChanged=$(git diff --numstat <remote>/<baseBranch>...HEAD | awk '{a=($1~/^[0-9]+$/)?$1:0; d=($2~/^[0-9]+$/)?$2:0; add+=a; del+=d} END{print add+del}')`

   Size rules:
   - **small**: `linesChanged <= 200` AND `filesChanged <= 5`
   - **medium**: `linesChanged <= 800` AND `filesChanged <= 20`
   - **big**: anything larger

   Map to follow-up time:
   - small → **5 minutes**
   - medium → **10 minutes**
   - big → **20 minutes**

11. **Schedule a one-shot follow-up to check review comments**

   Schedule a one-time reminder (do **not** use `/loop` here):

   - Say (verbatim) in the chat:

      - `In <N> minutes, check the PR review status and new comments for <PR URL>, then solve the comments one by one. Run: gh pr view <PR NUMBER> --comments && gh pr view <PR NUMBER> --json reviewDecision --jq '{url:.url, reviewDecision:.reviewDecision}'`

   Where `<N>` is 5/10/20 based on the size classification.

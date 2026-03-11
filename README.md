# dev-workflow

A Claude Code plugin that provides skills for software development workflow, such as creating branches and shipping PRs.

## What it provides

- `create-branch` skill: safely switch to the repo's default branch (remote HEAD), fast-forward to the latest remote, then create a new branch.
- `ship-pr` skill: commit local changes, push the current branch, create or update a PR, then schedule a follow-up check for review comments.

## Installation

### Install from marketplace

In Claude Code:

```bash
/plugins marketplace add vincent178/dev-workflow
```

Then invoke:

- `/create-branch`
- `/ship-pr`

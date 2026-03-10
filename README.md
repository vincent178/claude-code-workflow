# claude-code-workflow (Claude Code plugin)

This repository is a **Claude Code plugin**.

## What it provides

- `create-branch` skill: safely switch to the repo's default branch (remote HEAD), fast-forward to the latest remote, then create a new branch.
- `ship-pr` skill: commit local changes, push the current branch, create or update a PR, then schedule a follow-up check for review comments.

Because this is a plugin, skills are **namespaced**.

The namespace is the plugin `name` from `.claude-plugin/plugin.json`.

## Local development / testing

From the directory that contains this plugin repo:

```bash
claude --plugin-dir .
```

Then in Claude Code, invoke:

- `/git:create-branch`

Optional:
- `/git:create-branch <baseBranch>`

To ship a PR from your current branch:

- `/git:ship-pr`

Optional:
- `/git:ship-pr <baseBranch>`

## Notes

- Plugin manifest: `.claude-plugin/plugin.json`
- Skills live under `skills/<skill-name>/SKILL.md`

If you want a shorter namespace prefix, change the `name` field in `.claude-plugin/plugin.json`.

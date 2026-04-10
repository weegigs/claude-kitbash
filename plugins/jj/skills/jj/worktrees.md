# Git Worktree Interop (Superset)

This repo is **colocated jj+git** — jj uses git as its storage backend and automatically exports bookmarks to git refs. This enables git worktree-based tools like Superset to manage parallel workspaces.

## How It Works

```
jj bookmark → git ref (automatic) → git worktree (Superset creates these)
```

jj auto-exports bookmarks to git refs on every operation. Superset reads those refs and creates git worktrees from them. Each worktree is an isolated directory with its own branch.

## Creating Branches Superset Can See

Superset sees git branches. To make a jj revision visible:

```bash
jj bookmark create feature-x -r @-    # Create bookmark on a commit
# Superset now sees "feature-x" as a branch and can create a workspace from it
```

## Syncing After Worktree Work

If commits are made in a worktree (by an agent or manually), import them back:

```bash
jj git import    # Pull worktree commits into jj's view
```

## Agent Context

- **Main workspace** (`/Users/kevin/Projects/weegigs/ars-militaria/`) — has `.jj/`, use jj commands
- **Superset worktrees** — git-only directories (no `.jj/`), agents there use git commands

An agent can detect which context it's in by checking for `.jj/` in the repo root.

## Allowed Git Commands

The tooling guard whitelists these git commands (everything else is blocked):

| Allowed | Purpose |
|---------|---------|
| `git worktree add/remove/list/prune` | Workspace lifecycle |
| `git branch` (read-only flags) | Branch enumeration |

## Key Constraints

- **jj owns the main workspace** — never use `git add`/`git commit` there
- **Worktrees are disposable** — short-lived, deleted after merging
- **Always import after** — run `jj git import` in the main workspace after worktree work

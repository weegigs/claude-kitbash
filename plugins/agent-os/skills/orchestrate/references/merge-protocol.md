# Merge Protocol

How the master reviews and merges worker output.

## Merge Workflow

```
Worker completes → Master reviews → Merge to main → Cleanup workspace
```

## Pre-Merge Review

Before merging, master validates worker output:

### 1. Check Task Status

```bash
bd show $TASK_ID --json | jq '{status, notes}'
```

Expected: `status: closed`

### 2. Review Changes

```bash
# From main workspace
cd $(jj root)

# View commit history
jj log -r "$TASK_ID@"

# View diff against main
jj diff --from @ --to "$TASK_ID@"
```

### 3. Run Verification

```bash
# In worker workspace
cd ~/.jj-workspaces/$PROJECT/$TASK_ID

# Run standard checks
jj log -r @ --stat  # What changed
# Run project's test command if exists
```

### 4. Assess Quality

| Check | Action if Failed |
|-------|------------------|
| Tests pass | Worker must fix before merge |
| Lint clean | Worker must fix |
| Matches requirements | Worker must revise |
| Code quality acceptable | Master provides feedback, worker revises |

## Merge Execution

Once approved:

```bash
# From main workspace
cd $(jj root)

# Squash worker's changes into main lineage
jj squash --from "$TASK_ID@" -m "Completed $TASK_ID: <summary>"

# Verify merge succeeded
jj log -r @ --stat
```

## Cleanup

After successful merge:

```bash
PROJECT=$(basename $(jj root))
TASK_ID="$1"

# Forget the workspace in jj
jj workspace forget $TASK_ID

# Remove workspace directory
rm -rf ~/.jj-workspaces/$PROJECT/$TASK_ID
```

## Conflict Resolution

If merge produces conflicts:

### 1. Identify Conflicts

```bash
jj status  # Shows conflicted files
jj diff    # Shows conflict markers
```

### 2. Resolve with /conflict-merge

```bash
invoke /conflict-merge
```

### 3. Mark Resolved

```bash
jj resolve --mark <file>
```

### 4. Complete Merge

```bash
jj squash --from "$TASK_ID@" -m "Completed $TASK_ID (conflicts resolved)"
```

## Multi-Worker Merge Order

When merging multiple workers from same batch:

1. **Order by independence**: Merge workers with fewer overlapping files first
2. **Check for conflicts after each**: Resolve before next merge
3. **Run verification between merges**: Catch integration issues early

```bash
# Example: Batch has T1, T2, T3

# Merge first (fewest overlaps)
jj squash --from "T1@" -m "Completed T1"
jj workspace forget T1

# Check state
jj status
invoke /check --quick

# Merge second
jj squash --from "T2@" -m "Completed T2"
# ... resolve if conflicts ...

# Merge third
jj squash --from "T3@" -m "Completed T3"

# Full verification after batch
invoke /check
```

## Failed Merge Recovery

| Scenario | Recovery |
|----------|----------|
| Conflict too complex | Pause, ask user for guidance |
| Worker introduced bugs | Revert with `jj restore`, respawn worker |
| Worker diverged too far | Forget workspace, create fresh worker |

## Merge Checklist

- [ ] Task status is `closed`
- [ ] Worker log shows clean exit
- [ ] Changes match task requirements
- [ ] Tests pass in worker workspace
- [ ] No unintended changes
- [ ] Squash merge executed
- [ ] Workspace cleaned up
- [ ] Batch verification passed (if last in batch)

## Best Practices

1. **Review before merge**: Never auto-merge without inspection
2. **Squash for clarity**: One commit per task, not worker's internal history
3. **Descriptive messages**: Include task ID and summary in commit
4. **Prompt cleanup**: Don't let workspaces accumulate
5. **Verify after batches**: Run `/check` at batch boundaries, not after each merge

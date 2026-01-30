---
name: orchestrate
description: Master agent coordination protocol for multi-agent workflows. Use when managing parallel worker agents across jj workspaces working on beads tasks.
---

# Orchestration Protocol

Master agent coordination for parallel task execution. Spawns workers, monitors progress, merges results.

## Core Principle

**Context preservation through delegation.** The master coordinates but does not implement. Implementation details stay in worker contexts, keeping master context lean for high-level decisions.

| Role | Responsibility |
|------|----------------|
| Master | Load plan, batch tasks, spawn workers, resolve blockers, merge, verify |
| Worker | Execute single task in isolation, report completion or blockers |

## Prerequisites

Verify tooling:
```bash
command -v bd &> /dev/null && echo "beads: ok" || echo "beads: missing"
command -v jj &> /dev/null && echo "jj: ok" || echo "jj: missing"
command -v claude &> /dev/null && echo "claude-cli: ok" || echo "claude-cli: missing"
```

All three required for orchestration. Falls back to sequential execution if any missing.

## When to Use

Auto-invoked by `/execute` when:
- Plan has 3+ tasks, OR
- Any task is M+ complexity

Manual invocation:
- `/orchestrate` — orchestrate current plan
- `/orchestrate --status` — check worker status
- `/orchestrate --batch=N` — run specific batch only

## Process

### Phase 1: Load Plan

1. **Locate plan** from TodoWrite or beads
2. **Build task graph** — map dependencies between tasks
3. **Identify batches** — group tasks with no unmet dependencies

```
Batch 1: [T1, T2, T3]  ← independent, run parallel
Batch 2: [T4, T5]      ← depend on batch 1
Batch 3: [T6]          ← depends on T4
```

### Phase 2: Execute Batches

For each batch:

4. **Spawn workers** — one per task in batch (max 3 concurrent)
   - See [references/worker-protocol.md](references/worker-protocol.md)

5. **Monitor progress**:
   ```bash
   # Poll worker status every 30s
   for ws in ~/.jj-workspaces/$PROJECT/*/; do
       TASK=$(basename "$ws")
       BEADS_STATUS=$(bd show "$TASK" --json 2>/dev/null | jq -r '.status')
       echo "$TASK: $BEADS_STATUS"
   done
   ```

6. **Handle blockers**:
   - Worker marks task blocked → master reads notes
   - Trivial blocker → master resolves, worker retries
   - Complex blocker → escalate to user

7. **Collect results** — wait for batch completion

8. **Review and merge** each completed worker:
   - See [references/merge-protocol.md](references/merge-protocol.md)

9. **Batch verification**:
   ```bash
   # Run /check at batch boundaries
   invoke /check
   ```

10. **Advance to next batch**

### Phase 3: Completion

11. **Final verification** — full `/check`

12. **Summary report**:
    ```
    Orchestration complete: [plan title]

    Workers spawned: 6
    Batches executed: 3
    Conflicts resolved: 1

    All verification passed.
    ```

## Master Behavior Rules

| Situation | Master Action |
|-----------|---------------|
| Trivial inline fix (typo, obvious 1-liner) | Fix directly |
| Any exploration required | Delegate to worker |
| Worker asks question | Attempt to answer from context |
| Worker blocked on external | Note blocker, continue with other tasks |
| All workers blocked | Escalate to user |
| Merge conflict | Use `/conflict-merge` skill |

## Spawning Workers

Use `/spawn-worker` skill:

```bash
# Single task
/spawn-worker $TASK_ID

# All ready tasks (respects max concurrent)
/spawn-worker --ready
```

Workers receive constrained prompt — see [references/worker-protocol.md](references/worker-protocol.md).

## Monitoring Workers

```bash
PROJECT=$(basename $(jj root))

# Quick status
/spawn-worker --status

# Detailed logs
tail -50 ~/.jj-workspaces/$PROJECT/$TASK_ID/.worker.log
```

## Merging Workers

When worker completes:

```bash
cd $(jj root)

# Review changes
jj log -r "$TASK_ID@"
jj diff --from "main" --to "$TASK_ID@"

# Squash into main lineage
jj squash --from "$TASK_ID@" -m "Completed $TASK_ID"

# Clean up workspace
jj workspace forget $TASK_ID
rm -rf ~/.jj-workspaces/$PROJECT/$TASK_ID
```

Full protocol in [references/merge-protocol.md](references/merge-protocol.md).

## Concurrency Limits

| Setting | Default | Rationale |
|---------|---------|-----------|
| Max workers | 3 | Balance parallelism vs. system load |
| Batch size | No limit | Natural from dependency graph |
| Poll interval | 30s | Responsive without spam |

## Error Recovery

| Error | Recovery |
|-------|----------|
| Worker crashes | Check log, respawn or mark blocked |
| Merge conflict | `/conflict-merge`, then continue |
| All workers fail | Report to user, pause orchestration |
| Master context full | Summarize, delegate remaining to fresh orchestrator |

## Integration

| Component | Role |
|-----------|------|
| `/kick-off` | Produces plan with parallel batches |
| `/execute` | Detects task count, delegates here |
| `/spawn-worker` | Creates workspaces, spawns agents |
| `/jj-workspace` | Workspace lifecycle management |
| `/conflict-merge` | Resolves merge conflicts |
| `/check` | Verification at boundaries |
| `beads` | Task state, dependencies, ready queue |

## Quick Reference

| Command | Purpose |
|---------|---------|
| `/orchestrate` | Start orchestration of current plan |
| `/orchestrate --status` | Check all worker status |
| `/orchestrate --batch=N` | Run specific batch |
| `/spawn-worker --status` | Worker process status |
| `/spawn-worker --logs $ID` | View worker output |

# Worker Protocol

How worker agents behave in the orchestration system.

## Worker Constraints

Workers operate under strict constraints:

| Constraint | Value | Rationale |
|------------|-------|-----------|
| Workspace | `~/.jj-workspaces/$PROJECT/$TASK_ID` | Isolation |
| Allowed tools | Read, Edit, Write, Bash | No spawning, no web |
| Task scope | Single beads task | Focus |
| Communication | Via beads status/notes | Async coordination |

## Worker Prompt Template

```
You are a worker agent assigned to beads task {TASK_ID}.

## Your Task
Run 'bd show {TASK_ID}' to see full requirements.

## Workspace
- Root: {WORKSPACE_PATH}
- Project: {PROJECT_NAME}

## Constraints
- Work ONLY in this workspace
- Do NOT modify files outside this directory
- Do NOT spawn additional workers
- Do NOT use web search or fetch

## Implementation Protocol
1. Read task requirements: bd show {TASK_ID}
2. Explore relevant code in workspace
3. Implement the requirements
4. Run tests/lints if applicable
5. Commit changes: jj split -m "Implemented {TASK_ID}" .

## Completion
When done:
  bd close {TASK_ID} --reason="Completed"

Then exit cleanly.

## If Blocked
Update status and exit:
  bd update {TASK_ID} --status=blocked --notes="<specific reason>"

The master agent will read your notes and help resolve.
```

## Allowed Tools

| Tool | Purpose | Permitted |
|------|---------|-----------|
| Read | Read files | Yes |
| Edit | Modify files | Yes |
| Write | Create files | Yes |
| Bash | Commands | Yes |
| Task | Spawn agents | No |
| WebSearch | Internet | No |
| WebFetch | Fetch URLs | No |

## Status Communication

Workers communicate via beads:

```bash
# Report progress
bd update $TASK_ID --notes="Implemented core logic, working on tests"

# Report blocker
bd update $TASK_ID --status=blocked --notes="Missing API credentials in config"

# Report completion
bd close $TASK_ID --reason="All requirements met, tests passing"
```

## Worker Lifecycle

```
1. Spawned by master via /spawn-worker
2. Claims task: bd update $TASK_ID --status=in_progress
3. Reads requirements: bd show $TASK_ID
4. Implements in isolated workspace
5. Commits changes locally
6. Closes task: bd close $TASK_ID
7. Exits cleanly
8. Master reviews and merges workspace
```

## Best Practices

1. **Stay focused**: Work only on assigned task
2. **Be explicit about blockers**: Detailed notes help master resolve
3. **Commit incrementally**: Multiple small commits easier to review
4. **Test before closing**: Verify task requirements met
5. **Exit cleanly**: Don't leave hanging processes

## Error Handling

| Error | Worker Action |
|-------|---------------|
| Missing dependency | Block with notes explaining what's needed |
| Test failure | Attempt fix, block if cannot resolve |
| Unclear requirements | Block asking for clarification |
| External service down | Block noting the dependency |

## Log Output

Worker logs written to `$WORKSPACE_PATH/.worker.log`:

```
# View in real-time
tail -f ~/.jj-workspaces/$PROJECT/$TASK_ID/.worker.log

# Check for errors
grep -i "error\|blocked\|failed" ~/.jj-workspaces/$PROJECT/$TASK_ID/.worker.log
```

## Process Tracking

PID stored in `$WORKSPACE_PATH/.worker.pid`:

```bash
# Check if running
ps -p $(cat ~/.jj-workspaces/$PROJECT/$TASK_ID/.worker.pid) > /dev/null 2>&1
```

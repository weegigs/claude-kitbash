---
name: kick-off
description: Create an execution plan from a requirement, spec, or task. Use when starting new work that needs structured breakdown into tasks.
---

# Workflow Kick-off

Create a detailed execution plan. Does NOT implement — use `/execute` after approval.

## Prerequisites

### Plan Mode

Kick-off requires plan mode. If not active, use the `EnterPlanMode` tool to switch.

### Task Tracking

Detect availability:
```bash
command -v bd &> /dev/null && echo "beads" || echo "todowrite"
```

- **beads available**: Use `bd` commands for full task management
- **beads unavailable**: Use TodoWrite with naming convention (see references)

### Knowledge Base

Detect ByteRover:
```bash
command -v brv &> /dev/null && [ -d ".brv" ] && echo "byterover" || echo "none"
```

- **byterover available**: Query prior knowledge before planning
- **byterover unavailable**: Skip knowledge queries

## Guardrails

- Favor straightforward implementations; add complexity only when required
- Keep plans tightly scoped to requested outcome
- Ask clarifying questions before creating tasks
- All subtasks must be completable in a single session
- Do NOT implement during kick-off

## Process

### Phase 1: Requirement Analysis

1. **Parse input** — identify source type:
   - Free-text description → analyze directly
   - Document reference → read and extract
   - Beads task → `bd show <id>`
   - Spec file → read from `.agent-os/specs/`

2. **Query prior knowledge** (if byterover available):
   ```bash
   brv query "What do we know about <topic>?"
   brv query "Any past issues with <area>?"
   ```
   
   Prior knowledge may reveal lessons learned, architectural decisions, or gotchas. Skip if byterover unavailable.

3. **Explore context** — understand:
   - Related existing code and patterns
   - Dependencies and constraints
   - Similar prior implementations

4. **Inject standards** (if agent-os configured):
   ```
   If .agent-os/standards/ exists:
     Invoke /standards-inject (auto-suggest mode)
   ```

5. **Ask clarifying questions** (3-5 non-obvious):
   - Edge cases, error handling, assumptions
   - Performance, security, backwards compatibility
   - Acceptance criteria and verification approach

### Phase 2: Task Planning

6. **Create parent task**:

   **With beads:**
   ```bash
   bd create --title="<requirement summary>" --type=feature|task|bug --priority=2
   ```

   **Without beads:**
   ```
   Add to TodoWrite: "[EPIC-XXX] <requirement summary>"
   ```

7. **Identify logical breakpoints**:
   - Group into phases (data layer, business logic, UI, etc.)
   - Each phase produces a verifiable, working state
   - Mark critical points requiring code review

8. **Break into atomic subtasks**:
   - Each subtask independently verifiable
   - Include acceptance criteria in description
   - Add dependencies (beads: `bd dep add`, TodoWrite: use ordering)
   - Insert checkpoint tasks at phase boundaries
   - Add final task: "Final checkpoint: Full workflow verification"

9. **Generate execution plan**:
   - Ordered subtask list with checkpoints
   - Files likely modified per phase
   - Testing approach
   - Risks or blockers

### Phase 3: Parallel Decomposition

10. **Analyze task independence**:
    - Which tasks can run simultaneously?
    - Which require outputs from others?
    - Flag tasks needing master coordination (blocking decisions, user input)

11. **Group into parallel batches**:
    - Tasks with no unmet dependencies form a batch
    - Each batch runs concurrently, then next batch starts
    - Maximum 3 workers per batch (system limit)

12. **Document execution plan**:

**Example structure (parallel-aware):**
```
Batch 1 (parallel):
  - [EPIC/1] Add migration
  - [EPIC/2] Implement repository
  → Checkpoint after batch

Batch 2 (parallel):
  - [EPIC/3] Add validation service (depends: 1,2)
  - [EPIC/4] Implement commands (depends: 1,2)
  → Checkpoint after batch

Batch 3 (sequential - master coordination needed):
  - [EPIC/5] Wire up components (depends: 3,4)
  → Final checkpoint
```

**Dependency notation:**
- `depends: X,Y` — blocked until X and Y complete
- `master:` — requires master coordination (not delegated)
- `parallel:` — can run alongside other tasks in same batch

### Phase 4: Handoff

13. **Present plan**:
    - Summary of requirement as understood
    - Task IDs (beads) or TodoWrite items
    - Parallel batch structure
    - Remaining uncertainties

14. **Save to TodoWrite**:
    - Full plan for agent continuity
    - Enables `/execute` to find and resume

15. **On approval**, remind user:
    - Run `/execute` to begin implementation
    - For 3+ tasks: `/orchestrate` will be auto-invoked for parallel execution

## Completion Checklist

- [ ] Parsed input (free-text / document / beads / spec)
- [ ] Queried prior knowledge (if byterover available)
- [ ] Explored codebase context
- [ ] Injected relevant standards (if agent-os configured)
- [ ] Asked 3-5 clarifying questions
- [ ] Created parent task
- [ ] Identified phases and breakpoints
- [ ] Created subtasks with acceptance criteria
- [ ] Added dependencies/ordering
- [ ] Inserted checkpoint tasks
- [ ] Analyzed task independence
- [ ] Grouped into parallel batches
- [ ] Plan summary with batch structure prepared
- [ ] Saved to TodoWrite

## See Also

- `/execute` — Execute the plan after approval (auto-delegates to /orchestrate for 3+ tasks)
- `/orchestrate` — Parallel execution coordination
- `/next` — Find next task when resuming
- `/check` — Verification at checkpoints
- `/standards-inject` — Inject relevant coding standards (agent-os)

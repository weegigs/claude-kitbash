# Claude Kitbash

Shareable Claude Code plugins for code quality and search.

## Plugins

| Plugin | Description |
|--------|-------------|
| `code-quality@kitbash` | Code quality agents, principles, language skills and review commands |
| `search@kitbash` | Search and research skills with date validation guards |

## Installation

```bash
/plugin marketplace add weegigs/claude-kitbash
/plugin install code-quality@kitbash
/plugin install search@kitbash
```

## Requirements

The code-quality review commands use the Codex CLI.

## What's Included

### code-quality Plugin (v1.3.0)

| Component | Purpose |
|-----------|---------|
| `cleaner` agent | Automated code cleanup using @cleaner and @principles skills |
| `/codex-review` | Multi-agent code review via Codex CLI |
| `/codex-spec-review` | Multi-agent spec review via Codex CLI |

**Skills:**

| Skill | Purpose |
|-------|---------|
| `@codex` | Neutral Codex CLI base (jj-native) |
| `@codex-review` | Code review with multi-agent support |
| `@codex-spec-review` | Spec review with multi-agent support |
| `@cleaner` | Code cleaning methodology |
| `@principles` | 12 design principles with Rust/TypeScript examples |
| `@cleaning` | Language-specific patterns (TypeScript, Rust, Tokio, Svelte) |

**Multi-agent reviews** scale by complexity:
- Simple: 1 agent (comprehensive)
- Medium: 2 agents (parallel perspectives)
- Complex: 3 agents (design + safety + quality)

### search Plugin

Search and research skills with guards that check dates in results against the current date.

## Retired plugins

beads, jj, workflow, convex, agent-os, mise, ui-kit, experimental and byterover were removed on 12 December 2026 because nothing used them. They remain in the repository history.

## License

MIT License - Wee Gigs Pty Ltd

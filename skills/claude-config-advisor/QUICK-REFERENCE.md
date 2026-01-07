# Claude Code Configuration Quick Reference

Essential syntax for common configurations. For complete templates, see [CONFIG-TEMPLATES.md](CONFIG-TEMPLATES.md).

## File Locations

| Configuration | Personal (all projects) | Project (shared with team) | Local (just you, this project) |
|---------------|------------------------|---------------------------|-------------------------------|
| Subagents | `~/.claude/agents/*.md` | `.claude/agents/*.md` | — |
| Skills | `~/.claude/skills/*/SKILL.md` | `.claude/skills/*/SKILL.md` | — |
| Settings | `~/.claude/settings.json` | `.claude/settings.json` | `.claude/settings.local.json` |
| Memory | `~/.claude/CLAUDE.md` | `CLAUDE.md` or `.claude/CLAUDE.md` | `CLAUDE.local.md` |

## Subagent Syntax

**File**: `.claude/agents/[name].md`

```markdown
---
name: agent-name-here
description: When to use this agent (Claude reads this to decide)
tools: Read, Edit, Bash, Grep, Glob
model: inherit
---

System prompt content goes here.
Instructions for what the agent should do.
```

**Valid fields**:
| Field | Required | Values |
|-------|----------|--------|
| `name` | Yes | Lowercase letters and hyphens |
| `description` | Yes | Natural language, describes when to use |
| `tools` | No | Comma-separated: Read, Edit, Bash, Grep, Glob, Write, WebFetch, WebSearch, Task |
| `model` | No | `inherit`, `sonnet`, `opus`, `haiku`, or specific model ID |
| `permissionMode` | No | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |
| `skills` | No | Comma-separated skill names to auto-load |

## Skill Syntax

**File**: `.claude/skills/[name]/SKILL.md`

```markdown
---
name: skill-name-here
description: What this skill does and when to use it (max 1024 chars)
allowed-tools: Read, Grep, Glob
model: claude-sonnet-4-20250514
---

Skill instructions go here.
Reference supporting files like [REFERENCE.md](REFERENCE.md).
```

**Valid fields**:
| Field | Required | Values |
|-------|----------|--------|
| `name` | Yes | Lowercase, hyphens, max 64 chars (should match directory name) |
| `description` | Yes | Max 1024 chars, Claude uses this to decide when to apply |
| `allowed-tools` | No | Tools Claude can use without asking when skill is active |
| `model` | No | Specific model to use when skill is active |

## Hook Syntax

**File**: `.claude/settings.json`

```json
{
  "hooks": {
    "EVENT_NAME": [
      {
        "matcher": "TOOL_NAME",
        "hooks": [
          {
            "type": "command",
            "command": "shell command here",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**Valid events**:
| Event | When it fires |
|-------|---------------|
| `PreToolUse` | Before tool executes |
| `PostToolUse` | After tool completes successfully |
| `PermissionRequest` | When permission dialog shown |
| `Stop` | When Claude is about to stop |
| `SessionStart` | At session beginning |
| `SubagentStop` | When a subagent completes |

**Hook types**:
| Type | Purpose |
|------|---------|
| `command` | Run shell command |
| `prompt` | Ask Claude to evaluate (returns JSON decision) |

**Environment variables** (available in command hooks):
- `$TOOL_INPUT_FILE_PATH` — File being operated on
- `$CLAUDE_PROJECT_DIR` — Project directory

## CLAUDE.md Syntax

**File**: `CLAUDE.md` (project root) or `.claude/CLAUDE.md`

```markdown
# Project Name

## Overview
Brief description of the project.

## Key Commands
- `npm run dev` — Start dev server
- `npm test` — Run tests

## Architecture
- Key patterns and conventions

## Conventions
- Code style notes
- Naming conventions

## Off-Limits
- Files or patterns to avoid modifying
```

## Settings.json Structure

**File**: `.claude/settings.json`

```json
{
  "permissions": {
    "allow": ["Bash(npm run:*)"],
    "deny": ["Read(.env)"]
  },
  "hooks": {
    "PostToolUse": [...]
  },
  "env": {
    "VARIABLE_NAME": "value"
  }
}
```

## Common Patterns

### Auto-format TypeScript on Edit
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "if [[ \"$TOOL_INPUT_FILE_PATH\" == *.ts ]]; then npx prettier --write \"$TOOL_INPUT_FILE_PATH\"; fi",
        "timeout": 10
      }]
    }]
  }
}
```

### Simple Debugger Subagent
```markdown
---
name: debugger
description: Debug errors and test failures
tools: Read, Edit, Bash, Grep, Glob
model: inherit
---

You are a debugging specialist. Analyze errors, form hypotheses, test systematically, and fix root causes.
```

### Basic Project CLAUDE.md
```markdown
# [Project Name]

## Commands
- `npm test` — Run tests
- `npm run build` — Build

## Conventions
- [Key convention 1]
- [Key convention 2]
```

## Verification

After creating configuration:

**Subagents**: Ask "What subagents are available?" or check with `/agents`

**Hooks**: Trigger the relevant tool and check if hook fires

**CLAUDE.md**: Start new session, Claude should reference the content

**Skills**: Ask "What skills are available?" — skill should appear if description matches context

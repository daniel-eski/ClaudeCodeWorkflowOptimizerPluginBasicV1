---
description: Get Claude Code configuration recommendations (subagents, hooks, CLAUDE.md, skills) for a task or project workflow.
argument-hint: [workflow type or task description]
allowed-tools: Read, Grep, Glob, Bash(ls:*)
---

# Configuration Advisor Request

The user wants Claude Code configuration recommendations for:

**Context**: $ARGUMENTS

Please activate the claude-config-advisor skill and:

1. Understand the configuration need (workflow type, scope)
2. Check existing configuration (if any)
3. Read CONFIG-TEMPLATES.md for accurate syntax
4. Make specific recommendations with complete file contents
5. Provide implementation steps

**Important**: This is about configuring Claude Code, not about understanding or planning tasks. Focus on:
- Subagent recommendations (when to use, complete file contents)
- Hook recommendations (when to use, complete JSON)
- CLAUDE.md additions (what context to persist)
- Skill recommendations (if recurring capability needed)

Do NOT:
- Restate or clarify the user's task objectives
- Surface assumptions about what the user wants to build
- Propose implementation approaches for their task

If the user needs help understanding their task before configuration, suggest they use /workflow-optimizer:optimize first.

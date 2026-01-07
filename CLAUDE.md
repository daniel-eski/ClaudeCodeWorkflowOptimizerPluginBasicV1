# Workflow Optimizer Plugin

This is a Claude Code plugin containing two complementary skills for optimizing workflows.

## Project Overview

This plugin provides:
1. **prompt-optimizer** — Clarifies objectives and ensures alignment before task execution (platform-agnostic)
2. **claude-config-advisor** — Recommends optimal Claude Code configuration (platform-specific)

These are intentionally separate skills addressing different concerns at different frequencies.

## Key Files

```
├── skills/
│   ├── prompt-optimizer/           # Understanding tasks
│   │   ├── SKILL.md                # Core skill logic
│   │   └── COMPLEXITY-GUIDE.md     # When to use full analysis
│   └── claude-config-advisor/      # Configuring Claude Code
│       ├── SKILL.md                # Core skill logic
│       ├── CONFIG-TEMPLATES.md     # Ready-to-use configurations
│       └── QUICK-REFERENCE.md      # Essential syntax reference
├── commands/
│   ├── optimize.md                 # /workflow-optimizer:optimize
│   └── config-advisor.md           # /workflow-optimizer:config-advisor
├── README.md                       # User documentation
├── PHILOSOPHY.md                   # Design rationale and insights
├── IMPLEMENTATION-PLAN.md          # Detailed design spec
└── TESTS.md                        # Validation criteria
```

## Design Principles

1. **Separation of concerns** — Each skill does one thing well
2. **Platform-agnostic where possible** — prompt-optimizer could work in any LLM context
3. **Bundle missing knowledge** — claude-config-advisor includes syntax Claude doesn't know natively
4. **Progressive disclosure** — Essential info in SKILL.md, details in supporting files

## Critical Insight: The Knowledge Gap

Claude's system prompt tells it how to USE tools (Read, Write, Bash), but NOT how to CONFIGURE Claude Code (skills, subagents, hooks, CLAUDE.md syntax).

This means:
- Claude won't proactively optimize its configuration
- Claude may make syntax errors in config files if relying on memory
- Detailed configuration knowledge must be bundled into skills/context

The `claude-config-advisor` skill addresses this by:
- Including explicit "read templates first" instructions
- Bundling complete, validated configuration templates
- Providing syntax quick reference

## When Modifying This Plugin

### Editing prompt-optimizer
- Keep it platform-agnostic (no Claude Code-specific recommendations)
- It should NEVER recommend subagents, hooks, skills, or CLAUDE.md additions
- It MAY mention that configuration advice is available separately

### Editing claude-config-advisor
- Keep it focused on configuration only (no task planning)
- Always update CONFIG-TEMPLATES.md when adding new patterns
- Ensure syntax matches official Claude Code documentation

### Testing Changes
- Run tests in TESTS.md
- Verify separation of concerns is maintained
- Check that forbidden terms don't appear in wrong skill

## Common Tasks

### Test the plugin locally
```bash
claude --plugin-dir /path/to/this/directory
```

### Install as personal skills (without plugin)
```bash
cp -r skills/prompt-optimizer ~/.claude/skills/
cp -r skills/claude-config-advisor ~/.claude/skills/
```

### Validate structure
```bash
# Check all required files exist
for f in ".claude-plugin/plugin.json" "skills/prompt-optimizer/SKILL.md" "skills/claude-config-advisor/SKILL.md"; do
  [ -f "$f" ] && echo "✓ $f" || echo "✗ $f MISSING"
done
```

## Version History

- **v2.0.0** — Refactored into two separate skills (prompt-optimizer + claude-config-advisor)
- **v1.0.0** — Initial combined skill (deprecated due to conflating concerns)

## Related Documentation

- See PHILOSOPHY.md for the reasoning behind design decisions
- See IMPLEMENTATION-PLAN.md for detailed architecture
- See README.md for user-facing documentation

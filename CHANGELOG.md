# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2025-01-07

### Changed
- **Breaking**: Refactored from single combined skill into two separate skills
- Renamed plugin from `prompt-optimizer` to `workflow-optimizer`

### Added
- `prompt-optimizer` skill — Platform-agnostic prompt optimization
- `claude-config-advisor` skill — Claude Code configuration recommendations
- PHILOSOPHY.md documenting design rationale and key insights
- CLAUDE.md for Claude Code context when working in this project
- QUICK-REFERENCE.md with essential configuration syntax
- TESTS.md with validation criteria
- LICENSE (MIT)
- .gitignore

### Removed
- Combined "prompt optimization + configuration" logic (separated into two skills)
- Claude Code configuration content from prompt-optimizer skill

### Fixed
- Separation of concerns: prompt-optimizer no longer recommends Claude Code configuration
- Knowledge gap: claude-config-advisor now requires reading templates before recommending

## [1.0.0] - 2025-01-07

### Added
- Initial combined prompt-optimizer skill
- CONFIG-TEMPLATES.md with subagent, hook, CLAUDE.md templates
- COMPLEXITY-GUIDE.md for assessing task complexity
- Basic README.md

### Known Issues (Fixed in 2.0.0)
- Conflated prompt optimization with Claude Code configuration
- Knowledge gap not properly addressed
- Skill too heavy for simple prompt optimization needs

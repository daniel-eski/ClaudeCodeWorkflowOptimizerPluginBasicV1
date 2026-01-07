# Design Philosophy & Key Insights

This document captures the reasoning behind design decisions and insights discovered during development. It's intended for understanding the "why" behind this plugin.

---

## The Original Problem

When using Claude Code for complex tasks, two problems frequently occur:

1. **Misalignment** — Claude starts working before fully understanding the objective, leading to wasted effort and rework

2. **Suboptimal configuration** — Claude uses default settings rather than configuring itself optimally for the task (custom subagents, hooks, CLAUDE.md context)

The initial approach was a single skill that would handle both: clarify the task AND recommend configuration.

---

## Key Insight #1: Separation of Concerns

**The realization**: Prompt optimization and configuration optimization are fundamentally different concerns that occur at different frequencies.

| Concern | Frequency | Platform Dependency |
|---------|-----------|---------------------|
| Understanding the task | Every complex task | None (platform-agnostic) |
| Configuring Claude Code | New projects, workflow setup | Claude Code specific |

**Implication**: Combining them creates a skill that:
- Is heavier than needed for most tasks
- Conflates platform-agnostic logic with platform-specific logic
- Can't be reused in other LLM contexts

**Solution**: Two separate skills that can be used independently or chained together.

---

## Key Insight #2: The Knowledge Gap

**The discovery**: Claude's system prompt tells it how to USE tools, not how to CONFIGURE Claude Code.

### What Claude Knows (from system prompt)
- Tool definitions (Read, Write, Bash, Task, etc.)
- How to call tools with correct parameters
- Behavioral guidelines

### What Claude Doesn't Know
- YAML frontmatter syntax for skills/subagents
- Hook JSON schema and valid event types
- Valid field names and values for configuration
- Best practices and design patterns
- The detailed "how and why" from documentation

### Evidence
When asked to recall specific configuration details without reading documentation:
- Claude knew `name`, `description`, `tools` for subagents
- Claude didn't know `permissionMode`, `skills` fields, or valid values
- Claude didn't know all hook event types or decision control schema

### Implication
If Claude "knew" its capabilities fully, it would proactively optimize. It doesn't because:
1. Configuration knowledge isn't in the system prompt
2. There's no feedback loop from past sessions
3. The LLM instance is different from the overall agent system

### Solution
Bundle configuration knowledge INTO skills:
- Explicit "read templates before recommending" instruction
- Complete templates with validated syntax
- Quick reference for essential patterns

---

## Key Insight #3: Chaining, Not Merging

**The realization**: Skills should chain naturally, not be merged into monolithic tools.

**Anti-pattern** (what we initially built):
```
User prompt → Combined skill (does everything)
```

**Better pattern** (what we refactored to):
```
User prompt → prompt-optimizer (understand task)
           → [optional] claude-config-advisor (if setup needed)
           → Plan Mode (if detailed planning needed)
           → Execution
```

Benefits:
- Each skill stays focused and lightweight
- User has control over which steps to take
- Skills can be used independently
- Easier to maintain and test

---

## Key Insight #4: Progressive Disclosure

**The realization**: Not all information should be in SKILL.md.

Skills share Claude's context window with:
- Conversation history
- Other skills
- User requests

**Solution**: Put essential information in SKILL.md, detailed reference material in separate files that Claude reads only when needed.

For `claude-config-advisor`:
- SKILL.md: Core logic and process
- CONFIG-TEMPLATES.md: Complete templates (loaded when recommending)
- QUICK-REFERENCE.md: Essential syntax (loaded when needed)

---

## Design Decisions

### Why two skills instead of one?

1. **Different frequencies** — Prompt optimization is needed for every complex task; configuration optimization is occasional
2. **Different dependencies** — Prompt optimization is platform-agnostic; configuration is Claude Code specific
3. **Cleaner separation** — Each skill can be tested, maintained, and reasoned about independently
4. **User control** — User decides whether to get configuration advice

### Why explicit "read templates" instruction?

Claude may skip reading supporting files if not explicitly instructed. The knowledge gap means Claude might hallucinate syntax if relying on memory. Explicit instruction ensures templates are consulted.

### Why include syntax in QUICK-REFERENCE.md?

Even with templates, Claude benefits from having essential syntax patterns readily available without reading the full CONFIG-TEMPLATES.md file. This enables faster, lighter recommendations when full templates aren't needed.

### Why mention config-advisor in prompt-optimizer?

To enable natural chaining. prompt-optimizer can identify when configuration might help and mention it, without actually providing configuration (which would violate separation of concerns).

---

## What We Learned About LLM Agent Optimization

1. **LLMs don't self-optimize** without explicit knowledge and instructions
2. **Configuration knowledge must be bundled** — it's not in the system prompt
3. **Separation of concerns applies to skills** — just like code
4. **Chaining > Merging** — let skills compose rather than combine
5. **Progressive disclosure saves context** — load details only when needed
6. **Explicit instructions beat implicit expectations** — tell Claude to read files

---

## Potential Extensions

### For prompt-optimizer
- Domain-specific variants (security review, data science, etc.)
- Integration with external requirements documents
- Learning from past session patterns

### For claude-config-advisor
- Company-specific template libraries
- Automatic detection of project type for recommendations
- Integration with existing project configuration

### For the workflow
- A "meta-orchestrator" that decides which skills to invoke
- Session templates for common workflow types
- Persistent learning across sessions

---

## Questions This Raises

1. **How much should Claude Code know about itself?**
   - More built-in knowledge would reduce need for bundled documentation
   - But keeps configuration flexible and user-controlled

2. **Should configuration be dynamic or static?**
   - We chose static (files) because mid-session changes often require restart
   - Dynamic configuration could enable more adaptive behavior

3. **What's the right level of automation?**
   - Current design requires user to invoke config-advisor explicitly
   - More automation could be helpful but reduces user control

---

## References

This plugin was developed through iterative dialogue exploring:
- Claude Code's actual capabilities vs. perceived capabilities
- The epistemology of LLM self-knowledge
- Optimal workflow design for complex tasks

Key documentation consulted:
- Claude Code skills documentation
- Claude Code subagents documentation
- Claude Code hooks documentation
- Claude Code settings reference

# Workflow Optimizer Plugin

A Claude Code plugin with two complementary skills for optimizing workflows:

1. **prompt-optimizer** — Clarifies objectives and ensures alignment before task execution
2. **claude-config-advisor** — Recommends optimal Claude Code configuration for tasks and projects

These skills address different concerns and can be used independently or together.

---

## Why Two Separate Skills?

| Concern | Skill | When Needed |
|---------|-------|-------------|
| Understanding the task | `prompt-optimizer` | Every complex task |
| Configuring Claude Code | `claude-config-advisor` | New projects, workflow setup |

**prompt-optimizer** is platform-agnostic—it's about understanding what you want to accomplish. It would be useful in any LLM context.

**claude-config-advisor** is platform-specific—it's about configuring Claude Code's features (subagents, hooks, skills, CLAUDE.md). It bundles configuration knowledge that Claude doesn't have natively.

Keeping them separate means:
- You can optimize prompts without getting configuration advice
- You can get configuration advice without re-explaining your task
- Each skill stays focused and lightweight

---

## Skill 1: prompt-optimizer

### Purpose

Ensures clear understanding and alignment before executing complex tasks by:
- Restating objectives clearly
- Surfacing assumptions that could cause misalignment
- Identifying critical context (files, information) needed
- Flagging risks and ambiguities
- Proposing a high-level approach
- Asking clarifying questions

### When It Activates

- Complex multi-step tasks
- Unfamiliar domains or codebases
- User says "help me plan", "complex task", "I want to build"
- Ambiguous requirements

### Usage

**Automatic**: Describe a complex task and the skill activates based on context.

**Explicit**: Use the command:
```
/workflow-optimizer:optimize Add user authentication with OAuth2 support
```

### Example Output

```
## Prompt Optimization Analysis

### Objective
Add OAuth2 authentication to allow users to log in via Google and GitHub,
replacing the current email/password system.

### Assumptions
- Assuming we want to keep email/password as a fallback option
- Assuming user data migration is not required (new users only)
- Assuming we have access to create OAuth apps on Google/GitHub

### Critical Context

Must read:
- `src/auth/` — Current authentication implementation
- `prisma/schema.prisma` — User model structure

Should check:
- `src/middleware/` — How authentication is enforced
- `.env.example` — Current auth-related environment variables

Need from user:
- Should email/password remain as a fallback?
- Any specific OAuth scopes required beyond basic profile?

### Risks & Ambiguities

Ambiguities:
- "Replace" could mean deprecate or completely remove email/password

Risks:
- OAuth callback URLs need to match deployment environment
- Session management may need restructuring

### Proposed Approach

1. Research current auth implementation and user model
2. Design OAuth integration architecture
3. Implement OAuth providers (Google, GitHub)
4. Update user model and middleware
5. Add tests and update documentation

### Clarifying Questions

1. Should email/password login remain available? — Affects migration complexity
2. Do we need to link OAuth accounts to existing email accounts? — Affects user model

---

**Ready to proceed?** Once aligned, I recommend entering Plan Mode for detailed planning.
```

### What It Does NOT Do

- Recommend subagents, hooks, or skills
- Suggest CLAUDE.md additions
- Provide Claude Code configuration
- Configure tools or setup

---

## Skill 2: claude-config-advisor

### Purpose

Recommends optimal Claude Code configuration by:
- Assessing whether configuration would benefit the task
- Recommending subagents with correct syntax
- Recommending hooks with correct JSON structure
- Suggesting CLAUDE.md additions
- Providing ready-to-use file contents

### The Knowledge Gap Problem

Claude's system prompt tells it how to *use* tools (Read, Write, Bash, etc.), but NOT how to *configure* Claude Code (skills, subagents, hooks). Without this skill, Claude will:
- Use default configurations rather than optimal ones
- Make syntax errors when writing config files
- Miss features it doesn't know exist

This skill bundles configuration knowledge and templates with correct syntax.

### When It Activates

- Starting a new project
- Setting up a specific workflow (debugging, reviewing, testing)
- User asks for "setup help", "configure Claude", "optimize workflow"
- After prompt-optimizer suggests configuration might help

### Usage

**Explicit**: Use the command:
```
/workflow-optimizer:config-advisor debugging workflow
```

Or ask directly:
```
Help me set up Claude Code for a debugging workflow
```

### Example Output

```
## Configuration Recommendations

### Subagents

**Recommended**: Yes

**Purpose**: Isolated debugging context for error analysis

**File**: `.claude/agents/debugger.md`

```markdown
---
name: debugger
description: Debug errors and test failures. Use proactively when encountering issues.
tools: Read, Edit, Bash, Grep, Glob
model: inherit
---

You are a debugging specialist. Analyze errors systematically:
1. Capture exact error and stack trace
2. Form hypotheses ranked by likelihood
3. Test each hypothesis
4. Implement minimal fix for root cause
5. Verify fix works
```

---

### Hooks

**Recommended**: Yes

**Purpose**: Auto-run tests after code changes

**Add to**: `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "npm test 2>/dev/null || true",
        "timeout": 60
      }]
    }]
  }
}
```

---

### Implementation Steps

1. Create directory: `mkdir -p .claude/agents`
2. Save debugger subagent: copy content above to `.claude/agents/debugger.md`
3. Create/update settings: copy hook JSON to `.claude/settings.json`
4. Restart Claude Code for changes to take effect

### Verification

- Ask "What subagents are available?" — should list debugger
- Edit a file — test hook should fire
```

### What It Does NOT Do

- Clarify task objectives
- Surface assumptions about requirements
- Propose implementation approaches
- Plan task execution

---

## Using Both Skills Together

For complex new projects, you might use both:

1. **First**: Run prompt-optimizer to understand and align on the task
   ```
   /workflow-optimizer:optimize Build a real-time chat feature
   ```

2. **Then**: If the task warrants it, run config-advisor for setup
   ```
   /workflow-optimizer:config-advisor real-time feature development
   ```

3. **Finally**: Enter Plan Mode for detailed implementation planning

The skills chain naturally—prompt-optimizer will mention when configuration might help.

---

## Installation

### Option 1: As a Plugin (Recommended for Sharing)

**Local testing:**
```bash
claude --plugin-dir /path/to/prompt-optimizer-plugin
```

**From a Git repository:**
```bash
/plugin install https://github.com/your-username/workflow-optimizer-plugin
```

### Option 2: Personal Skills (Just for You)

Copy both skill folders to your personal skills directory:
```bash
cp -r prompt-optimizer-plugin/skills/prompt-optimizer ~/.claude/skills/
cp -r prompt-optimizer-plugin/skills/claude-config-advisor ~/.claude/skills/
```

Restart Claude Code.

### Option 3: Project Skills (Share with Team)

Copy to your project's `.claude` directory:
```bash
cp -r prompt-optimizer-plugin/skills/prompt-optimizer .claude/skills/
cp -r prompt-optimizer-plugin/skills/claude-config-advisor .claude/skills/
```

Commit to version control.

---

## File Structure

```
workflow-optimizer-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── prompt-optimizer/
│   │   ├── SKILL.md              # Core prompt optimization skill
│   │   └── COMPLEXITY-GUIDE.md   # When to use full analysis
│   └── claude-config-advisor/
│       ├── SKILL.md              # Core configuration skill
│       ├── CONFIG-TEMPLATES.md   # Complete configuration templates
│       └── QUICK-REFERENCE.md    # Essential syntax reference
├── commands/
│   ├── optimize.md               # /workflow-optimizer:optimize
│   └── config-advisor.md         # /workflow-optimizer:config-advisor
├── README.md
└── IMPLEMENTATION-PLAN.md        # Design documentation
```

---

## Customization

### Modify prompt-optimizer

Edit `skills/prompt-optimizer/SKILL.md` to:
- Adjust output format
- Add domain-specific considerations
- Change complexity thresholds

### Modify claude-config-advisor

Edit `skills/claude-config-advisor/CONFIG-TEMPLATES.md` to:
- Add company-specific subagent templates
- Add team hooks and conventions
- Include standard CLAUDE.md content for your projects

---

## Troubleshooting

### Skills don't activate

1. Check skills are loaded: ask "What skills are available?"
2. Use explicit commands: `/workflow-optimizer:optimize` or `/workflow-optimizer:config-advisor`
3. Ensure files are in correct locations

### prompt-optimizer gives configuration advice

The skill should NOT do this. If it does, check that SKILL.md doesn't contain configuration content (it was refactored to remove this).

### config-advisor clarifies task objectives

The skill should NOT do this. If it does, check that SKILL.md is the correct version that focuses only on configuration.

### Configuration syntax is wrong

Ensure CONFIG-TEMPLATES.md and QUICK-REFERENCE.md are present. The config-advisor skill must read these before making recommendations.

---

## License

MIT — Use, modify, and share freely.

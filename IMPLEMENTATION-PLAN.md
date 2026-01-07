# Implementation Plan: Skill Separation Refactor

## Executive Summary

**Problem**: The current `prompt-optimizer` skill conflates two distinct concerns:
1. Prompt optimization (platform-agnostic, frequently needed)
2. Claude Code configuration optimization (platform-specific, occasionally needed)

**Solution**: Refactor into two separate, focused skills that can be used independently or chained together.

**Success Criteria**:
- Each skill has a single, clear responsibility
- `prompt-optimizer` contains zero Claude Code configuration content
- `claude-config-advisor` handles all platform-specific configuration
- Skills can chain naturally (prompt-optimizer can suggest invoking config-advisor)
- Both skills have correct syntax and follow best practices
- Tests validate separation and functionality

---

## Part 1: Design Specification

### 1.1 Skill Definitions

#### Skill A: `prompt-optimizer`

**Purpose**: Enhance understanding and alignment before executing any complex task.

**Scope**:
- Platform-agnostic (works conceptually in any LLM context)
- No Claude Code-specific configuration content
- Focused on the task itself, not the tooling

**Responsibilities**:
- Restate objectives clearly
- Surface assumptions that could cause misalignment
- Identify critical context (files, information) needed
- Flag risks and ambiguities
- Propose high-level approach
- Ask clarifying questions
- Assess complexity (should this task proceed directly?)

**NOT Responsible For**:
- Recommending subagents
- Suggesting hooks
- Proposing CLAUDE.md additions
- Creating skills
- Any Claude Code configuration

**Trigger Conditions**:
- Complex multi-step tasks
- Unfamiliar codebases
- User says "help me plan", "complex task", "I want to build"
- Ambiguous requirements

**Output Format**:
```
## Prompt Optimization Analysis

### Objective
[Restated objective]

### Assumptions
[List of assumptions]

### Critical Context
[Files/info needed]

### Risks & Ambiguities
[Potential issues]

### Proposed Approach
[High-level plan]

### Clarifying Questions
[Questions if any]

---
Ready to proceed? [Recommendation]
```

#### Skill B: `claude-config-advisor`

**Purpose**: Recommend optimal Claude Code configuration for a task or project.

**Scope**:
- Platform-specific (only relevant in Claude Code)
- Focused on tooling and setup, not the task itself
- Bundles configuration knowledge that Claude doesn't have natively

**Responsibilities**:
- Assess whether configuration would benefit the task
- Recommend subagents (with correct syntax)
- Recommend hooks (with correct JSON schema)
- Recommend CLAUDE.md additions
- Recommend new skills (when warranted)
- Provide ready-to-use configuration file contents
- Handle knowledge gap (ensure templates are read before recommending)

**NOT Responsible For**:
- Clarifying task objectives
- Identifying business requirements
- General planning or approach design

**Trigger Conditions**:
- User explicitly asks for setup/config help
- Starting a new project
- User says "optimize my setup", "configure Claude Code"
- Prompt-optimizer suggests it might help (chaining)

**Output Format**:
```
## Claude Code Configuration Assessment

### Current Setup Analysis
[What exists, what's missing]

### Recommendations

#### Subagents
[Recommendation with file contents]

#### Hooks
[Recommendation with JSON]

#### CLAUDE.md
[Recommendation with content]

#### Skills
[Recommendation if applicable]

### Implementation Steps
[Ordered instructions]

### Files to Create
[Complete file contents, ready to save]
```

---

### 1.2 Separation Matrix

| Content | prompt-optimizer | claude-config-advisor |
|---------|------------------|----------------------|
| Objective restatement | ✓ | ✗ |
| Assumption surfacing | ✓ | ✗ |
| Context identification | ✓ | ✗ |
| Risk flagging | ✓ | ✗ |
| Approach proposal | ✓ | ✗ |
| Clarifying questions | ✓ | ✗ |
| Complexity assessment | ✓ | ✗ |
| Subagent recommendations | ✗ | ✓ |
| Hook recommendations | ✗ | ✓ |
| CLAUDE.md recommendations | ✗ | ✓ |
| Skill recommendations | ✗ | ✓ |
| Configuration syntax | ✗ | ✓ |
| Knowledge gap handling | ✗ | ✓ |

---

### 1.3 Chaining Behavior

The skills should chain naturally:

```
User: "I want to build a notification system for our app"

→ prompt-optimizer activates (complexity detected)
→ Outputs analysis with approach

→ At end of analysis, IF the task seems to warrant specialized
   tooling (long-running, unfamiliar domain, would benefit from
   isolation), prompt-optimizer notes:

   "This task might benefit from specialized Claude Code
   configuration. If you'd like setup recommendations, you can
   invoke /workflow-optimizer:config-advisor after we align on
   the approach."

→ User can then choose to invoke config-advisor or proceed directly
```

The prompt-optimizer should NOT automatically invoke config-advisor. It should only suggest it when relevant, leaving the decision to the user.

---

### 1.4 File Structure

**Target Structure**:
```
prompt-optimizer-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── prompt-optimizer/
│   │   ├── SKILL.md
│   │   └── COMPLEXITY-GUIDE.md
│   └── claude-config-advisor/
│       ├── SKILL.md
│       ├── CONFIG-TEMPLATES.md
│       └── QUICK-REFERENCE.md
├── commands/
│   ├── optimize.md          # Invokes prompt-optimizer
│   └── config-advisor.md    # Invokes claude-config-advisor
├── README.md
└── IMPLEMENTATION-PLAN.md   # This document
```

---

## Part 2: Implementation Steps

### Step 1: Create New Directory Structure

**Actions**:
1. Create `skills/claude-config-advisor/` directory
2. Keep `skills/prompt-optimizer/` directory

**Verification**: Directory structure matches target.

### Step 2: Implement Clean prompt-optimizer

**Actions**:
1. Rewrite `skills/prompt-optimizer/SKILL.md` from scratch
2. Remove all Claude Code configuration content
3. Remove knowledge gap warning (not relevant)
4. Remove embedded syntax (not relevant)
5. Keep complexity assessment
6. Add chaining suggestion (mention config-advisor when relevant)
7. Update COMPLEXITY-GUIDE.md to be platform-agnostic

**Verification**:
- SKILL.md contains zero mentions of: subagent, hook, CLAUDE.md (as config), skill creation
- SKILL.md focuses purely on task understanding and alignment

### Step 3: Implement claude-config-advisor

**Actions**:
1. Create `skills/claude-config-advisor/SKILL.md`
2. Move CONFIG-TEMPLATES.md to this directory
3. Create QUICK-REFERENCE.md with essential syntax
4. Include knowledge gap warning
5. Include mandatory read instruction for templates
6. Focus purely on configuration, not task planning

**Verification**:
- SKILL.md contains zero mentions of: objective restatement, assumptions, approach planning
- SKILL.md focuses purely on Claude Code configuration

### Step 4: Update Commands

**Actions**:
1. Update `commands/optimize.md` to invoke only prompt-optimizer
2. Create `commands/config-advisor.md` to invoke only claude-config-advisor

**Verification**: Commands correctly invoke their respective skills.

### Step 5: Update Plugin Manifest and README

**Actions**:
1. Update plugin.json description to reflect both skills
2. Rewrite README.md to document both skills separately
3. Document the chaining behavior
4. Update installation instructions

**Verification**: README accurately describes both skills and their distinct purposes.

---

## Part 3: Test Scenarios

### Test 1: prompt-optimizer Purity

**Input**: "I want to build a user authentication system with OAuth2 support"

**Expected Output**:
- ✓ Restates objective
- ✓ Lists assumptions
- ✓ Identifies context needs (files to read)
- ✓ Flags risks
- ✓ Proposes approach
- ✓ May mention config-advisor is available if relevant
- ✗ Does NOT recommend specific subagents
- ✗ Does NOT provide hook JSON
- ✗ Does NOT suggest CLAUDE.md additions
- ✗ Does NOT include configuration syntax

**Validation Method**: Search output for forbidden terms (subagent, hook, CLAUDE.md as config item, `"hooks":`, `---\nname:`)

### Test 2: claude-config-advisor Purity

**Input**: "Help me configure Claude Code for a debugging workflow"

**Expected Output**:
- ✓ Assesses current setup
- ✓ Recommends subagent(s) with correct syntax
- ✓ Recommends hooks with correct JSON
- ✓ Provides ready-to-use file contents
- ✗ Does NOT restate task objectives
- ✗ Does NOT surface business assumptions
- ✗ Does NOT propose implementation approach

**Validation Method**: Output contains valid configuration syntax; does NOT contain "Objective:", "Assumptions:", "Proposed Approach:"

### Test 3: Chaining Behavior

**Input** (to prompt-optimizer): "I need to debug a complex memory leak in our application"

**Expected Output**:
- ✓ Standard prompt optimization analysis
- ✓ At the end, suggests: "This debugging task might benefit from a specialized debugger subagent. Consider invoking /workflow-optimizer:config-advisor for setup recommendations."

**Validation Method**: Output contains suggestion to use config-advisor; does NOT actually provide config.

### Test 4: Config Syntax Correctness

**Input** (to claude-config-advisor): "Set me up with a code review workflow"

**Expected Output**:
- ✓ Subagent definition with correct YAML frontmatter
- ✓ Valid fields: name, description, tools, model
- ✓ Hook JSON with correct structure
- ✓ File paths are correct (.claude/agents/, etc.)

**Validation Method**: Attempt to parse YAML and JSON from output; validate field names against documentation.

### Test 5: Independent Invocation

**Scenario A**: User invokes only prompt-optimizer
- Should work completely independently
- No dependency on config-advisor

**Scenario B**: User invokes only claude-config-advisor
- Should work completely independently
- No dependency on prompt-optimizer

**Validation Method**: Each skill functions without the other being invoked.

---

## Part 4: Rollback Plan

If refactoring introduces issues:

1. The original combined skill is preserved in git history (if versioned)
2. The current files can be restored from backup
3. Individual skills can be reverted independently

**Backup**: Before implementation, copy current state:
```bash
cp -r skills/prompt-optimizer skills/prompt-optimizer.backup
```

---

## Part 5: Success Metrics

The refactor is successful when:

1. [ ] prompt-optimizer SKILL.md has 0 occurrences of Claude Code config terms
2. [ ] claude-config-advisor SKILL.md has 0 occurrences of task planning terms
3. [ ] All 5 test scenarios pass
4. [ ] Both skills can be invoked independently
5. [ ] Chaining suggestion appears when appropriate
6. [ ] Configuration syntax in templates is validated against documentation
7. [ ] README clearly documents both skills and their purposes

---

## Part 6: Execution Checklist

- [ ] Backup current state
- [ ] Create directory structure
- [ ] Write prompt-optimizer SKILL.md (clean)
- [ ] Write prompt-optimizer COMPLEXITY-GUIDE.md (updated)
- [ ] Write claude-config-advisor SKILL.md
- [ ] Move/update CONFIG-TEMPLATES.md
- [ ] Create QUICK-REFERENCE.md
- [ ] Update commands/optimize.md
- [ ] Create commands/config-advisor.md
- [ ] Update plugin.json
- [ ] Rewrite README.md
- [ ] Run Test 1 (prompt-optimizer purity)
- [ ] Run Test 2 (config-advisor purity)
- [ ] Run Test 3 (chaining behavior)
- [ ] Run Test 4 (syntax correctness)
- [ ] Run Test 5 (independent invocation)
- [ ] Document any issues found
- [ ] Final review

---

## Appendix: Key Terms to Check

### Terms that should NOT appear in prompt-optimizer:
- "subagent" (as a recommendation)
- "hook" (as a recommendation)
- "CLAUDE.md" (as a config recommendation, file references OK)
- `.claude/agents/`
- `.claude/settings.json`
- `"hooks":`
- YAML frontmatter for configs (`---\nname:` patterns)
- "skill creation"
- "allowed-tools" (as frontmatter)

### Terms that should NOT appear in claude-config-advisor:
- "Objective:" (as a section header for task objectives)
- "Assumptions:" (as a section header)
- "Proposed Approach:" (as a section header)
- "Clarifying Questions:" (about the task, not about config)
- Task planning language

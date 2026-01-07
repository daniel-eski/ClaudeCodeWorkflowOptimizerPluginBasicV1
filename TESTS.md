# Test Scenarios and Validation

## Test 1: prompt-optimizer Purity

**Purpose**: Verify prompt-optimizer contains NO Claude Code configuration content.

**Method**: Search for forbidden terms in SKILL.md.

**Forbidden terms** (should have 0 occurrences):
- "subagent" (as a recommendation, not general mention)
- "hook" (as a recommendation)
- `.claude/agents/`
- `.claude/settings.json`
- `"hooks":`
- YAML frontmatter for configs (`---\nname:` as config syntax)
- "skill creation" / "create a skill"
- "allowed-tools" (as frontmatter to recommend)

**Allowed terms**:
- "Plan Mode" (this is a recommendation for planning, not config)
- References to files the user should read (general file paths)
- "configuration" when saying the user can ask for it separately

**Status**: [ ] Pass / [ ] Fail

---

## Test 2: claude-config-advisor Purity

**Purpose**: Verify claude-config-advisor contains NO task planning content.

**Method**: Search for forbidden terms in SKILL.md.

**Forbidden terms** (should have 0 occurrences as section headers):
- "### Objective" (as output section)
- "### Assumptions" (as output section)
- "### Proposed Approach" (as output section)
- "### Clarifying Questions" (about the task)

**Allowed terms**:
- Questions about configuration needs
- Understanding what type of workflow to configure

**Status**: [ ] Pass / [ ] Fail

---

## Test 3: Structural Completeness

**Purpose**: Verify all required files exist.

**Required files**:
```
prompt-optimizer-plugin/
├── .claude-plugin/plugin.json          [ ]
├── skills/
│   ├── prompt-optimizer/
│   │   ├── SKILL.md                    [ ]
│   │   └── COMPLEXITY-GUIDE.md         [ ]
│   └── claude-config-advisor/
│       ├── SKILL.md                    [ ]
│       ├── CONFIG-TEMPLATES.md         [ ]
│       └── QUICK-REFERENCE.md          [ ]
├── commands/
│   ├── optimize.md                     [ ]
│   └── config-advisor.md               [ ]
└── README.md                           [ ]
```

**Status**: [ ] Pass / [ ] Fail

---

## Test 4: Config Syntax Validation

**Purpose**: Verify CONFIG-TEMPLATES.md contains valid syntax.

**Checks**:
- [ ] Subagent YAML has required fields: `name`, `description`
- [ ] Subagent YAML has valid optional fields: `tools`, `model`, `permissionMode`, `skills`
- [ ] Hook JSON has valid structure: `hooks.EVENT[].matcher`, `hooks.EVENT[].hooks[].type`
- [ ] Hook types are valid: `command` or `prompt`
- [ ] File paths are correct: `.claude/agents/`, `.claude/settings.json`, etc.

**Status**: [ ] Pass / [ ] Fail

---

## Test 5: Command Correctness

**Purpose**: Verify commands invoke correct skills.

**Checks**:
- [ ] `commands/optimize.md` references prompt-optimizer skill
- [ ] `commands/optimize.md` does NOT mention configuration
- [ ] `commands/config-advisor.md` references claude-config-advisor skill
- [ ] `commands/config-advisor.md` does NOT mention task objectives

**Status**: [ ] Pass / [ ] Fail

---

## Test 6: Chaining Behavior

**Purpose**: Verify prompt-optimizer mentions config-advisor appropriately.

**Check in prompt-optimizer SKILL.md**:
- [ ] Contains escalation note about configuration
- [ ] Does NOT automatically provide configuration
- [ ] Suggests user can ask for configuration advice separately

**Status**: [ ] Pass / [ ] Fail

---

## Test 7: Knowledge Gap Handling

**Purpose**: Verify claude-config-advisor handles knowledge gap.

**Check in claude-config-advisor SKILL.md**:
- [ ] Contains knowledge gap warning
- [ ] Requires reading CONFIG-TEMPLATES.md before recommending
- [ ] References QUICK-REFERENCE.md

**Status**: [ ] Pass / [ ] Fail

---

## Execution Checklist

Run these checks in order:

1. [ ] Test 1 - prompt-optimizer purity
2. [ ] Test 2 - claude-config-advisor purity
3. [ ] Test 3 - structural completeness
4. [ ] Test 4 - config syntax validation
5. [ ] Test 5 - command correctness
6. [ ] Test 6 - chaining behavior
7. [ ] Test 7 - knowledge gap handling

---

## Manual Testing (Optional)

### Scenario A: Complex Task → prompt-optimizer

**Input**: "I want to build a user authentication system with OAuth2 support"

**Expected**:
- Receives prompt optimization analysis
- Does NOT receive subagent/hook recommendations
- May mention configuration advice is available separately

### Scenario B: Configuration Request → claude-config-advisor

**Input**: "Help me configure Claude Code for a debugging workflow"

**Expected**:
- Receives configuration recommendations
- Does NOT receive task objective restatement
- Provides complete, valid configuration files

### Scenario C: Both Skills in Sequence

**Input 1**: "I want to refactor the payment processing module"
**Input 2**: (after alignment) "Now help me configure Claude Code for this refactoring work"

**Expected**:
- First response: prompt optimization analysis
- Second response: configuration recommendations
- No overlap in content

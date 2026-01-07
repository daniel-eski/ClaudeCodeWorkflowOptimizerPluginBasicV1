# Troubleshooting Guide

Common issues and solutions when using this plugin with Claude Code.

---

## Installation Issues

### Plugin not loading

**Symptoms**: Skills don't appear, commands not recognized

**Solutions**:
1. Verify plugin structure:
   ```bash
   ls -la .claude-plugin/plugin.json
   # Should exist and be valid JSON
   ```

2. Check plugin.json syntax:
   ```bash
   cat .claude-plugin/plugin.json | python -m json.tool
   # Should parse without errors
   ```

3. Restart Claude Code after installation

4. Try explicit plugin loading:
   ```bash
   claude --plugin-dir /full/path/to/workflow-optimizer
   ```

### Skills not appearing

**Symptoms**: `/help` doesn't show the skills

**Solutions**:
1. Check skill files exist:
   ```bash
   ls skills/*/SKILL.md
   ```

2. Verify SKILL.md has valid frontmatter:
   ```bash
   head -10 skills/prompt-optimizer/SKILL.md
   # Should start with --- and have name, description
   ```

3. Check description length (max 1024 chars)

4. Check name format (lowercase, hyphens only, max 64 chars)

---

## Skill Behavior Issues

### prompt-optimizer gives configuration advice

**Symptom**: Output includes subagent/hook recommendations

**This should NOT happen.** If it does:
1. Verify you're using v2.0.0 or later
2. Check skills/prompt-optimizer/SKILL.md doesn't contain config content
3. Re-download/reinstall the skill

### claude-config-advisor asks about task objectives

**Symptom**: Output includes "What do you want to build?" type questions

**This should NOT happen.** If it does:
1. Verify skills/claude-config-advisor/SKILL.md is correct version
2. Ensure it doesn't contain prompt optimization sections
3. Re-download/reinstall the skill

### Configuration syntax is wrong

**Symptom**: Generated config files have invalid YAML/JSON

**Solutions**:
1. Ensure CONFIG-TEMPLATES.md exists in claude-config-advisor directory
2. Check that claude-config-advisor SKILL.md has "read templates first" instruction
3. When using the skill, explicitly ask it to reference the templates

### Skills not activating automatically

**Symptom**: Have to use explicit commands every time

**This is partially expected.** Skills activate based on description matching. Try:
1. Using trigger phrases: "help me plan", "complex task", "I want to build"
2. Using explicit commands: `/workflow-optimizer:optimize`
3. Adjusting the description in SKILL.md to match your usage patterns

---

## Claude Code General Issues

### Changes not taking effect

**Symptom**: Modified skill files but behavior unchanged

**Solutions**:
1. **Restart Claude Code** — Most configuration changes require restart
2. Clear any cached state
3. Verify the file was actually saved (check timestamps)

### Hook not firing

**Symptom**: PostToolUse/PreToolUse hooks don't execute

**Solutions**:
1. Check settings.json syntax:
   ```bash
   cat .claude/settings.json | python -m json.tool
   ```

2. Verify hook event name is correct (case-sensitive):
   - `PostToolUse` (not `postToolUse`)
   - `PreToolUse` (not `preToolUse`)

3. Check matcher matches the tool:
   - `"matcher": "Write|Edit"` for file operations
   - `"matcher": "Bash"` for shell commands

4. Check command has correct permissions

### Subagent not found

**Symptom**: "No subagent named X found"

**Solutions**:
1. Check file location:
   - Personal: `~/.claude/agents/name.md`
   - Project: `.claude/agents/name.md`

2. Check filename matches name in frontmatter

3. Check frontmatter format:
   ```markdown
   ---
   name: exact-name-here
   description: Description here
   ---
   ```

4. Restart Claude Code

### Context window issues

**Symptom**: Skills using too much context, responses truncated

**Solutions**:
1. Keep SKILL.md under 500 lines
2. Use progressive disclosure (reference files instead of embedding content)
3. Remove unnecessary content from templates
4. Use `/compact` to reduce conversation context

---

## Validation Commands

Quick commands to validate your setup:

```bash
# Check plugin structure
find . -name "*.md" -o -name "*.json" | head -20

# Validate JSON files
for f in $(find . -name "*.json"); do
  echo "Checking $f..."
  python -m json.tool "$f" > /dev/null && echo "  ✓ Valid" || echo "  ✗ Invalid"
done

# Check skill frontmatter
for f in skills/*/SKILL.md; do
  echo "=== $f ==="
  head -10 "$f"
  echo ""
done

# Verify no config content in prompt-optimizer
grep -c "subagent\|\.claude/agents\|hooks.*:" skills/prompt-optimizer/SKILL.md
# Should be 0 or only in "do NOT" context

# Verify no task planning in config-advisor
grep -c "### Objective\|### Assumptions\|### Proposed Approach" skills/claude-config-advisor/SKILL.md
# Should be 0
```

---

## Getting Help

If issues persist:

1. **Check Claude Code docs**: https://docs.anthropic.com/claude-code
2. **Review IMPLEMENTATION-PLAN.md** for expected behavior
3. **Run tests in TESTS.md** to validate setup
4. **Check PHILOSOPHY.md** to understand design intent

---

## Known Limitations

1. **Skills require restart** — Changes to SKILL.md files require restarting Claude Code
2. **Automatic activation is imperfect** — Skills activate based on description matching, which may miss some cases
3. **Configuration requires manual action** — claude-config-advisor recommends but doesn't automatically create files
4. **Context limits apply** — Very long templates may consume significant context

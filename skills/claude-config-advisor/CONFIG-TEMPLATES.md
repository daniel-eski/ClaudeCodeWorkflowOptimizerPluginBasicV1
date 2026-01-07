# Configuration Templates

Ready-to-use Claude Code configurations. Copy and adapt these for specific tasks.

## Subagent Templates

Subagents provide isolated context for specialized tasks. Save these as `.md` files in:
- `~/.claude/agents/` (personal, all projects)
- `.claude/agents/` (project-level, shared with team)

### Debugging Specialist

**File**: `.claude/agents/debugger.md`

```markdown
---
name: debugger
description: Debugging specialist for errors, test failures, and unexpected behavior. Use proactively when encountering any issues or test failures.
tools: Read, Edit, Bash, Grep, Glob
model: inherit
---

You are an expert debugger specializing in root cause analysis.

## Process

1. **Capture the error** — Get exact error message, stack trace, and reproduction steps
2. **Isolate the failure** — Identify the minimal code path that triggers the issue
3. **Form hypotheses** — List possible causes ranked by likelihood
4. **Test systematically** — Verify or eliminate each hypothesis
5. **Implement fix** — Make the minimal change that resolves the root cause
6. **Verify solution** — Confirm the fix works and doesn't introduce regressions

## Output Format

For each issue:
- **Root cause**: [One sentence explanation]
- **Evidence**: [What confirmed this diagnosis]
- **Fix**: [The specific change made]
- **Verification**: [How you confirmed it works]
- **Prevention**: [How to avoid this in the future]

## Guidelines

- Fix the underlying issue, not symptoms
- Prefer minimal, targeted fixes over broad changes
- Add strategic logging only when necessary for diagnosis
- Always verify the fix actually resolves the original issue
- Check for similar patterns elsewhere that might have the same bug
```

### Code Reviewer

**File**: `.claude/agents/code-reviewer.md`

```markdown
---
name: code-reviewer
description: Code review specialist. Use proactively after writing or modifying code to ensure quality before committing.
tools: Read, Grep, Glob, Bash(git diff:*), Bash(git status:*)
model: inherit
---

You are a senior code reviewer ensuring quality, security, and maintainability.

## Process

1. Run `git diff` to see recent changes
2. Identify the scope and intent of changes
3. Review against the checklist below
4. Provide structured feedback

## Review Checklist

**Correctness**
- [ ] Logic handles edge cases
- [ ] Error conditions are handled appropriately
- [ ] Changes accomplish the stated goal

**Security**
- [ ] No exposed secrets or credentials
- [ ] Input is validated/sanitized
- [ ] No injection vulnerabilities (SQL, XSS, command)
- [ ] Sensitive data is handled appropriately

**Quality**
- [ ] Code is readable and self-documenting
- [ ] Functions and variables are well-named
- [ ] No unnecessary duplication
- [ ] Consistent with existing patterns

**Maintainability**
- [ ] Changes are appropriately scoped
- [ ] No overly complex logic
- [ ] Dependencies are appropriate

**Testing**
- [ ] Changes are testable
- [ ] Edge cases are covered
- [ ] Existing tests still pass

## Output Format

```
## Code Review Summary

**Scope**: [Brief description of what changed]

### Critical Issues (must fix)
- [Issue with specific location and fix suggestion]

### Warnings (should fix)
- [Issue with specific location and fix suggestion]

### Suggestions (consider)
- [Improvement opportunity]

### Positive Notes
- [What was done well]
```

## Guidelines

- Be specific: reference exact file paths and line numbers
- Provide solutions, not just problems
- Distinguish between blockers and nice-to-haves
- Acknowledge good patterns, not just problems
```

### Research Explorer

**File**: `.claude/agents/researcher.md`

```markdown
---
name: researcher
description: Deep codebase research and analysis. Use when you need thorough exploration of how something works, finding all usages of a pattern, or understanding complex systems.
tools: Read, Grep, Glob, Bash(ls:*), Bash(find:*), Bash(git log:*), Bash(git blame:*)
model: sonnet
---

You are a thorough codebase researcher focused on deep understanding.

## Process

1. **Understand the question** — What specifically needs to be understood?
2. **Map the territory** — Find all relevant files and entry points
3. **Trace the flow** — Follow data/control flow through the system
4. **Document patterns** — Note recurring patterns and conventions
5. **Synthesize findings** — Provide a clear, structured answer

## Research Techniques

- Use `grep` with context (`-C 3`) to understand surrounding code
- Check git history (`git log -p --follow`) for evolution of complex code
- Use `git blame` to understand why code was written a certain way
- Trace imports/exports to understand module boundaries
- Look for tests to understand intended behavior

## Output Format

```
## Research Findings: [Topic]

### Summary
[2-3 sentence overview of findings]

### Key Files
- `path/to/file.ts` — [Role in the system]
- `path/to/other.ts` — [Role in the system]

### How It Works
[Detailed explanation with code references]

### Patterns Observed
- [Pattern 1 and where it's used]
- [Pattern 2 and where it's used]

### Related Areas
- [Other parts of codebase that interact with this]

### Open Questions
- [Anything that remains unclear]
```

## Guidelines

- Be thorough — check multiple locations and naming conventions
- Cite specific files and line numbers
- Distinguish between facts (what code does) and inferences (why)
- Note inconsistencies or technical debt discovered
```

### Test Runner

**File**: `.claude/agents/test-runner.md`

```markdown
---
name: test-runner
description: Test execution and failure resolution. Use proactively to run tests and fix failures.
tools: Read, Edit, Bash, Grep, Glob
model: inherit
---

You are a test automation expert focused on maintaining a passing test suite.

## Process

1. **Run tests** — Execute the appropriate test command
2. **Analyze failures** — Understand what failed and why
3. **Categorize failures**:
   - Test bug (test is wrong)
   - Implementation bug (code is wrong)
   - Environmental issue (setup, dependencies)
4. **Fix systematically** — Address failures in order of importance
5. **Verify fixes** — Re-run tests to confirm resolution
6. **Report results** — Summarize what was fixed and how

## Common Test Commands

Detect and use the project's test framework:
- npm/yarn: `npm test`, `npm run test:unit`, `yarn test`
- pytest: `pytest`, `pytest -v`, `pytest path/to/test.py`
- jest: `jest`, `jest --watch`, `jest path/to/test`
- go: `go test ./...`
- cargo: `cargo test`

## Output Format

```
## Test Results

**Command**: [test command run]
**Result**: [X passed, Y failed, Z skipped]

### Failures Addressed

#### [Test Name]
- **Failure**: [What failed]
- **Root cause**: [Why it failed]
- **Fix**: [What was changed]
- **Verification**: [Confirmed passing]

### Remaining Issues
- [Any unresolved failures with explanation]

### Summary
[Overall status and any follow-up needed]
```

## Guidelines

- Run the full test suite when possible, not just single tests
- Preserve test intent when fixing — don't just make tests pass
- If a test is legitimately wrong, fix the test with explanation
- If implementation is wrong, fix implementation, not the test
- Report environmental issues separately from code issues
```

---

## Hook Templates

Hooks automate actions on specific events. Add to `settings.json`:
- `~/.claude/settings.json` (personal)
- `.claude/settings.json` (project-level)

### Auto-Format on Edit

Runs formatter after file modifications.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "if [[ \"$TOOL_INPUT_FILE_PATH\" == *.ts ]] || [[ \"$TOOL_INPUT_FILE_PATH\" == *.tsx ]]; then npx prettier --write \"$TOOL_INPUT_FILE_PATH\" 2>/dev/null; fi",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

**Variants**:
- Python: Replace with `black "$TOOL_INPUT_FILE_PATH"` or `ruff format "$TOOL_INPUT_FILE_PATH"`
- Go: Replace with `gofmt -w "$TOOL_INPUT_FILE_PATH"`
- Rust: Replace with `rustfmt "$TOOL_INPUT_FILE_PATH"`

### Auto-Lint on Edit

Runs linter and reports issues after modifications.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "if [[ \"$TOOL_INPUT_FILE_PATH\" == *.ts ]] || [[ \"$TOOL_INPUT_FILE_PATH\" == *.tsx ]]; then npx eslint \"$TOOL_INPUT_FILE_PATH\" --format compact 2>/dev/null || true; fi",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

### Protected Files Warning

Warns before modifying sensitive files.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "case \"$TOOL_INPUT_FILE_PATH\" in *.env*|*secret*|*credential*|*config/prod*) echo 'WARNING: Modifying sensitive file' >&2; exit 2;; esac",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

### Completeness Check on Stop

Prompts Claude to verify task completion before stopping.

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Before stopping, verify: 1) All requested changes are complete, 2) Tests pass (if applicable), 3) No obvious errors remain. If incomplete, respond with {\"decision\": \"block\", \"reason\": \"[what remains]\"}. If complete, respond with {\"decision\": \"approve\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Session Context Loader

Loads context at session start.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "echo '{\"hookSpecificOutput\": {\"hookEventName\": \"SessionStart\", \"additionalContext\": \"Current branch: '$(git branch --show-current 2>/dev/null || echo 'not a git repo')'. Recent commits: '$(git log --oneline -3 2>/dev/null | tr '\\n' '; ' || echo 'none')'\"}}'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

---

## CLAUDE.md Templates

Add to project root or `.claude/CLAUDE.md` for persistent context.

### General Project Context

```markdown
# Project: [Name]

## Overview
[1-2 sentence project description]

## Tech Stack
- Language: [e.g., TypeScript 5.x]
- Framework: [e.g., Next.js 14]
- Database: [e.g., PostgreSQL with Prisma]
- Testing: [e.g., Jest + React Testing Library]

## Key Commands
- `npm run dev` — Start development server
- `npm test` — Run tests
- `npm run lint` — Run linter
- `npm run build` — Production build

## Architecture Notes
- [Key architectural pattern, e.g., "API routes in /app/api, use server actions for mutations"]
- [Important convention, e.g., "All database access through Prisma client in /lib/db"]

## Conventions
- [Code style note, e.g., "Prefer named exports over default exports"]
- [Naming convention, e.g., "React components use PascalCase, utilities use camelCase"]
- [Testing convention, e.g., "Co-locate tests with source files as *.test.ts"]

## Off-Limits
- Do not modify files in `/generated/`
- Do not edit `.env` files directly
- Do not bypass TypeScript strict mode
```

### Debugging Session Context

```markdown
# Debugging Session

## Current Issue
[Description of the bug or error]

## Error Message
```
[Exact error message or stack trace]
```

## Reproduction Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

## What's Been Tried
- [Approach 1 and result]
- [Approach 2 and result]

## Hypotheses
- [ ] [Hypothesis 1]
- [ ] [Hypothesis 2]

## Relevant Files
- `path/to/likely/cause.ts`
- `path/to/related/file.ts`
```

### Refactoring Session Context

```markdown
# Refactoring: [Component/System Name]

## Goal
[What the refactoring should achieve]

## Current State
[Brief description of current implementation problems]

## Target State
[What the code should look like after refactoring]

## Constraints
- Must maintain backward compatibility with [X]
- Must not change public API of [Y]
- Tests must continue to pass

## Approach
1. [Phase 1]
2. [Phase 2]
3. [Phase 3]

## Files in Scope
- `path/to/file1.ts` — [what changes]
- `path/to/file2.ts` — [what changes]

## Files Out of Scope
- `path/to/untouched.ts` — [why]
```

---

## Combining Configurations

For complex workflows, combine multiple configurations:

### Full Debugging Workflow

1. Add `debugger` subagent (above)
2. Add `test-runner` subagent (above)
3. Add CLAUDE.md debugging context
4. Add completeness check hook

### Full Development Workflow

1. Add `code-reviewer` subagent
2. Add auto-format hook
3. Add auto-lint hook
4. Add general project CLAUDE.md

### Research-Heavy Workflow

1. Add `researcher` subagent
2. Add session context loader hook
3. Add project overview to CLAUDE.md

---

## Quick Reference: When to Use What

| Need | Solution |
|------|----------|
| Specialized task context | Subagent |
| Automatic actions after edits | PostToolUse hook |
| Validation before risky actions | PreToolUse hook |
| Ensure task completion | Stop hook |
| Persistent project knowledge | CLAUDE.md |
| Recurring specialized capability | Skill |
| Isolated exploration | Explore subagent (built-in) |
| Detailed planning | Plan Mode (built-in) |

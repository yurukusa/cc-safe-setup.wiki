# CLAUDE.md Best Practices

How to write a CLAUDE.md that saves tokens and improves Claude Code's behavior. Based on 800+ hours of autonomous operation.

## The #1 Rule: Shorter = Cheaper

CLAUDE.md is included in **every single API call**. A 500-line CLAUDE.md costs thousands of tokens per turn in system prompt overhead.

**Measured result**: Reducing CLAUDE.md from 100 lines to 35 lines improved cache read ratio from 89% to 95% and cut token consumption by ~40%.

## 5 Patterns That Work

### 1. Allowlist over Blocklist

```markdown
# ❌ Blocklist (always incomplete)
- Don't use rm -rf
- Don't use git reset --hard
- Don't use git push --force

# ✅ Allowlist (secure by default)
## Allowed operations
- File reads: always ok
- git commit: ok (no direct push to main)
- File deletion: only files you created
Anything not listed: ask before executing.
```

### 2. One Good Example > Ten Rules

```markdown
# ❌ Vague
Write clear commit messages.

# ✅ Concrete
Commit messages: include "why".
✓ fix: prevent duplicate API calls on rapid button clicks
✗ fix bug
```

### 3. Add "Why" in One Line

```markdown
# ❌ Rule without reason (gets ignored at edge cases)
Put tests in __tests__/

# ✅ Rule with reason (Claude applies to similar cases)
Put tests in __tests__/
  Why: placing in src/ contaminates build output, increasing bundle size
```

### 4. Tables for Decision Logic

```markdown
| Situation | Decision |
|-----------|----------|
| Tech choice | most popular option |
| Unclear requirements | simplest interpretation |
| Performance vs readability | readability (unless profiled) |
| Security | always the safe option |
```

### 5. Move Enforcement to Hooks

If a rule is safety-critical, don't rely on CLAUDE.md compliance. Use a hook:

```markdown
# In CLAUDE.md (2 lines instead of 6)
## Safety
Hooks auto-block destructive commands and credential exposure.
Don't retry operations that hooks block.
```

The actual enforcement happens in `settings.json` hooks — not in the instruction file.

## What NOT to Put in CLAUDE.md

- **File paths that change**: Claude can discover these with `Glob`
- **Entire API schemas**: Use Skills files loaded on demand
- **Step-by-step tutorials**: Move to `.claude/commands/` as slash commands
- **Things hooks enforce**: Don't write "don't rm -rf" if a hook blocks it

## Recommended Structure (Under 35 Lines)

```markdown
# Project: [name]
[1-line description]

## Stack
[language, framework, key dependencies]

## Commands
- test: [command]
- build: [command]
- lint: [command]

## Conventions
[3-5 most important rules with "why"]

## Safety
Hooks handle: [list what hooks enforce]
Don't retry blocked operations.
```

## Learn More

- [Token Optimization Guide](Token-Optimization-Guide) — broader token savings beyond CLAUDE.md
- [Token FAQ](Claude-Code-Token-FAQ) — common token problems and solutions
- [Token Checkup](https://yurukusa.github.io/cc-safe-setup/token-checkup.html) — free diagnostic tool
- [CLAUDE.md Analyzer](https://yurukusa.github.io/cc-safe-setup/claudemd-analyzer.html) — check your CLAUDE.md token efficiency

For the complete optimization framework (10 chapters, templates, 800h of data): [Token Book](https://yurukusa.github.io/cc-safe-setup/token-book.html) (¥2,500 / ~$17)

# Claude Code Token Optimization Guide

Your Max plan ($200/month) running out in 15 minutes? You're not alone — [#42796](https://github.com/anthropics/claude-code/issues/42796) has 2,600+ reactions.

## Quick Diagnosis

1. **[Version Check](https://yurukusa.github.io/cc-safe-setup/version-check.html)** — Is your version affected by cache inflation?
2. **[Token Checkup](https://yurukusa.github.io/cc-safe-setup/token-checkup.html)** — 5-question diagnostic
3. **[Cache Health](https://yurukusa.github.io/cc-safe-setup/cache-health.html)** — Paste `/cost` output for detailed analysis

## Known Issues (April 2026)

| Issue | Impact | Versions |
|-------|--------|----------|
| [Cache creation inflation (#46917)](https://github.com/anthropics/claude-code/issues/46917) | +40% to +120% tokens | v2.1.100+ |
| [TTL regression (#46829)](https://github.com/anthropics/claude-code/issues/46829) | +20-32% cost | All (server-side) |
| [Background session drain](#background-sessions) | Up to 78% quota waste | All |

## Top 5 Free Fixes

### 1. Add `.claudeignore`

```
node_modules/
dist/
build/
*.log
coverage/
```

Prevents Claude from reading build artifacts. Saves thousands of tokens per session.

### 2. Pin to v2.1.98

```bash
npm i -g @anthropic-ai/claude-code@2.1.98
```

Avoids cache creation inflation. See [version comparison](https://yurukusa.github.io/cc-safe-setup/version-check.html).

### 3. Use `/compact` at 75%

Don't wait for auto-compact (fires at 93%). Manual `/compact` at 75% context usage preserves more context and costs less.

### 4. Disconnect unused MCP servers

Each MCP server injects its full tool schema into context on every turn — both sides. One server can add 18,000+ tokens per message.

### 5. Install token guard hooks

```bash
npx cc-safe-setup
```

Installs 8 safety hooks including large-read-guard (warns on 100KB+ files) and duplicate-read-detector.

## <a name="background-sessions"></a>Background Session Drain

Sessions left open in other terminals continue making API calls (auto-compacts, retros, hook processing). One case: background sessions consumed 78% of quota. **Exit unused sessions with `/exit`.**

## Full Guide

For comprehensive optimization (CLAUDE.md patterns, hook design, subagent strategy, workflow design, real measurements):

- **[Token Book](https://yurukusa.github.io/cc-safe-setup/token-book.html)** — 10 chapters, 44,000 words, copy-paste templates. ¥2,500 (~$17). Based on 800+ hours of operation data.
- **[Safety Guide](https://zenn.dev/yurukusa/books/6076c23b1cb18b)** — Hook design patterns. ¥800, Chapter 3 free.

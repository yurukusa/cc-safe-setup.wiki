# Claude Codeのトークン消費を半分にする方法

Claude Codeのトークン消費を800時間の自律運用で半分に減らした方法をまとめる。

## まず診断する

1. **[Token Checkup](https://yurukusa.github.io/cc-safe-setup/token-checkup.html)** — 5つの質問で消費パターンを診断（30秒）
2. **[Cache Health](https://yurukusa.github.io/cc-safe-setup/cache-health.html)** — /costの出力を貼り付けて即診断
3. **[CLAUDE.md Analyzer](https://yurukusa.github.io/cc-safe-setup/claudemd-analyzer.html)** — トークン効率チェック

## 5つの対策

### 1. CLAUDE.mdを35行以下にする（効果: -40%）

CLAUDE.mdの全行が毎回APIに送信される。100行→35行に整理しただけでキャッシュヒット率89%→95%、トークン消費約40%減少。

### 2. hookでトークン浪費を自動検知する

```bash
npx cc-safe-setup --install-example token-spike-alert
```

### 3. サブエージェントを適切に使い分ける（効果: -30%）

- 広範な検索 → サブエージェント ✅
- 単純なGrep → メインで実行 ✅（サブエージェント起動コスト7,000トークンを節約）

### 4. /compactを戦略的に使う

コンテキスト50%超えたらタスク区切りで実行。頻繁すぎるとキャッシュ破壊。

### 5. Opus 4.7に注意する

Opus 4.7は最大4倍のトークン消費（[#49541](https://github.com/anthropics/claude-code/issues/49541)）。`claude --model claude-opus-4-6` で固定。

詳細: [Opus 4.7 Survival Guide](https://yurukusa.github.io/cc-safe-setup/opus-47-survival-guide.html)（22セクション / 38+ Issues追跡中）

## 安全対策も同時に

```bash
npx cc-safe-setup          # 8つの基本安全hook
npx cc-safe-setup --opus47  # Opus 4.7専用の4つの防御hook
```

## さらに詳しく

**[Token Book — Claude Codeのトークン消費を半分にする](https://zenn.dev/yurukusa/books/token-savings-guide)**（¥2,500・はじめに+第1章 無料）

10章・44,000字。CLAUDE.mdテンプレート、hook設定、16の症状別トラブルシューティングを収録。

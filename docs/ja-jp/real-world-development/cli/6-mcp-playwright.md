---
title: "レッスン 6 - Playwright MCP で機能を検証する"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Playwright MCP サーバーを使用し、Copilot CLI に実ブラウザーでフィルター機能を検証させます。

## MCP を設定する

リポジトリの MCP 設定に Playwright サーバーを追加します。

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

## ブラウザーでテストする

```text
Using Playwright, open http://localhost:4321, apply category and publisher filters, combine both filters, and report any behavior that differs from the acceptance criteria.
```

テスト結果を確認し、問題があれば Copilot に修正を依頼してからプルリクエストを更新します。

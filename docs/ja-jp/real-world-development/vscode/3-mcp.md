---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

フィルター機能をブラウザーで確認します。手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させてテストします。

この演習では、次の作業を行います。

- Model Context Protocol（MCP）と MCP サーバーについて学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能をテストさせます。
- ブランチを公開してプルリクエストを作成します。

## Model Context Protocol（MCP）とは

MCP は、エージェントをエディター外のツールやサービスに接続する標準的な方法です。

![エージェントモードの内部動作と、MCP サーバーや VS Code 拡張機能から提供されるツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

MCP サーバーは、AI エージェントと GitHub API、ブラウザー、npm パッケージなどの外部ツールの橋渡しをします。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**は、リポジトリ、Issue、プルリクエストを管理する API へのアクセスを提供します。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**は、ページ移動、フォーム入力、ボタン操作などのブラウザー自動化を提供します。

> [!CAUTION]
> MCP サーバーはプロジェクトの依存関係と同様に慎重に扱ってください。ソース、公開元、セキュリティ影響を確認し、信頼できるサーバーだけにアクセス権を付与してください。

## MCP 設定を確認する

`.vscode/mcp.json` に利用可能な MCP サーバーを設定します。

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

この設定はプロジェクトテンプレートに含まれており、前の演習で Copilot が Issue を確認できるようにします。

## Playwright MCP サーバーを追加する

`.vscode/mcp.json` に `playwright` を追加します。

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

ファイルを保存します。`playwright` はローカルサーバーで、Codespace 内では `--headless` によりブラウザーを非表示で実行します。

## サーバーを起動して信頼する

1. `.vscode/mcp.json` の `playwright` エントリの **Start** を選択します。
2. VS Code が信頼確認を求めたら、設定を確認して信頼します。

## フィルター機能をテストする

アプリを `http://localhost:4321` で起動し、次のプロンプトを送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot がブラウザーで各条件を確認し、結果を報告します。Issue の受け入れ基準と照合し、問題があれば修正を依頼してから PR を作成します。

## ブランチを公開して PR を作成する

1. **Source Control** で変更を確認し、ステージします。
2. コミットメッセージを作成し、**Publish** でブランチを公開します。
3. Copilot Chat で新しいセッションを開始し、エージェントモードを選択します。
4. 現在のブランチに対応するフィルター Issue を見つけて PR を作成するよう依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

生成されたリンクで PR を確認します。まだマージしないでください。

## まとめと次のステップ

MCP サーバーを使ってフィルター機能をブラウザーでテストし、ブランチと PR を作成しました。

次に、アクセシビリティレビュー向けのカスタムエージェントを作成します。[演習 4 - カスタムエージェント][next-lesson]に進んでください。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/

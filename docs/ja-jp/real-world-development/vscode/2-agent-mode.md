---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数ファイルの変更、テスト、デバッグが必要になることがあります。Copilot エージェントモードは、IDE 内でプロジェクトを調査し、必要な変更を加え、テストなどのタスクを実行し、検出した問題の修正を支援します。

> [!NOTE]
> エージェントモードと cloud agent は用途が異なります。エージェントモードは IDE 内で高速なフィードバックを得ながら作業します。cloud agent は Issue とプルリクエストを通じて非同期に作業します。

この演習では、エージェントモードがプロジェクトを調査して関連ファイルを特定し、UI とデータ層全体に調整された変更を加える方法を学びます。

## シナリオ

ゲーム数が増えるため、ユーザーがカテゴリとパブリッシャーでフィルターできるようにします。前の演習で publishers ヘルパーを追加したため、残りのデータ層、UI、テストをエージェントモードで完成します。

## Tailspin Toys サイトを起動する

1. `main` に戻り、フィルター用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 開発サーバーを起動します。

   ```bash
   npm run dev
   ```

3. ターミナルに表示された `http://localhost:4321` を開きます。Codespace の場合、ローカル URL は Codespace のプライベートトンネルにリダイレクトされます。

## バックログを確認する

Copilot Chat で **Agent** を選択し、リポジトリの Issue を確認して優先順位を付けます。

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

## インストラクションファイルを確認する

`.github/instructions/ui.instructions.md` を開き、アーキテクチャ、コンポーネント設計、テスト、アクセシビリティに関するガイドラインを確認します。

> [!TIP]
> インストラクションファイルから他のインストラクションファイルやプロジェクトファイルを参照できます。

## フィルター機能を実装する

次の変更をエージェントモードに実行させます。

- データ層のフィルター処理を追加または更新する
- フィルター動作のテストを追加または更新する
- ゲーム一覧ページのフィルター UI を更新する

Copilot Chat のコンテキストとして `ui` インストラクションを選択し、次のプロンプトを送信します。

```plaintext
Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
```

Copilot がプロジェクトを調査し、ファイルを変更し、テストを実行するまで待ちます。提案された変更を確認し、テストを実行するかどうかを求められたら **Continue** を選択します。

> [!CAUTION]
> AI が生成したコードは必ず確認してください。

ブラウザーでフィルター機能を確認し、問題がなければ **Keep** を選択します。

## まとめと次のステップ

エージェントモードを使って、UI、データ層、テストをまたぐフィルター機能を実装しました。

次に、Playwright MCP サーバーで機能をブラウザーからテストします。[演習 3 - Playwright MCP サーバーで機能をテストする][next-lesson]に進んでください。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/

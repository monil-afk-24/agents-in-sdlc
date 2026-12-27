---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]は、特定のタスクや領域に合わせた専門 AI アシスタントです。リポジトリの `.github/agents` に Markdown ファイルを定義することで、集中したインストラクション、ベストプラクティス、コーディングパターンを Copilot に提供できます。

カスタムエージェントは `.github/agents` または `~/.copilot/agents` の Markdown ファイルで定義します。ファイルには `name` と `description` を含む YAML フロントマターと、エージェントの動作を定義するプロンプトを記載します。

カスタムエージェントと[エージェントスキル][agent-skills-concept]の関係は、カスタムエージェントが作業者、スキルがツールに相当する形で整理できます。

> [!NOTE]
> カスタムエージェントには唯一の正しい作成方法があるわけではありません。環境とシナリオに合わせてテストし、反復改善してください。

## シナリオ

Tailspin Toys のサイトでは、すべての利用者が利用できるアクセシブルな実装が求められています。デザインチームは、ユーザーがオン・オフできるハイコントラストモードの追加を依頼しました。

この演習では、アクセシビリティカスタムエージェントを確認し、Copilot Chat でハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

1. `main` の最新状態から、アクセシビリティ用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開きます。
3. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` のフロントマターが必要です。

4. 責任範囲、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使用する

1. Copilot Chat のエージェント一覧から **Accessibility agent** を選択します。
2. 次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

3. Copilot がコードベースを調査し、Astro コンポーネント、CSS、テストなどへの変更案を提示します。
4. 各差分を確認し、必要な変更を保持します。

## まとめと次のステップ

アクセシビリティカスタムエージェントを使い、ハイコントラストモードを実装しました。

次に、エージェントの作業を監視し操作します。[演習 5 - エージェントの監視と管理][next-lesson]に進んでください。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

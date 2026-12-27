---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムインストラクション][previous-lesson] |
|:--|

多くの組織では技術的負債に課題を抱えています。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残った機能要求などがあります。GitHub Copilot cloud agent は、コード更新や機能追加などのタスクを自律的に実行し、作業完了後にレビュー用のドラフト PR を作成します。

この演習では、次の内容を確認します。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- Issue のスコープを明確にする重要性
- Issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys では、ドキュメントの不足や関連ゲームの表示機能などを、cloud agent に任せて解決します。

## Copilot cloud agent を利用する

[Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)はバックグラウンドでタスクを実行します。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、進捗を追跡するドラフトプルリクエストを作成し、環境をセットアップして作業を開始します。

> [!TIP]
> タスクのスコープは明確に定義してください。[cloud agent のベストプラクティス][cloud-agent-best-practices]に従い、目標、制約、完了条件を具体的に記載します。

## 開発環境をセットアップする

cloud agent は作業環境に GitHub Actions を使用します。リポジトリの `.github/workflows/copilot-setup-steps.yml` でセットアップワークフローを設定すると、作業前に必要な依存関係やツールを準備できます。

このラボでは、Node.js、npm 依存関係、Playwright、データベースのセットアップが事前に構成されています。

## ドキュメントの不足を解消する

1. 新しいブラウザータブでリポジトリを開きます。
2. **Issues** タブを選択し、**New issue** を選択します。
3. **Blank issue** を選択します。
4. タイトルを `Code lacks documentation` にします。
5. 説明に、TSDoc ドキュメントコメントが必要な場所へコメントを追加する要件を記載します。
6. Issue を作成し、右側の **Assign to Copilot** から Copilot に割り当てます。
7. 作成されたドラフト PR を確認し、セッションの進行状況を監視します。

## 関連ゲームセクションを追加する

Copilot にゲーム詳細ページへ関連ゲームを表示する機能を依頼します。

1. リポジトリに新しい Issue を作成します。
2. タイトルを `Show related games on the game details page` にします。
3. 次の要件を記載します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Issue を作成し、**Assign to Copilot** を選択します。

## まとめと次のステップ

Issue を Copilot に割り当てると、cloud agent がバックグラウンドで環境を構築し、計画を立てて非同期に作業を実行します。

次に、カスタムエージェントを作成して使用します。[次のレッスン: カスタムエージェント][next-lesson]に進んでください。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment

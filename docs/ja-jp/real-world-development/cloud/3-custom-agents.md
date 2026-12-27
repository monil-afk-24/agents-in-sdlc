---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]は、開発ワークフロー内の特定のタスクや領域に合わせた専門 AI アシスタントです。リポジトリの `.github/agents` に Markdown ファイルを定義することで、集中したインストラクション、ベストプラクティス、コーディングパターン、ドメイン知識を Copilot に提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには少なくとも `name` と `description` を含む YAML フロントマターを設定し、エージェントの動作と専門知識を定義します。

カスタムエージェントと[エージェントスキル][agent-skills-concept]は役割が異なります。カスタムエージェントは作業者、スキルはツールと考えると整理しやすくなります。

> [!NOTE]
> カスタムエージェントには唯一の正しい作成方法があるわけではありません。環境とシナリオに合わせてテストし、反復改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## アクセシビリティカスタムエージェントを確認する

このワークショップでは、アクセシビリティ用のカスタムエージェントが用意されています。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` のフロントマターが必要です。

3. アクセシブルな Web サイトを生成するための責任、ベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## Issue を作成して割り当てる

1. リポジトリを開き、**Issues** の **New issue** を選択します。
2. タイトルを `Add high contrast mode to website` にします。
3. 説明には、ハイコントラストモードの切り替え、ローカルストレージへの設定保存を記載します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. Issue を作成し、**Assign to Copilot** を選択します。
5. カスタムエージェント一覧から **Accessibility agent** を選択します。
6. **Assign** を選択します。

## まとめと次のステップ

カスタムエージェントはチームの専門知識と標準を再利用可能なエージェントとしてコード化します。

次に、エージェントセッションを監視して操作します。[演習 4 - エージェントの監視と管理][next-lesson]に進んでください。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/

---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使うと、GitHub Copilot がクラウド上で非同期に作業します。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリの調査、変更、プルリクエストの作成を進めるため、学習者は他の作業に集中できます。

この演習では、cloud agent が従うカスタムインストラクションを追加し、GitHub Issue を割り当てて作業を実装させます。カスタムエージェントを使ってアプローチを調整し、エージェントダッシュボードでセッションを監視・操作して、最後にプルリクエストを確認し、結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|------|----------|------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタムインストラクション][ex1] | コンテキスト | cloud agent が従うカスタムインストラクションを追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し操作します |
| [5. 繰り返し改善][ex5] | レビュー | PR を確認し、Copilot の作業を反復改善して次のステップを選択します |

## 前提条件

ワークショップに参加する前に、次の準備を確認してください。

- [ ] アクティブな **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを持つ GitHub アカウント
- [ ] アカウントまたは Organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、認証済み学生であれば [GitHub Education][callout-student-plan-education] から GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランが対象です。Copilot Business または Enterprise では、管理者が Organization に対して有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP を扱いません。Copilot で MCP サーバーを使用する方法については、[CLI ワークショップ](../cli/)または [VS Code ワークショップ](../vscode/)を参照してください。

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/

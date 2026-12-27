---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

これらの演習では、Copilot CLI のインストールと認証から始め、カスタム命令でプロジェクトのコンテキストを与えます。そのうえで、星評価を追加する小さな変更から、エージェントモード、カスタム命令、エージェントスキル、Playwright MCP を使ったブラウザーテストまで進めます。最後に、QA エージェント、プルリクエスト、スラッシュコマンド、振り返りを確認します。また、[GitHub Copilot CLI と Foundry を使う全 3 モジュールのオプションシリーズ][foundry]では、モデルを準備し、ホスト型エージェントを構築してデプロイし、サイトに統合できます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する][ex2] | 小さな変更 | 最初の会話とプルリクエストを作成する |
| [3. エージェントモード][ex3] | エージェントモード | モードを切り替えて小さな機能を実装する |
| [4. カスタム命令][ex4] | コンテキスト | プロジェクト固有の命令を追加する |
| [5. エージェントスキル][ex5] | スキル | 専門スキルで Copilot を強化する |
| [6. Playwright MCP][ex6] | 外部ツール | MCP サーバーを追加し、ブラウザーで機能をテストする |
| [7. QA エージェント][ex7] | レビュー | ブランチの変更を確認してフィードバックする |
| [8. プルリクエストを作成する][ex8] | GitHub | レビュー済みの変更をプルリクエストにまとめる |
| [9. CLI の便利な機能][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agent への委任を確認する |
| [10. 振り返り][ex10] | まとめ | 重要な概念と次のステップを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/

---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオと実際のアプリケーション、共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。計画、コード作成、動作テスト、プルリクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

Tailspin Toys の新しい開発者になった学習者は、ボードゲームのクラウドファンディングを提供する架空の企業で働きます。チームのバックログはすでに GitHub Issues に登録されており、取り組む準備が整っています。フィルターやページネーションなどの機能開発に加えて、アクセシビリティやコーディング規約などの品質改善も含まれています。

## 環境を選択する

GitHub Copilot は作業環境に合わせて利用できます。構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モード、オートパイロットモード、インストラクション、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを扱います。

### [GitHub Copilot app][app]

並行エージェントセッション、セッションモードの切り替え、キャンバスでの共同作業、GitHub Issues とプルリクエストの管理をデスクトップ app で行います。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を進行管理し、エージェントが作成するプルリクエストを確認します。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを使います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/

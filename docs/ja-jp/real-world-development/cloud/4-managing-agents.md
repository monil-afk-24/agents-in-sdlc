---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

複数のタスクを cloud agent に割り当てる場合でも、進行状況を監視し必要に応じて操作できることが重要です。GitHub の[エージェントページ][agents-page]から、開いているプルリクエストを持つすべてのエージェントタスクを確認し、セッションを操作できます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を要求します。

## Copilot cloud agent のタスクを確認する

1. [Copilot エージェントページ](https://github.com/copilot/agents)を開きます。
2. 割り当てたタスクと実行状況を確認します。
3. 実行中のタスクを選択し、コードのチェックアウト、環境の準備、MCP サーバーのセットアップ、タスクの実行などを確認します。
4. 右側のプルリクエストペインで変更ファイルを確認します。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

## cloud agent を操作する

ハイコントラストモードに加えてライトモードも追加したい場合は、実行中のセッションに追加の指示を送ります。

1. ハイコントラストモードのタスクを選択します。
2. タスクがセットアップを完了し、作業を開始するまで数分待ちます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押して送信します。
5. Copilot が指示を認識し、作業フローに反映することを確認します。

## まとめと次のステップ

エージェントページを使うと、タスクの監視だけでなく、実行中のセッションに追加指示を送ってスコープを調整できます。

次に、Copilot が作成したプルリクエストを繰り返し改善します。[演習 5 - Copilot の作業を反復改善する][next-lesson]に進んでください。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview

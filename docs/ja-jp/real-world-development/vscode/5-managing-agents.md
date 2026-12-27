---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

エージェントモードでは、Copilot がコードベースを調査し、変更案を提示し、ファイルを編集し、コマンドを実行します。Copilot Chat では各ツール呼び出しとファイル編集をリアルタイムで確認でき、差分ごとに変更を保持または取り消し、追加指示で作業を調整できます。

この演習では、次の作業を行います。

- アクセシビリティエージェントの作業をリアルタイムで監視します。
- 提案されたファイル編集を確認して保持または取り消します。
- 実行中のセッションにライトモード切り替えを追加します。

## Copilot の進行状況を監視する

1. Exercise 4 の Copilot Chat に戻ります。
2. エージェントがファイルを読み取り、編集し、ターミナルコマンドを実行する様子を確認します。
3. 差分が表示されたら、**Keep** で保持、**Undo** で取り消します。
4. **Files changed** を開いて、セッション中に変更されたファイルの一覧を確認します。

> [!NOTE]
> ターミナルコマンドなどの権限が必要な操作では、エージェントが **Allow** を表示します。実行内容を確認し、安全な場合のみ承認してください。

エージェントがハイコントラストモードの実装を完了するまで待ちます。

## ライトモードを追加する

同じチャットセッションで、ライトモード切り替えを追加します。

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

エージェントは既存のコンテキストを維持しながら、ライトモードの変更案を提示します。各差分を確認し、不要な変更は **Undo**、必要な変更は **Keep** を選択します。

作業方向を変更したい場合は、チャット入力欄の **Stop** ボタンでエージェントを停止し、明確な追加指示を送信します。

## 作業セットを確認する

1. VS Code の **Source Control** を開きます。
2. 変更された Astro コンポーネント、スタイル、テストを確認します。
3. ARIA 属性、キーボードナビゲーション、セマンティック HTML、local storage による設定保存を確認します。
4. 問題がなければステージしてコミットします。

## まとめと次のステップ

エージェントモードで作業をリアルタイム監視し、差分を確認し、追加指示でライトモードを実装しました。

次のレッスンでアクセシビリティの変更をプルリクエストとして公開します。[演習 6 - Copilot の作業を反復改善する][next-lesson]に進んでください。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/

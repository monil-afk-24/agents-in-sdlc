---
title: "レッスン 2 - 星評価を追加する: クイックな改善"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したら、次はプロジェクトへの最初の変更を行います。変更は小さくします。ゲームには既にデータとして星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントにその評価を表示させ、変更を確認し、最初のプルリクエストとしてマージします。

このレッスンでは、次の操作を行います。

- 機能ブランチで Copilot との会話を開始します。
- エージェントにプロジェクトへの小さな変更を依頼します。
- `/diff` を使って変更を確認します。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲームの詳細ページには既に表示されています。一方、ホームページのゲームカードにはタイトル、カテゴリー、発行元、説明しか表示されていません。ウォームアップとして、エージェントに既存の評価を各カードに表示させます。これは小規模で自己完結した変更で、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLI を使ってタスクに取り組む場所です。Copilot app と異なり、通常の CLI 会話では専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存した会話に戻ることもでき、その間もファイルとブランチは通常のディスク上の Git 状態として保持されます。

会話には主に次の 3 要素があります。プロンプトとエージェントの応答、プロジェクトを調査してファイルを編集するエージェントのツール操作、`/diff` で確認できる変更です。

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を進めます。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. 開いていない場合は、次のコマンドを使って Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` スラッシュコマンドを実行し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトを使って変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査し、ゲームの詳細を表示するファイルを特定して、必要なコードを作成します。これで、Copilot CLI を使って新しい機能を追加できました。

## 差分を確認する

小さな変更でも、AI が生成した変更はすべてマージ前に確認してください。ここで Copilot CLI 内から変更を確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価が存在する場合はゲームカードに数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗がある場合は修正を依頼します。
5. 確認が完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot はほかの生成 AI ツールと同様、決定論的ではなく確率的に動作します。完全に一致する実装を期待するのではなく、動作を確認してください。

## 変更を確認する

コードを読むだけで動作を確認したと思うのは不十分です。Codespaces が転送するブラウザーで更新後のユーザーインターフェイス（UI）を確認できるよう、Copilot に Web サイトの起動を依頼します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲームカードに評価が 5 点満点で表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次に、新しいコードをマージするためのプルリクエスト（PR）を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットをプッシュして PR を作成し、PR の URL を表示します。
3. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら、Copilot CLI が表示した URL を選択します。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` を使って Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

お疲れさまでした。GitHub Copilot CLI を使って最初の変更を公開できました。具体的には、次の操作を行いました。

- 機能ブランチで集中した Copilot の会話を開始しました。
- エージェントにゲームカードへの小さな変更を依頼しました。
- `/diff` を使って変更を確認しました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初のプルリクエストを作成してマージしました。

次は、[フィルター Issue から開始し、Plan モードと Autopilot モードを使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI の概要][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

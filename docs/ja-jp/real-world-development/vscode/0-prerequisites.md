---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を始める前に、Tailspin Toys リポジトリのコピーを作成し、Codespace を起動し、Copilot Chat を準備します。

## ラボリポジトリをセットアップする

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** を選択し、**Create a new repository** を選択してコピーを作成します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベントの指示に従うか、GitHub Copilot を利用できる Organization または個人アカウントにリポジトリを作成します。

    ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパスを記録します。

> [!NOTE]
> テンプレートからリポジトリを作成すると、ワークショップで使用する GitHub Issue のバックログが自動的に作成されます。

## Codespace を作成する

1. 作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブで **+** を選択して新しい Codespace を作成します。

    ![Codespace を作成する](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習でも Codespace を使用するため、ブラウザータブを開いたままにしてください。

> [!NOTE]
> ワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。ローカルで実行する場合は、リポジトリをクローンし、VS Code で **Reopen in Container** を選択します。

## Copilot Chat とエージェントモードを準備する

Copilot Chat のエージェントモードを利用できるようにします。GitHub Codespaces を使用している場合は、拡張機能がインストール済みの可能性があります。

1. Codespace を開きます。
2. エディター右側に Copilot Chat が表示されていない場合は、上部の Copilot Chat アイコンを選択します。
3. チャットに「Hello world」と入力し、Enter キーを押します。
4. 認証が必要な場合は、GitHub アカウントでサインインします。

    ![Copilot Chat 認証プロンプト](../../../_images/ex1-copilot-authentication.png)

## まとめ

ラボリポジトリ、Codespace、Copilot Chat を準備できました。

## 次のステップ

[演習 1 - カスタムインストラクション][next-lesson]で、Copilot のプロジェクト規約を設定します。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/

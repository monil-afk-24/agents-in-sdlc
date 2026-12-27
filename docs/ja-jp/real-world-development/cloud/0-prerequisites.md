---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、インストラクションファイルの編集や cloud agent の作業確認に使用する Codespace を起動します。

## ラボリポジトリをセットアップする

[テンプレートリポジトリ][template-repository]から、自分のリポジトリを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. **Use this template** を選択し、**Create a new repository** を選択して、リポジトリのコピーを作成します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. イベント主催者の指示がある場合は、その指示に従います。個人で実施する場合は、GitHub Copilot を利用できる Organization または個人アカウントにリポジトリを作成します。

    ![リポジトリテンプレートの設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）を記録します。

## Codespace を作成する

[GitHub Codespaces][codespaces]はブラウザー上でコードの作成、実行、デバッグを行えるクラウド開発環境です。

1. 作成したリポジトリを開きます。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを開き、**+** ボタンで新しい Codespace を作成します。

    ![Codespace を作成する](../../../_images/ex0-create-codespace.png)

作成には数分かかります。作成中は、このワークショップで使用する GitHub Copilot の機能について確認してください。

> [!CAUTION]
> 後の演習で Codespace を使用します。ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers]で実行できます。どちらも必要な前提条件を整えています。ローカルで実行する場合は、リポジトリをクローンし、VS Code で **Reopen in Container** を選択してください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリと Codespace を準備できました。

## 次のステップ

cloud agent が従うカスタムインストラクションを追加します。[演習 1 - カスタムインストラクション][next-lesson]に進んでください。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/

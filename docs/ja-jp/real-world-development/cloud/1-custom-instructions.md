---
title: "演習 1 - カスタムインストラクション（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う場合、タスクを特定の方法で実行する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストを利用できる形で提供する必要があります。[インストラクションファイル][instruction-files]を使うと、Copilot に実行内容だけでなく実行方法も伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタムインストラクションとパススコープのインストラクションファイルから、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に渡る仕組みを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加します。

> [!NOTE]
> VS Code と CLI の演習とは異なり、ここでは before/after をリアルタイムで比較しません。Copilot cloud agent は GitHub Issues 上で非同期に動作するためです。後続の演習で生成されたプルリクエストを確認するときに、インストラクションファイルの影響を確認できます。

## インストラクションファイル

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データ層では常に単体テストを作成します。
- UI はダークモードを採用し、モダンな外観にします。
- コードには TSDoc ドキュメントコメントを追加します。
- 各ファイルの先頭には、ファイルの目的を説明するコメントブロックを追加します。

インストラクションファイルを使うことで、Copilot にこれらのプラクティスを伝えられます。

## カスタムインストラクションの種類

- `.github/copilot-instructions.md` は、リポジトリ全体の Copilot リクエストに送られる単一のインストラクションファイルです。プロジェクトレベルの技術スタック、構造、グローバルなコーディング規約などを記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルタイプ、タスクに適用するインストラクションファイルです。

リポジトリのインストラクションファイルを確認します。

1. `.github/copilot-instructions.md` を開きます。
2. **Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどのインストラクションを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` フィールドで TypeScript テストへの適用範囲を確認します。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` に、TSDoc ドキュメントコメントとファイルヘッダーを必須とするルールを追加します。

1. ブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` の **Code formatting requirements** セクションを開きます。
3. 次の Markdown を既存の標準の下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## コミット、プッシュ、マージする

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHubでプルリクエストを作成し、`main` にマージします。cloud agent は次の演習でこのインストラクションを読み取ります。

## まとめと次のステップ

インストラクションファイルを確認し、リポジトリ全体のドキュメント標準を追加しました。

次に、最初の Issue を Copilot cloud agent に割り当てます。[次のレッスン][next-lesson]に進んでください。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses

---
title: "演習 1 - カスタムインストラクション（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

Copilot に特定の方法で作業させる場合は、[インストラクションファイル][instruction-files]でコンテキストを提供します。

この演習では、リポジトリのカスタムインストラクションとパススコープのインストラクションファイルを確認し、新しいリポジトリ標準を追加してから同じプロンプトを再実行します。

> [!CAUTION]
> 生成コードは設定した標準と完全に一致しない場合があります。AI の出力は決定的ではありません。この演習の目的は、インストラクション更新後に動作がどのように変化するかを見ることです。

## インストラクションファイルを確認する

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
3. `.github/instructions` フォルダーで Astro、Drizzle、テストなどのインストラクションを確認します。
4. `.github/instructions/unit-tests.instructions.md` の `applyTo` で、適用対象が `**/*.test.ts` になることを確認します。

> [!NOTE]
> Copilot Chat のコード生成ではインストラクションファイルを使用できますが、コード補完や次の編集候補には使用されない場合があります。

## ブランチを作成する

```bash
git checkout -b custom-instructions
```

## インストラクション更新前のプロンプト

1. `src/lib/publishers.ts` を開きます。
2. Copilot Chat でエージェントモードを選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

生成されたヘルパーに TSDoc コメントとファイルヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` の **Code formatting requirements** セクションに次のルールを追加します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

ファイルを保存します。

## 同じプロンプトを再実行する

Copilot Chat の新しいチャットで同じプロンプトを送信し、ファイルヘッダーと TSDoc コメントが生成に反映されることを確認します。

```plaintext
Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
```

## コミットしてプッシュする

```bash
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

## プルリクエストを作成してマージする

Copilot Chat に、更新されたインストラクションと publishers ヘルパーを含む PR を作成し、バックログの Issue をクローズするよう依頼します。PR を確認し、承認して `main` にマージします。

## まとめと次のステップ

インストラクションファイルが Copilot の生成に与える影響を確認し、新しいリポジトリ標準を追加しました。

次に、エージェントモードでフィルター機能を構築します。[演習 2 - エージェントモード][next-lesson]に進んでください。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization

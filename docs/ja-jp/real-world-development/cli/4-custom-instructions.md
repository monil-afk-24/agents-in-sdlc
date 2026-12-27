---
title: "レッスン 4 - カスタムインストラクションで Copilot をガイドする"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

リポジトリのカスタムインストラクションとパススコープのインストラクションファイルを使い、Copilot CLI の出力にプロジェクト規約を反映します。

1. `.github/copilot-instructions.md` を確認します。
2. `.github/instructions` 内のファイルを確認します。
3. ファイルヘッダーと TSDoc ドキュメントコメントを追加する標準を設定します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

変更をコミットしてプッシュし、次のタスクで Copilot がインストラクションを参照することを確認します。

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards"
git push
```

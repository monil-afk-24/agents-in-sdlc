---
title: "レッスン 7 - QA エージェントを作成して使用する"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

アクセシビリティ、テスト、ブラウザー検証を担当する QA エージェントを作成し、Copilot CLI で使用します。

## QA エージェントを作成する

`.github/agents` にエージェント定義を追加し、少なくとも `name` と `description` を含む YAML フロントマターを設定します。

QA エージェントには、次の責任を記載します。

- 変更をアクセシビリティ基準と照合する
- 単体テストとブラウザーテストを実行する
- 再現可能な手順で問題を報告する
- 修正後に検証を繰り返す

## エージェントを使用する

Copilot CLI から QA エージェントを選択し、フィルター機能とアクセシビリティに関するレビューを依頼します。

```text
Review the current changes as a QA engineer. Run the relevant tests, verify the filtering behavior in a browser, and report accessibility issues with reproduction steps.
```

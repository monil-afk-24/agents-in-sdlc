---
title: "第 4 课 - 自定义指令"
description: "为 Copilot CLI 创建仓库级和任务级指令。"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

项目指令帮助 Copilot 了解技术栈、编码标准和文档要求。

1. 审查仓库中的 `.github/copilot-instructions.md`。
2. 针对特定语言或文件类型使用 `.github/instructions/*.instructions.md`。
3. 添加如 TSDoc、测试和文件注释等明确规则。
4. 再次运行相同提示，比较更新指令前后的生成结果。

> [!NOTE]
> 指令是影响生成的上下文，不是安全边界。仍需审查所有建议的更改。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

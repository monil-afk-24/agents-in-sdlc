---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI 提供斜杠命令，用于执行高级功能、查看后台信息并调整配置。在本课中，你将使用 `/context` 和 `/compact` 管理上下文，使用 `/model` 选择模型，使用 `/share` 导出或共享会话，并了解并行工作、工作树和云智能体委派等可选命令。

## 场景

核心 CLI 工作流已完成；现在继续探索上下文管理、模型切换、会话共享以及可选的[云智能体委派][about-cloud-agent]。

## 探索上下文

处理大型任务时，模型可能接近上下文窗口上限。Copilot CLI 会在必要时自动压缩对话，也可以手动检查或压缩。

1. 在仓库根目录启动 Copilot CLI。
2. 输入 `/context`，查看模型、令牌用量及上下文分区。
3. 输入 `/compact` 压缩对话，然后再次输入 `/context` 对比结果。

> [!NOTE]
> 上下文接近上限时，Copilot CLI 会自动压缩。切换到无关任务时，可使用 `/clear` 或 `/new` 开始全新对话。

## 选择模型

输入 `/model` 查看可用模型及用量信息，保留当前模型或选择其他模型；按 <kbd>Esc</kbd> 可关闭列表。

## 共享会话

`/share` 可以将会话导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

1. 输入 `/help` 查看当前版本支持的共享选项。
2. 需要共享时选择合适目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 发布前审查导出内容；会话导出可能包含提示词、回复和项目详情。

不要发布团队无意共享的仓库或对话内容。

## 可选：横向扩展或委派

- `/fleet` 可将独立子任务分配给多个子智能体并行运行。
- `/worktree` 可为独立任务创建隔离的 Git 工作树。
- `/delegate` 可将任务委派给异步工作的 Copilot 云智能体。

尝试这些可选命令前，先启动范围明确的新任务，并通过正常工作流审查结果。

## 小结和后续步骤

斜杠命令可帮助你管理上下文、选择模型、共享会话并查看后台状态。继续[审查所学内容并确定后续步骤][next-lesson]。

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent

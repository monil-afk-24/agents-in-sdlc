---
title: "第 12 课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查拉取请求并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但你仍需负责审查更改并确认站点已上线。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和拉取请求。
- 跟踪部署并验证发布后的站点。

## 场景

Space Quiz 已位于 GitHub 仓库中，但用户仍需要一种简单的方式来体验它。使用 GitHub Pages 发布单文件站点即可公开访问，无需添加服务器或运行时依赖。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。在发送提示之前，请检查审批设置和目标仓库。启用 **Approve all** 时，系统可能不会再显示单独的确认提示。

在 `space-quiz` 的 Copilot app 会话中发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只在仓库没有 README 时才添加 README。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发条件和权限。
3. 确认工作流部署默认分支，而不是未合并的拉取请求。
4. 请求必要的更正并审查更新后的差异。授权合并前，请等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的拉取请求、修改仓库的 Pages 设置并发布站点。请仅在完成审查、确认仓库和拉取请求后发送。

将 `<PR_NUMBER>` 替换为已审查拉取请求的编号，然后发送以下独立提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功的 GitHub Actions Deploy website 运行（包含 Build website、Upload artifact 和 Deploy to Pages 步骤）；以及位于 yourname.github.io/space-quiz/ 的线上 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到成功。
2. 打开报告的 URL，并确认 Space Quiz 可以加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照其给出的具体说明操作。只有站点成功部署并可加载时，才应视为任务完成。

## 小结和后续步骤

你的 Space Quiz 已通过线上站点提供，并且你已亲自验证部署，而不仅仅依赖智能体的报告。继续学习 [第 13 课：审查和后续步骤][next-lesson]。

[next-lesson]: ../13-review/

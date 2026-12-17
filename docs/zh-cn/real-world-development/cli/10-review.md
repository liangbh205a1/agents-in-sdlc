---
title: "练习 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目并找到了预置的筛选功能 issue；
- 添加了星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求（PR）；
- 从筛选功能 issue 开始，在 Plan 模式中确定方案、在 Autopilot 模式中实现，并在 Interactive 模式中审查；
- 使用自定义说明引导智能体、自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查；
- 添加了 Playwright 模型上下文协议（MCP）服务器，并通过真实浏览器体验筛选功能；
- 创建并选择 QA 自定义智能体，评估需求、覆盖范围、技能结果和浏览器证据；
- 审查了完整的筛选功能更改，并批准为筛选功能 PR 启用 Agent Merge；
- 探索了用于上下文、模型、共享以及可选云端委派的斜杠命令。

## 已交付的内容

本研讨会包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：** 实现筛选功能、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一段对话和同一分支。为简化研讨会，我们将这些工作合并到了一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 综合检查了这些结果、需求和测试覆盖范围，然后才创建 PR。

添加的测试应弥补真实缺口；QA 运行不需要新增测试也可能是正确的。授权合并前，请审查代码和证据；如果代码更改影响了证据，也要重新检查。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义技能、创建 QA 配置并设置 MCP 服务器。可以在多个对话中复用这些配置，并根据团队需求调整。说明用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专用角色，MCP 服务器用于连接外部工具。请检查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在实现前考虑方案，使用 **Interactive** 跟进聚焦的小改动，使用 **Autopilot** 处理范围明确的任务。日常编辑可选择更快的模型，复杂工作则选择能力更强的模型。

上下文仍和基础设施同样重要。清晰说明要构建*什么*、*为什么*构建以及*如何*实现，会显著影响输出。

## 继续探索

你已学习核心工作流。还可以了解一些 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改；
- 使用 `/rubber-duck` 讨论问题并获得另一种观点；
- 使用 `/fleet` 并行编排独立子任务；
- 使用 `/worktree` 隔离单独任务；
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 后续步骤

提高任何工具使用能力的最佳方式就是持续练习！可以用它处理生产代码、个人项目，或者多年来一直想构建却尚未着手的小应用。与团队分享经验，也向团队成员学习。别忘了继续探索文档。

如果想通过终端扩展 Tailspin Toys，可以继续选修 [Foundry Backer Concierge 系列][foundry]。若想了解其他环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

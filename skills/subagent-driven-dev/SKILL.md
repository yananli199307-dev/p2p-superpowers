---
name: coding-subagent-driven-dev
description: "执行实现计划：每个任务派全新subagent，完成后两轮审查（需求合规→代码质量）。自动连续执行不停。"
user-invocable: true
---

# Subagent 驱动开发

每个任务派一个全新 subagent，完成后两轮审查。

**核心原则：** 新 subagent 每任务 + 两阶段审查（先 spec 后 quality）= 高质量快速迭代

**连续执行：** 任务之间不中断等待用户。一直跑完所有任务。只有遇到 BLOCKED 或真正的歧义才停。

## 流程

1. 读 plan 文档，提取所有任务，建 TodoWrite
2. 对每个任务：
   - 派 implementer subagent（用 `./implementer-prompt.md` 模板填充任务内容）
   - 等 implementer 回报 → 如果是 DONE，继续审查
   - 派 spec-reviewer subagent（用 `./spec-reviewer-prompt.md` 模板）
   - 不通过 → 让 implementer 修复 → 重新审查
   - 通过 → 派 code-quality-reviewer subagent（用 `./code-quality-reviewer-prompt.md` 模板）
   - 不通过 → 修复 → 重新审查
   - 通过 → 标记任务完成
3. 全部完成后 → 调用 coding-finishing-branch

## Subagent 派发方式

使用 `sessions_spawn` 派发每个 subagent。关键：
- **context: "fork"** — 这样 subagent 不继承当前对话历史
- **给 subagent 的第一条消息 = 填充好的 prompt 模板**
- subagent 能读代码、写代码、跑测试、提交

## 模型选择

- 机械任务（1-2文件，需求明确）：快速便宜模型
- 集成任务（多文件协调）：标准模型
- 审查任务：最强模型

## 如何处理 Subagent 汇报状态

- **DONE** → 进入审查
- **DONE_WITH_CONCERNS** → 读疑虑，处理后再审查
- **NEEDS_CONTEXT** → 补充信息，重新派
- **BLOCKED** → 换更强模型，或拆分任务，或升级给用户

## 禁止

- 一次派多个 implementer（会冲突）
- 跳过审查
- spec review 没通过就开始 code review
- subagent 说"差不多"就放过
- 让 implementer 自我审查代替真实审查

---
name: coding-dispatching-parallel-agents
description: "当多个任务相互独立时，并行派发subagent加速开发。"
user-invocable: false
---

# 并行派发 Subagent

**前置条件：** 多个任务完全独立（不共享文件、无依赖关系）。

## 流程

1. 从 plan 中识别无依赖的任务组
2. 对每个任务用 implementer-prompt 模板构造消息
3. 同时派发所有 implementer subagent
4. 等全部返回后依次进行 spec review + code review

## 禁止

- 任务有文件重叠时并行派发（会冲突）
- 并行数量超过 4 个（容易乱）
- 跳过后续的逐个审查

---
name: coding-writing-plans
description: "设计方案批准后，拆解为可执行的详细任务清单。每个任务2-5分钟，精确到文件路径。"
user-invocable: true
---

# 写实现计划

从批准的设计文档出发，产出详细的实现计划。

## 流程

1. 读设计文档
2. 拆解任务 — 每个任务2-5分钟，精确到文件路径，包含验证步骤
3. 按依赖关系排序
4. 写出 plan 文档到 `docs/specs/YYYY-MM-DD-<主题>-plan.md`
5. 用户审阅批准后 → 调用 coding-subagent-driven-dev

## 任务格式

每个任务必须包含：文件路径、具体内容（函数签名/结构体）、测试要求、验证命令

## 原则

- 每个任务独立可测试
- 先基础设施后业务逻辑
- YAGNI — 只为 spec 需求拆任务

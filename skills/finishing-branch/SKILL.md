---
name: coding-finishing-branch
description: "所有任务完成后，验证、合并、清理。"
user-invocable: false
---

# 完成开发分支

## 流程

1. **最终验证** — 跑全量测试 `go test ./...`
2. **提交剩余更改**
3. **展示选项** — 合并到主分支 / 创建 PR / 保留待审查 / 放弃
4. **清理** — 删除 worktree（如果用了）

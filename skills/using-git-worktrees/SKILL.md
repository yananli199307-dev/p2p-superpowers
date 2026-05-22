---
name: coding-using-git-worktrees
description: "开始新功能开发时，创建隔离工作区，保护主分支不被污染。"
user-invocable: true
---

# Git 隔离工作区

核心原则：先在隔离区工作，确认后再合并。

## 检测是否已在隔离区

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
```

GIT_DIR != GIT_COMMON 且非 submodule → 已在隔离区。

## 创建隔离区

```bash
git worktree add -b feature/<分支名> ../项目名-<分支名>
cd ../项目名-<分支名>
```

初始化依赖，跑基线测试确认环境正常。

## 完成后

合并回主分支 → `git worktree remove` 清理隔离区。

## 禁止

- 在主分支上直接开发
- 不隔离就开始改代码

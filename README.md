# P2P Superpowers — OpenClaw 版 AI 编码方法论

> 灵感来自 [obra/superpowers](https://github.com/obra/superpowers)，适配 OpenClaw Skill 系统。

## 安装

将整个 `p2p-superpowers` 目录复制到 OpenClaw 的 skills 目录：
```bash
cp -r p2p-superpowers/skills/* ~/.openclaw/plugin-skills/
```

或者直接在 OpenClaw 配置中指定自定义 skills 目录。

## 工作流

```
💡 想法
  ↓ coding-brainstorming      — 先问清楚，不准写代码
  ↓ coding-writing-plans      — 拆成 2-5 分钟小任务
  ↓ coding-subagent-driven-dev — 每任务全新 Agent + 两轮审查
  │   ├── coding-test-driven-dev  (TDD)
  │   └── coding-code-review      (审查清单)
  ↓ coding-finishing-branch    — 验证、合并、清理
```

## 技能清单

| 技能 | 文件 | 触发方式 |
|------|------|---------|
| 编码前设计 | brainstorming/SKILL.md | 任何编码任务时 |
| 写实现计划 | writing-plans/SKILL.md | 设计批准后 |
| Subagent开发 | subagent-driven-dev/SKILL.md | 计划批准后 |
| TDD | test-driven-dev/SKILL.md | 实现阶段自动 |
| 代码审查 | code-review/SKILL.md | 审查阶段自动 |
| 完成分支 | finishing-branch/SKILL.md | 全部任务完成后 |

## Subagent 模板

`subagent-driven-dev/` 目录下三个模板文件定义了 subagent 的行为：
- `implementer-prompt.md` — 实现者
- `spec-reviewer-prompt.md` — 需求合规审查者
- `code-quality-reviewer-prompt.md` — 代码质量审查者

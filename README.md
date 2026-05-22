# P2P Superpowers — OpenClaw 版 AI 编码方法论

> 灵感来自 [obra/superpowers](https://github.com/obra/superpowers)，适配 OpenClaw Skill 系统。

## 安装

```bash
cp -r p2p-superpowers/skills/* ~/.openclaw/plugin-skills/
```

## 完整工作流

```
💡 想法
  ↓ coding-brainstorming              — 先问清楚，不准写代码
  ↓ coding-writing-plans              — 拆成 2-5 分钟小任务
  ↓ coding-using-git-worktrees        — 创建隔离工作区
  ↓ coding-subagent-driven-dev        — 每任务全新 Agent + 两轮审查
  │   ├── coding-test-driven-dev      (TDD)
  │   ├── coding-code-review          (审查清单)
  │   └── coding-receiving-code-review (响应反馈)
  ↓ coding-verification-before-completion — 验证后才说完成
  ↓ coding-finishing-branch           — 合并、清理

遇到bug → coding-systematic-debugging — 4阶段根因分析
并行任务 → coding-dispatching-parallel-agents
需确认 → coding-executing-plans (备选)
```

## 全部技能（12个）

| 技能 | 触发时机 | 核心规则 |
|------|---------|---------|
| coding-brainstorming | 任何编码任务 | 不批准设计不准写代码 |
| coding-writing-plans | 设计批准后 | 每任务2-5分钟，精确到文件路径 |
| coding-using-git-worktrees | 开始开发前 | 隔离工作区，不污染主分支 |
| coding-subagent-driven-dev | 计划批准后 | 每个任务全新Agent+两轮审查 |
| coding-test-driven-dev | 实现阶段 | RED-GREEN-REFACTOR，测试先于代码 |
| coding-code-review | 审查阶段 | 需求合规+代码质量双重审查 |
| coding-receiving-code-review | 收到反馈 | 不防御，逐条处理 |
| coding-verification-before-completion | 声称完成前 | 没跑验证命令就不准说完成 |
| coding-systematic-debugging | 遇到bug | 4阶段根因分析，禁止猜测修复 |
| coding-finishing-branch | 全部任务后 | 最终验证、合并、清理 |
| coding-dispatching-parallel-agents | 独立任务 | 并行加速 |
| coding-executing-plans | 需频繁确认 | 分批执行+人工检查点 |

## Subagent 模板

`subagent-driven-dev/` 下三个模板定义 subagent 行为：
- `implementer-prompt.md` — 实现者：TDD、自我审查、汇报
- `spec-reviewer-prompt.md` — 需求审查：不信报告、读代码验证
- `code-quality-reviewer-prompt.md` — 代码审查：质量+结构+测试

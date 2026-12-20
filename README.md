# Agent Handoff Skill

> 把模糊需求变成可执行的施工单，让不同 Agent 在同一个项目里稳定接力。

Agent Handoff 是一套面向 AI Agent 协作的 Markdown skill。它把跨 Agent 工作拆成两种清晰角色：产品经理负责把需求写成自包含的施工单，工程施工方负责自主定位代码、实现、验收并回填结果。

适合希望让 Claude Code、Codex、Cursor、Antigravity 等工具协同工作的个人开发者和团队。

## 它解决什么问题

- 需求说过一次，后续 Agent 仍能独立理解
- 产品决策与工程实现分开，减少重复沟通
- 每项工作都有状态、验收标准、执行回执和提交记录
- 施工单长期留档，方便接手、复盘和继续施工
- 避免 Agent 抢单、漏改文档或把无关改动混进任务

## 两种工作模式

| 模式 | 触发方式 | 主要职责 | 产出 |
| --- | --- | --- | --- |
| 派单模式 | “写施工单”“写交接文档”“handoff” | 快速明确背景、目标、边界和验收标准 | `docs/handoff/tasks/HO-YYYYMMDD-NN-<short-name>.md` |
| 接单模式 | “去看交接文档”“执行施工单”“继续施工” | 读取总览、自主调研、实现、测试和回填 | 代码改动、验收结果、执行回执 |

## 标准工作流

```text
需求提出
   ↓
派单方创建施工单
   ↓
接单方领取并标记为 🚧 执行中
   ↓
自主调研 → 实现 → 测试 → 同步文档
   ↓
回填回执并标记为 ✅ 已完成
```

施工单状态包括：

- `📝 待执行`
- `🚧 执行中`
- `✅ 已完成`
- `⛔ 阻塞`
- `🔁 待返工`
- `🗑️ 已取消`

## 安装

### 方式一：克隆到 skill 目录

```bash
git clone https://github.com/lalala625k-ops/handoff-skill.git

# Claude Code
mkdir -p ~/.claude/skills/agent-handoff
cp -R handoff-skill/* ~/.claude/skills/agent-handoff/

# Codex
mkdir -p ~/.codex/skills/agent-handoff
cp -R handoff-skill/* ~/.codex/skills/agent-handoff/
```

### 方式二：只安装核心文件

```bash
mkdir -p ~/.claude/skills/agent-handoff
curl -L https://raw.githubusercontent.com/lalala625k-ops/handoff-skill/main/SKILL.md \
  -o ~/.claude/skills/agent-handoff/SKILL.md
```

如果需要自动生成施工单模板，请同时复制仓库中的 `templates/` 目录。

## 使用方式

安装后，可以直接对 Agent 说：

```text
写一张施工单，目标是……
```

```text
按 agent-handoff 接单，执行 HO-20261220-01
```

```text
去看交接文档，继续施工
```

派单模式只负责 `docs/handoff/` 下的施工单和总览。接单模式负责代码实现、测试、回执和本地 Git 提交。

## 推荐目录

```text
docs/handoff/
├── INDEX.md
└── tasks/
    ├── HO-20261220-01-search-result-card.md
    └── HO-20261220-02-import-qc.md
```

`INDEX.md` 是施工进度的唯一真相源。每张施工单都应包含背景、目标、范围、验收标准、依赖和执行回执。

## 为什么值得使用

Agent Handoff 把“让另一个 Agent 接着做”变成了一个可追踪的工程协议。需求不会只停留在聊天记录里，执行过程也不会变成无法复盘的黑盒。

它尤其适合：

- 多 Agent 并行开发
- 产品与工程分工协作
- 长周期重构和持续迭代
- 需要审计、回退和交接的项目
- 个人开发者管理多个 AI 工作流

## 仓库内容

- `SKILL.md`：完整的 Agent Handoff 协议
- `templates/INDEX.md`：施工总览模板
- `templates/task.md`：施工单模板

## 参与改进

欢迎提交 Issue 或 Pull Request，分享你在不同 Agent、项目类型和团队流程中的使用经验。

---

Made for clear handoffs between humans and agents.

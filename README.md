# skills - v2 Framework

人与 AI 协作流程优化 v2 方案。

## 核心创新：第 0 步设计根因检测

从 4-5 轮无限循环 → 2 轮一次完成。通过识别设计缺陷的共同根因，建议重构而非修补。

## 结构

```
skills/
├── rules/
│   └── collab-baseline.md           ← 通用基线规则
├── skills/                          ← 【只有 3 个核心 skills】
│   ├── convergent-review/           ← 唯一的审核工具（包含所有决策逻辑）
│   ├── compact-plan/                ← 规划工具
│   └── ship-worktree/               ← 发布工具
├── standards/                       ← 【参考文档，非 skill】
│   ├── review-architecture-first.md
│   ├── implement-code-cleanly.md
│   ├── review-reachable-security.md
│   ├── validate-code-proportionately.md
│   ├── flutter-view-conventions.md
│   └── govern-rust-builds.md
└── README.md
```

## 3 个核心 Skills

| Skill | 用处 | 时机 |
|-------|------|------|
| `convergent-review` | 唯一的代码审核工具，包含所有决策逻辑 | 代码审核时 |
| `compact-plan` | 规划工具，风险预警 | 功能提案时（P1） |
| `ship-worktree` | 发布确认 | 功能完成时（P3） |

## 参考文档

`standards/` 中的文档仅供参考，不强制执行，不会与 skills 冲突。

## 关键特性

- ✅ 第 0 步：设计根因检测 + 风险预警
- ✅ 0 级问题放行标准（避免过度防御）
- ✅ 一次审核完成（不再循环）
- ✅ 人工确认仅需 3 次，共 ~8 分钟

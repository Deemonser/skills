---
name: ship-worktree
description: "Complete and ship a feature branch to production. Use after code review is complete and all changes are verified. Corresponds to P3 (ship checkpoint) in the collaboration baseline."
---

# Ship Worktree（发布功能分支）

**目的**：在功能完成后进行最终确认，合并到主分支并推送到生产。

**使用场景**：
- 代码审核完成
- 所有修改都已验证通过
- 准备合并到 main 并推送

---

## 执行流程

### 步骤 1：最终检查清单

在合并前，验证以下内容：

```
✅ 代码审核完成
  └─ convergent-review 已完成
  └─ 所有 2 级改动都已修改并验证
  └─ 所有 1 级改动都已修改并验证
  └─ 所有 0 级问题都已记录（不影响 ship）

✅ 测试验证通过
  └─ 单元测试：全绿
  └─ 集成测试：全绿
  └─ Lint / clippy：无警告
  └─ 格式检查：通过

✅ 文档/注释已更新
  └─ README 或设计文档已同步
  └─ API 文档已更新（如需要）

✅ 分支状态
  └─ 当前分支已变基到 main
  └─ 没有冲突
  └─ 可以快进合并
```

### 步骤 2：确认 0 级问题的处理

**重要**：确认 convergent-review 中的「0 级问题已记录」。

```
0 级问题的含义：
  - 触发频率 < 1%，或
  - 修复成本 >> 用户伤害，或
  - 已被评估为「放行」

这些问题不影响 ship，只需要记录在案。

确认：这些 0 级问题都已经被适当记录了吗？✅
```

### 步骤 3：准备合并

```
1. 确保当前分支在最新的 origin/main 上
   git fetch origin
   git rebase origin/main

2. 解决任何合并冲突（如有）

3. 再次运行验证：
   - 全量测试
   - 格式检查
```

### 步骤 4：合并并推送

```
1. 本地合并到 main
   git checkout main
   git merge --ff-only [current-branch]

2. 推送到 origin/main
   git push origin main

3. 清理本地分支（如需要）
   git branch -d [current-branch]
   git worktree remove [worktree-path]
```

### 步骤 5：输出完成报告

**格式**：

```
# 功能发布完成

## 功能描述

[功能的简述]

## 改动摘要

- [改动 1]：涉及 [文件]
- [改动 2]：涉及 [文件]

## 验证状态

✅ 审核完成（convergent-review）
✅ 测试通过（单元 + 集成）
✅ Lint 通过
✅ 0 级问题已记录

## 发布信息

- **提交 SHA**：[SHA]
- **分支**：[branch-name]
- **推送时间**：[时间]
- **预期上线时间**：[时间]
```

---

## 与基线规则的映射

此 Skill 对应 [`~/.ai-collab/rules/collab-baseline.md`](../rules/collab-baseline.md) 中的：
- **P3：Ship 确认** - 功能完成后，AI 给出检查清单，人类确认 ship
- **0 级问题的处理** - 确认 0 级问题只是记录，不影响 ship

---

## 重要提示

**0 级问题不影响 ship**：经过 convergent-review 的 0 级问题已经被评估为「修复成本 > 伤害」，所以已记录即可，无需改动。这是新方案中的关键创新。

**最后确认**：在推送前，确认人类同意这个发布。这是 P3 确认点。

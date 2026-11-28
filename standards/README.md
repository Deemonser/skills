# 审核参考标准（仅供参考，不强制）

此文件夹包含一些审核的参考标准和原则。**这些不是独立 skill**，而是在 `convergent-review` 中可能被参考的背景知识。

---

## 包含的参考文档

| 文档 | 用处 | 何时参考 |
|------|------|--------|
| `validate-code-proportionately.md` | 验证的比例原则 | 阶段 3 执行修改时 |
| `review-architecture-first.md` | 架构优先审核 | 阶段 1 设计检测时 |
| `implement-code-cleanly.md` | 简洁实现 | 阶段 3 执行修改时 |
| `review-reachable-security.md` | 安全审核 | 分级安全相关问题时 |

---

## 领域约定（特定技术栈）

| 文档 | 适用 | 何时参考 |
|------|------|--------|
| `flutter-view-conventions.md` | Flutter 项目 | 修改 Flutter 代码时 |
| `govern-rust-builds.md` | Rust 项目 | 管理 Rust 构建时 |

---

## 可选进阶工具

| 文档 | 用处 | 何时用 |
|------|------|-------|
| `spec-domain-driven-development.md` | 设计评审 | 大型功能的前期设计（不是审核工具） |
| `delegate-engineering-safely.md` | 多 agent 委派 | v2 中不主要使用 |

---

## 重要说明

**这些文档仅供参考**，不是强制规则。`convergent-review` Skill 是唯一的审核执行工具，包含了所有必要的决策逻辑。

如果你想深入了解某个领域的审核原则，可以参考相应的文档。但在实际使用中，只需要调用 `convergent-review` 即可。

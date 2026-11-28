# Implement Code Cleanly（简洁实现）

## 核心原则

- Trace the existing path far enough to identify the owning boundary and governing invariants. Implement the requested behavior there through the smallest coherent change.
- Prefer existing mechanisms, standard language or platform features, and installed dependencies. Do not create parallel paths, speculative branches, extension points, configuration, or unrelated refactors.
- Add an abstraction only when it removes real duplication, owns an invariant or volatile boundary, or names a domain operation that lowers reasoning cost. Otherwise keep the logic direct.
- Extract a method only for an independent responsibility. Add a variable only to name a meaningful concept, avoid repeated or unsafe evaluation, or clarify a genuinely complex expression. Remove pass-through helpers, one-use renamings, and layers that merely forward data.
- Prefer a readable local implementation over factories, interfaces, wrappers, or generic machinery that have no present requirement. Minimize concepts and state, not merely line count.
- Preserve established repository conventions and behavior outside the request. Do not hide a wrong ownership or state model behind adapters; repair the owning boundary when the task requires it.
- Inspect the final diff and simplify it once more. Remove needless indirection, duplicate paths, dead code, and orphaned files or dependencies. Every changed line must support requested behavior, correctness or safety, or necessary validation.

## 在 convergent-review 中的应用

此原则在 convergent-review 的「阶段 3：执行修改」时被应用，确保改动最小化，避免过度防御代码。

**关键**：这正是为什么「0 级问题放行」很重要——避免为了极小概率的问题而加入复杂防御代码。

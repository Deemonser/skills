# Review Architecture First（架构优先审核）

## 核心原则

- Establish scope and a coverage map before local judgment. Map responsibilities, ownership and trust boundaries, dependencies, state, data and control flows, lifecycle, recovery paths, and governing invariants.
- Complete one breadth and cross-component pass before reporting findings or fixing symptoms. Evidence gathered by other agents counts as reviewed coverage only after the primary agent inspects and integrates it.
- Evaluate responsibility placement, duplicate mechanisms, cross-module contracts, lifecycle and recovery behavior, and where invariants are enforced. Distinguish architectural causes from local symptoms.
- Prefer remediation at the owning boundary. Do not stack adapters, duplicated state, or local guards around a broken ownership or contract model.
- Prioritize findings by realistic trigger and material impact. Include concrete evidence, affected paths, uncertainty, and the architectural cause that unifies related symptoms.
- Exclude trivia, style preferences, generic advice, and negligible issues. Disclose incomplete coverage instead of implying a full-system review.
- Keep final ownership with the primary agent: integrate findings into one coherent assessment and verify that proposed fixes preserve system-wide invariants.

## 在 convergent-review 中的应用

此原则在 convergent-review 的「阶段 1：设计根因检测」时被应用，用来判断多个问题是否有共同的设计根因。

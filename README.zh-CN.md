# 🍳 Agent Recipes

**不再每次从零写 Prompt。**

面向 Codex、Claude Code 及其他 Coding Agent 的可复用、可验证工程工作流。

定位缺陷、开发功能、安全重构、补齐测试、审查变更——重点不是让 Agent “开始写代码”，而是让整个过程有方法、有边界、有证据。

[English](README.md) · [Recipe 规范](docs/recipe-spec.md) · [贡献指南](CONTRIBUTING.md)

## 快速开始

1. 根据工程任务选择一个 Recipe。
2. 复制其中的 **Copyable Instructions**，或让 Agent 直接读取该 Markdown 文件。
3. 补充真实任务、现有证据、限制条件和验收标准。
4. 让 Agent 完整执行工作流，而不是直接跳到改代码。
5. 查看它实际运行的验证，再判断是否完成。

示例：

> Read `recipes/debugging/fix-a-bug.md`.
>
> Follow its workflow, guardrails, verification, and completion criteria. Continue autonomously until verification is complete. If a check cannot run, explain why and what remains unverified.
>
> Bug: [复现步骤、预期/实际行为、环境与约束]

核心内容不需要安装依赖，也不要求接入某个服务；直接在 GitHub 阅读和复制即可使用。

## 为什么需要 Recipe

“修一下这个 Bug”只给出了终点，没有规定工程方法。Agent 可能尚未复现就修改代码，把根因当成异常行，顺手重构无关模块，削弱失败测试，或者没有执行关键验证便宣布完成。

Recipe 将过程变成可检查的结构：

**目标 + 工作流 + 护栏 + 验证 + 完成条件 + 可复制指令 + 示例**

它不是 Prompt 大全。不同任务必须有不同方法：生产日志需要时间线与跨组件关联；回归定位需要稳定的 Good/Bad 判断与版本区间；无行为变化重构需要不变量；Diff Review 只报告由当前变更引入且真实可达的问题。

## 推荐 Recipe

- [修复 Bug](recipes/debugging/fix-a-bug.md)：先复现，再建立因果链，用最小修复和回归测试闭环。
- [从需求实现功能](recipes/feature-development/implement-feature-from-requirements.md)：将需求映射到现有架构和可执行验收用例。
- [保持行为不变的重构](recipes/refactoring/refactor-without-behavior-change.md)：明确不变量，分步变换，逐项比较前后行为。
- [添加回归测试](recipes/testing/add-regression-test.md)：证明测试在缺陷状态下失败、在修复状态下通过。
- [审查 Git Diff](recipes/review/review-git-diff.md)：只输出当前变更引入、有触发条件和实际影响的问题。

## 全部 Recipe

V0.1 的 10 个 Recipe 当前均为 **Draft**。仓库尚未加入满足 Verified 标准的执行记录。

| 分类 | Recipe | 核心方法 |
|---|---|---|
| 调试 | [修复 Bug](recipes/debugging/fix-a-bug.md) | 复现 → 因果链 → 最小修复 |
| 调试 | [从生产日志调试](recipes/debugging/debug-from-production-logs.md) | 证据边界 → 关联时间线 → 首个有效故障 |
| 调试 | [定位回归](recipes/debugging/find-a-regression.md) | 行为 Oracle → Good/Bad 区间 → 语义变化 |
| 功能开发 | [从需求实现功能](recipes/feature-development/implement-feature-from-requirements.md) | 需求模型 → 架构适配 → 验收矩阵 |
| 功能开发 | [以最小变更实现功能](recipes/feature-development/implement-feature-with-minimal-changes.md) | 文件边界 → 范围警戒线 → Diff 审计 |
| 重构 | [保持行为不变的重构](recipes/refactoring/refactor-without-behavior-change.md) | 不变量 → 可逆步骤 → 前后对比 |
| 重构 | [简化过度设计](recipes/refactoring/simplify-over-engineered-code.md) | 间接层地图 → 抽象价值判断 → 完整移除 |
| 测试 | [添加回归测试](recipes/testing/add-regression-test.md) | 回归契约 → 有辨别力的红/绿验证 |
| 测试 | [查找遗漏边界用例](recipes/testing/find-missing-edge-cases.md) | 契约维度 → 覆盖映射 → 风险排序 |
| 审查 | [审查 Git Diff](recipes/review/review-git-diff.md) | 固定变更集 → 验证可达风险 → 按严重度输出 |

## 一个 Recipe 包含什么

每个文件都遵循统一的 [Recipe Specification](docs/recipe-spec.md)：

- **Status / Works With**：诚实表达当前证据和兼容性边界；
- **When to Use / Goal / Inputs**：界定场景、目标和开始所需信息；
- **Workflow**：描述该任务特有的阶段、禁止事项和阶段证据；
- **Guardrails**：约束最容易发生的错误行为；
- **Verification**：把结论映射到命令或可观察结果；
- **Completion Criteria**：让“完成”成为明确清单；
- **Copyable Instructions**：可以直接交给 Coding Agent；
- **Example**：用小场景展示调用方式，并标明来源性质。

## 示例

分页表格第二页仍显示 1–10 时，泛化指令可能让 Agent 去改后端分页参数。[Fix a Bug](recipes/debugging/fix-a-bug.md) 会要求先确认第二页网络数据是否正确，再区分页面内索引和全局展示索引，只修改展示边界，并验证不同页码与 page size。

完整过程见 [前端分页序号错误](real-world/frontend/pagination-index-bug.md)。

## 真实工程场景

V0.1 提供 5 个 **Synthetic but realistic example（合成但符合真实工程逻辑的示例）**。它们不是生产事故复盘，也不构成 Recipe 的 Verified 证据。

- Spring Boot：[事务自调用与回滚](real-world/spring-boot/transaction-self-invocation.md)
- Spring Boot：[订单列表 N+1 查询](real-world/spring-boot/n-plus-one-query.md)
- 前端：[分页展示序号错误](real-world/frontend/pagination-index-bug.md)
- DevOps：[Docker 容器启动后立即退出](real-world/devops/docker-container-startup-failure.md)
- DevOps：[本地成功但 CI 构建失败](real-world/devops/ci-build-environment-mismatch.md)

每个示例都包含问题、上下文、交给 Agent 的任务、采用的 Recipe、证据、工作流、验证、结果与经验。

## 与 Codex 一起使用

可以直接粘贴 Copyable Instructions，让 Codex 读取 Recipe 文件，或将 Recipe 与项目的 `AGENTS.md` 配合使用。

两者不要混为一谈：`AGENTS.md` 保存长期稳定的项目规则；Recipe 描述本次任务的方法与完成标准。具体方式见 [Codex 使用指南](docs/using-with-codex.md)。

## 与 Claude Code 一起使用

直接粘贴指令，或引用工作目录内可读取的 Markdown 文件即可。Recipe 核心不依赖某个厂商的专有格式。要求最终输出明确区分：已运行检查、失败检查、未运行检查及剩余风险。

具体方式见 [Claude Code 使用指南](docs/using-with-claude-code.md)。

## 验证理念

Agent 的完成说明只是结论；缺陷复现、测试、构建、运行时观察与最终 Diff 才是证据。Draft 不代表内容无价值，只代表仓库尚未保存足够的执行证明。

升级为 Verified 需要一份可复现、经过审查的记录，至少说明 Recipe 版本、场景、环境、执行命令、修复前后证据和局限。一次成功只能证明该场景，不能推导普遍成功率或兼容性。

更多边界见 [设计原则](docs/design-principles.md)。

## 参与贡献

欢迎能够解决真实工程问题、方法与现有内容明显不同、验证路径明确的贡献。不接受泛化 Prompt、换标题的重复内容、未经人工审查的批量生成、SEO 内容或无法证明的营销说法。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，使用 [Recipe 模板](templates/recipe-template.md)，并遵守 [行为准则](CODE_OF_CONDUCT.md)。涉及不安全指导的问题请按 [安全策略](SECURITY.md) 私下报告。

## 路线图

- **V0.1（当前）**：10 个核心 Recipe、5 个工程示例、统一规范、Codex / Claude Code 使用说明。
- **V0.2（计划）**：更多带执行证据的案例，以及经过严格审查的社区 Recipe。
- **V0.3（探索）**：用于复制 Recipe 的轻量 CLI。
- **V0.4（探索）**：Agent 原生安装方式。
- **V0.5（探索）**：社区注册表与发现机制。

路线图只描述方向。V0.1 不实现 CLI、网站、后端、Marketplace、Agent 编排或自动模型调用。

## License

[MIT](LICENSE)

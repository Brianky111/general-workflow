---
name: general-workflow
description: 用于新项目、接手旧仓、架构取舍、功能开发和缺陷修复。围绕用户可观察结果做最小改动，按风险验证。支持按需接入 repo_guard、clean_scopes 和架构检查。
---

# Codebase-First Agent Workflow

## 日常开发

1. **明确结果**。从需求、调用方和现有测试找出真实入口、预期行为与必须保持的约束。能从仓库查明的事实自行核实。仅在未决选择会改变交付结果或授权范围时提问。
2. **最小实现**。按需求确定接口和验收条件，复用现有实现。修缺陷先复现，改契约优先写行为测试。先交付一条可验证路径，再扩展。探索性问题可用临时原型澄清。
3. **验证行为**。运行相关检查，从实际入口对照预期，覆盖直接受影响的失败路径。说明改动、实测结果和未验证项，满足需求即停。

普通任务到此即可。遵守目标仓已有规则和 CI。已接入 `.guardrails/`、需要专项设计或治理时，按 `references/00-router.md` 选择相关检查。普通新项目和局部修改默认沿用仓库工具，按需记录影响长期维护的决策。

## 工程约束

守住数据完整性、权限隔离与已有公共契约。资金、授权放宽、不可逆迁移、破坏性变更和放宽既有护栏须有明确人工授权。验证失败时修复原因或报告阻塞，禁止降低验收标准迁就实现。

解决重复问题时，按成本和风险选能阻止复发的最简单办法。以下是选择顺序，具体任务可直接采用最适用的一项。

1. 代码库与 API 设计，减少误用。
2. 静态分析与可执行检查，优先复用类型系统和原生 Lint。
3. 运行时与形式化验证，按行为和风险选择。
4. 极薄文档与规则，记录难从代码推断的取舍。

## Reference Map

- `00-router.md` — 专项入口与已有护栏
- `01-intent-and-invariants.md` — 需求、原型与接手旧仓
- `01a-stack-and-architecture.md` — 技术选型与模块边界
- `01b-dataflow-and-contracts.md` — 数据流、契约与可选架构包
- `01c-distributed-and-sync.md` — 跨系统一致性
- `01d-high-assurance-bounds.md` — 账务与资源上限
- `01e-client-state-flow.md` — 客户端交互状态
- `02-codebase-guardrails.md` — API、类型与静态检查
- `03-verification-and-artifacts.md` — 行为验证与证据
- `04-correction-and-gardening.md` — 纠错与技术债
- `05-outer-loop-factory.md` — 自动化与评测
- `06-repo-guard-contract.md` — 配置、命令与迁移

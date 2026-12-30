# 按需选择检查

问方法直接回答。日常开发按 `SKILL.md` 完成。只读当前问题需要的参考，处理完回到任务。

## 已接入护栏的仓库

先看 `.guardrails/config.json` 和仓库规定的命令。复用已有 CI 入口，避免重复执行。需要诊断时运行：

```sh
python "<skill绝对路径>/scripts/repo_guard.py" --root "<目标项目绝对路径>" --json
```

- `ready` 表示本次检查通过。交付时按 `03-verification-and-artifacts.md` 运行相关场景和仓库要求的检查。
- `invalid` 时核对具体错误，修复本次引入的问题。已有失败单独说明，保持原门禁。
- `uninitialized` 时沿用项目原有工具。接入护栏或迁移 `legacy_v1` 时查 `06-repo-guard-contract.md`。

## 专项入口

| 当前问题 | 参考 |
| --- | --- |
| 需求不清、原型、旧仓接手 | `01-intent-and-invariants.md` |
| 改选技术栈、模块或部署边界 | `01a-stack-and-architecture.md` |
| 改数据所有权、跨模块契约或要求 `--check-arch` | `01b-dataflow-and-contracts.md` |
| 改类型、API 或 Lint | `02-codebase-guardrails.md` |
| 行为验证、性能、产物 | `03-verification-and-artifacts.md` |
| 重复缺陷、技术债治理 | `04-correction-and-gardening.md` |
| 配置自动化、评测或调整 L0、L1、L2、L3 | `05-outer-loop-factory.md` |

`vendor/pstack/skills/` 提供可选专题。需要深入排查时按问题选用 `vendor/pstack/skills/poteto-mode/playbooks/bug-fix.md`、`vendor/pstack/skills/poteto-mode/playbooks/perf-issue.md` 或 `vendor/pstack/skills/poteto-mode/playbooks/refactoring.md`。使用当前宿主支持的工具，遵守用户授权及仓库约束。

## 全局停止条件

完成需求并验证后停止。遇到未授权的不可逆操作或会改变用户结果的歧义时暂停相关步骤，继续独立工作。检查失败先查原因，能自行恢复就继续。缺外部输入才说明具体阻塞。反复失败时重新验证假设，避免重复同一尝试。

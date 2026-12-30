# 数据流与接口契约

## 默认做法

沿本次改动的路径确认输入如何解析、谁写入权威数据、哪些副作用可能部分成功，以及调用方如何感知失败。已有类型、Schema、接口测试和迁移脚本可直接表达这些约束。优先修改权威定义，避免在文档中复制实现。

为受影响的接口确定输入、输出、错误和可观察结果。重放或并发会影响正确性时，明确重复请求、旧版本写入和恢复语义。已发布的契约需验证已有调用方和存量数据。用一个可运行场景验证最关键的集成点。

## 完整架构包（按需）

仅当用户或仓库要求 `--check-arch` 时准备以下文件。命令检查格式和必要字段，设计取舍仍需对照真实需求判断。

| 路径 | 内容 |
| --- | --- |
| `docs/intent.md` | `01-intent-and-invariants.md` 的八字段模板，已有 `.guardrails/intent.md` 时复用 |
| `docs/adr/0001-stack.md` | 选型及影响决策的约束 |
| `ARCHITECTURE.md` | 模块地图、依赖与检查入口，使用符号名，限 6,000 字节；待落实的约束标 `UNCOMPILED:` |
| `docs/arch/dataflow.md` | SSOT 与写入者、Mermaid 或 `入口 -> 写入 -> 返回` 流图、关键失败和上限 |
| `docs/arch/contracts.md` | 边界类型、错误与兼容语义，可引用权威定义 |
| `docs/arch/slice-queue.md` | Markdown 表，前两列为序号和可观察结果，至少一条可验证的交付路径 |

```sh
python "<skill绝对路径>/scripts/repo_guard.py" --root "<目标项目绝对路径>" --check-arch
```

通过时返回 `arch_ready`。如还需初始化护栏，可预先提供 `docs/arch/guardrails-fragment.json`。等首条路径有源码和检查命令后再按 `06-repo-guard-contract.md` 执行 `--init`，由脚本创建 `.guardrails/` 并合并片段。

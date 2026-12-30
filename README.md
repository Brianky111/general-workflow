# General Workflow v2

从真实入口确定预期结果，做最小可验证的改动，按风险检查行为。默认只需 [SKILL.md](SKILL.md)。普通新项目和已有仓库可以直接使用现有工具。

## 使用场景

| 任务 | 做法 |
| --- | --- |
| 修复缺陷 | 复现问题，修复后用同一输入验证，按需补回归测试 |
| 新增功能 | 从一条可演示的路径开始，复用已有接口、测试和 CI |
| 选型或修改系统边界 | 只记录影响长期维护的决策，按需查 [架构设计](references/01a-stack-and-architecture.md) 和 [契约](references/01b-dataflow-and-contracts.md) |
| 项目已有 `.guardrails/` | 遵守项目检查，按 [行为验证](references/03-verification-and-artifacts.md) 实跑相关场景 |
| 治理旧债或配置自动化 | 参考 [纠错](references/04-correction-and-gardening.md)、[自动化](references/05-outer-loop-factory.md) 和 [护栏契约](references/06-repo-guard-contract.md) |

[专项路由](references/00-router.md) 按当前问题选择参考。完整架构包、护栏初始化和对照评测按需求启用。资金、权限、不可逆数据操作、破坏性契约变更和放宽护栏须有人明确授权。

## 可选护栏

`repo_guard.py` 随技能安装。接入时先用 `--scan` 检查探测结果，核对源码范围和项目命令，再用 `--init` 建立基线。已有项目按其约定检查。`--check-arch` 只用于主动采用完整架构包的项目。

```sh
python scripts/repo_guard.py --root "<项目路径>" --scan
python scripts/repo_guard.py --root "<项目路径>" --init
python scripts/repo_guard.py --root "<项目路径>" --run-check
```

`--run-check` 执行 `check_command`。另行运行它未覆盖的业务场景。启用 `--check-head` 时，在检出待验提交后生成验证记录，随 CI 产物保存。下面是 [clean-app](examples/clean-app/) 中的配置和记录节选。

```text
<!-- .guardrails/config.json -->
  "guardrails_version": 2,
  "trust_level": "L1",
  "check_command": "python -X utf8 -B -m unittest discover -s tests -p \"test_*.py\"",
  "verify_cli": "python -X utf8 tools/verify.py",
  "source_roots": ["src"],
```

```markdown
<!-- .guardrails/feature-map.md -->
| Feature | Entrypoint | Verify CLI | Artifact | Priority |
| --- | --- | --- | --- | --- |
| 导出订单报表 | `python -X utf8 -m src.ui.cli export` | `python -X utf8 tools/verify.py export` | `artifacts/export-csv.txt` | core |
```

```markdown
<!-- .guardrails/verification.md -->
| Feature | Command | Observed | Artifact | Commit |
| --- | --- | --- | --- | --- |
| 导出订单报表 | `python -X utf8 tools/verify.py export` | 导出 2 条订单 CSV，首次 `first_changed=2` | `artifacts/export-csv.txt` | a1b2c3d |
```

另见 [示例项目](examples/README.md) 中的存量治理与分片功能地图。发现 v1 工作流时按[迁移说明](references/06-repo-guard-contract.md)处理。

## 安装与更新

在仓库根目录运行。`--target` 支持 `pi`、`claude`、`cursor`、`codex`、`agents` 和 `all`。`bundled` 只安装主技能及内置参考，默认 `core` 另装核心技能，`all` 另含原则技能。

```sh
python scripts/install.py --target pi --vendor-mode bundled --dry-run
python scripts/install.py --target pi --vendor-mode bundled
python scripts/install.py --target pi --uninstall
```

## 维护与验证

```sh
python -X utf8 scripts/sync_vendor.py --verify
python -X utf8 scripts/check_consistency.py
python -X utf8 -B -m unittest discover -s tests -p "test_*.py"
```

[贡献约定](AGENTS.md) 包含示例运行命令和文档预算。`archive/` 保存只读历史快照。内置 [pstack](vendor/pstack/UPSTREAM.json) 来自 Lauren Tan 和 cursor/plugins，按 [MIT](vendor/pstack/LICENSE) 许可分发。

本项目采用 [MIT 许可](LICENSE)。

# 意图与起步

## 确认需求

先用一句话描述谁从哪个入口做什么、应看到什么结果，再看失败时应保留哪些数据或限制。需求清楚时直接实施。用现有工单、接口或测试承载验收条件，只有跨团队协作或后续维护需要时才单独写文档。

遇到分歧先查调用方、业务术语和已有行为。可逆的内部选择自行决定。向用户询问会改变结果的分叉时，给出推荐和代价。涉及手感或技术可行性时，可在临时目录验证最大的未知项，参考 `vendor/pstack/skills/poteto-mode/playbooks/prototype.md`。

## 交付可验证的增量

优先打通一条用户路径。比如导出订单，先从实际入口导出一份内容正确的文件，再扩展格式。共享数据、接口或写入范围的任务先明确依赖顺序。相互独立且可分别验证的任务可按项目协作规则并行，合并后检查集成行为。

只有涉及选型或改变系统边界时才查 `01a-stack-and-architecture.md`。普通项目可直接从真实入口和一个验收例子开始。

## 接手已有仓库

从相关入口、构建清单、CI 和测试确定当前基线。优先复用项目已有检查。需要引入 `.guardrails/` 时才按 `06-repo-guard-contract.md` 使用 `--scan`，核对 `source_roots` 和 `check_command` 后再 `--init`。已有配置按原规则执行。

## 可选意图模板

仅在采用完整 `--check-arch` 时需要此格式。新仓写 `docs/intent.md`，已初始化的仓库也可用 `.guardrails/intent.md`。只记录实际约束。没有可配置项或不可逆操作时直接说明原因，单字“无”会被当作占位符。

```markdown
# Intent & Invariants
- problem: 财务需要导出指定批次的订单
- primary_users: 财务人员
- entrypoints: 订单页的导出按钮
- user_outcomes: 获得该批次的 CSV，失败时看到原因
- invariants: 只包含当前用户有权查看的订单
- non_goals: 定时发送报表
- configurable_params: CSV 格式固定，沿用现有导出设置
- irreversible_boundaries: 只读导出，禁止修改订单
```

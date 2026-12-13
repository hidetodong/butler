<!-- butler-artifact-template: 1.0.0 artifact=tech_plan -->
# TECH_PLAN — ITER-0128

方案状态: pass
方案审查日期: 2026-12-13
方案审查方式: user-ack

## Design Decisions

- 以 `origin/main`（`v4.0.0` + `ITER-0127`）为基线恢复 `/butler:progress`，不回滚 `ITER-0112`（知识文件夹退役）和 `ITER-0124`（`preference` 开关退役）；进度命令里的配置呈现收口为 `dangerous`、`independent_review`、`profiles` 与 `legacy_conflicts`。
- 完整保留 `1f7c091` 的参数切分规则、验收条数分组、`talk` / 「口述」四段版式与 `█`/`░` 10 格字符图规则。
- 业务工作流总数由 11 恢复为 12（Router + 12 个业务 skill = 13 个技能目录与软链），通过 `scripts/sync-workflow-registry.py --write` 和 `scripts/sync-project-overview.py --write` 派生所有投影。

## Failure Paths

- 若遗漏 `.agents/skills/butler-progress` 软链或 `review` 负向触发词，工作流注册表校验与路由回归测试会 fail-closed 拦截。
- 若进度正文仍引用已移除的 `preference` 配置字段，将与 `v4.0.0` `butler-config.schema.json` 产生口径漂移；已在两端正文统一剔除。

## Test Strategy

- 使用 `tools/verification-evidence/evidence.py run` 采集 `verify-codex-workflows.sh`、`test-workflow-registry.py`、`test-goal-host-wiring.py`、`pytest tools/project-config/tests` 与 `check-markdown-links.py` 的真实通过证据。
- 收口前运行 `tools/artifact-pipeline/contract.py check project`、`scripts/sync-project-overview.py --check`、`tools/state-ledger/state_ledger.py check`、`tools/handoff/handoff.py check` 与 `scripts/audit-project-state.py`。

## References Compliance

- N/A

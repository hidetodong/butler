<!-- butler-artifact-template: 1.0.0 artifact=verify_report -->
# VERIFY_REPORT — ITER-0128

## Verification Summary

四条验收项全部达成并已有机器通过证据。`/butler:progress` 与 `$butler-progress` 已在 `v4.0.0` 基线上恢复并保留 `brief`、`talk` / 「口述」字符图及完整九段报告；配置读取与 `v4.0.0` 的两开关合同对齐；工作流注册表投影（12 业务工作流 / 53 投影）、Codex 官方插件与技能校验、配置消费者测试、Goal 宿主接线测试和全仓 Markdown 链接校验均通过。

## AC Status

- [x] AC1 (auto·可靠): `.claude/commands/butler/progress.md` 与 `plugins/butler/skills/butler-progress/SKILL.md` 已恢复，保留三条分支与口述字符图规则，并移除已退役的 `preference` 配置口径；`iter-0128-workflows` 与 `iter-0128-consumers` 均通过。
- [x] AC2 (auto·可靠): `workflows/registry.json`、`workflows/router-examples.json`、`.agents/skills/butler-progress`、`docs/workflows.md` 与 `openai.yaml` 同步无漂移；`iter-0128-registry` 13 项测试全部通过。
- [x] AC3 (auto·可靠): `verify-codex-workflows.sh`、`test-workflow-registry.py`、`test-goal-host-wiring.py`、`pytest tools/project-config/tests` 与 `check-markdown-links.py` 全部退出码 0。
- [x] AC4 (auto·可靠): `README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md` 与 `.ai/OVERVIEW.md` 的工作流列表及数量口径已同步对齐。

## 人测道小结

- N/A（本轮无 human·待人 档 AC，人测道不适用）。

## Evidence Index

| Evidence ID | AC | 强度 | Outcome | Record |
|---|---|---|---|---|
| iter-0128-workflows | AC1, AC2, AC3 | captured | passed | .ai/iterations/ITER-0128/evidence/iter-0128-workflows/record.json |
| iter-0128-registry | AC2, AC3 | captured | passed | .ai/iterations/ITER-0128/evidence/iter-0128-registry/record.json |
| iter-0128-consumers | AC1, AC3 | captured | passed | .ai/iterations/ITER-0128/evidence/iter-0128-consumers/record.json |
| iter-0128-wiring-links | AC3, AC4 | captured | passed | .ai/iterations/ITER-0128/evidence/iter-0128-wiring-links/record.json |

## Verification Results

- `iter-0128-workflows`：`bash scripts/verify-codex-workflows.sh` 退出码 0（Router + 12 个业务 skill 与 vendored validators 全部通过）。
- `iter-0128-registry`：`python scripts/test-workflow-registry.py` 退出码 0（13 tests OK）。
- `iter-0128-consumers`：`python -m pytest tools/project-config/tests -q` 退出码 0（32 passed）。
- `iter-0128-wiring-links`：`test-goal-host-wiring.py`（7 tests OK）与 `check-markdown-links.py`（files=1026, links=120）均退出码 0。

## TDD Pair Status

- N/A（TECH_PLAN 未声明 TDD cycle）。

## Goal Calibration

- 当前无未闭合运行时信号（N/A）。

## Completion Inputs

- Review Verdict: pass
- Completion Blockers: none

## Gate Coverage

- 通用质量门禁：已采集 4 条机器证据并通过 `artifact-pipeline/contract.py`、`sync-project-overview.py --check`、`state_ledger.py check`、`handoff.py check` 与 `audit-project-state.py`。
- Workspace Scope：N/A（本轮 AC 无 `prd_refs`）。
- Tech Plan Alignment：所有改动均在方案范围内，未回退 `v4.0.0` 退役的 `preference` 与 `.ai/project/` 决策。
- References Compliance：N/A

## References Compliance

- N/A

## Remaining Risks

- 当前执行终端未安装 `uv`，`scripts/verify-ci.sh` 的顶层 `uv 0.9.28` 入口未直接跑通；其余底层的仓库 `.venv`（Python 3.12.12）校验项均已实测通过。

## Handoff / Next Step

- 完成 `ITER-0128` 归档与提交后切 `v4.1.0` 发布，随后推进 `ITER-0129`（项目 Logo 资产与接入）。

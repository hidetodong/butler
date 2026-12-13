# ITER-0128 · 恢复进度命令并保留口述输出

- 交付级别：迭代交付（小版本）
- 收口日期：2026-12-13
- 所属里程碑：—

## 本次交付目标

在 `v4.0.0` 基线（含 `ITER-0127` Grok 宿主）上恢复 `/butler:progress` 与 `$butler-progress` 只读进度聚合能力，完整保留 `talk` / 「口述」人话与 10 格字符图输出，并将配置字段口径、工作流注册表投影与测试校验全部对齐至 `v4.0.0`。

## 已完成内容

- 恢复 Claude 命令 `.claude/commands/butler/progress.md` 与 Codex/Grok 技能 `plugins/butler/skills/butler-progress/SKILL.md`，保留 `brief`、`talk` / 「口述」、完整九段报告三条只读分支，并去除已退役的 `preference` 配置字段引用。
- 在 `workflows/registry.json`、`workflows/router-examples.json` 与 `plugins/butler/.codex-plugin/plugin.json` 重新登记 `progress` 工作流，建立 `.agents/skills/butler-progress` 相对软链，并通过 `scripts/sync-workflow-registry.py --write` 生成 `agents/openai.yaml` 与 `docs/workflows.md`。
- 同步更新 `scripts/sync-workflow-registry.py`、`scripts/verify-codex-workflows.sh`、`scripts/test-goal-host-wiring.py`、`tools/codex-validators/test_vendored_validators.py` 与 `tools/project-config/tests/test_consumers.py` 的工作流计数与配置消费断言。
- 更新 `README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md` 与 `.ai/OVERVIEW.md`。

## 关键变更 / 用户可感知变化

- `/butler:progress` 与 `$butler-progress` 重新可用：留空输出固定九段进度报告，`brief` 输出一行摘要，`talk` 或「口述」以 10 格字符图和人话汇报同一份只读进度。
- 配置呈现对齐 `v4.0.0` 的 `butler.config.json`（仅展示 `dangerous`、`independent_review` 与 `profiles`）。

## 高层影响范围

- 工作流实体与软链：新增 `.claude/commands/butler/progress.md`、`plugins/butler/skills/butler-progress/`、`.agents/skills/butler-progress`。
- 注册表与投影：更新 `workflows/registry.json`、`workflows/router-examples.json`、`plugins/butler/.codex-plugin/plugin.json`、`docs/workflows.md`、`.ai/OVERVIEW.md`。
- 校验脚本与文档：更新 5 处脚本/测试断言及 4 份人读文档。

## 验证方式与结果摘要

- `bash scripts/verify-codex-workflows.sh` 通过（Router + 12 个业务 skill 与官方 validator 全过）。
- `python scripts/test-workflow-registry.py`（13 tests OK）、`python scripts/test-goal-host-wiring.py`（7 tests OK）、`python -m pytest tools/project-config/tests -q`（32 passed）与 `python scripts/check-markdown-links.py --root .` 全部通过。
- 已采集并归档 4 条机器证据至 `.ai/iterations/ITER-0128/evidence/`。

## 已知剩余风险 / 延后事项

- 当前执行终端未安装 `uv`，`bash scripts/verify-ci.sh` 的顶层 `uv 0.9.28` 入口需在安装 `uv` 的环境补跑确认；本迭代随后随 `v4.1.0` 发布。

## 引用（只引用路径，不嵌全文）

- `.ai/iterations/ITER-0128/CONCEPT.md`
- `.ai/iterations/ITER-0128/AC_LIST.md`
- `.ai/iterations/ITER-0128/TECH_PLAN.md`
- `.ai/iterations/ITER-0128/VERIFY_REPORT.md`
- `.ai/iterations/ITER-0128/CHANGELOG.md`
- `.ai/ITERATIONS.md`

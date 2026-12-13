---
状态: ack-frozen
ACK 日期: 2026-12-13
---
<!-- butler-artifact-template: 1.0.0 artifact=acceptance -->
# AC_LIST — ITER-0128

## Goal

- 在 `v4.0.0` 主线上恢复 `/butler:progress` 与 `$butler-progress`，保留完整九段报告、`brief` 一行摘要与 `talk` / 「口述」字符图输出。
- 所有工作流注册表投影、插件校验、配置消费者测试与文档计数保持一致。

## In Scope

- `.claude/commands/butler/progress.md`、`plugins/butler/skills/butler-progress/SKILL.md`、生成后的 `agents/openai.yaml` 与 `.agents/skills/butler-progress` 软链。
- `workflows/registry.json`、`workflows/router-examples.json`、`plugins/butler/.codex-plugin/plugin.json`、`docs/workflows.md`。
- `scripts/sync-workflow-registry.py`、`scripts/verify-codex-workflows.sh`、`scripts/test-goal-host-wiring.py`、`tools/codex-validators/test_vendored_validators.py`、`tools/project-config/tests/test_consumers.py`。
- `README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md`。

## Out of Scope

- 不修改任何其他工作流或已退役的 `preference` 开关。
- 本迭代不含品牌 Logo 资产与接入（另置 `ITER-0129`）。

## Acceptance Checklist

- [x] AC1: `.claude/commands/butler/progress.md` 与 `plugins/butler/skills/butler-progress/SKILL.md` 已恢复并保留 `brief`、`talk` / 「口述」、完整九段报告分支，配置字段与 `v4.0.0` 两开关一致。
- [x] AC2: `workflows/registry.json` 与 `workflows/router-examples.json` 恢复 `progress` 路由项，`.agents/skills/butler-progress` 软链与 `docs/workflows.md`、`openai.yaml` 同步无漂移，`scripts/sync-workflow-registry.py --check` 通过。
- [x] AC3: `bash scripts/verify-codex-workflows.sh`、`scripts/test-workflow-registry.py`、`scripts/test-goal-host-wiring.py`、`tools/project-config/tests` 与 `scripts/check-markdown-links.py` 全部通过。
- [x] AC4: `README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md` 与 `.ai/OVERVIEW.md` 的工作流列表及数量口径与注册表一致。

## Verification Method

- AC1 / AC3: 运行 `pytest tools/project-config/tests -q` 与 `bash scripts/verify-codex-workflows.sh`。
- AC2 / AC3: 运行 `scripts/sync-workflow-registry.py --check`、`scripts/test-workflow-registry.py` 与 `scripts/test-goal-host-wiring.py`。
- AC4: 运行 `scripts/sync-project-overview.py --check --project-root .` 与 `scripts/check-markdown-links.py --root .`。

## External References

- N/A

## Open Questions / Risks

- N/A

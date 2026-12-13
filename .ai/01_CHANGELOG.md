<!-- butler-artifact-template: 1.0.0 artifact=changelog -->
# ITER-0128 变更流

> 恢复进度命令并保留口述输出 · closed · 2026-12-13

## ADD

- `.claude/commands/butler/progress.md` — 恢复只读进度聚合命令，保留 `brief`、`talk` / 「口述」字符图与九段报告，并对齐 `v4.0.0` 两开关配置 → AC1
- `plugins/butler/skills/butler-progress/SKILL.md`、`plugins/butler/skills/butler-progress/agents/openai.yaml`、`.agents/skills/butler-progress` — 恢复 Codex / Grok 对应技能实体、元数据与相对软链 → AC1 / AC2

## EDIT

- `workflows/registry.json`、`workflows/router-examples.json`、`plugins/butler/.codex-plugin/plugin.json`、`docs/workflows.md` — 重新登记 `progress` 业务工作流、恢复 `review` 负向触发词与路由回归样例，并同步生成 53 项投影 → AC2
- `scripts/sync-workflow-registry.py`、`scripts/verify-codex-workflows.sh`、`scripts/test-goal-host-wiring.py`、`tools/codex-validators/test_vendored_validators.py`、`tools/project-config/tests/test_consumers.py` — 同步 12 个业务工作流计数、13 个技能校验与配置只读消费者断言 → AC1 / AC3
- `README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md`、`.ai/OVERVIEW.md` — 恢复进度总览与口述说明并同步工作流计数 → AC4

## DELETE

- 无

<!-- butler-artifact-template: 1.0.0 artifact=concept -->
# CONCEPT — ITER-0128 · 恢复进度命令并保留口述输出

## Current Understanding

- 用户明确要求在 `v4.0.0` 主线上恢复 `/butler:progress`（与 `$butler-progress`）只读进度命令，并完整保留此前实现的 `talk` / 「口述」人话与字符图输出能力。
- 需要同步对齐 `v4.0.0` 架构变更：`butler.config.json` 已移除 `preference` 开关（仅保留 `dangerous`、`independent_review` 与 `profiles`），且业务工作流数量、注册表投影、路由样例与校验测试需一并闭环。

## Scope

- 恢复 `.claude/commands/butler/progress.md` 与 `plugins/butler/skills/butler-progress/SKILL.md`（保留 `brief`、`talk` / 「口述」、完整九段报告三条分支，配置口径对齐 `v4.0.0` 两开关）。
- 在 `workflows/registry.json`、`workflows/router-examples.json`、`plugins/butler/.codex-plugin/plugin.json` 及 `.agents/skills/butler-progress` 重新注册并同步生成 `openai.yaml`、`docs/workflows.md` 与 `.ai/OVERVIEW.md`。
- 同步更新校验脚本、单测断言与人读文档（`README.md`、`HUMAN_GUIDE.md`、`Coder/README.md`、`docs/codex-compatibility.md`）。

## Open Questions / Risks

- 本机终端环境缺少 `uv`，`scripts/verify-ci.sh` 的顶层 `uv` 版本门禁需在带 `uv 0.9.28` 的环境复跑；仓库 `.venv` 下的全量单测与插件校验可直接验证。

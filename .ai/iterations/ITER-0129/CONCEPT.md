<!-- butler-artifact-template: 1.0.0 artifact=concept -->
# CONCEPT — ITER-0129 · 新增项目 Logo 资产并接入 README 与 Codex 插件

## Current Understanding

- 为 Butler 确立统一的视觉标识（同心真源图形：暖铜金核心象征唯一规则与状态真源，闭合深灰中环象征零漂移共享协议，外三道 120° 圆弧呼应规则三层与渐进三级），配色固定为深墨 `#0F172A` / 银白 `#F8FAFC` 配暖铜金 `#C99A3B` / `#E2B857`，全程无尖角。
- 本迭代在 `v4.1.0`（含 `ITER-0127` 与 `ITER-0128`）之后独立推进，输出全套仓库级与 Codex 插件级视觉资产，并接入 `README.md` 与 `plugins/butler/.codex-plugin/plugin.json`。

## Scope

- 在 `assets/` 新增深浅两版纯图形标 SVG、单色 `currentColor` SVG、深浅两版横向字标 SVG 与 `512×512` 深墨底高精 PNG。
- 在 `README.md` 顶部通过 `<picture>` 标签实现 GitHub 深浅主题自适应展示。
- 在 `plugins/butler/assets/` 新增插件内嵌 SVG 资产，并在 `plugins/butler/.codex-plugin/plugin.json` 配置 `brandColor`、`composerIcon`、`logo` 与 `logoDark`。

## Open Questions / Risks

- 不改动任何规则正文、Hook 门禁或状态机契约。

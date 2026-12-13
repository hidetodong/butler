<!-- butler-artifact-template: 1.0.0 artifact=changelog -->
# ITER-0129 变更流

> 新增项目 Logo 资产并接入 README 与 Codex 插件 · closed · 2026-12-13

## ADD

- `assets/logo-light.svg`、`assets/logo-dark.svg`、`assets/logo-mono.svg`、`assets/logo-lockup-light.svg`、`assets/logo-lockup-dark.svg`、`assets/logo-icon.png` — 新增同心真源系列品牌 SVG 与 512×512 高精 PNG 资产 → AC1
- `plugins/butler/assets/logo-light.svg`、`plugins/butler/assets/logo-dark.svg`、`plugins/butler/assets/composer-icon.svg` — 新增 Codex 插件内嵌自包含图标资产 → AC3

## EDIT

- `README.md` — 顶部居中接入 `<picture>` 深浅主题自适应 Logo 展示 → AC2
- `plugins/butler/.codex-plugin/plugin.json` — 配置 `brandColor`（`#C99A3B`）、`composerIcon`、`logo` 与 `logoDark` → AC3

## DELETE

- 无

---
状态: ack-frozen
ACK 日期: 2026-12-13
---
<!-- butler-artifact-template: 1.0.0 artifact=acceptance -->
# AC_LIST — ITER-0129

## Goal

- 为 Butler 交付完整的深浅双主题与单色矢量 Logo 资产及 512×512 头像 PNG。
- 将 Logo 接入 `README.md` 顶部和 Codex 插件元数据，并通过全部官方插件与链接校验。

## In Scope

- `assets/logo-light.svg`、`assets/logo-dark.svg`、`assets/logo-mono.svg`、`assets/logo-lockup-light.svg`、`assets/logo-lockup-dark.svg`、`assets/logo-icon.png`。
- `plugins/butler/assets/logo-light.svg`、`plugins/butler/assets/logo-dark.svg`、`plugins/butler/assets/composer-icon.svg`。
- `README.md` 顶部 `<picture>` 展示块与 `plugins/butler/.codex-plugin/plugin.json` 的 `brandColor` / `composerIcon` / `logo` / `logoDark` 字段。

## Out of Scope

- 不修改任何规则正文、Hook 逻辑、工作流数量或目标项目模板。

## Acceptance Checklist

- [x] AC1: `assets/` 产出全部 5 份格式合法的 SVG 与 1 份 `512×512` PNG，配色为深墨 / 银白配暖铜金且无尖角。
- [x] AC2: `README.md` 顶部使用 `<picture>` 随 `prefers-color-scheme` 自动切换 `assets/logo-dark.svg` 与 `assets/logo-light.svg`，并通过 Markdown 链接校验。
- [x] AC3: `plugins/butler/.codex-plugin/plugin.json` 正确配置 `brandColor`、`composerIcon`、`logo`、`logoDark` 且全部指向 `plugins/butler/assets/` 内真实文件，通过 `validate_plugin.py` 与 `verify-codex-workflows.sh`。

## Verification Method

- AC1: Python 解析全部 8 份 SVG 的 XML 结构并校验 `assets/logo-icon.png` 的 PNG 头尺寸为 `512×512`。
- AC2: 运行 `python scripts/check-markdown-links.py --root .`。
- AC3: 运行 `bash scripts/verify-codex-workflows.sh` 与 `python scripts/test-workflow-registry.py`。

## External References

- N/A

## Open Questions / Risks

- N/A

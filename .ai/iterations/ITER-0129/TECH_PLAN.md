<!-- butler-artifact-template: 1.0.0 artifact=tech_plan -->
# TECH_PLAN — ITER-0129

方案状态: pass
方案审查日期: 2026-12-13
方案审查方式: user-ack

## Design Decisions

- 采用已确认的同心真源几何方案（`viewBox="0 0 120 120"`）：暖铜金圆核半径 `12`、闭合中环半径 `23.75`（线宽 `8.5`）、外三道 120° 对称圆弧半径 `41.25`（线宽 `11.5`，每段 72° 步幅，圆头封口），两道同心留白均为 `7.5`。
- `README.md` 采用 GitHub 原生 `<picture>` 元素按深浅主题切换 SVG，不引入外部图床链接。
- Codex 插件校验器要求资源位于 `plugins/butler/` 内且路径不含 `.` 或 `..` 段，因此在 `plugins/butler/assets/` 放置自包含副本，并在 `plugin.json` 使用 `assets/...` 相对路径。

## Failure Paths

- 若 `plugin.json` 使用 `./assets/...` 前缀，官方校验器 `validate_plugin.py` 会直接拒绝；已严格采用无 `./` 前缀路径。
- 若 SVG 存在非法 XML 或 PNG 尺寸异常，解析脚本会非零退出拦截。

## Test Strategy

- 使用 `tools/verification-evidence/evidence.py run` 采集 SVG/PNG 完整性校验、`verify-codex-workflows.sh`、`test-workflow-registry.py` 与 `check-markdown-links.py` 的通过证据。

## References Compliance

- N/A

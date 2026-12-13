# ITER-0129 · 新增项目 Logo 资产并接入 README 与 Codex 插件

- 交付级别：迭代交付（小版本）
- 收口日期：2026-12-13
- 所属里程碑：—

## 本次交付目标

为 Butler 确立统一的同心真源视觉标识（深墨 / 银白配暖铜金，无尖角圆弧），交付完整的矢量与 PNG 品牌资产，并接入仓库 `README.md` 顶部与 Codex 插件元数据。

## 已完成内容

- 在 `assets/` 输出 5 份 SVG（深浅纯图形标、单色 `currentColor` 标、深浅横向字标）与 1 份 `512×512` 深墨底高精 PNG 头像 `logo-icon.png`。
- 在 `README.md` 顶部居中通过 `<picture>` 标签自动随 GitHub 深浅主题切换 `logo-dark.svg` 与 `logo-light.svg`。
- 在 `plugins/butler/assets/` 放置插件自包含图标，并在 `plugins/butler/.codex-plugin/plugin.json` 配置 `brandColor`、`composerIcon`、`logo` 与 `logoDark`。

## 关键变更 / 用户可感知变化

- GitHub 仓库首页自动展示深浅自适应的 Butler 品牌徽标。
- Codex 插件具备正式的品牌色（`#C99A3B`）、深浅主图标与输入框圆角徽章图标。

## 高层影响范围

- 新增资产：`assets/`（6 个文件）与 `plugins/butler/assets/`（3 个文件）。
- 接入文件：`README.md` 与 `plugins/butler/.codex-plugin/plugin.json`。
- 不改动任何规则正文、Hook 门禁、状态机或目标项目模板。

## 验证方式与结果摘要

- 8 份 SVG XML 合法性校验与 `512×512` PNG 校验通过。
- `bash scripts/verify-codex-workflows.sh`（含官方 `validate_plugin.py`）、`test-workflow-registry.py`（13 OK）与 `check-markdown-links.py` 全部通过。
- 已采集并归档 3 条机器证据至 `.ai/iterations/ITER-0129/evidence/`。

## 已知剩余风险 / 延后事项

- 当前执行终端未安装 `uv`，`bash scripts/verify-ci.sh` 的顶层 `uv 0.9.28` 入口需在安装 `uv` 的环境补跑确认；本迭代随后随 `v4.1.1` 发布。

## 引用（只引用路径，不嵌全文）

- `.ai/iterations/ITER-0129/CONCEPT.md`
- `.ai/iterations/ITER-0129/AC_LIST.md`
- `.ai/iterations/ITER-0129/TECH_PLAN.md`
- `.ai/iterations/ITER-0129/VERIFY_REPORT.md`
- `.ai/iterations/ITER-0129/CHANGELOG.md`
- `.ai/ITERATIONS.md`

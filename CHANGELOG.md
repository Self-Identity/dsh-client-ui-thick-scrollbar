# Changelog

## 1.0.1 - 2026-12-31

### English

- Updated `engines.dsh` to `^0.4.0-rc.2` for DSH 0.4.0-rc.2; checked the bundle against the current `plugins.bundle.config` slot, locale seat, `--dsh-scrollbar-width` theme contract and client module loader.
- Applied the width to both `<html>` and `<body>` so a scrollbar on the root element is covered too.
- Added a gated native `scrollbar-width` fallback for engines without `::-webkit-scrollbar`: `auto` for widths above the shipped 5px, `thin` for 4–5px.
- Exported `./icon` and `./locale/*.json` for plugin metadata, and added the English README to the published files.
- Updated the offline smoke tests; verified with `node --check`, `tools/smoke.mjs`, `check-bundle.mjs` and live client checks.

### 中文

- 将 `engines.dsh` 更新为 `^0.4.0-rc.2`，适配 DSH 0.4.0-rc.2；核对了当前的 `plugins.bundle.config` 插槽、locale 绑定、`--dsh-scrollbar-width` 主题契约与客户端模块加载格式。
- 宽度同时写入 `<html>` 与 `<body>`，根元素自身的滚动条也一并覆盖。
- 为不支持 `::-webkit-scrollbar` 的引擎新增带门控的原生 `scrollbar-width` 回退：宽度大于官方 5px 时用 `auto`，4–5px 用 `thin`。
- 导出 `./icon` 与 `./locale/*.json` 供插件元数据读取，并把英文 README 加入发布文件。
- 更新离线冒烟测试；通过 `node --check`、`tools/smoke.mjs`、`check-bundle.mjs` 与运行中客户端实测校验。

## 1.0.0 - 2026-10-18

### English

- Renamed the package from `dsh-client-ui-scrollbar-tuner` to `dsh-client-ui-thick-scrollbar`.
- Added release metadata: repository, homepage, bugs, keywords and author.
- Added a bilingual README, MIT `LICENSE` and this changelog.
- Preserved existing width settings by migrating the legacy `localStorage` key.
- Verified with `check-bundle.mjs`, `node --check` and `tools/smoke.mjs`.

### 中文

- 包名从 `dsh-client-ui-scrollbar-tuner` 改为 `dsh-client-ui-thick-scrollbar`。
- 补齐发布元数据：repository、homepage、bugs、keywords、author。
- 新增中英双语 README、MIT `LICENSE` 与本变更日志。
- 通过旧 `localStorage` 键迁移保留原有宽度设置。
- 通过 `check-bundle.mjs`、`node --check` 与 `tools/smoke.mjs` 校验。

# dsh-client-ui-thick-scrollbar

[中文](README.md) | [English](README.en.md)

[![npm](https://img.shields.io/npm/v/dsh-client-ui-thick-scrollbar.svg)](https://www.npmjs.com/package/dsh-client-ui-thick-scrollbar)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Global scrollbar thickness tuner for the DeepSeek Harness client: widen every scrollbar and adjust the width from the plugin page.

## What it does

The shipped DSH 0.4 theme paints every WebKit scrollbar from two body-level custom properties:

```css
body { --dsh-scrollbar-width: 5px; }
::-webkit-scrollbar { width: var(--dsh-scrollbar-width); }
```

This plugin writes the chosen width as an inline custom property on both `<html>` and `<body>`. Conversation panes, the sidebar, menus, dialogs and a scrollbar on the root element thicken together; disabling the plugin removes the inline properties and the shipped width returns. It does not replace the shipped stylesheet or patch official components.

For engines without `::-webkit-scrollbar` (such as Firefox), the theme falls back to the standard `scrollbar-width`. The plugin joins that path under the same `@supports not selector(::-webkit-scrollbar)` gate: widths above the shipped 5px default ask for `auto` (the engine's regular bar, thicker than the shipped `thin`), while 4–5px keep `thin`. The rule is inert in Chromium, so the desktop client still receives the exact pixel width.

## Install

1. Open **Plugins** in the client sidebar, then **Add plugin**.
2. Enter `dsh-client-ui-thick-scrollbar` (or choose the local source directory).
3. **Install**, then **Enable now**; restart the client if it says the change takes effect on the next start.
4. The card must read **Enabled / Mounted**.

## Adjust the width

1. Plugins → **Installed plugins** → open this plugin.
2. The **Scrollbar width** card sits between the description and the row list.
3. Pick a preset (6 / 8 / 10 / 12 px) or type a custom value from 4 to 20.
4. **Save** applies immediately; **Restore default** returns to 8px.

All visible copy follows the client language.

## Storage

Current key:

```text
dsh-client-ui-thick-scrollbar.settings.v1
```

When upgrading from the old package name `dsh-client-ui-scrollbar-tuner`, the plugin reads the legacy key once and migrates the value, so the saved width is preserved. Settings live in the renderer's `localStorage`; clearing site storage resets the width to 8px.

## Scope and limits

- The track and thumb widen together; the shipped thumb color, pill radius and hover color are kept.
- Horizontal scrollbars use the same variable and widen too.
- Electron / Chromium takes the `::-webkit-scrollbar` path and receives the exact pixel width (4–20px). Engines that fall back to the standard `scrollbar-width` accept keywords only (`auto` / `thin`), so they get a thicker native bar rather than an exact pixel value.
- Components that hide their own scrollbar stay hidden by design.
- The plugin changes one CSS variable and injects one small gated rule: no host service, no network, no files.

## Compatibility

Target client **0.4.0-rc.2**, with `engines.dsh` declared as `^0.4.0-rc.2` (the 0.4.x line). The contracts the plugin uses were checked against 0.4.0-rc.2: the `plugins.bundle.config` slot and its `locale` seat, the theme's `--dsh-scrollbar-width` variable (read by the `::-webkit-scrollbar` width/height and used for the plugins page alignment), the `--dsw-alias-*` tokens used by the form, and the `window.__ModuleLoader__.load` client module format. If a later client renames one of these contracts, the plugin goes inert or falls back to the shipped width instead of breaking the layout.

## Development

```powershell
node --check lib/index.js
node --check lib/client.js
node tools/smoke.mjs
```

## License

MIT. Not affiliated with DeepSeek.

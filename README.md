# dsh-client-ui-thick-scrollbar

[中文](README.md) | [English](README.en.md)

[![npm](https://img.shields.io/npm/v/dsh-client-ui-thick-scrollbar.svg)](https://www.npmjs.com/package/dsh-client-ui-thick-scrollbar)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

全局加粗 DSH 客户端滚动条，宽度可在插件页调节（4–20px，默认 8px）。

## 功能

DSH 0.4 主题用 body 级 CSS 变量绘制所有 WebKit 滚动条：

```css
body { --dsh-scrollbar-width: 5px; }
::-webkit-scrollbar { width: var(--dsh-scrollbar-width); }
```

本插件把 `--dsh-scrollbar-width` 写成 `<html>` 与 `<body>` 的内联自定义属性，因此会话区、侧边栏、菜单、弹窗以及根元素自身的滚动条会一起加粗；关闭插件时移除内联属性，立即恢复官方宽度。插件不替换官方样式表，也不改官方组件。

对于不支持 `::-webkit-scrollbar` 的引擎（例如 Firefox），主题会改走标准 `scrollbar-width`。插件在同一 `@supports not selector(::-webkit-scrollbar)` 门控下追加一条规则：所选宽度大于官方默认 5px 时用 `auto`（引擎常规滚动条，比主题的 `thin` 更粗），4–5px 仍用 `thin`。该规则在 Chromium 中不生效，桌面端仍按精确像素加粗。

## 安装

1. 客户端左侧 **插件** 页 → **添加插件**；
2. 填 `dsh-client-ui-thick-scrollbar`（或选择本地源码目录）；
3. **安装** → **立即启用**；若提示「改动在下次启动生效」，重启客户端；
4. 卡片显示 **已启用 / 已挂载** 即生效。

## 调节宽度

1. 插件页 → **已安装插件** → 打开本插件；
2. 在描述与行列表之间是 **滚动条宽度** 配置卡片；
3. 选择预设（6 / 8 / 10 / 12 px），或在 **自定义宽度** 里输入 4–20 的整数；
4. **保存** 立即生效，**恢复默认** 回到 8px。

配置文案跟随客户端语言。

## 存储

当前键：

```text
dsh-client-ui-thick-scrollbar.settings.v1
```

从旧包名 `dsh-client-ui-scrollbar-tuner` 升级时，会读取旧键并在首次加载时迁移到新键，不需要重新设置宽度。配置存在渲染进程的 `localStorage`，重启客户端后保留；清除站点存储会回到默认 8px。

## 范围与限制

- 加粗的是滚动条轨道宽度（滑块与轨道一起变宽），沿用官方主题的滑块颜色、圆角与 hover 变色。
- 横向滚动条使用同一个变量，因此一起变粗。
- Electron / Chromium 走 `::-webkit-scrollbar` 路径，得到精确的 4–20px；不支持该伪元素、走标准 `scrollbar-width` 的引擎只能用关键字（`auto` / `thin`），无法精确到像素。
- 组件显式隐藏自己的滚动条时（例如标签条的 `scrollbar-width: none`）仍保持隐藏。
- 插件只改一个 CSS 变量并注入一小段带门控的样式规则：没有 Host 服务、没有网络请求、不写文件。

## 兼容性

目标客户端 **0.4.0-rc.2**，`engines.dsh` 声明为 `^0.4.0-rc.2`（0.4.x 系列）。已在 0.4.0-rc.2 上核对插件依赖的契约：`plugins.bundle.config` 插槽与 `locale` 绑定、主题的 `--dsh-scrollbar-width` 变量（`::-webkit-scrollbar` 的宽高读取与插件页宽度对齐共用）、表单引用的 `--dsw-alias-*` 主题变量，以及 `window.__ModuleLoader__.load` 客户端模块格式。如果客户端后续改掉这些契约，插件会静默失效或退回默认宽度，不会破坏界面。

## 开发

```powershell
node --check lib/index.js
node --check lib/client.js
node tools/smoke.mjs
```

## 许可

MIT。与 DeepSeek 官方无隶属关系。

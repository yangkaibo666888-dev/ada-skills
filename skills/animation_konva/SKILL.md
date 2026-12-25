# Konva Canvas Interaction

## 本地安装

- 上游仓库是 https://github.com/konvajs/konva 。

- npm 包 konva@10.14.0 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install konva`，React 项目另装 react-konva。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 需要可拖拽、可缩放、可选中的画布对象，如海报编辑器、标注工具、流程图和座位图时。

- 只是播放矢量动画用 Two.js 或 Lottie，只做 DOM 动效用 Motion。

## 做法

- 按 Stage、Layer、Shape 三层组织，静态层和交互层分开以减少重绘。

- 拖拽开 draggable，缩放旋转用 Transformer，选中状态自己维护并同步到 React 状态时避免双向打架。

- 高清屏注意 pixelRatio，导出用 stage.toDataURL 并确认跨域图片已设 crossOrigin。

- 对象很多时用 listening false 关闭静态图形的事件检测，并实测帧率。

## 容易踩的坑

- Konva 本体不含 React 绑定，React 项目漏装 react-konva 会直接报错。

- 画布尺寸变化时要同步 Stage 宽高和缩放，不要只改 CSS 拉伸。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Konva Canvas Interaction 上游仓库](https://github.com/konvajs/konva) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

# Anime.js Animation

## 本地安装

- 上游仓库是 https://github.com/juliangarnier/anime 。

- npm 包 animejs@5.1.0 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install animejs`。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 无框架页面、落地页或小组件需要错峰入场、SVG 描边、数字滚动等轻量动效时。

- React 应用的布局与手势动画优先 Motion，Canvas 编辑器类交互优先 Konva。

## 做法

- 先读已安装版本的 README 和类型定义确认当前 API，v4 以后是模块化 ESM，不要套用 v3 的全局 anime 写法。

- 用 animate 与 createTimeline 编排多目标错峰，stagger 负责依次延迟，缓动从 easings 里选。

- 动画结束或组件卸载时暂停并清理，避免重复挂载叠加多条时间线。

- 把时长控制在能感知又不拖沓的范围，并为 reduced motion 提供直接呈现的终态。

## 容易踩的坑

- 网上旧教程多为 v3 语法，复制前先对照本地 node_modules 里的类型定义。

- 同时动画很多 DOM 节点时优先 transform 和 opacity，避免触发重排的属性。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Anime.js Animation 上游仓库](https://github.com/juliangarnier/anime) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

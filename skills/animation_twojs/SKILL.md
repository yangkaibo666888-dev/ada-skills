# Two.js 2D Animation

## 本地安装

- 上游仓库是 https://github.com/jonobr1/two.js 。

- npm 包 two.js@0.8.26 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install two.js`。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 用代码画可动画的 2D 矢量场景，如动态插画、粒子、像素烟火类小品和生成艺术时。

- 需要完整编辑器交互用 Konva，需要导出成视频用 Motion Canvas 或 Remotion。

## 做法

- 创建 Two 实例时选渲染器，SVG 适合少量清晰图形，Canvas 适合大量元素，WebGL 适合粒子规模。

- 图形用 makeCircle、makeRectangle、makePath 等创建，动画在 update 事件里改 position、rotation 和 scale。

- 用 two.play 与 two.pause 控制播放，尺寸变化时更新 width、height 并重新居中场景。

- 交付前在目标尺寸截图检查线条和文字，SVG 与 Canvas 的渲染差异要亲眼确认。

## 容易踩的坑

- Two.js 的坐标和分组变换容易算错，先画静态帧确认位置再加动画。

- 元素数量上千时不要用 SVG 渲染器。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Two.js 2D Animation 上游仓库](https://github.com/jonobr1/two.js) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

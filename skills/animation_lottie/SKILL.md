# Lottie Web Animation

## 本地安装

- 上游仓库是 https://github.com/airbnb/lottie-web 。

- npm 包 lottie-web@5.13.0 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install lottie-web`。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 设计师已给出 AE 导出的 Lottie JSON，需要在网页里原样播放、控制进度、循环或按状态切换片段时。

- 需要用代码从零编排 UI 动效时改用 Motion 或 Anime.js，Lottie 只负责播放现成资产。

## 做法

- 确认 JSON 来源和体积，压缩过大的文件并检查图片资产是内嵌还是外链。

- 用 `lottie.loadAnimation({container, renderer: 'svg', loop, autoplay, path})` 或传入 animationData 加载，canvas 渲染只在元素很多时考虑。

- 用 play、pause、goToAndStop、setDirection 和 playSegments 控制状态切换，监听 complete 与 DOMLoaded 再报完成。

- 组件卸载时调用 destroy 释放，尊重 prefers-reduced-motion 时停在首帧或末帧。

## 容易踩的坑

- 上游仓库更新较慢，属稳定但安静的状态，新项目先确认没有更合适的 dotLottie 方案。

- 外链图片路径在打包后最容易失效，交付前在构建产物里实际打开看一遍。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Lottie Web Animation 上游仓库](https://github.com/airbnb/lottie-web) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

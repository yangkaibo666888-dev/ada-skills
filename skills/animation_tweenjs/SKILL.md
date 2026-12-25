# TweenJS Animation

## 本地安装

- 上游仓库是 https://github.com/CreateJS/TweenJS 。

- npm 包 @createjs/tweenjs@2.0.0-beta.4 已装在 ~/workspace/animation-toolkit/node_modules，项目内用 `npm install @createjs/tweenjs`。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 维护旧 CreateJS 项目，或只需要把属性变化、等待和回调串成一条简单链时。

- 新项目一般优先 Anime.js 或 Motion，TweenJS 上游多年少更新，只作兼容和轻量补间储备。

## 做法

- 用 Tween.get(target) 起链，to 改属性，wait 停顿，call 触发回调，缓动用 Ease 里的函数。

- 需要循环时在 get 的选项里开 loop，并提供明确的停止入口，removeTweens 清理目标上的补间。

- 和 EaselJS 画布一起用时确认 Ticker 已启动，否则补间不会推进。

## 容易踩的坑

- npm 包仍是 beta 版，锁定版本并在目标浏览器实测，不要无条件跟随 latest 升级。

- 不要把 tweenjs/tween.js 和 CreateJS TweenJS 混为一谈，两者 API 不同。

- 该包依赖浏览器 window 环境，Node 里直接 require 会报错，验证要在浏览器或打包产物里做。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [TweenJS Animation 上游仓库](https://github.com/CreateJS/TweenJS) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

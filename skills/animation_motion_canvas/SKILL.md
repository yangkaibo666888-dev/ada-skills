# Motion Canvas Animation

## 本地安装

- 上游仓库是 https://github.com/motion-canvas/motion-canvas 。

- npm 包 @motion-canvas/core 与 @motion-canvas/2d 3.17.2 已装在 ~/workspace/animation-toolkit/node_modules，新项目用官方脚手架创建以带上编辑器 UI。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 做矢量讲解动画、算法演示和带旁白节奏的程序化动画，并希望有可视编辑器调时间轴时。

- React 模板批量出视频用 Remotion，数学公式推导动画用 Manim。

## 做法

- 场景写成 generator 函数，用 yield* 串联动画步骤，tween 与 all、chain、sequence 组织并行和先后。

- 图形节点用 @motion-canvas/2d 的 Circle、Rect、Txt 等，引用用 createRef 管理。

- 先在编辑器里 scrub 时间轴检查节奏，再导出视频，音频对齐以秒为单位标好节点。

- 项目依赖锁定在同一大版本，core 与 2d 版本不一致时先对齐再排查。

## 容易踩的坑

- 只装 core 与 2d 没有编辑器界面，正式项目要用脚手架补齐 UI 包。

- generator 场景里漏写 yield 会让动画瞬间跳完，节奏不对先查这里。

- core 与 2d 需要 Vite 等打包器解析，Node 里直接 require 会因目录导入失败，不代表安装损坏。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Motion Canvas Animation 上游仓库](https://github.com/motion-canvas/motion-canvas) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

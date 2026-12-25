# Remotion Code Video

## 本地安装

- 上游仓库是 https://github.com/remotion-dev/skills 。

- npm 包 remotion 与 @remotion/cli 4.0.550 已装在 ~/workspace/animation-toolkit/node_modules，官方技能仓库浅克隆在 ~/workspace/animation-toolkit/vendor/remotion-skills，含 14 个子技能。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 用 React 代码生成可复现的视频文件，如像素 MV、歌词视频、产品宣传和批量模板视频时。

- 网页内播放的交互动效用 Motion，数学讲解动画用 Manim 或 Motion Canvas。

## 做法

- 动手前先读本地 vendor/remotion-skills/skills/remotion-best-practices/SKILL.md，再按任务读 create、markup、render、captions 等对应子技能。

- 新项目用 create-video 脚手架或在现有项目装 remotion 与 @remotion/cli，Composition 定宽高、帧率和总帧数。

- 动画只依赖 useCurrentFrame 配合 interpolate 与 spring，不要用 CSS 动画或真实时钟，保证逐帧可复现。

- 先渲染静帧或短片段检查构图，再全量渲染，成品用 ffprobe 核对时长、分辨率和音轨。

## 容易踩的坑

- Remotion 许可证对个人和小团队免费，规模变大前先读本地 remotion-license 子技能确认条款。

- 官方技能仓库无独立 LICENSE 文件，只作本地参考使用，不要把其文件再分发进交付物。

- 渲染吃 CPU，长视频先降分辨率试渲，确认无误再出正式版。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Remotion Code Video 上游仓库](https://github.com/remotion-dev/skills) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

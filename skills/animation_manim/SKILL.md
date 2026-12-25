# Manim Math Animation

## 本地安装

- 上游仓库是 https://github.com/ManimCommunity/manim 。

- Python 包 manim 0.22.1 装在 ~/workspace/animation-toolkit/.venv 虚拟环境，用 ~/workspace/animation-toolkit/.venv/bin/manim 调用，系统需 ffmpeg。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 数学公式推导、几何变换、函数图像和科学讲解动画时。

- 通用宣传视频用 Remotion，网页动效不要用 Manim。

## 做法

- 场景类继承 Scene，在 construct 里用 Create、Transform、FadeIn 等动画组织 Mobject。

- 渲染用 manim render -qm 文件.py 场景名，先低清预览节奏，定稿再上 -qh 或更高。

- 公式用 MathTex 需要 LaTeX 环境，缺失时改用 Text 并说明差异，不要假装公式已渲染。

- 成品核对时长和分辨率，长场景拆成多段分别渲染再拼接。

## 容易踩的坑

- Manim 依赖 cairo、pango 等系统库，换机器时先跑 manim checkhealth 再排错。

- 缓存目录 media 会越积越大，项目交付时只保留成片和源码。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Manim Math Animation 上游仓库](https://github.com/ManimCommunity/manim) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

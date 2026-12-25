# affectUI Agent UI

## 本地安装

- 上游仓库是 https://github.com/flohoeller/affectui 。

- 仓库浅克隆在 ~/workspace/animation-toolkit/vendor/affectui，自带技能在 vendor/affectui/skills/affectui，组件在 components、blocks、illustrations、motion 目录。

- 更新前先看上游 release 说明，升级后跑一遍本技能的验证步骤再交付。

## 什么时候用

- 做 AI agent 产品界面，如运行轨迹、工具调用卡、审批收件箱、成本统计和带动效的 AI 聊天 UI 时。

- 通用网站动效用 Motion，affectUI 是组件库不是动画引擎，不要拿它替代动画库。

## 做法

- 动手前先读本地 vendor/affectui/skills/affectui/SKILL.md 和目标组件的 reference，确认 props 再写代码。

- 组件是单个自带样式的 tsx 文件，可直接复制进项目，或用 shadcn CLI 按 registry URL 安装。

- 只接真实数据和回调，示例里的假数据要换掉，Pro 组件不在仓库内不要假装可用。

- 检查深色模式和 prefers-reduced-motion 下的表现，组件自带支持但仍要实测。

## 容易踩的坑

- 上游要求 React 19，旧项目先确认版本兼容再引入。

- 免费组件与 Pro 组件要分清，交付说明里标明用了哪些。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [affectUI Agent UI 上游仓库](https://github.com/flohoeller/affectui) 是源码与文档出处，API 不确定时先查这里和本地已安装包的类型定义，不要凭旧教程猜。

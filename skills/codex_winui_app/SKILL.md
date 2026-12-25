# Codex WinUI App

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/winui-app ，含 SKILL.md 及附带脚本或参考文件，来源是 OpenAI 官方 openai/skills。
- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要做 WinUI 3 Windows 桌面应用时。

## Muse 适配做法

- 按上游 Microsoft 指引搭项目结构；本地是 Linux 时只能写代码和做静态检查，Windows 实机验证要明说未做。

## 容易踩的坑

- 不要声称在 Windows 上跑过，除非真的验证过。
- 上游面向 Codex，工具名和路径要翻译成 Muse 的，不要原样粘贴；技能里不写密钥和个人事实。需要外部账号或连接器时先确认已连接，部署、推送、对外发送等动作等老大确认。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [openai/skills](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。注意该仓库已标注 deprecated，现行插件目录在 openai/plugins，本地 vendor 已克隆，伙伴插件技能按老大点名再装。

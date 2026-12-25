# Claude Docx Documents

## 来源区分

- 本技能属于 Claude 侧（本地 `claude_*` / `superpowers_*`）。老大提示词里说用 Claude 或 Superpowers 的技能时用本侧；说用 Codex 或 OpenAI 时改用 `codex_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/claude-skills-toolkit/vendor/anthropics-skills/skills/docx ，含 SKILL.md 及附带脚本或参考文件，来源是 Anthropic 官方 anthropics/skills。
- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要新建、修改、提取或转换 Word 文档，或要带目录、页码、批注、修订痕迹的正式文件时。

## Muse 适配做法

- 优先用 Muse 的 documents 技能和 artifact 工具产出可编辑文件；上游 scripts 只作复杂格式处理参考，动手前先读上游 SKILL.md 对应章节。交付时附文件链接并说明改了什么。

## 容易踩的坑

- 不要为 PDF、表格或 Google Docs 误触发本技能；上游脚本依赖的外部工具先确认本地可用，不要假设已安装。
- 上游面向 Claude Code，工具名和路径要翻译成 Muse 的，不要原样粘贴；技能里不写密钥和个人事实。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [anthropics/skills](https://github.com/anthropics/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。

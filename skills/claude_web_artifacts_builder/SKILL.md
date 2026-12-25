# Claude Web Artifacts Builder

## 来源区分

- 本技能属于 Claude 侧（本地 `claude_*` / `superpowers_*`）。老大提示词里说用 Claude 或 Superpowers 的技能时用本侧；说用 Codex 或 OpenAI 时改用 `codex_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/claude-skills-toolkit/vendor/anthropics-skills/skills/web-artifacts-builder ，含 SKILL.md 及附带脚本或参考文件，来源是 Anthropic 官方 anthropics/skills。
- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 老大要复杂交互网页、带状态管理和多组件的应用型页面时。

## Muse 适配做法

- 在 Muse 里优先用 artifact 工具建空间；上游作 React、Tailwind、shadcn 组件组织参考。简单单页不要套重型脚手架。

## 容易踩的坑

- 先确认是简单页面还是真应用，避免过度工程；做完实际打开验证交互。
- 上游面向 Claude Code，工具名和路径要翻译成 Muse 的，不要原样粘贴；技能里不写密钥和个人事实。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [anthropics/skills](https://github.com/anthropics/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。

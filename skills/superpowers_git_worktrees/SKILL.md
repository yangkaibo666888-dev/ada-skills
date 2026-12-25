# Superpowers Git Worktrees

## 来源区分

- 本技能属于 Claude 侧（本地 `claude_*` / `superpowers_*`）。老大提示词里说用 Claude 或 Superpowers 的技能时用本侧；说用 Codex 或 OpenAI 时改用 `codex_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/claude-skills-toolkit/vendor/superpowers/skills/using-git-worktrees ，含 SKILL.md 及附带脚本或参考文件，来源是 obra/superpowers（MIT）。
- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 要在代码仓库里做较大改动、需要隔离或并行分支时。

## Muse 适配做法

- 先确认仓库状态和老大意图，再建 worktree 并跑基线测试；小改动直接在当前工作区做，不为流程建树。

## 容易踩的坑

- 不要在有未提交重要改动时乱切分支；worktree 用完按老大确认再清理。
- 上游面向 Claude Code，工具名和路径要翻译成 Muse 的，不要原样粘贴；技能里不写密钥和个人事实。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [obra/superpowers](https://github.com/obra/superpowers) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。

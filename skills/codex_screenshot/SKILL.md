# Codex Screenshot

## 来源区分

- 本技能属于 Codex 侧（OpenAI 出品，本地 `codex_*`）。老大提示词里说用 Codex 或 OpenAI 的技能时用本侧；说用 Claude 或 Superpowers 时改用 `claude_*` / `superpowers_*`，不要混用。未指定来源时按任务适配度选。

## 本地安装

- 上游原文在 ~/workspace/openai-skills-toolkit/vendor/openai-skills/skills/.curated/screenshot ，含 SKILL.md、references 和 scripts，Apache-2.0 许可，仓库是 https://github.com/openai/skills 。

- 动手前先读上游原文的对应部分，本文件只做 Muse 适配，冲突时以老大的要求和 Muse 工具现状为准。

## 什么时候用

- 要截屏、截窗口或指定区域，或检查界面渲染毛病时。

## Muse 适配做法

- 网页截图优先 Muse 浏览器和 Playwright，桌面级截图才用上游 scripts/take_screenshot.py。

- 当前 Muse 机器是无桌面的 Linux VM，桌面截图大概率不可用，先确认环境再承诺，老大手机或电脑上的画面请他发图。

- 截图存到老大指定的位置，没指定就放项目目录并把文件发回聊天里给他看。

## 容易踩的坑

- 截图前注意画面里有没有隐私内容，不要把无关窗口一起截进去外发。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Screenshot 上游仓库](https://github.com/openai/skills) 是原文出处，细节不确定时先查本地 vendor 原文，再查官网。

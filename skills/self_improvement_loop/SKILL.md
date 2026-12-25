# Self Improvement Loop

## 本地框架

- 框架文件在 ~/workspace/harness ，含八部件对照 README、探针集 probe_set.json、采纳记录 adopted_changes.md、护栏与子 agent 规则、候选与复盘模板。2026-12-22 借 Claude Code 架构补了：技能声明区 trigger_paths/allowed_tools/context（写在 SKILL.md，审计校验；注意不能写进 skill.yaml，额外字段会让技能从检索目录消失，2026-12-22 实测）、子 agent 分相纪律、fail-closed 默认、MEMORY.md 索引预算进自检、状态复灌模板 templates/state_reinjection.md。

- 经验沉淀在 ~/workspace/custom-skills/IMPROVEMENT_HARNESS.md ，总索引在 ~/workspace/custom-skills/SKILL_LIBRARY_INDEX.md 。

## 声明（条件触发与工具边界）

- trigger_paths: ~/workspace/custom-skills/**, ~/workspace/harness/**
- allowed_tools: exec, read, edit, write, skill_search
- context: inline

## 什么时候用

- 老大说自检、自我改进、优化框架、技能库升级，或批量装完新技能之后。

## 做法

- Propose：先写问题证据和候选改法，用 ~/workspace/harness/templates/candidate.md ，不凭感觉改。

- Probe：跑 python3 ~/workspace/harness/run_self_check.py 出记分卡，再用 muse.skill_search 以老大的中文说法复核探针排名。

- Compose：只保留有证据的改进，改完复检，采纳记录写进 ~/workspace/harness/adopted_changes.md 并注明回滚方式。

- Reflect：教训沉淀进 IMPROVEMENT_HARNESS.md，新技能必须中英双语触发词并进总索引。

- 边界：Muse 系统提示词、运行时护栏和模型本身改不了，只优化本地技能、脚本、探针和流程，并向老大说清。

## 容易踩的坑

- 探针要用老大的真实说法，不要用英文关键词自我感觉良好。

- 没有证据的改进不采纳，改坏了按采纳记录回滚。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [google-research/harness2](https://github.com/google-research/harness2) 是理念出处，本地实现细节以 ~/workspace/harness/README.md 为准。

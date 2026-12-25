---
name: voltagent-subagents
description: Use Ada's local copy of VoltAgent/awesome-claude-code-subagents (100+ specialized subagent definitions across 10 categories) as expert role prompts. Use when Ada asks for the expert team / 百个子智能体, or when a task would benefit from a named specialist role (code review, security audit, documentation, data analysis, etc.) from that collection. These are agent definitions, not SKILL.md skills.
---

# VoltAgent Subagents (local catalog)

Source: https://github.com/VoltAgent/awesome-claude-code-subagents
Local catalog (downloaded 2026-12-12, commit ed74d11):
`~/workspace/skill-catalogs/voltagent-subagents/categories/`
10 categories (core development, language specialists, infrastructure,
quality/security, data/AI, developer experience, specialized domains,
business/product, meta orchestration, research/analysis), 176 markdown files.

## How to use

1. Find the specialist: `rg -il '<keyword>' ~/workspace/skill-catalogs/voltagent-subagents/categories`
2. Read that agent definition and adopt its role, checklist and output format
   for the task, or hand it to a subagent as its brief when delegating.
3. The definitions are prompts, not programs; do not run install-agents.sh or
   other catalog scripts without inspecting them and Ada's go-ahead.
4. Tell Ada which specialist definition was used.

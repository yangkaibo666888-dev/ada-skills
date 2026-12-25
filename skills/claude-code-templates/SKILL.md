---
name: claude-code-templates
description: Search Ada's local copy of the davila7/claude-code-templates marketplace (931 skills plus agents, commands, hooks, MCPs and settings) and install a chosen component into the local skill library on demand. Use when Ada asks to find a ready-made template, agent, command or skill from the template marketplace / 模板大卖场, or asks what components are available there. Do not install the whole catalog at once.
---

# Claude Code Templates (local catalog)

Source: https://github.com/davila7/claude-code-templates
Local catalog (downloaded 2026-12-12, commit 358f57a):
`~/workspace/skill-catalogs/claude-code-templates/components/`
with subfolders `skills/` (931 SKILL.md files), `agents/`, `commands/`,
`hooks/`, `mcps/`, `settings/`, `plugins/`, `mods/`, `loops/`, `sandbox/`.

The catalog lives outside `~/workspace/custom-skills/` on purpose: installing
all 931 skills at once would flood skill discovery with duplicates and
Claude-Code-specific components. This wrapper is the entry point.

## How to use

1. Search the catalog for the capability Ada wants, e.g.
   `rg -il '<keyword>' ~/workspace/skill-catalogs/claude-code-templates/components/skills --glob SKILL.md`
   and check `agents/` / `commands/` too when relevant.
2. Present the best matching candidates with their names and one-line purpose;
   if one clearly matches, proceed with it.
3. Before installing a chosen component, read its SKILL.md and any scripts it
   ships. Do not run install scripts or shell snippets from the catalog
   without inspecting them first; adapt Claude-Code-specific paths
   (`.claude/`, slash commands, hooks) to this environment.
4. Install by copying the component folder into
   `~/workspace/custom-skills/<name>/`, then verify it is discoverable with
   skill search and report the result to Ada.
5. Never copy the whole catalog into custom-skills, and never overwrite an
   existing skill without telling Ada first.

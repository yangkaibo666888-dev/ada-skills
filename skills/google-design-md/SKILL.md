---
name: google-design-md
description: Author, review, and apply DESIGN.md design-system files (Google Labs format) that give coding agents persistent visual identity: YAML design tokens plus markdown rationale. Use when starting a website/app/space for Ada, defining a brand or design system, extracting tokens from an existing design, or checking a DESIGN.md for broken references, contrast, and section order. No API key or MCP required.
metadata:
  category: design-frontend
---

# Google DESIGN.md

Source learned 2026-12-25: https://github.com/google-labs-code/design.md
Local catalog (spec, examples, CLI source; read-only reference):
`~/workspace/skill-catalogs/google-batch-2026-12-25/design.md/`
Key files: `docs/spec.md`, `PHILOSOPHY.md`, `examples/*/DESIGN.md`.
The CLI (`@google/design.md`) is NOT installed; do not run npx for it
without Ada's approval. Validate manually using the rules below.

## Format

A DESIGN.md combines machine-readable tokens with human rationale.
Tokens are normative; prose explains why and how to apply them.

- YAML front matter (or interleaved ```yaml blocks per section):
  `name`, optional `description`, `colors`, `typography`, `rounded`,
  `spacing`, `motion`, `components`.
- Color: any CSS color. Dimension: number+unit (px/em/rem).
  Duration: number+ms. Token reference: `{colors.primary}`.
- Typography token: fontFamily, fontSize, fontWeight, lineHeight,
  letterSpacing, fontFeature, fontVariation.
- Component tokens map name -> sub-tokens: backgroundColor, textColor,
  typography, rounded, padding, size, height, width. Variants are
  separate entries (button-primary, button-primary-hover).
- Components may point to external files with `@path[#fragment]` in
  inline code spans.

## Section order (omit allowed, order fixed)

1. Overview (alias Brand & Style)
2. Colors
3. Typography
4. Layout (alias Layout & Spacing)
5. Elevation & Depth (alias Elevation)
6. Shapes
7. Motion & Micro-interaction
8. Voice & Content Strategy
9. Components
10. Do's and Don'ts

## Workflow

1. Before building a new site/app/space with a distinct look, write or
   update the project's DESIGN.md first, then build against its tokens.
2. Derive tokens from the subject's real materials and audience, not
   generic palettes. Keep one deliberate accent; body text meets
   WCAG AA 4.5:1 against its background.
3. In prose, state each token's role in one line (what it is for, where
   it must not be used). Rationale is what stops drift.
4. Manual lint before delivery:
   - every `{...}` reference resolves; no duplicate sections or
     duplicate top-level YAML keys;
   - a `primary` color exists; typography tokens exist if colors do;
   - component text/background pairs pass 4.5:1;
   - no orphaned color tokens (defined but never referenced);
   - sections in canonical order; unknown headings preserved, not
     treated as errors.
5. When restyling, diff tokens before/after and report regressions
   (removed tokens, contrast drops) instead of silently replacing.
6. Export on request by hand: Tailwind theme JSON, CSS `@theme`
   variables, or DTCG tokens.json, generated from the YAML tokens.

---
name: google-ai-visual-identity
description: Apply Google's AI-era visual identity principles when designing AI product interfaces, brand systems, icons, or motion: energy as the unifying metaphor, hue-shifted luminous gradients, translucent layering, single dominant hue icons with strong silhouettes, and conversational motion cues for listening/thinking/responding states. Use for AI assistant UI, brand refreshes, icon systems, and gradient/color work. No API key or MCP required.
metadata:
  category: design-frontend
---

# Google AI-Era Visual Identity

Learned 2026-12-25 from Google Design, "Designing Google for the AI
Era": https://design.google/library/google-ai-era-visual-identity

## Core metaphor: energy

Intelligence is invisible; energy is how the interface communicates it.
Signal AI state with translucent layers, luminous color, and
responsive gradients so users learn one language across products:
listening, reasoning, ready.

- Utility surfaces: energy stays out of the way, appearing only when
  assistance is actively useful. Content is king.
- Dialogue-first surfaces: the model is the product, so strip back
  containers, use lightweight iconography and a muted grayscale frame,
  and let energy carry expression.
- Motion follows conversational cadence: pulse when idle, gather
  presence as the user speaks, shift subtly while processing, recede
  when the answer is ready. State changes must be legible, never
  decorative noise.

## Color: hue-shifting, hand-picked first

- Do not interpolate hex values linearly; tints go chalky and
  gradients die. Pair each core color with a hand-picked
  high-luminance counterpart, rotating hue toward a neighbor spectrum
  as luminance rises (red toward warm pink, blue toward electric
  cyan, green toward cyan, yellow toward light pink).
- Draw what feels right first, codify into tokens after harmony is
  proven in context. Messier numbers, better visuals.
- Design gradient intersections deliberately: where two swatches meet
  they should create an unexpected third color ("1 + 1 = 3"), the way
  overlapping translucent layers add luminance. Muddy crossings are a
  defect.
- Validate in situ: hue-shifted blues tested as more appealing, more
  attention-drawing, and more legible in real product UI.

## Icons: one dominant hue, silhouette first

- Reserve full multi-color treatment for foundational platforms;
  individual tools claim a single dominant hue. Isolated color helped
  users identify apps 20% faster in testing.
- Shape must survive color disappearing (dynamic theming,
  monochromatic modes): preserve a distinctive motif per product
  (dog-eared corner, overlapping sheets, speech tail) and echo one
  shared contour family across the suite.
- Overlapping translucent layers create spatial depth and a third hue
  at intersections; iconic details (smile, grid lines, check mark)
  emerge from the collision of shapes, written by motion.

## Wordmark and type

- Evolve, do not replace, trusted anchors: hand-refine letterform
  terminals, loops, and bowls; brighten signature colors rather than
  changing them.
- One typeface family shared between product typography and wordmark
  gives the system a grounded, recognizable posture.

## Applying it

1. Name the AI states your surface has (idle/listening/thinking/
   ready) and give each one energy treatment; no state, no glow.
2. Build gradients from hand-picked hue-shifted pairs; check every
   intersection for a living third color.
3. Give each tool/feature one dominant hue and a silhouette that
   reads in pure black.
4. Keep utility chrome quiet; spend luminosity only where
   intelligence is acting.

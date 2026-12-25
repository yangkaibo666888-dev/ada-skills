---
name: veo-3-1-prompting
description: Write and refine Veo 3.1 video-generation prompts using Google's official prompting framework - five-part formula, cinematography language, dialogue/SFX/ambient sound direction, negative prompts, first-and-last-frame transitions, ingredients-to-video consistency, and timestamp multi-shot prompting. Use when Ada asks for a Veo prompt, a video prompt, dialogue scene, or multi-shot sequence. Prompt craft only; no API key or MCP required.
metadata:
  category: video-prompting
---

# Veo 3.1 Prompting

Learned 2026-12-25 from Google Cloud's Ultimate prompting guide for
Veo 3.1: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1

## Capabilities to design for

- 720p/1080p, 16:9 or 9:16, clips of 4/6/8 seconds.
- Native synchronized audio: multi-person dialogue, timed SFX, ambience.
- Image-to-video, ingredients-to-video (reference images for character,
  scene, object, style consistency, with audio), first-and-last-frame
  transitions, add/remove object (Veo 2 based, no audio).
- Output carries a SynthID watermark.

## Five-part formula

`[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`

- Cinematography: camera work and shot composition - the strongest
  tone lever. Movement: dolly, tracking, crane, aerial, slow pan, POV.
  Composition: wide, close-up, extreme close-up, low angle, two-shot.
  Lens/focus: shallow depth of field, wide-angle, soft focus, macro,
  deep focus.
- Subject: the focal character or object, described consistently.
- Action: one clear, filmable action per shot.
- Context: environment and background detail.
- Style & ambiance: aesthetic, mood, lighting (name the light source
  and quality, e.g. harsh fluorescent plus green monitor glow).

## Directing sound

- Dialogue in quotation marks with speaker and delivery:
  `she says in a weary voice, "Of all the offices in this town..."`
- SFX labeled: `SFX: thunder cracks in the distance`.
- Ambience labeled: `Ambient noise: the quiet hum of a starship bridge`.
- Score when wanted: name instrumentation and swell point.

## Negative prompts

Describe the desired absence concretely, not the category:
"a desolate landscape with no buildings or roads" beats
"no man-made structures".

## Advanced workflows

1. First and last frame: generate start and end frames as images first
   (same character/style), then prompt Veo to describe the transition
   and audio between them (e.g. a smooth 180-degree arc from front
   view to POV behind the subject).
2. Ingredients to video: prepare reference images for each character
   and the setting; per shot, prompt "Using the provided images for
   X, Y, and the setting, create a medium shot of..." Keep character
   descriptions identical across shots; vary only framing and line.
3. Timestamp prompting: one generation, timed segments for pacing and
   consistency:
   `[00:00-00:02] ... [00:02-00:04] ... SFX: ... [00:04-00:06] ...
   Emotion: ... [00:06-00:08] wide crane shot ... SFX: score swells.`
   Give each segment one shot type, one action, and its sound.

## Craft rules

- One shot, one action, one camera move; complexity comes from
  sequencing shots, not stacking verbs.
- Repeat identity anchors (hair, wardrobe, signature props) verbatim
  in every shot of a sequence; consistency is textual before it is visual.
- Match aspect ratio to destination first (9:16 vertical, 16:9 wide),
  then compose for it.
- If a prompt is thin, enrich it with cinematic detail before
  generating rather than re-rolling blindly.

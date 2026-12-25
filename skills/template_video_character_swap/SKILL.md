# Template Video Character Swap

## Inventory the template before you generate

- List every input you received before you generate anything, including the character image, the template video and one scene image for each scene the user named.

- Ask for any missing scene image before you generate, and name the scene it belongs to when you ask.

- Read the template and write down its full action list, its camera movement, its scene change timestamps, its props, its duration, its aspect ratio and its frame rate, and use that list as the check for every version you deliver.

- Treat a character only request as a strict rule, and change only the character unless the user names another change in the same request.

## State the limit before you substitute

- Check what the video tool in this session accepts before you promise a frame exact swap, and say plainly when it cannot take a video file as input.

- Say plainly when a requested duration, frame rate or scene change timestamp is a target you cannot guarantee, and do not present a regenerated clip as a frame exact replacement.

- Do not invent a replacement scene, prop, setting or action for a missing input, and do not add people, objects, narration or background music the user did not ask for.

- Stop after one failed or mismatched generation with the same inputs, and move to the platform route below instead of regenerating again.

## Generate and verify against the template

- Generate only after the inventory is complete or the user has told you to proceed without a missing input, and keep the character definition tied to the character image the user supplied.

- Check the finished clip against the template list, including duration, aspect ratio, frame rate, scene change positions, props staying where the template puts them, and a background with no added people when the user asked for an empty background.

- Report each mismatch plainly with its numbers when you deliver the clip, and name the scene or segment where it happened.

- Offer one fix at a time for a mismatch the user names, and keep every other part of the template unchanged while you fix it.

## Hand over platform ready prompts when native generation cannot match

- Ask which video to video platform the user wants, and prepare ready to paste prompts for that platform instead of claiming the native tool can do the swap.

- Write one strict prompt that replaces only the character and keeps the full action list, camera movement, timing, props, duration and format from the template.

- Write one changed background prompt only when the user asked for a new background, and keep the action list, timing and format from the template in that prompt too.

- Label scene change timestamps and frame rate in each prompt as targets to check against the original clip, and ask the user to pick one prompt before you or the user runs it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long template into its scene segments and check each segment against its timestamp before you join them.

- Keep the original audio as the timing check for the finished clip, and fix timing in editing when generation cannot hold it.

- Offer a still frame version only when the user accepts it, and label it as a still frame version rather than a full replacement.

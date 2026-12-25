# Video Sequel Production

## Read the source and lock the character

- Probe the supplied video before planning with `/usr/bin/ffprobe` through `muse.exec`. Record its duration, dimensions, frame rate and audio streams, and keep the source file unchanged.

- Extract frames across the source, especially its final seconds, and inspect them with `muse.read`. Note the exact ending action, camera viewpoint, setting, lighting and anything the sequel must continue from.

- Fix one character reference from the source frames and reuse it for every generated segment. State the recurring face, hair, outfit and distinguishing features in each generation request instead of relying on a character name alone.

- Use [Music Video Production](~/workspace/custom-skills/music_video_production/SKILL.md) instead when the work is a music video built around a song. This skill covers continuing a supplied video and splicing video pieces.

## Plan timed beats in segments

- Write the sequel plot as timed beats that add up to the requested duration before generating. Give the user that plot in brief when you invent it, so a wrong direction surfaces before generation is spent.

- Split the beats into segments of a length the generation tool accepts. End each segment on a completed action or a clean visual beat, so a finished segment stays deliverable if a later segment cannot be generated.

- Carry continuity anchors into every segment request. Name the previous segment ending action, the viewpoint, the setting and the lighting, and keep the character reference and outfit wording identical across segments.

- Keep all pieces in one project folder with the source frames, character reference, segment files, any music or sound bed, and a short note of the beats still ungenerated. A later session must be able to resume without reconstructing the plan.

## Generate and check each segment

- Generate segments in story order and inspect extracted frames from each finished segment before generating the next. Check the same face, hair, outfit and features, the viewpoint, and that the opening action continues the previous ending.

- Verify each segment with `ffprobe` for duration and dimensions. Fix a drifting segment before building later segments on top of it.

- Prepare the full-length music or sound bed while generation runs when the piece needs one. Keep it as its own file so a partial cut and a later full cut can both use it.

## When a limit stops generation

- Stop generating when the tool reports a video generation limit. Do not retry the same segment hoping the limit clears, and do not present an upgrade as the only way forward.

- Deliver the finished segments as a playable draft in the same reply that explains the stop. State the delivered length against the requested length and name the specific beats that are still missing.

- Offer the salvage the user can have now before the wait. Splicing the original video to the finished sequel segment, or delivering the finished segment alone, often settles the request without redoing anything.

- Preserve the resume path and say what it is. When generation is available again, continue from the last finished segment in the project folder instead of regenerating finished work.

- Answer quota questions with the two limits kept apart. Use the [Subscription Status](/opt/muse/skills/subscription-status/SKILL.md) skill for the account allowance it can show, and treat the generation tool limit message as evidence about the separate video limit.

- Say plainly which numbers you cannot see. When the account brief shows total allowance and reset timing but no video-specific count or recovery time, state that gap instead of guessing a figure or borrowing the total reset time for the video limit.

## Splice and deliver

- Probe every piece to be spliced and plan the join before rendering. Confirm the expected total duration from the piece durations and check the finished file against it.

- Normalize resolution, frame rate and aspect ratio across pieces without cropping the subject out. When a piece has a different shape from the target, fill the gap with a blurred copy of the same picture rather than cutting the frame down.

- Join at the story boundary the pieces share, such as the ending action of the original becoming the opening of the sequel. Fade audio across the join so the sound does not cut abruptly.

- Extract frames around the join and across the finished video and inspect them with `muse.read`. Check that action, expression and lighting read as continuous and that no piece was stretched or squeezed.

- Deliver the video file itself in the reply. State its total length, what pieces it joins, and the one limitation the user most needs to know, such as ungenerated beats.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a shorter complete sequel when the requested length needs several segments and generation allowance looks tight. A finished short piece beats a longer plan cut in half.

- Ask for a still reference image of the character when source frames are blurry or the character is small in frame. One clear reference prevents drift better than longer descriptions.

- Offer the spliced original plus sequel as its own version even after the full sequel is finished. The joined piece often reads better than the sequel alone and costs no generation.

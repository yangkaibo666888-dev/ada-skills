# Multi Segment Character Video

## Build the continuity ledger before you generate

- Read the reference image and the timed script first, and write down the character traits that must not change, including face, hair, outfit, body proportions and any feature the user says must stay in frame.

- Write one ledger line per segment with its start state and end state, covering outfit condition and how it changes over time, props in hand, how many copies of the character belong in frame, and where each scripted beat and line falls.

- Note any pacing rule the script sets, such as no long still stretch, so a quiet opening counts as a flaw when the script asks for action from the start.

- Reuse the same character description wording in every segment prompt, and change only the action and state the ledger assigns to that segment.

## Chain the segments, never generate them apart

- Generate the first segment from the reference, then generate each next segment from the previous segment generation context when the tool supports continuing from it, instead of starting each segment fresh from the reference.

- When the tool cannot continue from the previous segment, say so before generating the rest and let the user choose between accepting drift risk, shortening to one generation, or a platform route found with `muse.skill_search`, because separately generated segments may hold different characters.

- Keep the segment files and note which generation context each segment came from, so a later redo can chain from the right place.

- Remake a faulty segment chained from the kept segment before it, and recheck the join into the segment after it, remaking that following segment too when its start state no longer matches.

## Check the spliced final one frame per second and line by line

- Splice first, then extract one frame per second across the whole spliced file and inspect every frame against the reference image and the ledger before you deliver.

- Do not claim the character is consistent from spot checks, a few frames per segment or boundary frames alone, because gradual drift in face and proportions hides between sampled frames.

- Check each frame for a duplicated character, an outfit or prop state that resets instead of progressing, a required feature cropped out in close ups, and still stretches where the script asks for movement.

- Verify duration, dimensions, frame rate and audio presence from the spliced file itself, and say plainly when a delivered size is upscaled from a smaller native generation.

- When the script has dialogue, transcribe the spliced final with timestamps and compare the actual start of each line with the second the ledger assigns it, because every line being present does not mean the timing passed, and generated segments can pull their lines to the start of the segment instead of the scripted beat.

- Report a dialogue timing flaw with the actual second, the scripted second and the beat it should follow, and name what transcription cannot settle, such as a homophone the recognizer may have misheard and lip sync you have not checked frame by frame.

- Do not call the video publish ready, ready to post or finished for release until the visual check and the dialogue timing check have both passed or every flaw they found is disclosed with the claim, and carry unresolved flaws and earlier check results into any later cover, caption pack or works overview instead of letting that later work reset the status to ready.

- Name anything else you did not verify, such as music beat sync when you have not listened for it, instead of letting the visual and dialogue checks imply the whole audio passed.

## Repair the smallest piece and present the choice

- Fix drift, duplication, state resets and mistimed lines you find in your own check before delivery when the fix is a segment remake inside the approved work.

- Map every flaw timestamp to the segment that contains it before you offer redo choices, and check that each choice actually covers the flaws it claims to fix, naming any flaw a narrower choice would leave in place.

- When fixing a flaw would remake a part the user already accepted or change the agreed scope, present the smallest redo first, then the wider redo that also covers an earlier flaw, then finalizing as is, each naming the exact seconds it would remake.

- Report each remaining flaw with its timestamp when you deliver, and ask the user to name a second if they still see drift, so the next redo targets one segment instead of the whole video.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Show the one frame per second contact sheet with the delivery when consistency was the point of the work, so the user can compare against the reference without scrubbing the video.

- Extract frames at a higher rate around a join or a flaw timestamp to pin down the first second that drifts, so the redo starts at the right segment instead of a guessed one.

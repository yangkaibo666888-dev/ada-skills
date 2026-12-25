# Music Video Production

## Settle the audio first

- Confirm which recording the user wants and whether they can supply the audio file. A generated video carries its own synthesized sound and does not embed the named recording by itself.

- Say plainly when a version uses an original accompaniment in the same mood instead of the named recording. Never present that version as the original song.

- Probe a supplied file before editing with `/usr/bin/ffprobe` through `muse.exec`. Check its size, duration and streams, and ask for a reupload when the file is tiny or has zero playable duration.

- Extract only the audio track from a supplied file that also carries video, unless the user asked to reuse its picture. Keep the source file unchanged.

- Prefer stream copy when muxing the supplied recording into the finished video so it plays complete and unaltered. Verify the result by comparing duration and, when stream copy is used, the audio stream hash against the source.

## Plan scenes around the song

- Map the song structure before generating clips. Mark the intro, verses, choruses, bridge and outro with approximate times from listening or from an energy scan of the audio.

- Give quiet verses calmer and closer scenes and give choruses the widest and brightest scenes. Place transitions on phrase or section boundaries rather than at even intervals.

- Fix one character reference and one palette for the whole video. Reuse the reference for every new clip and state the recurring outfit and distinguishing features in each generation request.

- Generate a small set of strong scenes first. Extend a full length version by varying crop, camera movement, colour grade and scene order instead of looping a short cut mechanically.

- Add new scenes when a later version must follow the lyrics more closely. Reusing the same scenes with new labels does not make a lyric version.

## Align to lyrics honestly

- Check the [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) skill and any installed local model before deciding that word level timing is unavailable. Its helper needs an installed model and does not download one.

- Use timed transcription when it is available and the user wants scenes or subtitles matched line by line. Keep uncertain lines marked as uncertain instead of treating them as verified timing.

- Fall back to section level alignment when no usable transcription route exists. Combine the known lyric order with an energy curve and repeated section detection to place scenes by imagery.

- Tell the user which alignment the delivered version used. Distinguish line by line timing from section and imagery matching, and say whether lyric subtitles are burned in or absent.

- Invite the user to name a timestamp that feels mismatched. Adjust that segment in the existing project rather than rebuilding the whole video.

## Build, check and keep versions

- Keep all versions in one project folder with their clips, audio, build scripts and a short readme. Name each output by version so a short cut, a full cut and a lyric cut can sit side by side.

- Never overwrite an earlier delivered version when making a new one. The user may prefer or compare the earlier cut.

- Extract frames across every segment into a contact sheet and inspect them with `muse.read` before delivering. Check character consistency, style consistency and any scene that landed in the wrong section.

- Verify the finished file with `ffprobe` for duration, dimensions and frame rate. Confirm the duration matches the full recording when a complete version was requested.

- Deliver the video file itself in the reply. State its length and orientation, which recording it carries, and the one limitation the user most needs to know.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a vertical cut when the user mentions short video platforms or phone sharing. Reframe scenes for the narrower crop instead of only adding blurred side bars when the subject would be lost.

- Offer burned in lyric subtitles as a separate version when timing is reliable enough. Keep the clean version available beside it.

- Ask for a character or style reference image when consistency matters more than speed. One approved reference prevents drift across scenes better than longer text descriptions.

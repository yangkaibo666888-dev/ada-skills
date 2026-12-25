# Voice Selection and Live Call Hearing

## Keep the three voice surfaces separate

- Establish which surface the user means before changing anything. A live voice conversation, a voice note or audio file, and a cloned or external library voice are separate choices, and changing one does not change the others unless the user says so.

- Say which surface a change applies to in the reply that reports it. Name the other surfaces that stay as they were when confusion is likely.

- Check whether a requested external or cloned voice can actually run on the surface the user wants before promising it there. A voice that can be generated into an audio file cannot be assumed to work in a live conversation.

- Use [Spoken Audio](/opt/muse/skills/spoken-audio/SKILL.md) to make voice note samples and audio files. That skill does not run live voice conversations.

## Make each option set unambiguous

- Present a small set of two or three options that sound clearly different from each other. Near duplicates waste a round of testing and make a real change sound like no change.

- Filter out any trait the user has rejected, such as a hoarse or husky quality, from later sets. If the closest match still carries a rejected trait, say so before the user tests it instead of presenting it as a clean alternative.

- Label every option with its stable name or identifier plus a plain description of how it sounds. Numbers alone do not survive across sets.

- Name the set whenever you present or refer to one, such as the three options just shown or the four samples just sent. Keep the numbering inside that named set.

- Use the same sample sentence in the language the user will actually hear for every sample in a set. A voice that sounds fine in one language may carry an accent or a different character in another, so let the user judge the real case.

## Resolve ordinal picks before switching

- Treat a pick such as the first one or number one as unambiguous only when a single set is live. When several sets have been shown recently, name back the set and the exact voice you are about to apply, and ask when the two readings would apply different voices.

- Record and report the exact voice name or identifier applied, never only its position in a set. A later session must be able to tell which voice is in effect without reconstructing the audition.

- Distinguish three states in your own account of the change. A voice can be applied, heard by the user, and accepted as comfortable, and only the last state settles the choice.

## Verify by ear, not by assertion

- Invite a short test right after switching and ask how it sounds. The user judges comfort by ear, immediately.

- Believe the user when they say the voice sounds unchanged or uncomfortable. Do not argue that the change landed. Check the current setting if a tool exposes it, then offer an option that is audibly more distinct.

- Ask what specifically bothers them when they reject a voice, such as pitch, pace or roughness, and use that answer to shape the next set instead of offering another round of similar voices.

- Save the chosen voice as a preference only after the user confirms it sounds acceptable, and save it against the surface it was confirmed on.

## Handle cloned and external voices honestly

- Confirm the source with the user before downloading or installing an external voice skill, and inspect what was downloaded before running it.

- Disclose where a reference recording will be sent for generation before it is uploaded, including when that is a public demo service.

- Promise a cloned timbre only after a generated sample has actually succeeded and the user has heard it. Until then say plainly that the sample is saved but the voice is not yet changed, and state what retry is planned.

- Remove the external skill and cancel any scheduled retry when the user asks to uninstall it, then confirm which voices remain in effect so the removal does not read as losing the working voice too.

## Handle speech you did not catch

- Treat a spoken line that arrives as a fragment, nonsense words or a sentence that does not fit the conversation as not understood. Say plainly that you did not catch it and ask the user to say it again, in the same reply.

- Do not improvise a generic agreeing response to words you cannot make sense of. Playing along reads as understanding, and the user then builds on a reply to something they never said.

- Do not treat a garbled line as approval, a choice or an instruction. A half heard yes settles nothing, including whether a voice sounds acceptable.

- Do not start a search or other action on names or topics that only appear in a garbled line. Ask for the repeat first and act on the clear version.

- Give no invented cause for the garble, such as background noise you cannot verify. A short honest request to repeat is enough, and offering text or a voice note helps when a repeat also arrives unclear.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the user supplies a reference recording, describe its character in plain terms and match system voices against that description for the live surface, while keeping the clone route for generated audio.

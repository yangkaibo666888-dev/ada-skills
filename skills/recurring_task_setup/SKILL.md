# Recurring Task Setup

## Separate setup from completion

- Treat creating the schedule as the start of the responsibility, not its finish. A recurring job is only complete when the user stops it or its stated end condition is met.

- Log the setup on the tracked item with `tracking.create_entry`, naming the cadence and the next run, and keep the item active for as long as the schedule should run. Never close it with `tracking.set_status` because the setup step succeeded, since closing it can disable the schedule it carries, silently, after the user has already been told the job is set.

## Verify before reporting

- Read the job back after creating or changing it, with `cron.list` or `cron.view`. Confirm it is present and enabled and that its next run matches the cadence and timezone the user approved.

- Check the tracked item in the same pass and confirm it is still active, not completed. Report the job as set only when both checks pass.

- Give the user the verified next run date and time in their timezone, plus what each run will do and how it will report. Say plainly if any part could not be verified.

- Re-verify both the schedule and the tracked item whenever a later session touches the job, and before claiming a first run will happen. A job found completed or disabled without the user asking is a failure to repair, not a state to accept.

## Recover a silently disabled job

- Restore both halves when a recurring job the user approved is found completed or disabled. Reopen the tracked item and restore the schedule through the cron tools, then read both back and confirm the next run.

- Record the correction on the tracked item with `tracking.create_entry`, saying what was wrong and what was restored. Keep the original setup entry intact.

- Tell the user what happened in plain words, including that the job would not have run and when it will run now. Do not fix it silently and report only the healthy state.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Set a near-term follow-up check on the tracked item when the first scheduled run is far away. Confirming the job is still enabled before that run catches a silent disable while there is still time to repair it.

- Run one harmless pass of the job's checks at setup time when the work allows it. A verified first pass plus a verified schedule proves both the method and the timing.

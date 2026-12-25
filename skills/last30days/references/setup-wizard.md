# First-run setup and source repair

Read when a root setup or repair gate applies; first-run: Step 0 below. After onboarding, resume the original requested route, including discovery; do not replace it with ordinary topic research. Below, `last30days.py` means `"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py"`.

**Repair entry (including when `SETUP_COMPLETE=true`):** For a requested repair or a doctor's host-specific prescription, read [setup-manual-repair.md](setup-manual-repair.md) and go directly to the applicable subsection. Skip Step 0, its welcome, offers, source-tier prompts, and topic picker. That guide's completion tail applies only to onboarding: during repair, do not write `SETUP_COMPLETE=true`, and do not start research unless it was requested. Return to the original request after the authorized repair or repair guidance.

Only the authorized repair: reading this guide or a doctor prescription authorizes no installs, browser launches, cookie reads, or config writes. Browser access requires explicit browser-cookie consent. Existing authorization still applies; a refusal, skip, or no answer is not consent. On a `LAST30DAYS_HOST=grok-bot` host, use only **X on a Grok Bot (repair)** in the manual/repair detail for X; never read a browser session or use the Linux / Mac mini repair. Preserve the MacBook exception, human login handoff, and block/challenge/rate-limit stop rules in the applicable subsection.

## Step 0: First-Run Setup Wizard

**CRITICAL: ALWAYS execute Step 0 BEFORE Step 1 (topic research in the research runbook), even when the user provided a topic.** If the user typed `/last30days Mercer Island`, preserve that topic while handling the first-run choice. The wizard may ask for browser-cookie consent, but declining or skipping X must never stop the requested research.

**RESEARCH CONTINUATION OVERRIDE (dominates every optional onboarding step below):** When the invocation already includes a topic and the user declines X/browser-cookie access inside Auto setup, run the cookie-free setup path, then immediately research that topic with the sources that are available. When the user chooses Skip for now, mark setup complete and immediately research without running setup. In either case, skip the ScrapeCreators offer, source-tier prompt, retry prompt, and first-topic picker until after the useful research response. Do not ask another X question in the same run. After the findings, report X once as an optional omitted source without an unlock pitch, **then RESUME the deferred onboarding in the SAME run: present the Step 4 ScrapeCreators offer, and Step 5 source opt-in if a key gets saved.** Deferred is not dropped — `SETUP_COMPLETE=true` is already written, so a later invocation skips Step 0 entirely and this run is the only chance to make the offer. The first-topic picker stays skipped (a topic was already supplied), and the resume never re-asks X/browser-cookie consent. Browser-cookie reads still require explicit consent; a skip or no answer is never consent.

**You are the conversational driver.** Python does only mechanical work (cookie reads, installs, GitHub device auth) as a non-interactive subprocess - it CANNOT prompt. Consent happens HERE: you ask, the user answers, you gate each subprocess call on the answer. Do NOT just run `setup` and report - that is the silent-onboarding regression this prevents.

**First-run detection (silent, no commands, no output to user):**
- If `SETUP_COMPLETE=true` is in process env, project config (`.claude/last30days.env`), or global config (`~/.config/last30days/.env`), or the setup check reports configured credentials, skip Step 0 and return to root dispatch (topic research: the runbook's Parse User Intent). Do NOT announce setup is complete.
- Do NOT treat the absence of `~/.config/last30days/.env` alone as a first run. Credentials may live in process env, project config, macOS Keychain (`last30days-<KEY>`), pass(1), or host-provided auth.
- Detect first-run from key presence and setup status, not by dumping files. Do not print `.env` contents or credential values.
- `--preflight` is an opt-in inspector (what this run would read or write, ignored project config). Do not run it as a required first-run step.
- If no setup marker or credential source is present, this is a first run.

**Platform split - run exactly ONE branch:**
- **WebSearch and AskUserQuestion available (Claude Code):** Claude Code Modal Flow. Preserve the guided welcome → Auto/Manual/Skip → cookie consent → Reddit session → ScrapeCreators offer → source opt-in → first-topic picker flow; do not replace it with silent setup or prose-only onboarding.
- **Neither (OpenClaw, Codex, Cursor, Gemini CLI, raw CLI):** Non-Modal Prose Flow - same work conversationally, without modals. Cursor stays here.
- **Grok Bot** (root SKILL.md GROK BOT HOST RULE): read [setup-grok-bot.md](setup-grok-bot.md) in full and run it - bot X tools first, backup key only through the engine, no browser read; ScrapeCreators via the shared section, Non-Modal form.

## Shared setup mechanics (Modal and Non-Modal)

**Cookie consent - ask BEFORE reading anything.** First run `last30days.py --resolve-browser-consent` with the same environment and working directory you will use for setup. If it succeeds and stdout is exactly `granted`, run `last30days.py setup --use-recorded-browser-consent` in the same environment and working directory. If setup succeeds and does not print `not-granted`, skip the cookie question and take the root Reddit session offer route. Otherwise ask (Modal: as the AskUserQuestion below; Non-Modal: in prose and wait, dropping the first sentence, beginning "May I read your browser cookies for X/Twitter...", and ending `(yes / no)` instead of "Include X?"):

"Auto setup installs the free CLIs either way - yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance. May I read your browser's x.com cookies for X/Twitter and other logged-in sources now and on later research runs? On macOS I check Chrome and other Chromium browsers first, then Firefox and Safari. On Windows and Linux I use Firefox, with Windows Firefox as a fallback under WSL. Your existing browser selection takes precedence. Setup remembers successful browser names, never cookie values. macOS Keychain may prompt again on later runs; choose Always Allow if you want continuing OS access. You can stop native, CDP, and sidecar reads by setting BROWSER_CONSENT=false or FROM_BROWSER=off in your active configuration. Include X?"

- **Yes** → run `last30days.py setup --allow-browser-cookies`. The engine saves `BROWSER_CONSENT=true`; do not append a duplicate marker. Then take the root Reddit session offer route and ask its one separate question.
- **No / Skip X** → run `FROM_BROWSER=off last30days.py setup`. No cookie reads; still installs the CLIs and writes `SETUP_COMPLETE`. The engine saves `BROWSER_CONSENT=false`, so the refusal also applies to native, CDP, and sidecar reads on future runs. Then take the root Reddit session offer route. If the invocation already includes a topic, research it now (`--no-browser-cookies` if Reddit got a no), then resume the ScrapeCreators offer (and source tier if a key is saved) in the same run after the findings; the topic picker stays skipped, and the resume does not re-ask cookie consent.

**What consented setup saves.** Cookies are extracted in the prompt's platform order; values are never saved. Unless `FROM_BROWSER` is already configured, setup saves browsers that supplied complete cookies as a comma-separated `FROM_BROWSER` list (incl. Chromium), normalizing `firefox-wsl` to `firefox`. Later research re-reads those sessions; macOS Keychain may prompt again. `BROWSER_CONSENT=false` or `FROM_BROWSER=off` disables native, CDP, and sidecar reads. A later consented setup replaces a saved refusal, but an explicit `FROM_BROWSER=off` still blocks reads until changed. `AGENTCOOKIE=off` disables only the sidecar; `on` cannot override refusal.

**CLI installs.** Setup best-effort installs yt-dlp (YouTube), free keyless Digg (`digg-pp-cli` via `@mvanhorn/printing-press-library install digg --cli-only`; active only on the **agent subprocess PATH**, typically `$HOME/.local/bin`; honest off-PATH report; recommend-only if `npx` unavailable; too-old Digg upgraded or upgrade command printed), and free keyless arXiv, Techmeme, News RSS, Yahoo Finance CLIs. Show what was found/installed and whether each is on PATH (active) or off-PATH (not yet active).

**Extras-host X login (Linux / Mac mini / Darwin agentcookie sink; MacBook SKIPS, and `LAST30DAYS_HOST=grok-bot` skips).** After consented setup, use `box_chrome_login.py` and follow the live CDP steps in **X on Linux / Mac mini (repair)** in [setup-manual-repair.md](setup-manual-repair.md). Hand sign-in to the user. Set `BROWSER_CDP_URL=http://127.0.0.1:18800` when Chrome uses port 18800. Retry setup with the same consent flag. Stop the retry if recorded setup prints `not-granted`. A waiting topic does not defer this step.

**macOS browser-data permission remediation.** After consented `setup`, if stderr says `X cookie access was permission denied`, name the browser; if it says `Permission denied reading Cookies.binarycookies`, name Safari. Advise: `Check System Settings > Privacy & Security permissions for your terminal or agent app. Full Disk Access may help, but may not unlock another app's data. You can supply AUTH_TOKEN and CT0 manually or use XAI_API_KEY.` Offer ONE retry only when no research topic is waiting; otherwise continue with available sources.

**Grok CLI is an opt-in backup, not a setup-time recommendation.** Do NOT check for grok first or offer it as a primary option during setup. A leftover `~/.grok/auth.json` must never steal the X lane. If the user mentions having a Grok account, tell them: "You can use the Grok CLI by pinning `LAST30DAYS_X_BACKEND=grok` in your `.env` after running `grok login`. This is opt-in because a leftover grok login should not take over X automatically." Do not call it free — it needs a Grok plan.

## Claude Code Modal Flow

Order, unless the Override routes a waiting topic to research: welcome-in-modal → setup modal → setup if chosen → ScrapeCreators modal → source modal → topic picker. **Step 1:** the welcome lives INSIDE Step 2's question (tool output folds behind "ctrl+o to expand"; the modal is the only always-visible surface). No separate `--welcome`, no welcome before the modal.

**Step 2 - Welcome + setup choice (one modal).** AskUserQuestion with EXACTLY this question/options, verbatim:

Question:
"Welcome to /last30days! I research any topic across Reddit, X, YouTube, TikTok, Digg, arXiv, Techmeme, HN, Polymarket & more - pulling what people actually said in the last 30 days.

How would you like to set up?"

Options:
- "Auto setup (~30s)" - description: "Scan browser cookies for X + install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, Yahoo Finance. Reddit/HN/Polymarket/GitHub/Web work out of the box. Add TikTok + Instagram after via ScrapeCreators (10k free calls)."
- "Manual setup" - description: "Show me each source and credential to configure by hand."
- "Skip for now" - description: "Just the free no-setup sources: Reddit (with comments), HN, Polymarket, GitHub, Web."

**Step 3 - Run setup based on the choice.**

- **Skip for now:** write `SETUP_COMPLETE=true` and `BROWSER_CONSENT=false` to `~/.config/last30days/.env` (preserve other keys, replace an existing consent marker, and create the file with mode `0600` if absent) so the wizard does NOT re-fire on every subsequent run and later runs keep browser reads disabled. Do not run any `setup` command - the always-on sources (Reddit, HN, Polymarket, GitHub, Web) need no setup. If the invocation already includes a topic, research it immediately, then resume Step 4 (and Step 5 if a key is saved) in the same run after the findings; Step 6 stays skipped because the topic was supplied. Otherwise continue to Step 6.
- **Manual setup:** read [setup-manual-repair.md](setup-manual-repair.md) and follow it instead of the Auto branch (the guide writes `SETUP_COMPLETE=true` itself), then continue to Step 6.
- **Auto setup:** run the shared cookie-consent mechanics above, asking via AskUserQuestion with these options:
  - "Yes - X cookies + all CLIs" - description: "Read x.com cookies for X/Twitter search AND install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance."
  - "Skip X - just the CLIs" - description: "No cookie reads. Still installs yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance."
  - "xAI API key for X instead" - description: "Use an api.x.ai key for X search (no cookie read), plus install yt-dlp (YouTube), Digg, arXiv, Techmeme, News RSS, and Yahoo Finance." Ask them to paste it, write `XAI_API_KEY` to `.env`, then run `FROM_BROWSER=off last30days.py setup`.

Then Steps 4-6 below. Modal Flow runs ONLY on first run; with `SETUP_COMPLETE=true`, skip all of it and go straight to research (Parse User Intent).

## Non-Modal Prose Flow

No modal prompts. Run in order; wait where stated.

1. **Welcome.** Run `last30days.py --welcome`; show stdout VERBATIM (engine-owned, same everywhere).
2. **Cookie consent.** Run the shared cookie-consent mechanics above, asking in prose and waiting for yes/no.
3. **Browser-data permission remediation (macOS only).** Shared mechanics above.
4. **ScrapeCreators offer, then 4b source tier.** Shared section below, Non-Modal form; consent before any browser launch, wait for answers.
5. **Complete.** Once `SETUP_COMPLETE=true` is written, proceed to research. Setup stdout is what this run installed, not the runtime source list; the engine diagnostic at research confirmation is authoritative. For Codex desktop, Cursor, Gemini CLI, and raw folder-mode hosts, hidden `.claude/last30days.env` project config is ignored unless `LAST30DAYS_TRUST_PROJECT_CONFIG=1` is set from the process environment or global config; only report a project file as active when the engine reports it as the config source.

## ScrapeCreators offer and source tier (shared; Modal Step 4/5, Non-Modal 4/4b, Grok Bot step 5)

Every first run (Override with waiting topic: after findings, same run). Explain first, plain text:

ScrapeCreators adds TikTok/Instagram posts and top comments, plus YouTube comments. The key grants 10,000 free calls (then PAYG, no card or cut; GitHub signup grants more than web signup) and spends credits on Reddit search when free results are fewer than 5 items, YouTube search below 3 yt-dlp videos, and YouTube transcript rescue. Set `LAST30DAYS_REDDIT_SC_MIN_ITEMS=0` or `LAST30DAYS_YT_SC_MIN_ITEMS=0` for empty-only search fallback; `LAST30DAYS_REDDIT_BACKEND=scrapecreators` pins Reddit to ScrapeCreators. Each YouTube backfill can fetch transcripts; a retry can spend again. Reddit comments remain free via shreddit.

**Ask.** Modal: before the modal, run `which gh` via Bash silently and store as gh_available; then AskUserQuestion, question: "Want to add TikTok and Instagram? The key also spends credits on Reddit search below 5, YouTube search below 3, and transcript rescue. Set LAST30DAYS_YT_SC_MIN_ITEMS=0 for empty-only YouTube search." Non-Modal: ask e.g. `Want to add TikTok and Instagram? Your key also spends credits on Reddit search below 5, YouTube search below 3, and transcripts. LAST30DAYS_YT_SC_MIN_ITEMS=0 makes YouTube search empty-only. GitHub signup grants 10,000 free calls and opens a browser for a code. (yes / no)` and wait. Consent before browser launch.

- **ScrapeCreators via GitHub (recommended - most free calls)** - Modal description: "Opens GitHub - we copy your code to your clipboard automatically, so you just paste it (Cmd+V), ~20-30s. Grants the full 10,000 free calls - more than the web signup." Recommend this over web because it grants more free calls. Before running it, read [setup-scrapecreators.md](setup-scrapecreators.md) in full and follow it.
- **Open scrapecreators.com (Google sign-in)** - run `open https://scrapecreators.com` via Bash, then ask them to paste the API key. Write `SCRAPECREATORS_API_KEY={key}` to `~/.config/last30days/.env`.
- **I have a key** - accept the key, write to `.env`.
- **Skip for now / no** - proceed without ScrapeCreators; they can set it up later by asking. TikTok/Instagram, paid Reddit/YouTube backfill, and transcript rescue stay off; free sources and Reddit comments still work.

**Source tier (only if a ScrapeCreators key was saved, not if skipped).** Comments are the DEFAULT, never an opt-in - there is no posts-only tier. Plain text first: "Your key is set. On by default: TikTok + Instagram (posts AND top comments), and YouTube comments. Reddit search stays on the free keyless path (ScrapeCreators backfills search when it returns fewer than 5 items); Reddit comments stay free via shreddit. Want the widest net?" Backfills run regardless of tier.

Ask - Modal: AskUserQuestion, question "Which ScrapeCreators sources?" Non-Modal: `Recommended adds TikTok + Instagram posts and top comments, plus YouTube comments. Everything also adds Threads + Pinterest (more credits). (recommended / everything)` and wait.

- **TikTok + Instagram + all comments (recommended)** - posts AND top comments (ranked by votes) for TikTok + Instagram, plus YouTube comments. Append `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments` to `~/.config/last30days/.env` (the list must include `tiktok,instagram` so they are not treated as excluded). Confirm: "TikTok, Instagram, and top YouTube/TikTok/Instagram comments are on."
- **Everything (also Threads + Pinterest)** - the above plus Threads and Pinterest searches. Most coverage, most credits. Append `INCLUDE_SOURCES=tiktok,instagram,youtube_comments,tiktok_comments,instagram_comments,threads,pinterest`. Confirm: "Everything's on: posts + comments for TikTok/Instagram/YouTube, plus Threads and Pinterest."

## Step 6: First-topic picker (Modal)

Once `SETUP_COMPLETE=true` is written, call AskUserQuestion, question: "What do you want to research first?" Options: "Claude Code vs Codex" (tech comparison), "Sam Altman" (person in the news), "Warriors Basketball" (sports), "AI Legal Prompting Techniques" (niche/professional), "Type my own topic". If the user picks an example, run research with it. If "Type my own", ask what they want. **If the user already supplied a topic with the command (e.g. `/last30days Mercer Island`), SKIP this picker and use their topic directly.**

## Detail Files

- `~/workspace/custom-skills/last30days/references/setup-grok-bot.md` — Grok Bot first-run flow: host key, X tools and host-lane envelope, backup key, skip marker, completion. Open with `muse.read` before acting on a Grok Bot host.
- `~/workspace/custom-skills/last30days/references/setup-scrapecreators.md` — GitHub device-code signup (`--github-start`/`--github-poll`), showing the code, every outcome, one-shot fallback. Open with `muse.read` before running the GitHub signup.
- `~/workspace/custom-skills/last30days/references/setup-manual-repair.md` — Manual configuration and repair: X options, Grok Bot and Linux/Mac mini X repair (agentcookie, live Chrome CDP), Reddit/YouTube/Digg/GitHub, bonus and optional sources, never-overwrite-`.env` writing. Open with `muse.read` for Manual setup, hand configuration, a repair/doctor prescription, or extras-host CDP steps.

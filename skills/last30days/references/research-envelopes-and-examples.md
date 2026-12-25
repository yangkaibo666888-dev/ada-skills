# Research envelopes and worked examples

Detail for `research-runbook.md`. Open when Step 0.55 found host Reddit threads (2b) or host TikTok/Instagram URLs (2c) to pass to the engine, when resolving a comparison per entity, when writing the Step 0.75 JSON plan or its conditional fields, when running the engine or passing its options, or when formatting the Step 2.5 appendix.

## Host URL envelopes (Step 0.55 items 2b-2c)

**2b. Host Reddit threads.** Keep each `reddit.com/r/<sub>/comments/<id>/` URL found (no `/s/` share or redirect links; max 50). The engine reads only `url`, drops off-topic or stale ones. If any, write one-line JSON in the same shell as the engine call (fresh 12-char `{NONCE}`) and add `--reddit-threads="$REDDIT_THREADS_FILE"` (single-topic runs, as for 2c):

```bash
if [ "${_L30D_TMP_PID:-}" != "$$" ] || [ -z "${_L30D_TMP_DIR:-}" ]; then
  _L30D_TMP_DIR=$(mktemp -d "${TMPDIR:-/tmp}/last30days-envelopes.XXXXXX")
  _L30D_TMP_PID="$$"
  trap 'rm -rf -- "$_L30D_TMP_DIR"' EXIT
fi
REDDIT_THREADS_DIR="$_L30D_TMP_DIR"
REDDIT_THREADS_FILE="$REDDIT_THREADS_DIR/threads.json"
cat >| "$REDDIT_THREADS_FILE" <<'THREADS_EOF_{NONCE}'
{"schema": "last30days-reddit-threads/1", "topic": "{TOPIC}", "threads": [{"url": "{THREAD_URL}"}]}
THREADS_EOF_{NONCE}
```

**2c. Host TikTok/Instagram URLs.** Only if `tiktok` or `instagram` is active and `has_scrapecreators` is false: run 2-3 searches (`{TOPIC} site:tiktok.com`, `{TOPIC} tiktok account`, `site:instagram.com reel {TOPIC}`); keep post and `@creator` URLs, even old (max 40). Add up to 5 handles posting on it (official, fan, reviewer) to `RESOLVED_TIKTOK_CREATORS`. If any, write `shortform.json` in a private `mktemp -d` dir with an `EXIT` trap (reuse `$_L30D_TMP_DIR` only when `_L30D_TMP_PID == "$$"`) via `cat >|` + nonced single-quoted heredoc as `{"schema": "last30days-shortform-urls/1", "topic": "{TOPIC}", "urls": [{"url": "{URL}"}]}` and add `--shortform-urls="$SHORTFORM_FILE"`.

## Step 0.55 worked examples

**Concrete examples:**

| Topic | WebSearches needed | Reddit subs | TikTok hashtags | TikTok creators | IG creators | YT queries |
|---|---|---|---|---|---|---|
| **Kanye West** | 2 (subreddit + BULLY news) | `Kanye,WestSubEver,hiphopheads,Music` | `kanyewest,ye,bully` | (inferred: `kanyewest`) | (inferred: `kanyewest`) | `kanye west bully review,kanye west bully reaction` |
| **Sam Altman vs Dario** | 2 (subreddit + AI CEO news) | `artificial,MachineLearning,OpenAI,ClaudeAI` | `samaltman,openai,anthropic` | (skip - CEOs don't TikTok) | (skip - CEOs don't Reel) | `sam altman interview {YEAR},dario amodei interview {YEAR}` |
| **Tella** (SaaS) | 2 (subreddit + Tella news) | `SaaS,Entrepreneur,screenrecording,productivity` | `tella,tellaapp,screenrecording` | (only via Step 0.55 item 2c, when it applies) | (inferred: `tella.tv`) | `tella screen recorder review,tella tutorial` |

## Comparison per-entity resolution example

The runbook states the mandatory per-entity lookups; this is the batching and Resolved display for a three-way comparison.

Example batching for "OpenClaw vs Hermes vs Paperclip":

```
WebSearch("OpenClaw Hermes Paperclip github repos AI coding agent")
WebSearch("OpenClaw Hermes Paperclip founders twitter X handles")
WebSearch("OpenClaw Hermes Paperclip reddit subreddits community")
```

Three searches for 12 lookups (Trustpilot domains, when `trustpilot_can_run`, are a fifth lookup per entity). After resolving, display every lookup per entity in the Resolved block before running the engine:

```
Resolved (comparison):
- OpenClaw: X @openclawai | GitHub openclaw/openclaw | Founder @steipete | Reddit r/openclaw, r/AI_Agents
- Hermes: X @hermesagent | GitHub nousresearch/hermes | Founder @NousResearch | Reddit r/hermesagent, r/LocalLLaMA
- Paperclip: X @paperclipai | GitHub dotta/paperclip | Founder @dotta | Reddit r/OpenClawInstall
```

## Step 0.75 plan example

**Output a JSON plan with this shape:**

```json
{
  "intent": "breaking_news",
  "freshness_mode": "strict_recent",
  "cluster_mode": "story",
  "subqueries": [
    {
      "label": "primary",
      "search_query": "kanye west",
      "ranking_query": "What notable events involving Kanye West happened in the last 30 days?",
      "sources": ["reddit", "x", "hackernews", "youtube", "tiktok", "instagram"],
      "weight": 1.0
    },
    {
      "label": "album",
      "search_query": "kanye west bully album",
      "ranking_query": "How was Kanye West's BULLY album received?",
      "sources": ["youtube", "reddit", "tiktok", "instagram"],
      "weight": 0.8
    },
    {
      "label": "reactions",
      "search_query": "kanye west bully review reaction",
      "ranking_query": "What are the reviews and reactions to Kanye West's BULLY?",
      "sources": ["youtube", "tiktok", "reddit"],
      "weight": 0.6
    }
  ]
}
```

## Step 2.5 appendix format example

**Format example (canonical; match this shape):**

```
## WebSearch Supplemental Results

- **Flowtivity** (https://example.com/openclaw-vs-paperclip) — Side-by-side OpenClaw vs Paperclip framework comparison; concludes Paperclip solves coordination, OpenClaw solves execution.
- **Rahul Goyal** (https://example.org/hermes-review) — Honest three-way review: start with Hermes for simplicity, OpenClaw for tinkering, Paperclip only if running multiple agents.
- **Eigent** (https://example.net/openclaw-vs-hermes) — Feature-by-feature OpenClaw vs Hermes for founders; Hermes wins on self-improving skills, OpenClaw on ecosystem breadth.
```

## Step 0.75 conditional plan fields

- **Person identity anchors:** for collision-prone people, set `"person_identity_anchors"` to bare verified org names (`["Digg"]`); for an org whose first word also names others, its full name (`["Pace Capital"]`; never a descriptor like `Stripe payments`). Evidence must name one. Only the X subject is exempt.
- **Polymarket hints:** set `"polymarket_hints": {"kind": "team", "aliases": ["San Francisco 49ers"], "related": [{"name": "...", "relation": "player"}]}` when you know the subject. `kind`: team, company, person, product, or other; `team` keeps its title odds even when low. `aliases` name the same subject (Formula 1 → "F1", Claude Code → "Claude"). `related`: people or products tied to it right now (`relation` player, person, or product), e.g. the Warriors' stars and current rookie; they count only when leading a race. Unsure who? Check your Step 0.55 WebSearch. At most 5 each.

## Engine command templates

Run directly in the shell tool, never via `bash -lc`/`zsh -lc` wrappers (heredoc apostrophes break their quoting). The first command is the hosted/no-plan form.

```bash
# SKILL_DIR is already bound to the directory containing the loaded root SKILL.md.
# Never rebind it to this reference directory or search other installations.
if [ ! -f "$SKILL_DIR/scripts/last30days.py" ]; then
  echo "ERROR: scripts/last30days.py not found under SKILL_DIR=$SKILL_DIR" >&2
  echo "Re-check SKILL_DIR against the root SKILL.md loaded by the host; never use a reference directory." >&2
  exit 1
fi
# Quoted heredoc outside command substitution: macOS Bash 3.2 can misparse
# apostrophes/backticks in a heredoc nested inside $(...).
IFS= read -r -d '' RESEARCH_TOPIC <<'TOPIC_EOF' || true
{TOPIC}
TOPIC_EOF
RESEARCH_TOPIC=${RESEARCH_TOPIC%$'\n'}  # drop the heredoc's final newline
"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" "$RESEARCH_TOPIC" --emit=compact --save-dir="${LAST30DAYS_MEMORY_DIR}" --save-suffix=v3
```

With a plan, replace the invocation (`--plan -` reads JSON from stdin; the quoted delimiter keeps apostrophes, dollars, and backticks literal, no temp file) and add the runbook's targeting flags before the heredoc:

```bash
"${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" "$RESEARCH_TOPIC" --emit=compact --save-dir="${LAST30DAYS_MEMORY_DIR}" --save-suffix=v3 --plan - <<'PLAN_EOF'
{QUERY_PLAN_JSON_FROM_STEP_0.75}
PLAN_EOF
```


## Engine pass-through options

From the user's command: `--days=N` → look back N days instead of 30; `--lookback-days=N` is the same flag. `--as-of=YYYY-MM-DD` → window end date; `--days` counts back from it. `--quick` → faster, fewer sources (8-12 each); default balanced (20-30 each); `--deep` → comprehensive (50-70 Reddit, 40-60 X). `--register={default,exec,dev,creator,eli5}` → named audience template for the standard single-topic brief; pass through, never topic text; registers do not apply to JSON, discover, drill, library, or comparison output. `--max-results=N`, `--max-per-source=N`, `--max-source-fetches=N` → raise the ranked-pool, per-stream, and per-source fetch caps on high-volume topics where defaults under-cover. `--verify-freshness` / `--no-verify-freshness` → re-check source-grounded claims after research / explicitly disable that check. `--synthesis-file=PATH` → Markdown synthesis to embed in `--emit=html` output. `--publish-password=PASS` → shared password for `--publish-html` / `--publish`; prefer `LAST30DAYS_PUBLISH_PASSWORD` in the environment so the secret never appears in process lists. `--debug` → HTTP debug logging (troubleshooting only). `--store` → persist ranked findings to the SQLite research store. `--polymarket-keywords="kw1,kw2"` → disambiguate Polymarket for ambiguous single-token topics ("Warriors" → `nba,gsw,golden-state`).

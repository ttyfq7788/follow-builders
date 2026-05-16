# Follow Builders — CLAUDE.md

## What This Repository Is

**Follow Builders** is an AI-powered skill (plugin) for AI agents (OpenClaw, Claude Code, Cursor, etc.) that curates a daily/weekly digest of what top AI builders are saying across X/Twitter, YouTube podcasts, and official blogs.

The repository has two distinct roles:
1. **Central feed producer** — a GitHub Actions workflow runs `generate-feed.js` daily at 6am UTC, fetches content from all sources, and commits the results (`feed-x.json`, `feed-podcasts.json`, `feed-blogs.json`) to this repo.
2. **Installable skill** — users clone this repo and their AI agent reads `SKILL.md` to know how to run onboarding, schedule digests, and deliver them.

## Repository Structure

```
follow-builders/
├── SKILL.md                    # Agent instructions — how to run the skill
├── CLAUDE.md                   # This file
├── README.md                   # User-facing documentation (English)
├── README.zh-CN.md             # User-facing documentation (Chinese)
│
├── config/
│   ├── default-sources.json    # Curated list of podcasts, X accounts, and blogs
│   └── config-schema.json      # JSON Schema for ~/.follow-builders/config.json
│
├── prompts/                    # Plain-English LLM instructions (editable by users)
│   ├── digest-intro.md         # Overall digest format and assembly rules
│   ├── summarize-tweets.md     # How to summarize X/Twitter posts
│   ├── summarize-podcast.md    # How to summarize podcast transcripts
│   ├── summarize-blogs.md      # How to summarize blog articles
│   └── translate.md            # How to translate English content to Chinese
│
├── scripts/                    # Node.js scripts (ESM, "type": "module")
│   ├── generate-feed.js        # RUNS ON GITHUB ACTIONS — fetches content, writes feed JSON
│   ├── prepare-digest.js       # RUNS ON USER MACHINE — fetches feed JSON, outputs digest blob
│   ├── deliver.js              # RUNS ON USER MACHINE — sends digest via Telegram/email/stdout
│   ├── package.json            # Dependencies: dotenv, proper-lockfile
│   └── package-lock.json
│
├── feed-x.json                 # Generated: recent tweets from tracked builders
├── feed-podcasts.json          # Generated: recent podcast episodes with transcripts
├── feed-blogs.json             # Generated: recent articles from AI company blogs
├── state-feed.json             # Dedup state: seen tweet/video/article IDs (committed by CI)
│
├── examples/
│   └── sample-digest.md        # Example of what a rendered digest looks like
│
└── .github/
    └── workflows/
        └── generate-feed.yml   # Daily cron (6am UTC) + manual dispatch
```

## Architecture Overview

### Feed Generation Pipeline (runs in CI)

```
GitHub Actions (daily 6am UTC)
  → generate-feed.js
      ├── fetchXContent()        X API v2 → feed-x.json
      ├── fetchPodcastContent()  RSS + pod2txt API → feed-podcasts.json
      └── fetchBlogContent()     HTTP scraping → feed-blogs.json
  → git commit + push (state-feed.json + all feed-*.json files)
```

### Digest Delivery Pipeline (runs on user's machine)

```
User invokes /ai or cron fires
  → prepare-digest.js
      ├── Read ~/.follow-builders/config.json
      ├── Fetch feed-x.json, feed-podcasts.json, feed-blogs.json from GitHub raw
      └── Load prompts (user custom > GitHub remote > local default)
      → Output: single JSON blob to stdout

  → LLM reads JSON blob, remixes content per prompts
      └── Output: digest text

  → deliver.js
      ├── "stdout": print to terminal
      ├── "telegram": Telegram Bot API (split at 4000 chars)
      └── "email": Resend API
```

### User Configuration

User config lives at `~/.follow-builders/config.json` (never in this repo). Schema is in `config/config-schema.json`. Key fields:

| Field | Values | Purpose |
|-------|--------|---------|
| `platform` | `openclaw` / `other` | Determines cron setup method |
| `language` | `en` / `zh` / `bilingual` | Digest language |
| `frequency` | `daily` / `weekly` | Schedule frequency |
| `deliveryTime` | `HH:MM` (24h) | Time to deliver |
| `timezone` | IANA string | e.g. `America/Los_Angeles` |
| `delivery.method` | `stdout` / `telegram` / `email` | Output channel |
| `onboardingComplete` | boolean | Whether setup is done |

API keys (Telegram bot token, Resend API key) live at `~/.follow-builders/.env` — never committed to git.

User-customized prompts live at `~/.follow-builders/prompts/<filename>.md` and take priority over the centrally-maintained versions in `prompts/`.

## Key Scripts

### `scripts/generate-feed.js`

**Runs only in GitHub Actions.** Requires env vars: `X_BEARER_TOKEN`, `POD2TXT_API_KEY`.

- Fetches tweets via X API v2 (`/users/by`, `/users/:id/tweets`)
- Fetches podcast transcripts via pod2txt API (async polling, up to 5 × 30s attempts)
- Resolves YouTube episode URLs by matching podcast RSS titles against YouTube Atom feeds (or scraping `/videos` page as fallback)
- Scrapes Anthropic Engineering (Next.js `__NEXT_DATA__` JSON) and Claude Blog (Webflow HTML + JSON-LD)
- Tracks seen IDs/URLs in `state-feed.json` to deduplicate across daily runs; prunes entries older than 7 days
- CLI flags: `--tweets-only`, `--podcasts-only`, `--blogs-only`

**Lookback windows:**
- Tweets: 24 hours, max 3 per user
- Podcasts: 14 days (336h), 1 episode per run (transcript required)
- Blog articles: 72 hours, max 3 per blog

### `scripts/prepare-digest.js`

**Runs on user's machine.** No env vars required.

- Fetches all three feed JSON files from GitHub raw URLs
- Loads prompts with three-tier priority: user custom → GitHub remote → local copy
- Outputs a single JSON blob to stdout with keys: `config`, `podcasts`, `x`, `blogs`, `prompts`, `stats`, `errors`
- The LLM reads this blob and produces the digest; `prepare-digest.js` never invokes the LLM

### `scripts/deliver.js`

**Runs on user's machine.** Reads `~/.follow-builders/.env` for API keys.

- Accepts digest text from stdin, `--message`, or `--file` flags
- Telegram: splits at 4000 chars on newlines, retries without parse_mode if Markdown fails
- Email: uses Resend API, sends plain text

## Content Sources

Defined in `config/default-sources.json` — **curated centrally, not user-editable.**

- **Podcasts** (6): Latent Space, Training Data, No Priors, Unsupervised Learning, The MAD Podcast, AI & I by Every — each has `rssUrl` and `url` (YouTube channel/playlist)
- **Blogs** (2): Anthropic Engineering (`anthropic.com/engineering`), Claude Blog (`claude.com/blog`) — both scraped via HTTP
- **X Accounts** (25): Curated list of AI builders with `name` and `handle`

## Prompt Files

Plain English — not code. The LLM reads them verbatim as instructions. Key rules encoded in prompts:
- **No fabrication**: only content from the feed JSON, every item must have a URL
- **No @ handles** in digest (Telegram converts them to user links)
- **Author identification**: use `bio` field from JSON for role/company, never guess
- **Bilingual mode**: interleave English and Chinese paragraph-by-paragraph, never all-English then all-Chinese
- **Podcast links**: always link to specific YouTube video, never to channel page

## GitHub Actions Workflow

`.github/workflows/generate-feed.yml` runs daily at 6am UTC and on manual dispatch. Secrets required: `X_BEARER_TOKEN`, `POD2TXT_API_KEY`. After generating feeds, commits with message `chore: update feeds [skip ci]` and pushes to main. The workflow needs `contents: write` permission.

Manual dispatch supports mode selection: `all`, `tweets-only`, `podcasts-only`, `blogs-only`.

## Development Conventions

### Language and Runtime
- All scripts are **ES modules** (`"type": "module"` in `package.json`) — use `import`/`export`, not `require`
- Node.js 20+
- No TypeScript, no transpilation
- Dependencies: only `dotenv` (deliver.js) and `proper-lockfile` — kept minimal intentionally

### Extending Content Sources
To add a new source type, update `config/default-sources.json` and the corresponding fetch function in `generate-feed.js`. The feed JSON schema is append-safe: new fields in feed files won't break `prepare-digest.js`.

### Prompt Changes
Edit files in `prompts/`. Changes take effect on the next digest run because `prepare-digest.js` fetches prompts live from GitHub. Users with customized prompts at `~/.follow-builders/prompts/` won't pick up central changes — that's intentional.

### Blog Scraping
Anthropic Engineering: parses Next.js `__NEXT_DATA__` JSON blob first, regex HTML fallback second.
Claude Blog: JSON-LD structured data for metadata, Webflow `.u-rich-text-blog` / `.w-richtext` for body, full-page strip as last resort.
Both parsers are in `generate-feed.js` and must be updated if site layouts change.

### State File
`state-feed.json` is committed to the repo by GitHub Actions. It contains three maps (`seenTweets`, `seenVideos`, `seenArticles`) keyed by ID/URL to Unix timestamps. Entries older than 7 days are pruned on each save. Do not hand-edit this file — let `generate-feed.js` manage it.

### Install Locations
- OpenClaw: `~/skills/follow-builders/`
- Claude Code: `~/.claude/skills/follow-builders/`
- The `CLAUDE_SKILL_DIR` env var points to the install location at runtime

### Cron Scheduling
- **OpenClaw**: `openclaw cron add` — must specify `--channel` and `--to` explicitly; never use `--channel last`
- **Non-persistent agents + Telegram/Email**: system `crontab` piping `prepare-digest.js | deliver.js` directly (no LLM remixing in this path)
- **On-demand only**: no cron, user types `/ai` to trigger

## What NOT to Do

- Do not add new sources to `config/default-sources.json` without verifying they have RSS feeds and YouTube transcripts available
- Do not commit `~/.follow-builders/` files (config, .env, custom prompts) — they belong on the user's machine only
- Do not modify `state-feed.json` by hand
- Do not add API calls to `prepare-digest.js` — it must remain a pure data-gathering script; the LLM does all content interpretation
- Do not break ES module syntax — no `require()`, no CommonJS patterns
- Do not add `node_modules/` to git (it's in `.gitignore`)

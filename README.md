# QuadStar Deals MCP

An agentic Amazon tech-deal pipeline that an LLM agent drives through a 19-tool MCP server: scrape, score, write post copy, and schedule to social platforms, with a human approval step before anything goes live.

## Why it exists

Running a deals account by hand means checking deal sites, doing price math, writing posts and scheduling them several times a day. Handing all of that to an LLM is risky: it can misread a price, repost the same product, or drop the affiliate tag. This project splits the work. The agent makes judgment calls (which deals, which copy, which time slot). Plain Python enforces the rules it cannot break (price math, dedup, caps, affiliate tag, a live price re-check). A person approves every post in Discord.

## Features

- **MCP server** (`src/mcp_server.py`, stdio): 19 typed tools such as `get_candidate_deals`, `propose_deal`, `ingest_deals`, `scrape_category`, `get_posting_insights`, `read_feedback` and `get_status`.
- **Scraping**: Amazon deal pages via Scrapling with a Playwright fallback, DealNews via Playwright, and Slickdeals/DealNews RSS feeds.
- **Scoring**: a 0 to 100 composite deal score with an adaptive gate that rises as price history and engagement data build up.
- **Guard cage** (`src/guards.py`): hard checks on every post path. Not already posted, affiliate tag present, daily and per-category caps, content confidence, and a live Amazon price re-verify.
- **Human approval**: Discord cards with approve, reject and pick-time buttons (`discord.py`).
- **Copy generation**: DeepSeek (OpenAI-compatible API) with an OpenRouter fallback, plus a hardcoded banned-word filter for AI-sounding phrases.
- **Scheduling**: posts go out through a self-hosted [Postiz](https://github.com/gitroomhq/postiz-app) instance, with single-tweet and tweet-plus-reply formats.
- **Learning loop**: Discord reactions, A/B variant results and engagement by hour feed back into what the agent sees next run.
- **Reliability harness** (`src/agent_supervisor.py`): runs the agent with a timeout, checks it actually did something, and falls back to deterministic approval cards if it failed.
- **Agent profiles**: one YAML per niche in `profiles/` (tech ships; sneakers and home are examples), each with its own data directory.
- **Storage**: JSON files for the working set plus a SQLite archive (`data/quadstar.db`) for history.

## Architecture

```mermaid
flowchart LR
    cron[cron, 4x per day] --> sup[agent_supervisor.py]
    sup -->|1. scrape| api
    sup -->|2. run agent| agent[LLM agent, e.g. Hermes]
    agent <-->|MCP stdio, 19 tools| mcp[mcp_server.py]
    mcp -->|read-only and learning tools| core[agent.py, database.py]
    mcp -->|posting and bot tools over HTTP| api[FastAPI service :8001]
    api --> scrapers[Scrapling, Playwright, RSS]
    api --> guards[guards.py hard checks]
    guards --> discord[Discord approval card]
    discord -->|human approves| postiz[Postiz] --> x[X and other platforms]
    api --> sched[APScheduler: price monitor, A/B check, digest]
```

The MCP server runs as its own short-lived process. Tools that need the Discord bot or post anything are forwarded to the long-running FastAPI service (`QUADSTAR_SERVICE_URL`, default `http://127.0.0.1:8001`), so they run where the bot and scheduler live.

## Tech stack

Python 3.11+, MCP Python SDK (FastMCP, v1), FastAPI, Uvicorn, APScheduler, discord.py, Scrapling, Playwright, OpenAI Python client (pointed at DeepSeek and OpenRouter), Postiz, SQLite, pytest.

## Setup

Verified on Python 3.11 with no keys set: install, the test suite, importing the FastAPI app, and starting the MCP server and listing its tools.

```bash
git clone https://github.com/nitesht2/quadstar-deals-mcp.git
cd quadstar-deals-mcp
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run the tests (no keys or network needed, about 140 tests):

```bash
pip install pytest
python -m pytest -q
```

Start the MCP server over stdio (no keys needed to start and list tools):

```bash
python -m src.mcp_server
# or, pinned to the repo root:
scripts/run_mcp_server.sh
```

To register it with an MCP client, point the client at `scripts/run_mcp_server.sh` (it expects the venv at `./venv`).

### Running the full pipeline (needs keys, not verified here)

These steps need real accounts and were not run as part of verification:

1. `cp .env.example .env` and fill in the values below.
2. `playwright install chromium` for the scrapers.
3. Run Postiz (Docker) and connect your social accounts. `deploy/postiz.docker-compose.yaml` is a starting point.
4. Create a Discord bot with the Message Content intent and invite it to your server.
5. Start the service: `uvicorn src.api:app --host 0.0.0.0 --port 8001`. On startup it launches the Discord bot and the scheduler.
6. Schedule `scripts/run_hermes_mission.sh` (see `deploy/crontab.txt`) to run the supervised agent cycle. It expects a Hermes agent binary (`HERMES_BIN`).

`SETUP.md` has a full VPS rebuild guide (systemd, Caddy, cron).

## Configuration

All read from the environment or `.env`. See `.env.example` for comments.

| Variable | Needed for |
|---|---|
| `DEEPSEEK_API_KEY` (or `LLM_API_KEY`) | Copy generation |
| `LLM_MODEL` | Override the DeepSeek model |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | LLM fallback |
| `DISCORD_BOT_TOKEN`, `DISCORD_CHANNEL_ID` | Approval cards |
| `DISCORD_TWITTER_CHANNEL_ID`, `DISCORD_LINKEDIN_CHANNEL_ID`, `DISCORD_REPLY_CHANNEL_ID` | Optional per-platform channels |
| `DISCORD_WEBHOOK_URL` | Optional one-way alerts |
| `AMAZON_AFFILIATE_TAG` | Affiliate links |
| `POSTIZ_API_URL`, `POSTIZ_API_KEY` | Scheduling posts |
| `POSTIZ_JWT_SECRET`, `POSTIZ_USER_ID`, `POSTIZ_USER_EMAIL` | Image uploads to Postiz |
| `POSTIZ_TWITTER_ID`, `POSTIZ_INSTAGRAM_ID`, `POSTIZ_LINKEDIN_ID`, `POSTIZ_TIKTOK_ID`, `POSTIZ_FACEBOOK_ID`, `POSTIZ_REDDIT_ID`, `POSTIZ_BLUESKY_ID`, `POSTIZ_THREADS_ID` | Postiz channel IDs per platform |
| `X_BEARER_TOKEN`, `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET` | Direct X API calls (reply features) |
| `BRAND_NAME`, `BRAND_HASHTAG` | Branding in posts |
| `PIPELINE_MIN_DISCOUNT`, `PIPELINE_MIN_SCORE`, `PIPELINE_SCORE_GATE_PCT`, `PIPELINE_MIN_CONFIDENCE`, `PIPELINE_MAX_DAILY_POSTS`, `PIPELINE_MAX_PER_CATEGORY_PER_DAY` | Gate tuning |
| `MIN_REPOST_DROP_PCT`, `MIN_ALERT_DROP_PCT`, `MIN_REPOST_DROP_DOLLARS`, `MIN_PRICE_DROP_AUTO_PCT`, `MAX_PRICE_DROP_REPOSTS_PER_CYCLE`, `FAST_TRACK_MINUTES`, `LOWEST_IN_DAYS`, `ASIN_REPOST_COOLDOWN_DAYS` | Price-drop reposts |
| `AGENT_PROFILE`, `DATA_DIR` | Niche profile and data location |
| `QUADSTAR_SERVICE_URL` | Where the MCP server forwards posting tools |
| `HERMES_BIN`, `HERMES_MODEL`, `HERMES_MISSION_FILE`, `AGENT_TIMEOUT_SECS` | Agent supervisor |
| `OPENCLAW_WEBHOOK_URL`, `OPENCLAW_SECRET` | Optional OpenClaw browsing fallback |
| `LINKEDIN_ENABLED` | Turn on LinkedIn copy |

## Project structure

```
quadstar-deals-mcp/
├── src/
│   ├── mcp_server.py        # MCP server, 19 tools (stdio)
│   ├── api.py               # FastAPI service, Discord bot thread, APScheduler jobs
│   ├── agent.py             # Tool implementations shared by MCP and the webhook router
│   ├── agent_supervisor.py  # Runs the agent each cycle, deterministic fallback
│   ├── guards.py            # Hard checks every post must pass
│   ├── tool_router.py       # Free-text Discord chat to tool dispatch
│   ├── amazon_scraper.py    # Amazon pages (Scrapling, Playwright fallback)
│   ├── scraper.py           # DealNews via Playwright
│   ├── rss_scraper.py       # Slickdeals and DealNews RSS
│   ├── database.py          # JSON storage, dedup, scoring, adaptive gate
│   ├── archive.py           # SQLite history
│   ├── notifier.py          # Post copy generation and banned-word filter
│   ├── llm.py               # DeepSeek with OpenRouter fallback
│   ├── postiz_client.py     # Postiz scheduling and image upload
│   ├── discord_bot.py       # Approval cards and buttons
│   └── ...                  # price monitor, A/B testing, feedback, tweet learner
├── config/                  # settings.py (env vars), categories.py
├── profiles/                # Per-niche YAML profiles
├── deploy/                  # systemd unit, crontab, Caddyfile, Postiz compose
├── scripts/                 # MCP launcher, supervisor launcher, VPS deploy
├── tests/                   # pytest suite
├── docs/                    # Architecture notes and diagrams, older plans
├── .env.example
└── requirements.txt
```

## License

MIT. See [LICENSE](LICENSE).

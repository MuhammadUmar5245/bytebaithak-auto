# ByteBaithak Auto-Poster

**An AI content pipeline that plans, writes, fact-checks, designs and publishes daily tech posts for the Instagram page [@byte_baithak](https://www.instagram.com/byte_baithak/), with a human approval step before anything goes live.**

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED) ![LLM](https://img.shields.io/badge/LLM-Gemini%20%7C%20Groq%20%7C%20Ollama-8A2BE2) ![Instagram](https://img.shields.io/badge/Instagram-Graph%20API-E4405F)

---

## What it does

Every day, the system:

1. **Plans:** reads the day's topics from `data/calendar.csv`, or researches the top AI news story on its own
2. **Writes:** uses an LLM (Gemini, with Groq as fallback) to write slides, a caption and hashtags
3. **Quality gate 1, rules:** checks length, hashtags, links, hype words and duplicate topics
4. **Quality gate 2, fact-check:** a separate AI call verifies every claim and command; news only passes if it matches the source
5. **Designs:** renders branded 1080×1350 carousel slides (Jinja2 + Playwright), with automatic text fitting and clipped-text detection
6. **Quality gate 3, vision review:** a vision model inspects the finished slides for visual mistakes
7. **Gets approval:** sends a preview to Discord with ✅ Approve / ❌ Reject / ⏸ Pause buttons
8. **Publishes:** posts at the scheduled time through Meta's official Instagram Graph API
9. **Measures:** records performance after 24 and 72 hours, and sends a weekly report with new topic ideas every Sunday

If any check fails, the post is **stopped** and the reason is sent to Discord. Nothing is published without passing every check.

**Reels:** the pipeline can also produce 1080×1920 Reels, with animated scenes, an offline Kokoro voiceover and ffmpeg rendering.

**Web dashboard:** posts, approvals, Instagram performance, the content calendar and bot health, at `http://localhost:8787`, with optional password-protected remote access through a Cloudflare tunnel.

## Architecture

```
calendar.csv / AI news ──► LLM writer ──► Rule checks ──► AI fact-check ──► Slide renderer
                                                                              │
Instagram Graph API ◄── Scheduler ◄── Discord approval ◄── Vision review ◄────┘
        │
        └──► Performance tracking ──► Weekly report
```

## Tech stack

| Layer | Tools |
|---|---|
| Language | Python |
| AI / LLMs | Gemini (primary), Groq (fallback), Claude or local Ollama (optional) |
| Rendering | Jinja2, Playwright (Chromium), ffmpeg, Kokoro TTS |
| Scheduling | APScheduler |
| Storage | SQLite, Cloudflare R2 (media hosting) |
| Approvals | Discord bot (or Telegram) |
| Publishing | Meta Instagram Graph API |
| Deployment | Docker Compose, Cloudflare Tunnel |

---

## Getting started

### 1. Prerequisites

- **Docker Desktop** (with WSL2 on Windows). Turn on *Settings → General → Start Docker Desktop when you sign in*.
- For 24/7 running on a home PC: disable sleep while plugged in, and use a UPS. After a power cut, missed posts are caught up automatically (`CATCHUP_HOURS`).
- Copy `.env.example` to **`.env`**.

### 2. AI keys (free tiers)

| Key | Where to get it | `.env` variable |
| --- | --- | --- |
| Gemini | https://aistudio.google.com → Get API key | `GEMINI_API_KEY` |
| Groq (fallback) | https://console.groq.com → API Keys | `GROQ_API_KEY` |

Keep keys only in `.env`. Never commit or share them.

### 3. First test (nothing is posted)

```bash
docker compose build
docker compose run --rm worker python -m app.main check
docker compose run --rm worker python -m app.main preview --topic "What is Docker?" --pillar devops
```

- The first build takes 5–10 minutes (Chromium is downloaded).
- `check` reports which settings are ready. Discord, R2 and Instagram show FAIL until they are configured.
- After `preview`, the `output/` folder contains the slides (`slide-01.jpg` …), `caption.txt` and `report.json` with every check result.

Content pillars: `ai_news`, `super_ai`, `ml`, `devops`, `cloud`, `code`.

### 4. Discord approval bot

1. Create a Discord server (for example `ByteBaithak HQ`).
2. Go to `discord.com/developers/applications` → **New Application** → **Bot** → **Reset Token**, and put the token in `.env` as `DISCORD_BOT_TOKEN`. No privileged gateway intents are needed.
3. Generate the invite link and authorise the bot on your server:
   ```bash
   docker compose run --rm worker python -m app.main discord-setup
   ```
4. Run `check` again. The bot creates a private **#bytebaithak-approvals** channel and sends a test message.

Every post arrives in this channel with **✅ Approve / ❌ Reject / ⏸ Pause** buttons; only the server owner can use them. Slash commands: `/status`, `/pause`, `/resume`, `/approve`, `/reject`, `/retry`. If Discord is unreachable, previews are retried every 5 minutes.

**Telegram instead of Discord:** set `NOTIFY=telegram`, `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (find the chat ID with `python -m app.main telegram-chat-id`).

### 5. Running the system

```bash
docker compose up -d     # start (restarts automatically after a reboot)
docker compose logs -f   # follow live logs
docker compose down      # stop
```

Posts are generated daily at `GENERATE_AT` (default 06:00), previews go to Discord, and approved posts are published at the configured `SLOTS` (for example 1 PM, 6 PM, 9 PM).

### 6. Content calendar

Edit `data/calendar.csv` in Excel or any text editor:

```csv
date,slot,pillar,format,topic
2026-11-11,13:00,cloud,carousel,"IaaS vs PaaS vs SaaS"
2026-11-11,21:00,ai_news,carousel,AUTO_NEWS
```

`AUTO_NEWS` tells the system to find the day's top AI story from trusted sources (OpenAI, Google, DeepMind, Hugging Face, Microsoft, NVIDIA, TechCrunch, The Verge, Hacker News). If no good story or source text is found, no post is created.

### 7. Going live

Posting stays off while `DRY_RUN=true`. To publish to Instagram:

1. **Cloudflare R2:** create a bucket (for example `bytebaithak-media`), enable public access, create an API token and add the R2 values to `.env`.
2. **Meta developer app:** at developers.facebook.com, set up *Instagram API with Instagram Login*, connect the Instagram account, and add the long-lived token and IG user ID to `.env`.
3. Run `check` until everything is OK.
4. Set `DRY_RUN=false` and run `docker compose up -d`.

Recommended: keep `APPROVAL_MODE=all` for the first 2–4 weeks, then switch to `news_only` (approval only for AI news posts).

### 8. Switching AI providers

Change one line in `.env`:

- `LLM_PROVIDER=claude` + `ANTHROPIC_API_KEY`: paid, higher writing quality
- `LLM_PROVIDER=ollama`: free local model
  ```bash
  docker compose --profile local-llm up -d
  docker exec -it bytebaithak-ollama ollama pull qwen2.5:14b
  ```

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| AI check fails | Invalid key or free quota used up; keep `LLM_FALLBACK=groq` |
| Post shows `failed_check` | The reason is sent to Discord; see `output/.../report.json` |
| Discord check fails | Run `discord-setup` and open the invite link again; reset the token if needed |
| "Skipped (time passed)" | The PC was off longer than `CATCHUP_HOURS`; add a new date to the calendar |
| Anything else | Check `docker compose logs --tail 100` (never share your `.env`) |

## Tests

Offline tests, no API keys needed:

```bash
docker compose run --rm -e LLM_PROVIDER=mock -e LLM_FALLBACK=mock worker python -m tests.test_offline
docker compose run --rm -e LLM_PROVIDER=mock worker python -m tests.test_discord
```

## Credits

Fonts: Space Grotesk and JetBrains Mono, SIL Open Font License (`assets/fonts/`).

---

**Built by [Muhammad Umar](https://www.linkedin.com/in/muhammad-umar-ba197b227/).** Want an AI automation or content pipeline like this for your business? Get in touch on LinkedIn.

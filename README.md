<div align="center">

<img src=".github/assets/logo.jpg" alt="Comics Newsroom logo" width="112" height="112" />

# Comics Newsroom

**Anime, manga and comics news for Telegram.**

Only high-value anime, manga and comics developments, editorially selected.

[![Live](https://img.shields.io/badge/Live-@ComicsNewsroom-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://t.me/ComicsNewsroom)
[![Telegram%20Newsroom](https://img.shields.io/badge/Telegram%20Newsroom-111111?style=for-the-badge)](#tech-stack)

**[Open Comics Newsroom](https://t.me/ComicsNewsroom)**

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="Comics Newsroom desktop screenshot" width="820" />

| Phone |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="Comics Newsroom phone screenshot" width="300" /> |

</div>

## Editorial policy

- Exactly three sectors: **Anime**, **Manga**, **Comics**.
- Marvel and DC are subtopics of Comics.
- Normal discovery window: rolling **24 hours**.
- Meaningful fresh developments can update an older event; a bounded 72-hour exception is allowed when concrete new development signals are present.
- The bot runs every **3 hours**.
- Typical output target: **7-10 strong stories per run** when enough quality news exists. The bot never manufactures filler to hit the target.
- There is no forced quota. The bot may publish fewer or zero stories.
- Duplicate reporting is clustered into one event.
- Deep research is reserved for strong candidates.
- Official studios, publishers, platforms and primary sources are preferred for verification.
- Rumor, reported, announced, confirmed and released are kept distinct.
- Major trailers/PVs/teasers trigger direct official video discovery.
- FAN EXTRA is optional and strongly rate-limited so it never becomes filler.

## Pipeline

```text
RSS + Google News + Exa + Official Sources + Video Discovery
        -> 24h filter
        -> prefilter
        -> URL/title dedup
        -> event clustering
        -> AI editorial ranking
        -> deep research of strong candidates
        -> official-source verification
        -> fact/status verification
        -> soft sector diversity tie-breaker
        -> dynamic template selection
        -> image/video enrichment
        -> Telegram Rich Message
        -> persistent state + learning
```

## Production-load model

The expensive stages deliberately follow the proven working newsroom architecture: Cerebras calls are globally paced and sequential, story candidates are processed one at a time, Exa calls share a rate-limited clock, and one candidate failure does not cancel successful candidates. The run stops gracefully when the AI budget or rate limit is exhausted, leaving failed events retryable for a later run.

## AI / search stack

- Cerebras `gpt-oss-120b`
- `cerebras_cloud_sdk`
- `exa-py`
- `requests`, `urllib3`
- `beautifulsoup4`, `feedparser`, `trafilatura`
- `Pillow`

The bot uses the current Exa `search()` / `get_contents()` SDK flow and compact Cerebras strict JSON schemas.

## Telegram publishing

Primary transport:

```text
Rich Message -> photo + rich HTML + inline links
```

Fallback transport:

```text
Telegram Bot API -> sendPhoto
```

Trailer posts can include direct official video buttons such as YouTube or Crunchyroll when verified.

## GitHub Actions

The workflow runs every three hours and persists `news_state.json` / `posted_urls.txt` back to the repository.

Required GitHub secrets:

```text
EXA_API_KEY
CEREBRAS_API_KEY
TELEGRAM_BOT_TOKEN
```

Optional:

```text
TELEGRAM_ADMIN_CHAT_ID
```

## Local testing

The production dependencies are listed in `requirements.txt`.

Fast tests that do not need external APIs:

```bash
python main.py --self-test
python main.py --fixture-test
```

The repository also includes an offline executable-path harness under `tests/` that provides dependency stubs so the real `main.py` entrypoint can be executed without network access.

## Important limitation during offline validation

The build environment used for this release could not reach PyPI or the external APIs, so live Cerebras, Exa, RSS, YouTube/Crunchyroll and Telegram publishing could not be executed here. The offline executable path, schema contract, orchestration and fault-injection tests were run instead.


## Reliability tests

```bash
python main.py --self-test
python main.py --fixture-test
python main.py --rate-limit-test
```

The rate-limit test simulates 429 responses and proves that retries happen through one centralized Cerebras gate rather than through concurrent worker bursts.

## V4.1.1 editorial patch

The Manga relevance filter now recognizes Webtoon, webcomic, digital comic, manhwa and manhua terminology. These signals only allow a story into editorial ranking; they do not force publication.

## Privacy and safety

- Bot tokens and API keys live in GitHub Actions secrets, never in the repository.
- Only public channel posts are published; no reader data is collected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | GitHub Actions |
| Language | Python |
| Publishing | Telegram Bot API |
| Editorial AI | Cerebras |

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

## Features

| Feature | What it does |
| --- | --- |
| Discovery | Finds fresh comics newsroom stories from trusted sources |
| Editorial ranking | Scores and selects only high-value items |
| Verification | Checks facts and sources before publishing |
| Image cards | Clean photo cards with source branding |
| Scheduling | Runs automatically on GitHub Actions |
| Deduplication | Never repeats the same story |

## How it works

1. **Discover** — collect candidate stories from trusted sources.
2. **Rank** — score relevance, freshness and materiality.
3. **Verify** — check the facts against the source.
4. **Publish** — post the selected stories to Telegram with image cards.

## Setup

Add the required secrets in GitHub Actions settings (bot token, channel and
API keys named in the workflow file), then enable the workflow. Never commit
secret values to the repository.

## Project structure

```text
.github/workflows/   Scheduled publishing workflow
*.py                 Discovery, ranking and publishing code
README.md            This file
```


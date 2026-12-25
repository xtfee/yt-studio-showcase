# YT Studio: YouTube channels that run themselves

[![Horyzont Zdarzeń on YouTube](https://img.shields.io/badge/YouTube-Horyzont%20Zdarze%C5%84-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@26horyzontzdarzen)
[![AEZAKMI on YouTube](https://img.shields.io/badge/YouTube-AEZAKMI-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@4EZ4KMI)
[![Wyklipowane on YouTube](https://img.shields.io/badge/YouTube-Wyklipowane-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wyklipowane)

**A production system that researches, writes, fact-checks, narrates, edits and publishes videos on three Polish YouTube channels. I set the direction; the pipeline does the daily work.**

[Code samples](docs/CODE.md) · [Architecture](ARCHITECTURE.md) · [Gallery](docs/GALLERY.md) · [Polska wersja](README.pl.md)

| | |
|---|---|
| ![Voyager thumbnail](docs/thumbnails/voyager.jpg) | ![TON 618 thumbnail](docs/thumbnails/ton-618.jpg) |

## How it fits together

```mermaid
flowchart LR
    subgraph VPS["VPS, 4 GB RAM (Docker, Coolify)"]
        S["Scheduler and API<br/>FastAPI"] <--> DB[("SQLite<br/>stage of every episode")]
        S --> R["Render<br/>FFmpeg, OpenCV"]
    end
    subgraph GH["GitHub Actions"]
        A["Claude Code agents<br/>research, fact-check"]
        W["Wyklipowane<br/>whole episode build"]
    end
    S -- "repository_dispatch" --> GH
    GH -- "results over REST" --> S
    PC["Windows worker<br/>source footage"] <-- "job queue" --> S
    S <--> M["Models<br/>AWS Bedrock, Gemini, ElevenLabs"]
    R --> YT["YouTube Data API<br/>scheduled upload"]
    S --> T["Telegram<br/>alerts"]
```

| Channel | What it makes | How often |
|---|---|---|
| **Horyzont Zdarzeń** | space documentaries, 11–14 min | Wednesday and Sunday |
| **AEZAKMI** | stories from the world of GTA, about 15 min | Tuesday and Saturday |
| **Wyklipowane** | compilations of the best moments from Polish streams, 8–15 min | every day or every other day |

All three also get vertical Shorts, made automatically from every new film.

## In numbers

*As of 25 December 2026.*

| | |
|---|---|
| **26 of 37** | Horyzont episodes started since October that were finished and uploaded. The other 11 were stopped by quality gates (6) or bugs (5) |
| **about 77 min** | median processing time of the last ten Horyzont episodes on a 2 vCPU server, 49 of them rendering. Writing is not included: recent scripts were prepared in advance with Claude, and the automatic writer takes over in January 2027 |
| **900–2,100** | images and clips considered for a single Horyzont film |
| **about 1 h** | a complete Wyklipowane episode on a GitHub runner, from 140–210 candidate moments to the final cut |
| **$1.50–2** | model cost of one AEZAKMI script; the rest runs mostly on free tiers and flat subscriptions |
| **~25,000 lines** | of Python, 230 commits since October 2026 |

## What broke and how it was fixed

**Rendering killed the server.** One FFmpeg graph with twelve crossfade inputs ran out of memory on 4 GB. Crossfades are now rendered pair by pair and segments are cached, so the last two AEZAKMI renders peaked below 1 GB.

**The fact-checker made a film worse.** A model with web search removed five correct paragraphs and replaced a current speedrun record with an outdated one. The checker can now only replace sentences it quotes exactly, never delete paragraphs, and proofreading is rejected if any number changes.

**Four episodes died on the same bug.** A model sometimes returned a list instead of an object, and the parser trusted it. The fact-checker now accepts both shapes and skips entries it cannot read, and I treat model output like any other untrusted input.

**Six of sixteen minutes were a frozen picture.** Clips shorter than their slot silently repeated the last frame. I caught it before the premiere, fixed the length calculation and added a gate that refuses to upload a film with more than a few seconds of frozen footage.

**A timeout that did not time out.** `subprocess.run(timeout=…)` killed the downloader but not its child processes, and a worker hung for two hours. Processes now run in their own group and the whole tree is killed ([code](docs/CODE.md#a-timeout-that-really-stops-the-process)).

## Decisions worth asking about

- **A resumable stage machine instead of a job queue.** Every stage writes its result to SQLite, so a crash, deploy or API limit only pauses the episode ([code](docs/CODE.md#resumable-stage-machine)).
- **Different models for different jobs.** Kimi K3 writes, Claude Sonnet checks facts with web search, Gemini and Claude Haiku look at images. Each has a fallback, and "no answer" means wait, not lower quality.
- **Models change only on evidence.** Trimming the agent's context cut usage by 36–46% on 48 stream clips, with about 94% of decisions unchanged, so it shipped. GPT-6 Luna agreed with the current setup on 41 of 48 clips and returned 5 factual corrections where that setup had found 10, so it did not.
- **A budget guard.** The system meters its own cloud spending, warns at one threshold and turns off the most expensive model at the next ([code](docs/CODE.md#budget-guard)).
- **Tests built from real failures.** More than 50 automated tests run on every change, without network or model calls. To check them, 13 bugs, most of them from the project's history, were put back on purpose: the tests caught 12, and after one was strengthened, all 13 ([code](docs/CODE.md#a-test-built-from-a-real-failure)).
- **Pictures that land on the word.** The narration is transcribed with faster-whisper and aligned back to the script, so cuts and number cards appear exactly when the word is spoken ([code](docs/CODE.md#aligning-the-narrator-to-the-script)).

## What it looks like

| | |
|---|---|
| ![Descent into Jupiter](docs/animations/jupiter-descent.jpg) | ![Heights](docs/animations/heights.jpg) |
| *Horyzont: descent into Jupiter, drawn from Galileo probe measurements* | *Horyzont: true-scale mountains from elevation data* |
| ![Headline card](docs/aezakmi/headline.jpg) | ![Bar chart](docs/aezakmi/bar-chart.jpg) |
| *AEZAKMI: a real press headline with source and date* | *AEZAKMI: who got what from the settlement* |

![Four frames from Shorts](docs/shorts/shorts.jpg)

*Shorts from Horyzont Zdarzeń (left) and AEZAKMI (right). More frames in the [gallery](docs/GALLERY.md).*

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Python 3.12, **FastAPI**, SQLite, REST |
| Infrastructure | **Docker**, Coolify, Linux VPS (Hetzner), automatic deploy on push |
| Testing | **pytest**, run by GitHub Actions on every code change |
| Automation | **GitHub Actions** (`repository_dispatch`, cron, caching, artifacts, secrets), Windows Task Scheduler |
| Cloud and models | **AWS** (Amazon Bedrock, IAM, signed requests): Kimi K3, GLM-5, Claude Haiku, Amazon Nova; **Google Gemini** |
| Agents | **Claude Code**, headless, with web search and a custom lookup tool |
| Speech and matching | **ElevenLabs**, **faster-whisper**, local embeddings (fastembed) |
| Video and audio | **FFmpeg**, **OpenCV**, NumPy, Pillow, a small custom 3D renderer |
| APIs | YouTube Data API v3 (OAuth 2.0), Twitch Helix, Kick webhooks verified by RSA signature, Telegram |
| Data | NASA, ESA, Wikimedia Commons, JPL Horizons |

## My role

I designed how the system works and I run it in production. The main architecture decisions are mine:

- work runs on the server and GitHub, not on my computer, wherever possible
- tasks are split between models so that no single limit stops the films
- clips are judged in low resolution first, and only the chosen ones are downloaded in full
- a model is replaced only after a comparison on real data

I built it with Claude Code, which wrote most of the code to my requirements.

The full source is private. I am glad to walk through it live.

**Bartłomiej Dobranowski**, Computer Science student · [GitHub](https://github.com/xtfee) · [LinkedIn](https://www.linkedin.com/in/bartlomiej-dobranowski/) · ecomdobranowski@gmail.com

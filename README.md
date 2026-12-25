# YT Studio: self-running YouTube channels

[![Horyzont Zdarzeń on YouTube](https://img.shields.io/badge/YouTube-Horyzont%20Zdarze%C5%84-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@26horyzontzdarzen)
[![AEZAKMI on YouTube](https://img.shields.io/badge/YouTube-AEZAKMI-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@4EZ4KMI)
[![Wyklipowane on YouTube](https://img.shields.io/badge/YouTube-Wyklipowane-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wyklipowane)

**A production system that runs YouTube channels end to end. It picks a topic, researches it on the web, writes a story-driven script, fact-checks every claim, records the narrator, finds and edits the footage, builds animations from real data, adds the music and publishes it on schedule. No human in the loop.**

Three channels run on it:

- **Horyzont Zdarzeń** ("Event Horizon"): Polish popular-science documentaries about space, 11–14 minutes, every Wednesday and Sunday.
- **AEZAKMI**: Polish stories from the world of GTA (records, scandals, speedruns, history of the series), with gameplay and stream footage cut to the exact sentence, every Tuesday and Saturday.
- **Wyklipowane** ("Clipped"): 8–15 minute compilations of the funniest and most impressive moments from Polish streams, every day or every other day, with a weekly best-of on Sundays.

All three also publish vertical Shorts, made automatically from every new film.

| | |
|---|---|
| ![Voyager thumbnail](docs/thumbnails/voyager.jpg) | ![TON 618 thumbnail](docs/thumbnails/ton-618.jpg) |

> 🛠 **Status:** live in production, all three channels publish on schedule. The Horyzont scripts currently in the queue were prepared in advance with Claude; once they run out in January 2027, the automatic writer described below takes over.
>
> 🔒 **Closed-source.** The code (~25,000 lines of Python) is private. This repository is a technical case study.
>
> 💬 Happy to walk through the code and architecture in an interview.

---

## What makes it interesting

**Multi-model orchestration instead of one LLM.** Each job goes to the model that does it best, with automatic fallback down the chain:

| Job | Model |
|---|---|
| First-pass research | Gemini with Google Search grounding (Wikipedia / Amazon Nova web grounding as fallback) |
| Research verification and gap-filling | **Claude Sonnet** as an agent with web search and page fetching |
| Outline, script, Shorts selection | **Kimi K3** on **Amazon Bedrock** (GLM-5 or Gemini as fallback) |
| Final fact-check of the finished script | **Claude Sonnet** (every claim, every comparison recalculated) |
| Footage selection, "watching" video clips | Gemini vision on frame grids (Claude Haiku on Bedrock as fallback) |
| Judging stream clips | Claude Haiku as a sieve, then **Claude Sonnet** for the final choice and order |
| Narration | ElevenLabs, aligned to the script with faster-whisper |

In a side-by-side comparison on the same topics, this hybrid beat the previous single-model pipeline on every axis: more narrative and less lecture-like, fresher facts (papers from the current year instead of textbook numbers), and everyday comparisons that are actually correct.

**It works when the owner's computer is off.** The server is a small VPS, but some work needs a Claude subscription or a residential IP. The server publishes jobs through an API and wakes **GitHub Actions** with `repository_dispatch`. A headless Claude Code agent runs there, and a local worker runs on the owner's PC. Jobs are claimed, so the two never do the same work. Every job has a deadline derived from the premiere time, and the pipeline degrades gracefully if nobody picks it up.

**It is a journalist, not a text generator.**
- Every fact carries a source URL and a confidence level ("confirmed", "estimate", "disputed"). Disputed things are narrated as disputed.
- The fact-checker recalculates every comparison ("faster than a car from Warsaw to Kraków in…") and fixes the ones that don't add up.
- Hard editorial rules are enforced in code: no dates or names in the first minute, at most two names per film, no digits in narration (they are spelled out in correct Polish grammar before the voice is recorded).

**It chooses topics by demand, not by guessing (AEZAKMI).** An agent collects candidates, measures demand abroad through the YouTube Data API (views per day, not just views), checks what Polish creators already made, and only keeps topics where the channel has an advantage: new facts, a fresher state of things, better footage or a missing angle. Each topic gets a score and the queue refills itself.

**It finds the exact moment in a 40-hour stream.** For AEZAKMI the pipeline looks up Twitch VODs and clips through the Helix API, downloads a low-resolution window, samples frames and asks a vision model where the described moment happens. Only then does it fetch that fragment in 1080p.

**It has a sense of humour, within reason (Wyklipowane).** The first episodes started from 140–210 candidates each, and about 20 scored well enough to be used.
- Twitch clips come from the official API. Kick has no clip API, so the pipeline finds moments itself: spikes in chat activity, and loudness peaks where there is no chat data.
- Haiku looks at a grid of frames with the transcript and throws out the obvious misses. Sonnet reviews the rest, sets the exact in and out points and orders the episode.
- Sponsor banners burned into the stream are located, double-checked so that chat and gameplay stay visible, and blurred.
- The camera zooms in on the streamer's face only for a reaction, and only after the viewer has seen what caused it.
- Every streamer is credited on screen and in the description, and can be excluded with one request.

**It cuts its own Shorts.** A model reads the finished film with the narrator's timestamps, looks for a punchline and builds a story of under a minute around it. Weak candidates are dropped, so a film may yield five Shorts or one. Captions follow the narration word by word. On premiere day one Short goes out early as a teaser.

**Animations from real data.** Orbits, scale ladders, light-travel lookbacks, impact and race comparisons, mission timelines, ISS passes over Poland and 3D simulations are rendered from real catalogues and published numbers, never "by eye". A hard cap keeps them an accent, so a film never turns into a slideshow.

---

## What one narrated episode goes through

```
topic → research → [Sonnet: verify] → outline → script → [Sonnet: fact-check] → metadata
      → voice → visuals → render → quality gates → scheduled upload
```

- **Resumable stage machine.** Every stage persists its output in SQLite. A crash, redeploy, API limit or a job waiting for an agent just pauses the episode, and the next tick continues from that exact point.
- **Long LLM work runs off the main loop.** Writing with a reasoning model takes 20–30 minutes, so it runs in a background thread. The shared scheduler never blocks.
- **Typed errors.** "Wait" (quota, agent not done yet) never counts as a failure, quality-gate failures reject the topic, everything else is retried with Telegram alerts.

### Horyzont Zdarzeń: on-screen look

| | |
|---|---|
| ![Glass card](docs/frames/glass-card.jpg) | ![2.5D depth](docs/frames/depth-2-5d.jpg) |
| *Archive photo as a glass card over its own blurred copy, with the chapter bar* | *2.5D depth: the planet drifts away from the star field* |
| ![Magnifier](docs/frames/magnifier.jpg) | ![Chapter card](docs/frames/chapter-card.jpg) |
| *Magnifier: the camera moves onto the detail the narrator is naming* | *Chapter card, shown while the narrator reads the chapter title* |
| ![Number card](docs/frames/number-card.jpg) | ![Timeline](docs/frames/timeline.jpg) |
| *Number card, counting up on the exact spoken word* | *Timeline card, points appearing one by one* |

### Animations rendered from real data

| | |
|---|---|
| ![Descent into Jupiter](docs/animations/jupiter-descent.jpg) | ![Heights](docs/animations/heights.jpg) |
| *Descent into Jupiter, from the Galileo probe's measurements (NASA PDS)* | *True-scale cross-sections of Everest, Maxwell Montes and Olympus Mons (DEM data)* |
| ![Mass of the Solar System](docs/animations/mass-share.jpg) | ![Galaxy merger](docs/animations/galaxy-merger.jpg) |
| *Where the Solar System's mass is (NASA fact sheets)* | *Milky Way and Andromeda merger, an N-body simulation* |
| ![Future of the Sun](docs/animations/sun-future.jpg) | ![Lookback](docs/animations/lookback.jpg) |
| *The Sun's future from a stellar evolution model (MIST)* | *Light-travel lookback: what Earth looked like when the light left* |

### AEZAKMI: frames from the "Hot Coffee" episode

| | |
|---|---|
| ![Timeline](docs/aezakmi/timeline.jpg) | ![Headline card](docs/aezakmi/headline.jpg) |
| *Timeline of the scandal over gameplay footage* | *Real press headline with source and date* |
| ![Rating card](docs/aezakmi/rating-card.jpg) | ![Vote card](docs/aezakmi/vote-card.jpg) |
| *Rating change, M → AO* | *Number card over archive news footage* |
| ![Bar chart](docs/aezakmi/bar-chart.jpg) | ![End screen](docs/aezakmi/end-screen.jpg) |
| *Who got what from the settlement* | *Animated end screen* |

Every clip carries a credit tag of the channel it comes from.

### Wyklipowane and Shorts

![Wyklipowane channel banner](docs/wyklipowane/banner.jpg)

![Four frames from Shorts](docs/shorts/shorts.jpg)

*Shorts cut automatically from Horyzont Zdarzeń (left) and AEZAKMI (right)*

---

## Engineering highlights

**Quality over silent degradation.** When a model is rate-limited, the easy fallback is something worse (generic stock footage, unchecked facts). Here a missing answer means "wait and retry" until a deadline computed from the premiere, and only then a clearly reported fallback.

**Cost-aware routing.** Free tiers first, with per-model rotation and cooldowns. Writing runs on cloud credits, agent work on a flat-rate subscription. A monthly budget guard warns first, then switches the most expensive model off before the account limit can stop everything.

**Models are changed on evidence.** Every switch is tested on real production data first. Trimming the agent's context cut usage by 36–46% on 48 stream clips while about 94% of the decisions stayed the same and the rest were mostly borderline clips, so it shipped. A trial of GPT-6 Luna agreed with the current setup on 41 of 48 clips and returned 5 factual corrections where the current setup had found 10, so it did not.

**Timing to the spoken word.** The narration is transcribed with faster-whisper and aligned back to the script, so cuts, chapter cards and number cards land on the exact word.

**No repeated shots.** Perceptual hashing catches the same image hosted on two sites, a vision model rejects clips with burned-in text or the wrong mission, and adjacent generic shots are merged instead of cycling.

**Licensed music, mixed per film.** The score comes from a library of tracks composed with ElevenLabs Music under a commercial license, ordered per episode and joined with smooth crossfades, then ducked under the narrator with a sidechain compressor. A NumPy synthesizer stands by as a fallback, so a film never ships silent.

**Built for a 4 GB server.** Pairwise transitions instead of one huge filter graph, capped ffmpeg threads, models freed after use, a disk guard, and a code fingerprint in `/health` to confirm which build is live after every deploy.

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for the stage-by-stage breakdown.

---

## Tech stack

| Layer | Choice |
|---|---|
| Service | Python 3.12, FastAPI, SQLite, Docker, Coolify on a VPS |
| LLMs | Claude Sonnet (Claude Code, headless agent), Claude Haiku, Kimi K3 and GLM-5 on Amazon Bedrock, Google Gemini, Amazon Nova |
| Automation | GitHub Actions (`repository_dispatch`, cron, full renders), local Windows worker, job claiming via REST |
| Voice | ElevenLabs (one fixed narrator per channel), faster-whisper alignment |
| Video | ffmpeg, OpenCV, Pillow, data-driven animation renderer |
| Audio | ElevenLabs Music library, ffmpeg crossfades and sidechain compression, loudnorm, NumPy synth fallback |
| Sources | NASA, ESA, Wikimedia Commons, Pexels, Pixabay, Twitch Helix API, Kick API, YouTube Data API |
| Publishing | YouTube Data API v3 (resumable upload, scheduling, thumbnails, captions, playlists) |
| Notifications | Telegram Bot API |

---

## About

Built by **Bartłomiej Dobranowski**, Computer Science student.

- GitHub: [@xtfee](https://github.com/xtfee)
- LinkedIn: [bartlomiej-dobranowski](https://www.linkedin.com/in/bartlomiej-dobranowski/)
- Email: ecomdobranowski@gmail.com

*Polish version: [README.pl.md](README.pl.md). The source code is private. I am glad to walk through the actual codebase live.*

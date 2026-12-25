# Architecture

This document walks through how one episode is produced, stage by stage, and the decisions behind each step. Sections 1–11 follow **Horyzont Zdarzeń**, the first channel. [AEZAKMI](#second-channel-aezakmi), [Wyklipowane](#third-channel-wyklipowane) and [Shorts](#shorts) build on the same parts and are described further down.

## The stage machine

```
topic → research → outline → script → factcheck → metadata → voice → visuals → render → gates → upload
```

- An episode is a row in SQLite with a `stage`, a `status` and a JSON `data` blob. Each stage reads what it needs from `data`, writes its result back and moves the stage forward.
- **Errors are typed.**
  - A quota or overload error means "come back later". It does not count as a failure.
  - A quality-gate failure rejects the topic and starts a new one.
  - "Waiting for an agent" or "writing in the background" is the same kind of pause: the scheduler moves on and the next tick resumes.
  - Any other exception is retried. After 4 attempts the episode is marked failed and a Telegram alert goes out.
- **Scheduling** picks the next free slot (Wed / Sun, 15:00 local time) and keeps a configurable buffer of finished videos in the queue. A new episode starts only when the buffer runs low.
- **Re-doing an episode** from any stage clears the data owned by that stage and everything after it. The old YouTube upload stays scheduled until the replacement has finished uploading.

## 1. Topic

1. The LLM receives the channel niche, every past topic (rejected ones included, so a failed topic does not come back) and a short performance table (views per day per video).
2. It proposes candidates, each with an angle and search queries.
3. Candidates too similar to past topics (embedding cosine) are dropped.
4. The rest are scored by expected interest and by **footage availability**: real queries against NASA and Commons are run before committing to a topic.

## 2. Research

1. **First pass.** Gemini with Google Search grounding collects 30-40 facts, each with a source and a confidence level. If search is unavailable, Amazon Nova with web grounding or Wikipedia serves as the base.
2. **Agent review.** The server publishes a research job. A Claude Sonnet agent (Claude Code, headless) claims it, checks the facts against primary sources (agency pages, papers, mission sites) with web search and page fetching, adds the current state of things and the story elements (people, failures, surprises), and posts the result back.
3. **Deadlines, not hopes.** The review must arrive before *premiere − 36 h*. If no agent picks the job up, the episode continues with the first-pass research and a Telegram note says so.

## 3. Outline and script

- **Topic packages.** The queue can also hold a finished script with its facts, prepared in advance. Such an episode skips straight to production.
- **Written by Kimi K3 on Amazon Bedrock**, with GLM-5 and then Gemini as fallbacks. A reasoning model needs 20-30 minutes for a full script, so writing runs in a background thread and stores its result; the shared scheduler keeps serving the other channel meanwhile.
- **Outline:** one of six narrative structures, never one of the last three used, 6-9 chapters, length derived from the target duration. Chapter titles follow explicit rules for natural Polish (with good and bad examples in the prompt).
- **Script:** written chapter by chapter as "beats" (sentences with ids), which later carry timing and visuals. The prompt asks for a story with tension and a payoff, not an encyclopedia entry, and only for facts present in the research.
- **Editorial rules in code:** no dates or names in the first ~120 words, at most two names per film, comparisons the viewer can picture.
- **Anti-template gate:** the script embedding is compared against all finished episodes. If it is too similar, the episode is rejected.

## 4. Fact-check

1. The finished script goes back to a Sonnet agent with the research it was written from.
2. The agent checks every claim, recalculates every comparison and conversion, looks for orphaned pronouns and uncertainty stated as certainty, and returns minimal fixes addressed by beat id.
3. Fixes are applied in place, with chapter count and beat lengths guarded, so the meaning cannot drift.
4. **Fallback** (no agent before *premiere − 24 h*): the classic pass. Up to 40 claims are extracted and verified in batches with Google Search grounding or Wikipedia; wrong claims are rewritten, unsure ones softened, and a topic with too many doubtful claims is dropped.

## 5. Metadata and proofreading

- The LLM writes the title, thumbnail text, description and tags.
- A **proofreading pass** then fixes Polish grammar and naturalness in the title, thumbnail text, chapter titles and every beat.
- **Numbers are spelled out** in words with correct Polish inflection before recording, so the narrator never guesses how to read "4,2 mln km". A replacement is accepted only if it has no digits left and a sane length.
- Two safety checks guard the rewrite: the number of chapters must stay the same, and each rewritten beat must stay within 75-130% of its original length, so the meaning cannot drift.

## 6. Voice

**Recording**
- ElevenLabs is the engine, with one fixed narrator per channel, so viewers recognise the voice. When credits run out the film waits instead of switching to a different voice.
- The script is synthesized in chunks for natural intonation.
- Chapter announcements ("Chapter two. *Title*.") are recorded separately, with short pauses around them. The chapter card stays on screen for the whole announcement.

**Cleaning**
- TTS engines sometimes append a short burst of noise at the end of a chunk.
- Each chunk is trimmed to its first and last speech window.
- Bursts in the middle are detected and muted. A burst is a frame with very flat spectrum and speech-level loudness, which separates it from sibilants.

**Timing**
- faster-whisper produces word timestamps for the full narration.
- `difflib` aligns the recognized words to the script, which gives exact start and end times for every sentence and every number word.

**Cost**
- Each chunk is cached on disk under a hash of its text and voice.
- If a quota runs out mid-film, the next run only records what is missing.

## 7. Visuals

**Direction.** The LLM splits sentences into shots: 3-6 s in the hook, 5-14 s afterwards. Each shot gets an intent:
- specific subject
- general atmosphere
- number card on a given word
- chapter card

**Library.** For each topic a pool of candidates is built from:
- NASA images and video
- Wikimedia Commons (public domain / CC0 / CC BY only, with attribution in the description)
- Pexels and Pixabay space footage

**Ranking.** Candidate descriptions and shot text are embedded with a **local multilingual model** (fastembed). The Gemini embedding API was dropped because its free tier caps at 1,000 requests a day.

**Selection.** A vision model looks at contact sheets of the top candidates and picks the best match for each sentence. "Hero" shots for general moments are chosen as a set sized to the film's needs.

**Checks.**
- Video clips are sampled frame by frame. Clips with burned-in text, talking heads or a different mission are rejected.
- Perceptual hashing (dHash) removes duplicates across sources.
- Adjacent generic shots are merged into longer ones.

**Strict mode.** If Gemini does not answer, Claude Haiku on Bedrock looks at the same images. If neither answers, the stage raises a quota error and waits. It never falls back to unchecked footage.

## 8. Render

**Segments**
- One segment per shot at 1080p25.
- Images get Ken Burns motion computed in OpenCV with sub-pixel interpolation, which avoids the jitter of ffmpeg's integer `zoompan`.
- Segments are cached by a hash of their content, so re-renders only redo what changed.

**Animations.** Shots that explain scale or motion are rendered from real data: orbits from published elements, size and distance ladders, light-travel lookbacks, impact and race comparisons, mission timelines, ISS passes over Poland, 3D simulations. The numbers come from the fact-checked script or from published sources: NASA/JPL Horizons, NASA GIBS, CelesTrak, the Earth Impact Effects Program, Copernicus DEM, the Yale Bright Star Catalog, MIST stellar models, Galileo probe data and Wikidata. A hard cap on their share of screen time keeps the film footage-first.

**Look**
- Every photo gets a treatment chosen from its size and content:
  - *glass card*: the photo floats over a blurred copy of itself, with a slight 3D tilt, soft shadow and one light sweep;
  - *2.5D depth*: a bright object is separated from the star field and drifts away from it, the hole behind it inpainted;
  - *magnifier*: when the vision model has located the detail the narrator names, the camera moves onto it, circles it and labels it;
  - otherwise full-screen camera motion.
- Three chapter-bar styles rotate between films (observatory, control room, orbit).
- Animated cards (chapter, number, scale, timeline) are drawn frame by frame over a blurred still from the film.

**Transitions.** Crossfades are applied pairwise. One large `xfade` graph over a whole film ran out of memory on a 4 GB server.

**Audio mix**
```
narration ─┬────────────────────────────────┐
           └─ sidechain key ─┐              ├─ amix ─ loudnorm (-14 LUFS) ─ output
music ── volume ── sidechaincompress ───────┘
```
- The music bed is cut to the exact film length.
- Under speech it is compressed gently (ratio 2.5, slow release), so it stays audible but never competes with the voice.

**Subtitles.** An SRT file is built from the aligned sentences and chapter titles.

## 9. Music

- The score comes from a library of tracks composed with **ElevenLabs Music** (commercial license), each one written for a mood: wonder, mystery, tension, hope, melancholy, scale, curiosity, deep space.
- The order is shuffled from a seed (the episode id), so neighbouring films never open the same way, and tracks are joined with 6-second crossfades into one bed of the exact film length.
- **Fallback:** if the library is unavailable, a NumPy synthesizer generates a track from the same seed (key, chord progression, melody, one of four timbres), so a film never ships silent.

## 10. Thumbnail

1. Candidates come from NASA and Commons searches for the specific subject, plus the best images from the film.
2. A punchiness heuristic (contrast and saturation, with a penalty for white-background diagrams) narrows them to 10.
3. A vision model picks the final image.
4. The image edges are cropped (agencies put credits in the corners), and the subject is placed on the right, mirrored if needed.
5. The text layout tries every split into 1-3 lines and keeps the one with the largest font that fits.

## 11. Gates and upload

**Gates** check:
- duration against the narration (±1.5 s)
- that both video and audio streams exist
- 1920×1080 resolution
- the share of empty placeholder cards

**Upload**
- Resumable upload with `publishAt`, then the thumbnail and Polish captions.
- The description contains the chapters (YouTube timestamps), the sources and photo credits.
- If the process restarts mid-upload, it looks the video up instead of uploading a duplicate.

## Agents on demand: PC and GitHub Actions

Some work does not belong on a 4 GB VPS: agents that run on a Claude subscription, handling source footage, or simply long jobs.

```
server ── job list (REST) ──┬── local worker on the owner's PC (Windows Task Scheduler)
   │                        └── GitHub Actions runner (woken by repository_dispatch)
   └── results (REST) ◄──── headless Claude Code agent: web search, page fetch, helper CLI
```

- **Claims.** A worker asks for jobs with `claim=pc` or `claim=gh`; a claimed job is hidden from the other side for 45 minutes, so the same work is never done twice.
- **Wake-ups.** While a job waits, the server dispatches the workflow at most every 30 minutes. A weekly cron refreshes the topic ranking.
- **Deadlines** come from the premiere time. When one passes, the pipeline continues with its own fallback and reports it.
- **Whole episodes too.** Wyklipowane is built entirely on a GitHub runner (about an hour per episode), so its renders never compete with the other channels for the VPS. The runner holds no cloud keys: it asks the server to look at frames.

## Second channel: AEZAKMI

The same engine runs a channel of Polish stories from the world of GTA, with its own stages:

- **Topics by demand.** An agent gathers 12-15 candidates, measures demand on foreign YouTube through the Data API (views per day), checks Polish coverage and keeps topics where the channel has an advantage (new facts, fresher state, better footage, a missing angle). Score: demand 40, advantage 30, footage 20, freshness 10.
- **Research** with Gemini + Google, then a Sonnet review that marks unverified claims as rumours and attributes media reports.
- **Script** by Kimi K3 with clips described as *what should be visible*, *a search query or URL* and *the trigger word*.
- **Media.** Clips come from YouTube and Twitch. For a Twitch VOD the worker downloads a low-resolution window around the timestamp (or around the most-clipped moments), samples frames, lets a vision model point at the exact second, then fetches that fragment in 1080p.
- **Editing** puts footage literally under the sentence it illustrates, with a calm hook and no gratuitous effects.

## Third channel: Wyklipowane

Compilations of moments from Polish streams, with no narrator. The work is not writing but choosing.

```
collect → sieve (Haiku) → judge (Sonnet) → order and title → ads and zooms → render → thumbnail → upload → Shorts
```

- **Freshness.** Each episode starts collecting where the previous one stopped, and moments already used are excluded. Sundays look back over the whole week.
- **Collecting.** Twitch clips come from the Helix API. For Kick, chat activity arrives through signed webhooks; only message counts per ten seconds are stored, never the text or the authors. Channels without chat data are scanned for loudness peaks relative to their own level.
- **Judging.** Haiku sees a grid of frames and the transcript of every candidate in low resolution. Sonnet scores the survivors again, sets the cut points and orders the episode, and only the chosen clips are fetched in 1080p. Gambling, politics and adult content are rejected.
- **Sponsor banners.** Sonnet marks the ads on frames from across the clip, then reviews its own boxes in a second pass, because blurring chat or gameplay is worse than a loose edge. A clip that cannot be checked, or is mostly ads, is dropped.
- **Zooms.** Zero to two per clip, on a reaction, after its cause has been visible. With several webcams on screen there are none, because the wrong face is worse than no zoom.
- **Safety.** A rejected or removed video stops all further publishing until a human resumes it.

## Shorts

- **Choosing.** The model gets the finished film as numbered sentences with timestamps, finds a punchline and trims the story around it. It may drop sentences but not rewrite them. Anything below the score threshold is skipped.
- **Horyzont** Shorts are cut from the finished film: the vertical crop follows the brightest object, cards and animations are placed on a blurred background.
- **AEZAKMI** Shorts are rendered again from the source clips in 1080×1920, reusing the on-screen cards of the film.
- **Wyklipowane** Shorts pick one of several layouts (webcam over gameplay, face close-up, wide frame) depending on what is on screen.
- **Schedule.** One Short a day per channel at 18:00, plus a teaser before a premiere. A Short that YouTube fails to process is rebuilt for the same slot.

## Operations

- **Cost-aware routing.** Free tiers come first, with rotation between models and cooldowns. Writing runs on cloud credits and agent work on a flat subscription.
- **Budget guard.** Cloud spending is metered per month. A first threshold sends a warning, the second turns the most expensive model off and hands the writing to a cheaper one.
- `/health` exposes a fingerprint of the running code, so after a deploy it is clear whether the new container is live before anything is triggered.
- Manual controls:
  - `/redo?from_stage=`
  - `/rethumb`
  - `/reupload`
  - `/reschedule`
  - `/retry`
  - `/diag`, which checks API keys without revealing them
- Telegram messages:
  - new episode started
  - uploaded
  - rejected or failed
  - cloud budget warning
- A disk guard and automatic cleanup keep only the latest renders.
- Local development runs in **dry-run mode**: fake LLM and silent narrator, with real footage, real music and a real render, no API cost.

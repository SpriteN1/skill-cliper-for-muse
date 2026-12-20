---
name: skill-cliper-for-muse
description: Stream clipper for Muse — monitor livestreams (YouTube/Twitch/Kick), rank the strongest moments, saturation-check them, render transformative vertical 9:16 clips with word-synced captions and safe-zone packaging, write short human captions, and post spaced to Reels/Shorts/TikTok/X with verification after every post. Use when the user wants stream clips, Shorts/Reels from a VOD, a daily clip queue, or clip packaging for any destination.
---

# Skill Cliper for Muse

Turn a livestream or VOD into ready-to-post vertical clips. One work folder per stream; every step writes files there so work can stop and resume anywhere.

## Golden rules (locked)

1. **One strong clip over two mediocre ones.** Weak moment? Trash it, say why honestly.
2. **Transformative, never raw reuploads** (copyright/DMCA risk). Hook + captions + lower thirds + end card on every clip.
3. **Saturation-check before cutting.** Search the moment on the target platform first. If it's already everywhere, skip it — newest/under-clipped only.
4. **Max 3 clips per stream**, spaced, never bulk-posted. Rank the top 5 candidates, post at most 3.
5. **Approval-gated.** Show the caption before upload; never publish silently. A declined approval means nothing posted — don't retry unless asked.
6. **Verify after every post:** caption readback, thumbnail cover pictured in the grid (never left black), platform buttons (e.g. Stars) enabled. Uncertain write? Check the timeline for duplicates before any retry.
7. **Destination discipline.** Watermark, end card, opening title, caption, thumbnail, and follow CTA must all name the destination they are posted to. A mascot/brand mark for one brand never appears in another brand's clips.

## Workflow

### 1. Monitor
- Check each tracked streamer on a schedule (e.g. daily check + recheck every ~3h while live).
- Silent if nothing new. Report only fresh streams/moments.
- Clip only after the stream ends (or from a clearly finished segment).

### 2. Find candidates
Signals, strongest first: chat spikes, loudness peaks, replay heatmap, viewer-count jumps, interaction moments (streamer reacting to a person beats a solo stunt).
- Download per-section with `yt-dlp --no-check-certificate` (full VODs stall); transcribe candidate windows only.
- Rank top 5: self-contained moment, complete opening thought, a turn, ends on a line.
- Saturation-check each finalist on the destination platform before rendering.

### 3. Render — motion template v2 (locked)
Vertical 1080×1920, ~50s, one viral moment per clip:
- Kinetic hook in the first 2 seconds (stakes readable without context)
- Word-pop captions synced to **real word timestamps** (VTT / faster-whisper) — never proportional timing
- Lower thirds anchored to real spoken words
- Punch-in zoom on the turn; stat count-up when a number is the story
- Progress bar; animated FOLLOW end card; small clearly-visible watermark
- No map intro, no corner source credit (source goes in the end lower third), no mascot unless the brand owns one
- Safe zone (1920 tall): caption bottom **y=1360**, lower thirds **y=940**, watermark **y=220**; display font ~40px, active word pops to ~50px
- All on-video text must clear platform UI (profile name, caption block, right button column, search bar). QA with a platform UI overlay mock, not plain frames.

### 4. Split-screen format (facecam streamers)
- Whole centered facecam on top — tight crop, never cut or covered, no browser/chat sliver on the edges
- Screen/gameplay continuously below (B-roll if needed; never duplicate the face/chat below)
- Caption text in the bottom band below the screen panel
- Source credit as a **small semi-transparent pill centered on the seam** between panels — never big in frame middle
- No source-text strip

### 5. Captions (short + human)
Long template captions read as AI-made and kill engagement. Formula:
- Title/hook line (punchy, emoji ok for foreign audiences)
- 1 hook sentence
- 1 short comment question
- Short follow line — **except X, where captions carry NO follow/CTA line** (title + question + hashtags only, ≤280 chars unverified)
- Max ~5 hashtags. Vary wording like a real person; no synopsis paragraphs.

### 6. Post spaced, mirror smart
- Spaced cadence beats bulk: bulk posting cannibalizes later videos. Pages/TikTok: **1×/day** at the audience's prime time (e.g. 19:00 WIB for US/EU audiences, 21:00 WIB for Indonesian audiences). Streamer-clip profiles/YouTube/X may post more than once a day, spaced hours apart.
- **Mirror rule:** every clip posted to the main profile Reels also goes to YouTube Shorts with the same caption, max 3/day — unless the user explicitly excludes that clip. Never let a destination quietly go empty; surface a brand with no stock before the user finds it.
- Queue tools (e.g. Buffer free plan) for X when direct posting is blocked; never enter a credit card for a trial.
- Custom pictured thumbnail on every post where possible, installed **promptly after going live** and grid-verified — never batched for later, never left black.

### 7. QA before delivery
The user is not QC. Batch corrections into one re-render.
- Frame-check: captions synced, text inside safe zone, nothing clipped at edges, facecam whole, watermark correct for the destination
- Beat-sync cuts when music drives the edit (librosa; ≥90% of cuts within ±60ms of a beat)
- Lightweight preview for low-spec phones; deliver finished files one by one when asked

## Campaigns
- Read the campaign rules first; write them down before clipping.
- Never take a winning clipper's moment. Add the user's requested moment to your selection, never replace it.
- Track views against the campaign minimum; report honestly.

## Tools
- `ffmpeg`/`ffprobe`, `yt-dlp` (per-section downloads)
- faster-whisper for word timestamps; librosa for beat detection
- Remotion / Konva / anime.js for motion overlays; code-rendered video (no GPU assumed — chunked/sequential renders, conservative estimates)

See `references/` for moment selection, packaging, and posting checklists.

# Skill Cliper for Muse

A stream-clipper skill for [Muse](https://agent.meta.ai): turn long livestreams and VODs into ready-to-post vertical clips (9:16) for Facebook Reels, YouTube Shorts, TikTok, and X — with transformative editing, word-synced captions, safe-zone text placement, short human captions, and a strict quality bar.

Built from a real daily clipping workflow: monitor streamers, pick the one strong moment, package it per destination, post spaced, verify every readback.

## What's inside

- **`SKILL.md`** — the full skill: workflow, locked rules, formats, caption rules, QA gates.
- **`references/moment-selection.md`** — how to rank clip candidates and saturation-check before cutting.
- **`references/packaging.md`** — motion template, safe zones, watermark, thumbnails, end cards.
- **`references/posting.md`** — cadence, destination separation, mirror rule, verification checklist.

## Core principles

1. **One strong clip beats two mediocre ones.** If a moment is weak, trash it.
2. **Transformative, never raw reuploads.** Every clip gets a hook, captions, lower thirds, and an end card.
3. **Saturation-check first.** If everyone already clipped it, skip it — freshness wins.
4. **Destination discipline.** Each brand/platform gets its own packaging, watermark, and caption. Never cross-post the wrong package.
5. **Verify, don't assume.** Stars/button state, thumbnail cover in the grid, caption readback — check after every post.
6. **Approval-gated posting.** Show the caption, get the go-ahead, then post. No silent publishing.

## Install

Copy this folder into your Muse custom skills directory:

```bash
cp -r skill-cliper-for-muse ~/workspace/custom-skills/
```

Muse picks it up as the `skill-cliper-for-muse` skill.

## Requirements

- `ffmpeg` / `ffprobe` on PATH
- `yt-dlp` for VOD sections (download per-section; full VODs stall)
- Optional: faster-whisper for word-timestamp captions, librosa for beat-synced cuts

## License

MIT — use it, remix it, clip responsibly. Respect streamers' and platforms' copyright and reused-content rules; this skill is built to make transformative clips, not reuploads.

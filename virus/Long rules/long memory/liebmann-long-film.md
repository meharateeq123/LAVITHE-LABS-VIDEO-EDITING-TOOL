---
name: liebmann-long-film
description: swimming/output/liebmann-long - Johannes Liebmann 14:26.79 1500 WR long film; RENDERED 2026-11-04 (7:08 2K, no freezes, mean -31.8 dB) (Studio 3022); first film with the 20-type graphics set + gen.mjs variety check
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-04T08:49:18.758Z
---

**VO:** `tts-audio - 2026-11-04T114759.285.wav` (428.2s), 54 scenes. Hook music: Driving Ambition (0.045). The next film uses the next track in [[flick-hook-music-rotation]].

**Sources:**
- Er: Eurovision full final (crop [0.8,0.8,0.18,0.1]). Kept to ≤25% of runtime by mixing in other footage.
- Fk: Finke at Paris 2024.
- Sy: Sun Yang at London 2012.
- Pp: Pan Pacs 1500 (Sam Short).
- Fa, Pi: SwimSwam interviews with Finke and Pallister.
- Li: Liebmann interview in Stockholm.
- Ee: Stockholm fan-cam.
- Tk: a photo slideshow. Only 4 photos are clean, and they're hand-set in library.json.
- Rejected: German news report E86Xwl7LyAw (AI-made frames and subtitles), a reaction video, and a vertical interview.

**Traps:**
- Single-shot sources (Li, Ee) can't run back to back, so interleave them with other footage.
- The resolver can't find gaps between taken windows, so give it an exact free time.
- Wikimedia Commons is unreachable from this machine (TLS error). Face cards come from video frames.

**Graphics:**
- gen.mjs now handles the Gfx.tsx types: line, drop, timeline, check, chips, headline, ranks, stat, pie.
- gen.mjs prints a GFX TYPES count and warns when a cap is broken (see [[flick-graphics-variety]]).
- The user asked for a line graph in place of the race split panel.

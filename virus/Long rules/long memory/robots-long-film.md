---
name: robots-long-film
description: "output/robots-long - Robot Olympics truth film (WHRG 2026 Beijing), 4:52, built 2026-11-21 on the kharun-long pipeline with logo BLUR boxes; Studio 3096, not rendered"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-21T14:08:40.566Z
---

"The Robot Olympics JUST EXPOSED the Truth About Humanoid Robots". Built 2026-11-21 in `D:\flick\output\robots-long`. robots1-3 code is gone from disk and from git; only `D:\flick\robots\CLAUDE.md` (the robot rules) survives.

- **User asks:**
  - maximum relevance
  - EVERY logo blurred, including on Olympics clips
  - camera not too zoomed
  - very good motion graphics and hook
- **VO:** `Downloads\Music\tts-audio - 2026-11-21T172448.928.wav`, 291.6s (the WAV header is broken, so measure the length with ffmpeg). Whisper small on CPU took about 25 min, run as `python -m whisper`.
- **Pipeline:** the kharun-long pipeline: align (55 anchors), raw.txt, mkplan, plan, bake, gen.
  - bake.mjs gained a `BLUR` map: per-source [x,y,w,h] source-frame fractions.
  - The blur radius must use expressions, because small boxes break a fixed radius: `lr='min(22,min(w,h)/2-1)'`.
  - Measure logo positions on a frame with a 10% drawgrid; contact sheets mislead.
  - qc/bedgrid.mjs makes a 4-frame-per-bed QC grid.
- **Sources (dl.ps1):**
  - Tf: CN 100m final broadcast. Board 495.5s. Smoke at the barrier 476s. Robot 016 (Tiangong Ultra) close-up 418-422s.
  - Cn: CNBC-TV18 (crash, sparks, smoke, staff).
  - Fa, Na, Ap, Ju: falls, judges' table, stretcher.
  - Fv: HTWK 5v5 autonomous football.
  - Bx / Bf: boxing.
  - Mc: Virdyn mocap teleop.
  - Ws: WSJ 1X Neo. Avoid the 2:24 GET WATER overlay and the Ws74 CG heads.
  - Hd / Hm: hands.
  - Ar: AP WRC. Ar7 is a reporter talking head.
  - Bo: Bolt Berlin 2009.
- **Hook:** Hook10, 5 beats. Driving Ambition from 870 frames at 0.045. Board bed PREREF crop to the digits only.
- **Graphics:** 36 across 12 types. The Tiangong face card uses id/tiangong.jpg. "666 teams" has a single source, so it is not on screen.
- **Hook music rotation:** NEXT = Sports Highlights.

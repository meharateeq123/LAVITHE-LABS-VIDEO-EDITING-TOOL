---
name: dw50-long-film
description: "Douglass/Walsh 50 free 22.75 tie film (swimming/output/dw50-long) - RENDERED 2026-11-12 (2K, 5:56, 4 workers ~37 min, -31.8 dB); a stale render kept running after a kill - check render.ps1 driver PIDs and taskkill /T before restarting"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-12T15:04:49.278Z
---

"Kate Douglass & Gretchen Walsh JUST LIT UP FMC Natatorium on Fire! || The 50m Freestyle SHOWDOWN!" (the file name uses "-" in place of "||"). 5:56, 75 scenes, about 136 beats, 45 graphics in 17 types. Built on 2026-11-12 from the zhang-fly-long scripts.

- **Status:** the user said to show it in Studio first and to render only when they say so. Studio runs at localhost:3046.
- **VO:** Downloads\Music\tts-audio - 2026-11-12T130646.696.wav. It had no writer notes. Hook music: Sports Highlights.
- **Sources:** hardlinked from douglass-long (Df = the Westmont 50 free final, plus Dt/Di/Db) and walsh5 (U = Charlottesville 22.75, I = Walsh interview, B/Bw = Budapest 2024, Wa = Water Cube). I renamed walsh5's B3/B6 prefixes to Bx/By because the ids clashed.
- **Traps:**
  - Westmont broadcast clocks and straps need crop [0.76,0.76,0.12,0.04].
  - Df3 (18-24) has a reaction-time overlay.
  - Wt opens with a lane-name graphic.
  - Pf 25-35 is a start list; Pf13 is an NBC interview with logos.
  - Dp2 has a reaction-time overlay.
  - Nc has Ella Nelson and Kate Douglass straps.
  - Bw54 is a start list; Bw18 and Bw24 have WR straps.
  - Wa:140 is the curling hall.
  - Gi is a 9:16 video.
  - Gw/U/I are single-shot sources, so they can't be used back to back.

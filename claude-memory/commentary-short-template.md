---
name: commentary-short-template
description: User-approved 11-13 template for shorts that use race commentary - mcevoy2 is the reference; build every commentary short the same way
metadata:
  type: feedback
---

When a short should carry race commentary, the user said: "next time aisay hi bnani jismai commentary lagani hai". Build it the way `D:\flick\swimming\output\mcevoy2` (2026-11-13) is built.

1. **Opening clip, about 5-7.5s:** the winning moment, starting about 3s before the touch. Use the source's original broadcast commentary and end only after the commentator finishes the phrase. Never cut mid-word or mid-time, e.g. on "20.22".
2. **Quiet beat under the clip only:** a Mixkit track around 125-130 BPM ("K.O." 1183) at about 3 dB under the commentary. The user raised it twice from -12 dB. Fade it out at the end of the clip.
3. **Then our VO,** with no gap, over the athlete beds/stills and the Gfx5 graphics.
4. **Subtitles:** one word at a time, white bold uppercase with a black outline, centred on screen. Key words in green. Subtitle both the commentary and the VO.
5. **Graphics:** flag pins only on lanes verified from the broadcast, removed when the broadcast result pills appear. A race label bar at the bottom. Saturation about 1.25.
6. **Logos:** blur every sponsor/broadcast logo (OMEGA pill, banner rows, World Aquatics mark) with ffmpeg boxblur baked into the clip in source coordinates. Do not use CSS `backdrop-filter`.
7. **Before QC and render,** grep for a stray `from=` per [[studio-from-prop-trap]].

Music source: [[music-source-mixkit]]. Reference short: youtube.com/shorts/SCiU3OCakpk.

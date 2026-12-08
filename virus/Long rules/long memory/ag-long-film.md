---
name: ag-long-film
description: "Alexy vs Guiliano 100 free film (swimming/output/ag-long) - built 2026-11-14 with the NEW pool-timing-board graphics kit (components/Lane.tsx), Studio 3047, not rendered"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-14T14:16:36.105Z
---

"Jack Alexy vs. Chris Guiliano JUST Created a 100m Freestyle WAR! | 2026" (the file name uses "-" in place of "|"). 7:20, 89 scenes, 165 beats, 49 graphics in 15 types. Rendered 2026-11-14 at 2K with 4 workers (the session ended partway, so the render was restarted and the finished parts were skipped). No freezes; mean volume -31.4 dB.

- **New graphics look (user 2026-11-13):** "don't use the old motion graphics, I want something different" (puranai motion graphics n use krnai). The user chose the pool timing-board look.
  - The kit is components/Lane.tsx: LED dot-matrix amber digits on black scoreboard panels.
  - Graphic types: pboard, plane, pclock, psplit, ptouch, pdelta, pticker, pstamp, pheat, pcount, ppool, phist, pmath, pgap, pcard, plus PSlam for the hook.
  - Panels are drawn with CSS zoom 1.32. gen.mjs maps the p* types to the components.
  - Copy this kit for later films when a new look is wanted. See [[flick-graphics-variety]].
- **VO:** Downloads\Music\tts-audio - 2026-11-12T125707.458.wav. Whisper spells the names "alexey", "gileano"/"giliano" and "kornhev". Hook music: Driving Ambition.
- **Sources:** hardlinked from alexy-long. Every old source is overlay-heavy. The clean ALLOW stretches are in qc/mkplan.cjs:
  - Ch: reaction lists everywhere.
  - Ko: lane lists, plus the EQUALLED strap at 81-92.
  - Pz: speed labels and intro straps.
  - Pp: name strap at 64-75.
  - Ot: lane names on the water.
  - Gw: split lists and the Event box. Needs crop [0.62,0.62,0.19,0.2].
  - Ss: red question captions at 38-45, 64-71 and 134-142.
  - Po and Pr: avoid.
  - Wc:130 is a water park.

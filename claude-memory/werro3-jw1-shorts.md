---
name: werro3-jw1-shorts
description: "output/shorts/werro3 (Werro nightmare) + jw1 (Jefferson-Wooden rise) built 2026-10-28 on the werro2 template with ../mk.mjs, estimated timings, Studio 3017/3018, not rendered"
metadata:
  node_type: memory
  type: project
  originSessionId: 0552e3d8-85cb-4605-b4f5-e1bcdeba125a
  modified: 2026-10-28T18:35:26.623Z
---

Two Budapest Ultimate Championship shorts built in about 30 min on 2026-10-28. The user asked for "15 min". No VO yet, so words come from mk.mjs estimates and there is no audio except SFX.

**Pipeline:** `D:\flick\output\shorts\mk.mjs` reads `short.json` (script, dl, tail, beats {w, src, at, cx, s, cy}) and writes words.ts, timeline.ts (with BED_FROM) and footage.ts, then bakes the 9:16 bed-pool.
- Run it inside the short's folder: `node ..\mk.mjs [--list] [k3 ...]`.
- Never pipe it to `Select -First`: that kills the bake.

`FinalFilm.tsx` uses the werro2 Gfx (Slab, Stopwatch, Question). Each graphic uses `win(k)`, so it stays on its own bed.

**Sources used (don't reuse these windows in later shorts):**
- **werro3:** werro2/dl/O59z.mp4 (Day 1 extended highlights).
  - Clean windows used: 1017.0, 870.6, 852, 876.5, 906.8, 826, 712.75, 1007.5.
  - werro2 had already used 709, 808, 822, 912, 951, 988 and 1036.8.
- **jw1 (dl in jw1/dl):**
  - full100 = pzF2HH7VFXA (WA full 100m semis+final): used 1152.6, 899.6 (Alfred bib), 1146.35, 1024.6.
  - win100 = Ly0Gyu6ZSLs: used 5.2 and 10.6.
  - win200 = s4LUGlKrLf4: used 7.6 and 1.15.
  - day3 = VGEP4NM60-c was downloaded but not used.

**Traps:**
- WA highlights cross-dissolve between shots: the 1151-1152.5 and 1145.4-1146.3 windows show a ghost of the previous shot.
- In wide 800m shots Broeders-Bol and Hodgkinson fill the 9:16 crop, not Werro. Check that the crop actually shows the named athlete.

**Facts verified:**
- Werro: 1:55.88, Hodgkinson 1:56.26, Werro led from the gun, unbeaten outdoors in 2026, season best 1:53.70.
- Jefferson-Wooden: 10.62 beating Alfred and Richardson; 21.47 in the 200m.
- Richardson is never named on screen, because no shot proves her identity.

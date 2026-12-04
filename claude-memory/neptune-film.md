---
name: neptune-film
description: "Neptune maths film (D:\\Animated Math\\neptune) - observatory set, built 11-27 on draft timings, VO pending"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-27T10:30:26.062Z
---

"The Equation That Led Scientists to Neptune!" — built 2026-11-27 in D:\Animated Math\neptune (copy of fourier engine).
- Set: Observatory.tsx (mahogany desk, green leather, arched star windows); props in Neptune3D.tsx (Planet, Orrery, Telescope, StarChart/Eyepiece, Comet, SpiralGalaxy).
- 12 scenes, boards = 2 (from cue 2), 5, 8, 11. Timings are DRAFT (align/gen_draft.mjs, 3.1 w/s, ~8.4 min).
- When VO arrives: copy to public/vo/neptune.wav, whisper -> align/words.json + audio_end.txt, run fit_h10.py, set HAS_VO=true, QC, then render.cmd (out: render_neptune). Studio port 3064.
- remotion/node_modules is a JUNCTION to fourier's (7.3 GB) — never robocopy node_modules: it filled D: to 0 bytes once.
**Why:** disk full mid-copy cost time. **How to apply:** new maths projects: copy everything except node_modules, then mklink /J. See [[fourier-film]].

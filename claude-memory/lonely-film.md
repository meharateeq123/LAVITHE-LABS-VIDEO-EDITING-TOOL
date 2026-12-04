---
name: lonely-film
description: "Lonely Runner Conjecture film: D:\\Animated Math\\lonely (Remotion, copied from ramanujan), 17 scenes, built 2026-11-05 on estimated timings, waiting for VO"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-05T12:04:18.818Z
---

`D:\Animated Math\lonely\` is a copy of the [[ramanujan-film]] engine. The script lives in `align/script.txt` (it is the doc script written 11-05).

**Look:**
- 3D track scenes: 1–4, 9 (cube field) and 17 (ending crowd). Components: `Track.tsx`, `RaceStage.tsx`, `Lattice.tsx`, `Props.tsx`.
- Manim board scenes: 5–8 and 10–16. User asked on 11-05 for most of the later scenes to be Manim. The SVG kit is `Mani.tsx` (MTrack, MDot, MZones, MTape).

**When the VO lands:**
1. Copy it to `remotion/public/vo/lonely.wav` and `D:\Animated Math\vo\lonely_vo.wav`.
2. Run `align\run_transcribe.cmd`, then `fit_words_r.py`, then `gen_beats.py`.
3. Check whisper's first words match "Picture a round track".
4. Re-QC with `stills.ps1`.
5. Render with `render.mjs`.

**Facts kept in the film:** the 8, 9 and 10 runner proofs are 2025 computer-assisted preprints.

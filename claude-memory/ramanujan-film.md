---
name: ramanujan-film
description: "Rogers–Ramanujan / torus-knot film: D:\\Animated Math\\ramanujan, Studio 3020, 16 scenes, rendered 2026-11-04 (2K, 6:47, 2 workers)"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-04T09:35:42.293Z
---

`D:\Animated Math\ramanujan\` was copied from the bubbles engine ([[bubbles-film]]).

New pieces:
- `Rods.tsx` (Cuisenaire rods), `Board.tsx` (partition rows + tallies), `Knot.tsx` (torus knots), `Tiles.tsx`, `Desk.tsx`.
- `Hud.ManimBoard` + `Write`: equations on a black grid board ([[maths-equations-manim-board]]).
- `lib/parts.ts` lists and counts both sides of the identity; the counts are checked in code.

**VO trap:** the newest big wav in Downloads\Music on 11-04 (`tts-audio - 2026-11-04T114759.285.wav`) turned out to be a Bobby Finke swimming VO (only 67/1384 words matched). It was removed. When the real VO lands:
1. Copy it to `public/vo/ramanujan.wav` and `D:\Animated Math\vo\ramanujan_vo.wav`.
2. Run `align\run_transcribe.cmd`, then `fit_words_r.py`, then `gen_beats.py`.
3. Re-QC every scene.

**Check before fitting:** whisper's first words must match the script's first line.

**Rendered 2026-11-04** to D:\Animated Math\render_ramanujan\The Incredible Discovery That Reveals INFINITE Ramanujan Equations.mp4. The real VO was `tts-audio - 2026-11-03T164313.238.wav` (1301/1384 words matched). Studio 3020 was stopped to free RAM after a page crash.

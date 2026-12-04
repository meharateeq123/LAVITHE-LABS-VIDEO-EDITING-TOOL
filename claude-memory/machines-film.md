---
name: machines-film
description: "70-Year Journey (computers as math researchers) film: D:\\Animated Math\\machines, one continuous film (no scene cuts), 3D bench + Manim canvas; built 2026-11-07 on estimate timings, waiting for VO"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-07T12:56:16.829Z
---

`D:\Animated Math\machines\` is copied from [[lonely-film]]. Its architecture differs from the earlier films.

**One continuous film.** `src/film/Film.tsx` reads the absolute time `t`. There are no per-scene components; the `scene-NN` compositions are the same film started at that scene's frame.
- `film/plan.ts`:
  - `POS` (prop places on one bench)
  - `keys3d` (3D camera keys)
  - `BOARD` (board stretches)
  - `keysBoard` (board camera: hold/go between frames)
- `components/BoardWorld.tsx`: one huge Manim canvas. Frames sit at cells (i, j) of FW 2240 × FH 1280 (multiples of the 160 grid step, so the grid lines up with the slate texture).
- `film/Beats.tsx`: all board content.
- **3D ↔ board switch:** the 3D camera pushes full-frame into a `Slate` (grid texture), then a 0.28 s dissolve. This follows [[maths-camera-move-transitions]].
- **Props:** `components/Props3D.tsx`.

**Photos** (`public/img`, Wikimedia, licence in each card credit): russell, whitehead, simon, appel, hales, scholze, tao.
- Strassen and Haken: upload.wikimedia.org returned 429; retry later.
- No free photo on Wikipedia: Newell, Shaw, Hao Wang, Gonthier, McCune, Heule.
- Lookups: use node fetch via en.wikipedia.org. commons.wikimedia.org resets connections from this machine.

**When the VO lands:**
1. Copy it to `remotion/public/vo/machines.wav` and `D:\Animated Math\vo\machines_vo.wav`.
2. Set `HAS_VO = true` in `FinalFilm.tsx`.
3. Run transcribe, `fit_words_r.py`, `gen_beats.py`.
4. Check whisper's first words: "In 1956, a computer program".

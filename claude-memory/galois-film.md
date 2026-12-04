---
name: galois-film
description: "Galois documentary (D:\\Animated Math\\galois), einstein engine on one candle-lit bench + Manim board; built 2026-11-09 on estimated timings, waiting for VO"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-09T09:34:28.747Z
---

`D:\Animated Math\galois\` is a copy of [[einstein-film]], with node_modules junctioned to einstein's. Studio runs on port 3027. The title is "The 20-Year-Old Genius Who Changed Algebra Before His Death". The script is in `align/script.txt`, split into 20 scenes; every sentence is a cue.

**What is new in this film:**
- **Props:** `components/Desk3D.tsx` holds the 3D props.
  - Candle (point light).
  - Letter: the real scan `galois_letter.jpg`, revealed as it is written.
  - Note: "je n'ai pas le temps".
  - Quill and inkwell.
  - PistolCase.
  - OldBook (Legendre).
  - Tile, with `swapPath`: the front tile arcs over the top and the other one slides.
  - Memoir.
  - Banquet.
  - Crystal.
  - Rubik.
  - Octet and Padlock are defined in Film.tsx.
- **Slates:** they fade in only around their own board switch (`BOARD_SLATES` in plan.ts). On the 1832 desk a standing slate looked like a TV.
- **Board:** each board stretch has its own row of frames. Frames sit side by side, and a go lasts 1.7 s with a 0.8 zoom dip.
- **QC:** `remotion/qc.mjs <name> f:frames` renders final-film stills with one browser and tiles them into `qc/<name>.jpg`. It is much faster than stills.ps1.
- **Short 3D shots:** a 3D excursion shorter than about 6 s between a pull and the next push leaves almost no time on the subject. Keep such moments on the board instead. Scene 11 and the scene-20 tiles were moved to the board for this reason.
- **The old lab (the user liked this):** the user asked for an old lab with tables and the props on top. `components/Room.tsx` provides:
  - Separate turned-leg tables, each with its top at z = 0.
  - The plank floor, which is the Stage bench at `benchZ = FLOOR_Z` (-3.4).
  - A back wall with bookcases (instanced books), flasks, globes and moonlit windows.
  - Exposure is 0.7.
  - Keep the table clearcoat low, or the tops turn grey.
- **Photos:** all public domain except Cardano, which is a Wellcome image (CC BY 4.0).

- **VO:** `tts-audio (87)_2.wav` → `public/vo/galois.wav`, 494 s. 1599 of 1663 words matched. A full still QC was done on 11-09.
- **Camera guard in keys3d:** a push drops any view key that would land inside it, and keys that fall inside a pull are skipped, so cue gaps that shrink with the real VO can't make the camera bounce.
- **Status:** rendered 2026-11-09 (2K, 8:14, 671 MB) with 3 workers. The lab-heavy part 1 took 17 min; board-heavy parts took 2-7 min. CPU was at 100% while the GPU sat at 11%, so the lab is CPU-bound and more workers do not help. Make the next lab lighter.

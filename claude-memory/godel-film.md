---
name: godel-film
description: "Gödel incompleteness film (D:\\Animated Math\\godel): Vienna 1931 library set, hook built with draft timings, Studio 3061, VO pending"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-17T18:27:54.374Z
---

`D:\Animated Math\godel\` is a copy of the [[hilbert-film]] engine (node_modules junction to cantor's). Script: `D:\Animated Math\godel_script.txt` (~1300 words, under 10 min; also align\script_full.txt). 12 scene groups in align/gen_draft.mjs.

**Set (new on purpose, user: "har dafa aik hi lab nahi", match the topic):** components/Library.tsx (Floor parquet, ReadingDesk walnut + recessed green leather, BankerLamp, Shelves instanced books) and components/Godel3D.tsx (Doc, BookRun numbered books, RuleBook + ProofNet with unreachable gold crystal, Principia volumes, Converge paths). Hook has only 2 headings (VIENNA · 1931, CERTAINTY): user asked for less text in the hook.

**Status 2026-11-17:** the hook is built and QC'd with draft timings; the board (scenes 2-12) is still a stub. Studio runs from studio.cmd on port 3061.

**Downloads:** commons.wikimedia.org is unreachable from this PC (TLS reset), but en.wikipedia.org API + upload.wikimedia.org work, so `align\dl_godel.ps1` uses those. Gotcha: a PS script containing ö must be saved with a UTF-8 BOM. principia.png (54-43) got 429s, and HAVE/img() lives in have.ts (run align\gen_have.ps1).

**Why:** avoid the last film's mistakes: no glare (leather clearcoat 0, envMap 0.25), layered faces ≥6 mm apart, the camera must hold on the last prop before the slate push (T_SLATE waits for it).

**VO + full film 2026-11-18:** VO = tts-audio - 2026-11-18T000755.883.wav (377.5 s) -> public/vo/godel.wav (the two ~25 s files that day were Gödel SHORTS VO, not this film). Whisper on CUDA gave NaN: transcribe.py now uses fp16=False. All 12 scenes built (3D 1,3,5,8-9,11-12; board 2,4,6-7,10; pull-out slates in3/in5/in8/in11 near each station). Rendering via render.cmd -> D:\Animated Math\render_godel (8 parts, 2 workers).

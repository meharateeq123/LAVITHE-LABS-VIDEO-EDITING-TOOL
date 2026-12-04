---
name: artsmile1-artlift1-shorts
description: Artistic swimming shorts (smile underwater / impossible lift) built 2026-11-10 - first shorts with Gfx5 (no blur band, no cards), 2 Commons stills each; Studio 3044/3045, not rendered
metadata:
  type: project
---

Built 2026-11-10 in `D:\flick\swimming\output\artsmile1` and `artlift1`. Both have Studio open (3044/3045) and are **not rendered**.

**VO:** `Downloads\Music\tts-audio - 2026-11-10T140751.720.wav` is the smile short; `...140855.568.wav` is the lift short.

**Sources:** GY0VphFh9T0 (Paris 2024 "Grace in motion"), 43kZa7vA4Ic (2019 French Open underwater), 7yyYwzOwJnY (Paris team acrobatic), nmBzRYESDVQ (best of Paris). china1 sources were avoided.

**Stills:** from Commons via wikipedia.org:
- smile: carbonell.jpg (Ona Carbonell smiling), ukraine.jpg (Tokyo 2020)
- lift: grouplift.jpg (Mjlee317 throw), russia_free.jpg (Montreuil stack)
- unused in `img`: russia_combo.jpg, jiangsu.jpg

**Graphics:** `components/Gfx5.tsx` has Pop, Stack, Sweep, Arrow (labelAt) and Ask. There is no blur band and no cards, per [[shorts-no-blur-band-graphics]]. Copy this file for the next shorts.

**Traps:**
- `sheets.ps1` tiles sit about half a step late (a 9s step can be off by 4.5s), so verify windows with `D:\flick\surfing\laird2\probe.ps1`, which seeks exactly. Bakes start about 0.3s early, so check each bed's first and last frame.
- C: filled up: Remotion temp held 32 GB. With the user's OK, dirs older than 1 day were deleted. Run all Remotion work with `TEMP`/`TMP` set to `D:\flick\tmp`.

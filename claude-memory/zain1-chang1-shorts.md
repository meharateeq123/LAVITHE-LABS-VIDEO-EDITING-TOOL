---
name: zain1-chang1-shorts
description: Zain Ali (3 fly golds) + Chang Mohan (200 free/fly double) Dakar 2026 YOG shorts - rendered 2026-11-09, no images (none licensed), compositor-crash fix
metadata:
  type: project
---

These are in `D:\flick\swimming\output\zain1` and `chang1`. They were built from the [[laird2-slater2-shorts]] template (bake.mjs BEATS/STILLS, Gfx4) and rendered 2026-11-09.

**VO files:** `tts-audio (81)_2.wav` is Zain and `(82)_2.wav` is Chang. Files 90 and 91 belong to the maths session.

**Sources:**
- Olympics channel finals: N1kZy53hiqw (100 fly), BK3ubmzhc6o (50 fly), mx4KCrenJzo (200 fly), kuhvNYBHzCA (W 200 free), 61BLTnLD8PQ (W 200 fly).
- CGTN ome8d1Hqrnk, which is 720p only.

**Images:** neither athlete has a Wikipedia or Commons photo, so both shorts shipped with 0 images. The user did not like that; see [[shorts-min-2-images]].

**Render trap:** "Compositor error: No frame found at position N" hit random frames on every try. The beds themselves were fine. It was fixed by stopping the Studios, setting `$env:TEMP`/`TMP` to `D:\flick\tmp` (C: had 7 GB free), and running `--concurrency=1`.

**Slow-mo:** some beds look slow because they are broadcast replays in the source. The bake does not change speed.

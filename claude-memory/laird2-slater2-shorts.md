---
name: laird2-slater2-shorts
description: "Surfing lifestyle shorts laird2 + slater2 (2026-11-09) - built, Studio 3040/3041, not rendered; user asked 30% stills; commons.wikimedia.org blocked on this network"
metadata:
  node_type: memory
  type: project
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-11-09T09:23:47.830Z
---

Built 2026-11-09 in `D:\flick\surfing\laird2` and `D:\flick\surfing\slater2`. Both are copies of the swimming/moesha1 template plus a new `components/Gfx4.tsx` (Count, Trio). Bakes are in `bake.mjs` (BEATS + STILLS crops). QC scripts live in `laird2\`: `sheets.ps1`, `bedqc.ps1`, `stillqc.ps1`.

- **Stills:** the user asked for **30% stills** ("use 30 % images also"). This overrides the 20% ceiling in [[flick-image-usage-rules]] for these shorts. Each short has 3 Commons photos covering about 33% of runtime, each shown for 3s or less, with a credit line. Licences are in `img\licences.csv`.
- **Network:** `commons.wikimedia.org` is blocked here (connection reset), but `en/de/fr/pt.wikipedia.org` and `upload.wikimedia.org` work. Find files with `prop=images` on the athlete's Wikipedia pages and read licences via `prop=imageinfo&iiextmetadatafilter=...` on wikipedia.org. Space out upload downloads: rapid requests return 3 KB error pages.
- **Sources avoided:** the earlier laird1/slater1 sources (TaYDIL-NzL8, pYQQtxb8wv0, iZMMvl0bCRk, nvG6RSjYQRM, UgSRAPfltRQ, 65DQg5oY3ss).
- **Rejected sources:**
  - Qw7ueV9Z7-4 and u6zmblQX-dU: the Kelly $20M listing videos have captions burned in or are MLS screen recordings.
  - Low-res Laird Jaws clips.
- **Honest gaps:** no footage of the Gold Coast house exists. The Gold Coast lines use Kelly surfing D-Bah in May 2026 plus a drone shot, and the house is never labelled.
- **Seek trap:** contact-sheet times from `-ss` before `fps=1/N` are off by about 0.5s. Check the baked beds, not the sheets.

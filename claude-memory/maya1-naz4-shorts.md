---
name: maya1-naz4-shorts
description: "Surfing shorts maya1 (Maya Gabeira 73.5 ft record) + naz4 (Nazare wipeout & rescue), built 2026-11-19 from the laird2 template; Studio 3092/3093, not rendered"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-19T09:30:37.078Z
---

Both shorts are in `D:\flick\surfing\maya1` and `D:\flick\surfing\naz4`. Each is a copy of laird2 (full-screen 9:16, hard cuts, WordSubs), plus `components/GfxN.tsx` (LocationPin, HeightScale, RiskMeter from naz2). They were not rendered; the user renders on request.

- **VOs:** `Downloads\Music\tts-audio - 2026-11-19T120528.137.wav` (Maya, 19.32s) and `T120602.550.wav` (wipeout, 18.84s).
- **Whisper:** whisper on CUDA gave NaN logits this time. Run vo_words.py with `$env:CUDA_VISIBLE_DEVICES='-1'` (CPU).
- **maya1 sources:**
  - H17i_5-ebrc (Guinness record wave): avoid the captions at 52-72s
  - 1pyX7bohqn4 (lighthouse angle)
  - fTuqJE03aH4 (XXL angle)
  - uDI0XW_x12Q (Red Bull Return to Nazare): Maya on the pink board at 243.6s
  - 44ElZ_dqgMA (Maya and the Wave trailer)
- **maya1 stills:** the only licensed Maya photo is Commons "Maya Gabeira (14065821984).jpg" (CC BY 2.0, S Pakhrin). upload.wikimedia returned 429 all day, so the stills are frames: Red Bull beach at 56s and the trailer interview at 53.2s.
- **naz4 sources:**
  - a5HS9cQDGnw (4K wipeout + jet skis)
  - jzq1NvrtScc (Calado, cliff angle)
  - HqaqKPMGqR8 (SURFER wipeouts)
  - U4mtjcXv5l8 (FPV over the rescue)
- **naz4 stills:** none, because the script names no surfer.
- **Already used:** i68P82YUHJE was used in naz3. Rejected IJazR-7m1LA (overlays) and VpjGtZ3w-IE (zoom call).
- **Gfx3 change:** in naz4, Kinetic and Chain now take `mark` (default '?'). Both always add a question mark otherwise.

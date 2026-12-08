---
name: alexy-battle-long-film
description: "swimming/output/alexy-battle-long - 'JACK ALEXY JUST Set Up a HUGE Battle With Egor Kornev & Cameron McEvoy!' long film, started 2026-11-23 on the kharun-long pipeline"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-23T11:50:16.737Z
---

Started 2026-11-23. The user pasted the script and said "the vo is downloaded".

- **VO:** `Downloads\tts-audio - 2026-11-23T144851.149.wav` (7:37.8; it was in Downloads, not Downloads\Music). Copied to vo/ab.wav.
- **Pipeline:** copied from kharun-long. node_modules is a junction to kharun-long's.
- **Sources:**
  - Hardlinked from alexy-long (R, Ch, Cs, Ko, Ot, Bu, Gw, Ss, Pz, Po, Bd, Wc, Bj), mcevoy1 (Kf, Wb) and kharun-long (Lw, Np).
  - New downloads are in dl.ps1 (Mw, Mt, Mp, Cl, Mk, Wt, Bf, Gc, Gx, Nc, Gs).
- **Bf (Budapest 2024 100 free final, grJ6g3BbF2s) is no longer available** on YouTube. Bu (Budapest relay) stands in for it.
- **Built so far:**
  - align.mjs: 113 scenes. "xx" in an anchor is a number wildcard. Whisper splits "20.88" into two words, "20" and ".88".
  - qc/setplan.cjs writes ALLOW and RAW into plan.mjs.
  - gfx.mjs has about 75 graphics.
  - Hook10: 279 frames, cuts [0,77,146,214].
  - New crops in bake PRE: Mk/Cl/Mt/Mw/Mp/Gc.
  - Pp and Df were added from alexy-long, to take load off R and Ko.
  - Face photos: McEvoy is Mw at 48.6s (cropped), Caribe is Gc at 72s.
- **Status 2026-11-23:** built and QC'd. Studio is on port 3110. Port 3097 was already taken by another Studio. RENDERED 2026-11-23 with 4 workers: 7:37.8, 2560x1440, no freezes, mean -31.7 dB. Before the render, BLUR boxes were added to bake.mjs for every logo and overlay (user: 'logo hai usai blur krdo').
  - The user said "dont pick messy footages", so every bed was gridded (qc/bedgrid.mjs) and these were swapped out: name straps, start lists, results overlays, Cyrillic tables, presenters, the wrong swimmers (Morozov).
  - Extra sources: Ka (Kornev reactions only, 60-82s), Kb (Baku 50 back race, 1-21s), Wr (Tashkent recap, race clips only).
  - beds.json once got corrupted (it was all spaces). If bake crashes on JSON.parse, delete beds.json and re-run bake.
- **Hook music:** Sports Highlights. This film is next in the rotation after robots-long.
- **Disk:** D: had only 12.8 GB free at the start.

See [[alexy-long-film]], [[kharun-long-film]], [[mcevoy2-short]].

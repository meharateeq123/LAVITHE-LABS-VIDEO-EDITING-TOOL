---
name: mccarthy1-film
description: "swimming/output/mccarthy1 \"Katie McCarthy JUST Got a HUGE Opportunity at USA Swimming Trials!\" long film (2K, 6:48), built 2026-10-29; rules-heavy script, solo 1500 race sources, hard cuts + no SFX version of the xu1 pipeline"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T17:36:49.103Z
---

**v2 remake (2026-10-29, in Studio port 3017, not rendered yet).** Rebuilt under the new rules: [[flick-no-repeated-looking-clips]], [[flick-image-usage-rules]], [[flick-stills-athletes-only-no-reuse]], [[flick-framing-and-athlete-arrows]], [[flick-selective-slowmo]].
- **Race share:** R cut from 58% to 23%.
- **New footage sources:** Wa (WA women's 1500 final, Budapest 2022, crop [0.78,0.78,0.11,0.09]), Bd (Beijing drone), Mp (Minneapolis drone), Ec (Edina drone), Gh (Gophers hype; don't show a Minnesota swimmer's face on a "she" line), Gt (Georgia Tech pool).
- **Stills:** only three different gophersports photos of her (Ph27, Ph28, Nw), about 2%, placed in graphic-free scenes. The 26 Commons venue/city stills were dropped by the athletes-only rule.
- **Slow-mo:** 4 ramp beds ('!'). minterpolate crashes on this broadcast, so 30fps ramps are 0.85x→0.65x with no interpolation.
- **Arrows:** only on the finish wide (R19@1.7!); its rank graphic was removed so the two don't collide.
- **Tools:** `bake --check` prints source shares, stills %, first still, and ramps. v1 plan backed up as plan_v1.mjs. Commons fetch is commons.py (search via api.wikimedia.org, licences via en.wikipedia; commons.wikimedia.org resets on this network).

**Delivered 2026-10-28 (v1):** 6:48.15, 818 MB, no freezes.

**Render trap:** detached CIM-launched workers got Ctrl+C-killed mid-render. Re-running them as Claude background tasks worked, and four workers ran fine. When the main worker re-renders a part that has finished in the meantime, kill everything and concat by hand.

VO: `tts-audio - 2026-10-29T043800.368.wav` (408.12s). It has 77 scenes; scene 1 is Hook10 (ALONE, WESTMONT pin, name tag, empty lanes, psych sheet "HER.", 16:10.50 clock). The music is Driving Ambition from 0:29 at 0.04 ([[flick-hook-music-rotation]]: the next film gets Sports Highlights).

**Sources:**
- **R, the race:** `-GFOdTfxBUI`, USA Swimming's own upload. Lane 4 is alone the whole way.
  - 0-15s: her on the blocks.
  - 16-22s: the start with empty lanes.
  - 989-1013s: at the wall, face visible.
  - 1017s on: the empty pool.
  - Scene detection misses its dissolves; take shot times from the 10s sheets.
- **Same meet:**
  - Er: the men's 800 free, `qIZqXDWddyc`.
  - Df: the Day 1 finals, `Cnf9MAiyjXo`. Only Df2 (empty pool) and the USA promo shots Df3-42 are unique; everything else duplicates R/Er.
- **Places:**
  - Bj: the Beijing promo.
  - Wc: the Water Cube. xu1's shots were not reused. Wc10 has an "ETFE?" annotation and Wc15 is a water park.
  - Um: UMN drone footage. Um1/Um2 have title overlays.
  - Fa/Fb: the Freeman Aquatic Center.
  - Ed: an Edina drive. It has street-name captions, so crop the bottom.
  - Nc: the NCAA 1650 (`yR6bQnXuh-Q`). This is the fastest heat; McCarthy (11th) is NOT in it, so it's venue/event footage only.
- **Photos:**
  - `id/head.jpg`: the official gophersports.com roster headshot.
  - `id/news.jpg`: the Gophers 2026-10-27 underwater photo, used as the Nw push-in bed.

**Traps:**
- **Broadcast crop:** the name strip at the top-left and the clock/WR box at the bottom need crop [0.74,0.74,0.13,0.09]. 0.78/0.05 still showed "McCARTHY".
- **Short promo shots:** they're 1-1.5s, so gen reported "frames short" (frozen tails). Swap them for shots of 3s or more.
- **Unavailable sources:** HCrHK-style National Games mislabels; `kdo4-tI30-c` (FMC promo) and `_WeNEjIBTQE` are gone. The Westmont village video is a podium speech.
- **Pipeline changes:**
  - plan.mjs takes "R:209" refs (absolute source seconds) and resolves them via library.json.
  - The bake cap is 4.0s.
  - gen writes `hookBeds.ts`; TRANSITION_IN is all null; BedChain links use `kind={null}` (hard cuts); no Hit SFX.
- **VO:** Whisper heard "100 freestyle" for the 1000 free state record, so the graphic shows 1000 FREE.

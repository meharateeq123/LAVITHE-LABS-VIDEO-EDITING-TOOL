---
name: douglass-im-long-film
description: "Kate Douglass 200 IM WR Beijing 2026 long film (douglass-im-long), 12-01; sources, blur boxes, traps"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-12-01T15:50:35.754Z
---

D:\flick\swimming\output\douglass-im-long: "KATE DOUGLASS JUST REWROTE SWIMMING HISTORY!". VO is Downloads\tts-audio 2026-12-01T230022 (384.92s; the 561s file the same day was Kakeya's). 90 scenes, lochte pipeline plus westcol's chunk.cjs and resolver. RENDERED 12-01 with 3 workers: 6:24.95, no freezes, -31.6 dB.

- Beijing final footage is only Ky (CGTN, 26s: start, breaststroke, Yu at the wall, podium). Abu Dhabi 2021 (voI_0Etw7K8) would not download; Ch and Br failed.
- Sources: Ti (trials 200 IM SC) and Tf (100 free WR 49.64) as the backbone; Bi, Rf, Bk and Gf are sections of the World Aquatics "Every WR Budapest 2024" video (_AvUqfhQrgc, chapters); Yy (Pan Pacs 200 IM, Yu Yiting); Ax (Alex Walsh 200 IM).
- Rejected: Nc (NCAA, name straps everywhere), Ms (Singapore leader overlays), Bp (title cards). Bb only 26-66 (title card, lane names and DOUGLASS flag outside that). Gf from 13.
- Blur: USA Swimming bottom band [0,0.8,1,0.2] plus split table [0,0,0.36,0.22]; World Aquatics left panel, clock and corner bug.
- Trap: the copied gen.mjs and FinalFilm still played the previous film's VO (vo/lo.wav). Always grep for the old VO name after copying a pipeline.
- Music: Sports Highlights ([[flick-hook-music-rotation]]).

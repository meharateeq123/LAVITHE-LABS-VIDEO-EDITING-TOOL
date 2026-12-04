---
name: alexy-long-film
description: "swimming/output/alexy-long \"Jack Alexy JUST DESTROYED a World Record Nobody Expected!\" (44.64) long film, built 2026-10-31 on the v2 template; rendered 2K 2026-10-31 (5:56, no freezes), 2 render workers only (user)"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-31T11:50:04.422Z
---

VO: `tts-audio - 2026-10-31T154142.047.wav` (356.2s), 52 scenes. The hook is Hook10 (SINCE 2021, MATCHED 4 WEEKS AGO, Illinois pin, -0.20 + name tag, THE SECOND 50) with Driving Ambition (0.04, from 0:29); next film: Sports Highlights.

**Sources:**
- R: dvagx1fzcao, the USA Swimming WR race (race 3-60, wall 63-103, replay 106-137, interview 162-232, celebration 247-265). R is capped at about 21%.
- Same meet: Df (50 free, Dressel 1st / Alexy 2nd), Di (Dressel 100 IM), Gw (Guiliano 200 free).
- Old record: Ch (Chalmers, Kazan 2021) and Ko (Kornev equals it, Baku).
- Other footage:
  - Ot: 2024 Olympic Trials 100 free.
  - Bu: phone video of the Budapest relay WR, one long shot, so never two Bu beds back to back.
  - Pp / Pf / Pr: Pan Pacs 100 free, 50 free and relay.
  - Pz: Paris 100 free.
  - Po: Singapore 2025 100 free (Popovici 1st, Alexy 2nd).
  - Ss: SwimSwam close-up interview.
- Rejected: Gj (a game show, wrong tone).

**Face cards:**
- Official headshots: Alexy (calbears), Hobson (texassports), K. Smith (gatorzone; he really is blond with glasses).
- Commons: Dressel, Pan, Popovici.
- Footage frames: Guiliano (Gw:135), Chalmers (Ch:57), Kornev (Ko:79.5). Commons "egor vas-kornev" is the wrong person.

**Traps:**
- The prefix "P5" broke the parser, because prefixes must be letters only.
- PowerShell `Set-Content -Encoding utf8` adds a BOM, which breaks beds.json.
- The AUS flag as tricolor stripes reads as French, so use green-gold.
- Cards spoken about 1s apart overlap. Time them separately.
- GPU: the GTX 1650 driver is CUDA 11.4, too old for torch cu126 (installed). Whisper stays on CPU until the user updates the NVIDIA driver. Whisper "small" on CPU took about 40 min, "base" is about 4x faster.

Still QC: `remotion/stills.mjs <frames...>` bundles once and renders stills to qc/.

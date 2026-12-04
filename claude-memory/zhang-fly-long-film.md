---
name: zhang-fly-long-film
description: "Zhang Yufei 50 fly 25.41 film (swimming/output/zhang-fly-long) - built + 3 QC passes 2026-11-10, not rendered; source traps (Mc logos, J medal overlays, P straps, T overlays), C: full -> TEMP on D:"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-10T14:49:36.122Z
---

"Zhang Yufei JUST DESTROYED the 50m Butterfly With an EPIC 25.41!": 6:33, 77 scenes, 161 beats, 45 graphics in 18 types. Built on 2026-11-10 from the wellbrock-long scripts. Rendered 2026-11-10 (2K, 3 workers, ~56 min; no freezes, audio mean -31.7 dB).

- **VO:** Downloads\tts-audio (93)_2.wav. qc/cutvo.cjs removed the writer note "I want to be honest... I did not see the race footage".
- **Sources:** zhang12 dl hardlinked, plus its library.json. Usable ranges:
  - race.mp4 (R): Wu walkout 192-200, Zhang 222-251, Ikee blocks 252-262, race 297-311, reactions 324-358, replays 360-400. Name straps need crop [0.82,0.82,0.09,0.03].
  - podium.mp4 (P): Ikee 176-220.5, Wu 232-254, Zhang 262-306 / 318-335. The Ikee strap is at 221+, Zhang's at about 306-318.
  - Other sources:
    - V: ceremony crying
    - Mc: Zhang/Ikee hug; needs crop [0.66,0.66,0.19,0.11] for the Macao Daily logos
    - L, C: relay and ceremony
    - T: Tokyo 2020. Race overlays at 256/270/300+, result board at 440-460, name strap at about 780. Crop [0.8,0.8,0.08,0.08].
    - Hk: Hangzhou, Ikee with flowers at about 12-16; crop [0.76,0.76,0.08,0.06]
- **Traps:**
  - Jakarta jkt18 (J) has Japanese TV medal-tally overlays at 54-111. Use only 111-142.
  - nat25 (N) race shots have a bottom clock.
  - Cu has a CGTN strap.
  - In needs crop [0.8,0.8,0.1,0.02].
- **plan.mjs resolver change:** it now prints FAR (fallback more than 12s away) and NOFREE instead of silently grabbing a random shot. Copy this for the next film; silent fallbacks put Ikee's walkout under an "average speed" line.
- **C: drive filled up (0 MB)** with 4127 Remotion temp folders (32.7 GB) in %TEMP%. The user did not approve deleting them. Set `$env:TEMP=$env:TMP='D:\flick\tmp'` before any node/remotion command.

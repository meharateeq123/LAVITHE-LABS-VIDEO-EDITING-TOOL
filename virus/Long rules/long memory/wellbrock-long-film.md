---
name: wellbrock-long-film
description: Wellbrock Cancun 3km knockout film (swimming/output/wellbrock-long) - rendered 2026-11-08 (2K, 4 workers; workers died overnight - delete parts\*.tmp.mp4 and rerun all scripts); VO had script-writer notes cut out; no Cancun footage
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-07T20:59:38.586Z
---

Wellbrock beat Betlehem by 0.9s in the Cancun World Cup 3km knockout (7 Nov 2026). The film is 6:50, 78 scenes. The render was started on 2026-11-08 with 2 workers.

- **VO:** tts-audio (54).wav. The TTS read the writer's notes aloud ("results you gave me", "a correction I need to make", "I did not have access to the race footage"). qc/cutvo.cjs cuts them out and shifts the word times. Listen for this kind of line in every new VO.
- **Footage:** there was no Cancun footage. I used knockout broadcasts and labelled none of them as Cancun:
  - Ga: Golfo Aranci 2025
  - St: Setubal 2025
  - Ws, Wm, Wt: Singapore 2025
  - Ex: the explainer
  - Bb: Belgrade 2024 (Betlehem / Olivier)
  - Ol: Doha 2022
  - Wi: interview
  - Td: training film
- **Traps:**
  - Broadcast clocks need crop [0.8,0.8,0.19,0.1] (St needs [0.78,0.78,0.08,0.06]).
  - bake.mjs reuses already-baked beds, so after changing a crop run `--force` or delete those beds.
  - Ol has FINA lower thirds everywhere. Bb has an app ad at 32-40s. The Td coach shot has a name strap at 96-105s. The Wm opening has a picture-in-picture ID card.
  - Face photos are frames from the Ws podium and the Bb interviews.
- Hook music: Sports Highlights was used here. See [[flick-hook-music-rotation]].

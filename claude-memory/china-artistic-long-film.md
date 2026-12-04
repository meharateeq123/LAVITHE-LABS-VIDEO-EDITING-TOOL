---
name: china-artistic-long-film
description: "swimming/output/china-artistic-long - 'What Is China Hiding Behind Its Artistic Swimming DOMINANCE' long film; built 2026-11-06, Studio 3024, RENDERED 2026-11-06 (6:47 2K, no freezes, mean -31.8 dB)"
metadata:
  type: project
---

**VO:** `tts-audio (30).wav`. The TTS read the script tags [FACT] and [ANALYSIS] aloud ("Fact", "Alice's"), so 3 spots were cut with ffmpeg aselect and vo-words.json was shifted to match.

**Rule for every next script:** check pasted scripts for [TAG] markers. Ask the user to remove them before TTS, or cut them out after.

**Sources:** 23 (China + rivals).
- `Gd` is Russia winning in Xi'an.
- `Ca` is Canada team acrobatic in Pontevedra.
- No footage of Zhang Xiaohuan or Tarres, so they get name labels only.
- The Xu Huiyan face card uses the World Aquatics name card at Xu 6s.

**Bug found:** the `big` graphic with 3 lines crashes the render (BigType has only 2 ats).

**Music:** Driving Ambition from 0:29.

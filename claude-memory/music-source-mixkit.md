---
name: music-source-mixkit
description: Background music for shorts - Pixabay blocks scripts (403); Mixkit works (free licence, no credit); reference-style commentary shorts use a quiet beat ~12 dB under commentary
metadata:
  type: reference
---

**Pixabay Music:** `pixabay.com/music` returns 403 to scripts. The user's own Pixabay downloads land in `Downloads\Music` (e.g. `bombinsound-...-566571.mp3`).

**Mixkit:** scriptable and free under the Mixkit licence, no credit needed.
- Tag pages are `mixkit.co/free-stock-music/tag/<tag>/`.
- Files are at `assets.mixkit.co/music/<id>/<id>.mp3`.
- Candidates already downloaded to `D:\flick\tmp\music`: "K.O." 1183 (129 BPM, strongest beat), "Daredevil" 777 (129 BPM), "Sports Highlights" 989, "Trap Electro Vibes" 1091.

**Reference style (youtube.com/shorts/SCiU3OCakpk):**
- The commentary has a faint beat underneath at about 123 BPM.
- I can't listen to audio. I matched by tempo and beat strength with a numpy flux autocorrelation script (python without `-I`, because numpy is in user site).
- mcevoy2 (2026-11-13) uses "K.O." 7.0-12.4s at about 12 dB under the commentary, only under the 5s opening commentary clip.
- The user asked that the opening commentary clip be only 5s: 3s before the winning touch and 2s after, then our VO. Related: [[shorts-no-blur-band-graphics]]

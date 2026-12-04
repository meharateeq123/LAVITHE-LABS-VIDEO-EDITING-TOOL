---
name: yuzidi-life-long-film
description: "swimming/output/yuzidi-life-long \"The Silent Lifestyle of YU ZIDI Is INCREDIBLE!\" long film, built 2026-11-01 on the v2 template; Studio 3021, RENDERED 2026-11-02 (7:08, 2K, no freezes, mean -31.6 dB); plan.mjs has a hint resolver + ALLOW lists"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-02T15:39:05.457Z
---

VO: `tts-audio - 2026-11-02T180141.603.wav` (428.2s), 66 scenes. Hook10 shows a diary page with her quote typed in word by word, then WHO WRITES THAT?, then NOT AN ADULT. Music: Sports Highlights (0.035); next film: Driving Ambition.

**New plan.mjs resolver (reuse it):**
- A ref like "Pre:t" is a hint. The resolver picks the nearest free window: 4s for video, 2.9s for photos, 2.6s for a ramp.
- It never overlaps a window already taken, never reuses a photo shot, and never repeats the previous bed's shot.
- `ALLOW[pre]` lists verified stretches. Use it for sources that mix in other people (Ye Shiwen in CGTN, male teammates in the camp video, another swimmer's interview).
- A "*" suffix is a verified exception, e.g. Ye Shiwen's own swim on her line, or Wang Shun's cap on his line.
- A window cut short by ALLOW gets an explicit length "@offxlen", which bake.mjs reads.

**Sources:**
- CGTN: Cy (the Yu x Ye feature), Tc (China camp in Beijing; WANG SHUN cap at Tc 135.8-141.8), Nc (2026 nationals; 57-70 is Peng Xuwei, not Yu).
- Ct, CTi news: her childhood (first coach Li Chao, beginner class, 2021 Hebei youth meet). It has burned-in subtitles, so it needs a heavy crop [0.6,0.6,0.14,0.1].
- Hn: a montage, including Yu eating a meal at 148.
- WION, Sports Today and CBC are photo slideshows, counted as stills. The same agency photos repeat across them, so pick each photo once.
- 200 IM final video _WeNEjIBTQE was unavailable.

**Fact fix:** the script's "0.40 off McIntosh's WR" right after her 400 IM is really the 200 IM (2:06.10 vs 2:05.70), and the graphic shows the 200 IM.

**No photos:** Li Chao, Kang Jing, Ke Wenxi, Flanagan and Bergeron get name labels or attributed quotes instead of face cards.

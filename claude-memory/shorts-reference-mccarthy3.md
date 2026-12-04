---
name: shorts-reference-mccarthy3
description: "APPROVED template for every new short (user said 'yai short final hai, next shorts same tarah banana', 2026-10-29): swimming/output/mccarthy3 - full-screen clips, 5 distinct beds, 2 static athlete stills not back to back, 5 varied graphics on a blur band, word-for-word subs"
metadata:
  node_type: memory
  type: project
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-10-29T17:48:44.860Z
---

The user approved `D:\flick\swimming\output\mccarthy3` ("Katie McCarthy JUST Got a HUGE Opportunity at USA Swimming Trials") as the **final look. Build every next short the same way.** It was approved in Studio (port 3085); it is not rendered yet (render only when they say "render krdo", and ask 1080 or 2K).

**Recipe (copy the folder, change the VO, words, beds and graphics):**
- **Scaffold:** copy `mccarthy3/remotion` (not node_modules, bundle, bed-pool), add a junction to `D:\flick\output\shorts\sha5\remotion\node_modules`, and copy `bake.mjs` and `render.ps1` with the project name replaced. `vo_words.py` makes words.ts. Fix names, numbers and merged tokens by hand.
- **Beds:** full-screen 9:16 crops of 1080p sources, hard cuts, no zoom punch, no repeat of a clip or moment inside the short. Each bed is 3-4s (LEN in footage.ts). Verify every bed with 3-4 frames per bed; freezedetect all. If a broadcast name strip is on, crop the bottom (s 0.78, cy 0.40). Strong hook shot first, nothing venue-only.
- **Stills:** two athlete photos (the exact athlete, different photos, licence noted), each ~2.4s, about 20% of the duration, full-screen cover crop, held still (no pan or zoom), a small credit line, never back to back (a clip between them).
- **Graphics (Gfx3.tsx):** only on key facts: Name, Timer, Lanes, Versus, Chain, Kinetic, Banner. About 5 per 24s, a frosted-blur band at the top (y 0-530) so faces stay clear; leave other clips clean.
- **Subtitles:** WordSubs, one word at a time, yellow bold italic, bottom, word for word with script spelling.
- **Render:** `render.ps1` (bundle, render, volume +14.5 dB, alimiter, probe). It has `--scale=1.3333333333333333` for 2K (exactly that value; 1.3333333333 fails with a non-integer height). Drop the flag for native 1080. Output name is `<title>.mp4` without `: ? !`.

**Why:** it satisfies [[shorts-editing-rules-2026-10-29]], [[footage-quality-rules-2026-10-29]] and [[flick-image-usage-rules]] together.

**Known weaknesses to say honestly every time:** full-screen crops of a 16:9 source are soft; two stills are the official team photos with unverified licences; hook face may be turned away if the source has no better shot.

Related: [[shorts-delivered-log]], [[flick-render-commands]].

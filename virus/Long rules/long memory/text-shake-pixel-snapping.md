---
name: text-shake-pixel-snapping
description: "Maths films: text \"shakes\" because Chrome snaps HTML text to whole pixels under slow camera drift; tools/shake_qc.py finds it in a render"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-09T13:28:34.656Z
---

On 2026-11-09 the user said "buht ziada scenes mai text shake hora hai" about the Galois render. They asked for a QC that finds it, and said not to fix it yet.

**Cause (measured in the render):** text and photos on the Manim board do not move smoothly. Under the board camera's breathing zoom and slow glides, they sit still, then jump 1 px, about once a second. Tags projected from 3D (`Stage` Tags, positioned with left/top) do the same.

**What is not affected:**
- Top captions are rock-still once they are shown.
- 3D textures (canvas text on props) move smoothly.

**Tool:** `D:\Animated Math\tools\shake_qc.py <video> [--step 3 --win 3] [--at t1,t2]`.
- It splits each frame into tiles and runs phase correlation per tile per frame.
- A tile counts as shaking when it is mostly still but has 2 or more snaps of more than 0.45 px.
- It writes stills with the shaking tiles boxed, plus a list of stretches.
- **Known false alarm:** when a caption or card changes, the tool counts the change as a shake.
- Install `opencv-python-headless` if it is missing. Do not run it with `python -I`, because numpy lives in user site-packages.

**Fix, applied and verified 2026-11-09 in galois (copy these files for the next film):**
- **Board:** `plan.ts camBoard` has no breathing zoom (z = g(3)). The board is perfectly still between glides, and the glides are fast enough not to show snapping.
- **Grid:** BoardWorld draws the grid inside the moving layer, in world units, snapped to 160 px cells plus a 60 px y offset.
- **Tags:** Stage draws tags as three.js sprites (TagSprites, canvas text at 3x) instead of HTML.
- **Tried and failed:**
  - `will-change: transform` alone still snapped.
  - Adding `rotate(0.02deg)` made it worse (a sawtooth).
- **Result on test clips:** the board went from 5–10 shaking tiles to 0. A tag's frame-to-frame jerk dropped from 0.62 px to 0.24 px max.
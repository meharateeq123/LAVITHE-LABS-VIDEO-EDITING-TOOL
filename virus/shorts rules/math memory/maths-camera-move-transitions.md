---
name: maths-camera-move-transitions
description: "Maths films change scene only by camera movement (one continuous world), never hard cuts. This is the opposite of the sports-film hard-cut rule."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-07T11:29:11.680Z
---

In maths films, every change of scene or beat happens through a camera move. There are no hard cuts.

**Why:** on 2026-11-07 the user said "scenes change hotai hard cut ni hon gai, only camera movements hon gi". This applies to the maths films only. The sports and flick rule [[no-cut-transitions]] (plain hard cuts) does not apply here.

**How to apply:**
- **3D:** lay the props out on one long bench, as one world, and glide or whip-pan the camera from prop to prop.
- **3D → Manim:** push the camera into a board or screen object in the 3D scene until it fills the frame, then hand over to the full-screen Manim board.
- **Manim → Manim:** treat the board as one huge grid canvas with each beat at its own place on it. Pan or zoom the board camera between beats.
- **Hook:** fast beats use quick whip-pans or zooms instead of cuts. See [[maths-hook-fast-beats]].

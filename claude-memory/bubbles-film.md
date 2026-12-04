---
name: bubbles-film
description: "Soap-film / minimal-surfaces film (\"The Math Behind Nature's Most Beautiful Shapes\"): Remotion + three.js in D:\\Animated Math\\bubbles, Studio 3019, 26 scenes on the 6:17 VO, rendered 2026-11-01 (2K, ~3.2 min per 1500-frame part at 3 workers)"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-01T14:22:56.445Z
---

`D:\Animated Math\bubbles\` holds this film:
- `align\`: script, `words.json`, `fit_words_bubbles.py`, `gen_beats.py`.
- `remotion\`: node_modules is a junction to eddie1's.
- `stills.ps1`: QC sheets.

The VO is `public/vo/bubbles.wav` (from Downloads\Music `tts-audio - 2026-10-31T200704.100.wav`), 376.6 s, 11,318 frames.

**Look (the user asked for realistic, "koi galti na ho"):**
- Soap film = MeshPhysicalMaterial with iridescence (real thin-film colours, 260–900 nm), black-ish diffuse, drawn **additively**.
- A seamless swirled thickness map drifts slowly.
- Environment: the Polyhaven studio HDRI on a sphere, plus a big softbox behind the camera and an overhead softbox, baked once with PMREM `fromScene`.

**Traps:**
- Without the softboxes, a flat film facing the camera shows no colour.
- The thickness noise must be periodic in both axes, or seams show.
- Clamp additive output with `max(...,0)` in onBeforeCompile, or dark holes appear.
- Clipping planes are world-space: Cluster and DoubleBubble must not sit in a transformed group.
- Marching-tetrahedra triangles must be wound to the gradient (gyroid speckle bug).
- Many overlapping gyroid layers saturate to white: keep film level low or use a solid material.

**Exact maths used:**
- Catenoid necks (`lib/catenoid.ts`, limit 0.6627 ring-width).
- Double bubble: d² = r1² + r2² − r1r2, wall radius r1r2/(r2−r1).
- Symmetric triple bubble with 120° walls and a 109.47° vertex.
- Kelvin cell = BCC Voronoi; Weaire–Phelan = A15 Voronoi (`lib/voronoi.ts`). Face counts are read from the geometry.
- Enneper surface curvature circles.

**Photos:** credits are shown on the cards (CC BY-SA requires them). Frei Otto had no free photo, so a text panel is used.

**Rendered 2026-11-01** to D:\Animated Math\render_bubbles\The Math Behind Nature's Most Beautiful Shapes.mp4 (2560x1440, 6:17, 536 MB). Before rendering, the coins and spirals render intermediates were deleted with the user's OK to free D: space.

Related: [[coins-film]], [[remotion-for-maths-films]], [[maths-shorts-realistic-3d]].

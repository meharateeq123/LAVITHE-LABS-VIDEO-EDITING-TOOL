---
name: maths-shorts-realistic-3d
description: "Standing rule from 2026-10-28: maths Shorts must be built on real, lit 3D objects, not glowing flat diagrams on a black floor. The batch of ten built the old way flopped."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 965b55a1-c203-4287-bdb0-90beabfbb7a1
  modified: 2026-10-28T18:47:54.184Z
---

Every maths Short from now on is carried by **real 3D objects with real materials and real
lighting** — a potato with skin that catches a key light and drops a shadow, actual cars on an
actual road, actual coins. Not glowing outlines, flat `Patch` polygons and `Glow` polylines
floating on the near-black `BlackStage` floor.

**Why:** the user, 2026-10-28, on the ten paradox shorts delivered 10-26 (see
[[maths-shorts-batch-2026-10-26]]): *"hmari last short buht hi fazool thi views bhi ni ai agli dafa
sai realistic banna hai"*. Asked what "realistic" meant, they chose: real 3D objects with proper
lighting, instead of glowing flat lines and polygons on a black floor. All ten under-performed as a
group, so this is about the house look of that whole batch, not one bad short.

**How to apply:**
- Each short gets one **photoreal hero object** that is the subject, moving, with the camera on it —
  the same instinct as [[manimgl-no-simple-films]] ("every scene needs a moving 3D hero object"),
  but now the object has to *look real*, not just be 3D. The `seven` film's props
  ([[seven-film]]) are the nearest existing precedent; the glowing-diagram look of `nines` and
  `primes` is what was rejected.
- Real materials and real light: PBR surfaces, a key light plus fill, visible shadows and contact
  with the ground, reflections where the surface warrants it. A flat fill at 0.6 opacity is not a
  material.
- Prefer the **Remotion + three.js** pipeline ([[remotion-for-maths-films]]) for this, not ManimGL —
  it does PBR materials, HDRI environment lighting and shadows properly, which the ManimGL black
  stage does not.
- Abstract overlays (labels, arrows, the equation) stay, but demoted to **annotation over the real
  object**, never the main image. Numbers still go top of frame ([[maths-shorts-formulas-on-top]]).
- Everything already standing still holds: no dead opening ([[shorts-no-dead-opening]]), nothing
  overlapping or out of frame ([[manim-framing-and-overlap]]), compute the claim and assert it.

**Still unproven:** low views may also owe something to hooks, titles and topic choice, not only the
visual style. Worth reviewing those separately — but the look is what the user named, and the look
changes.

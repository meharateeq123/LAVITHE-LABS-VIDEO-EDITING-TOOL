---
name: einstein-film
description: "Einstein field equations film: D:\\Animated Math\\einstein, continuous film (machines engine), bench set + space set + Manim board, every sentence a cue; rendered 2026-11-08 (2K, 10:18, 4 workers OK)"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-08T16:16:01.182Z
---

`D:\Animated Math\einstein\` is copied from [[machines-film]] and uses the same continuous-film architecture.

**What is new:**
- **Every sentence is a cue.** `align/gen_beats.py` derives the cues from the sentence starts, so `c(scene, i)` is the i-th sentence. There is no hand-written cue list.
- **Two 3D sets.**
  - Bench: near x = 0. Ball drop, elevator, trampoline, lattice, LIGO (`Bench3D.tsx`).
  - Space: stations at x = 400–900, past the end of the bench. Black hole, Sun/Mercury/eclipse, warp grid, shapes, Earth/GPS/EHT, galaxies (`Space3D.tsx`).
  - When `cam.x > 200`, Film sets `bench = 0` (no fog), shows `Stars`, and turns DOF off.
  - Floating slates in space handle the switch to the board.
- **Photos:** in `public/img`, all public domain except the EHT images M87* and Sgr A* (CC BY 4.0): newton, einstein_young, einstein, grossmann, eddington, dyson, schwarzschild, friedmann, lemaitre, hubble, m87, sgra.
- **VO:** `tts-audio (75)_2.wav` → `public/vo/einstein.wav`.

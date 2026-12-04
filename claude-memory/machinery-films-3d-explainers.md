---
name: machinery-films-3d-explainers
description: "Machinery long films (robots, guns, cars, trucks) - explain how it works with realistic 3D (maths-film style), real clips for the rest"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-28T15:45:26.144Z
---

For long films about machinery (robots, guns, cars, trucks), the user wants the explanation parts done as 3D animation the way the animated maths films do it. Every other line stays on real clips as usual. Written up 2026-11-28 in D:\virus\Long rules\ROBOT_RULES.md.

**Why:** the user said (2026-11-28) "animated maths daikh lo, 3d use krna hai explanation k lia, baki clips hi jo hum lagatai hai", right after the engineai-long film, where the actuator, IMU and motion-capture lines were covered only by product clips and data cards.

**How to apply:**
- "How it works" lines (actuators, joints, IMU, balance, a gun's action, an engine) get a 5-12s Remotion + three.js beat. Story, event and person lines get real clips.
- The 3D must look realistic, with real materials, key and fill lights and shadows ([[maths-shorts-realistic-3d]]), one moving hero object per beat, and exploded or cut-away views.
- Camera: never still, slow, front-on, close, with a focus zoom on the named part ([[camera-never-still]], [[maths-camera-slow-no-empty]], [[focus-zoom-camera-rule]]).
- Labels with arrows on the spoken word, no overlap ([[manimgl-arrows-and-labels]], [[manim-framing-and-overlap]]). No subtitle captions.
- Render a still of every 3D beat before the final render.
- **Realistic means real GLB models** (user, 11-28: "3D is not realistic... card boards"). Use downloaded Sketchfab GLBs plus the maths HDRI. **If no GLB exists, build the model myself**; the user said "khud bna lo" about the Glock. Never use block primitives as the hero object.
- **No hard cuts inside 3D** (user, 11-28). When two 3D beats play back to back, the second starts on the first one's last camera and glides to its own close-up, keeping the same model state. In guns-long this is `chainCams` plus a global-frame camera drift, with Film passing `prev`.
- The 3D must show the thing the line is about. On guns-long, "no gas piston/op rod/buffer spring" was first shown on an AR-15 and flagged as wrong, because the line is about the pump shotgun.
- **APPROVED TEMPLATE (2026-11-28, user: "yahi chz good hogia"):** `D:\flick\output\engineai-long\remotion\src\Actuator3D.tsx`, composition `actuator-3d`. It is a 10s beat in @remotion/three:
  - a white robot leg in a dark studio, with RoomEnvironment reflections, a shadowed floor and fog for a soft horizon;
  - camera keyframes eased plus a breathing push;
  - an exploded actuator (housing, copper stator, magnet rotor, flange), with the coils glowing on "electric motors";
  - callouts drawn as HTML over the scene, projected through a matching PerspectiveCamera;
  - a heading that swaps text ("THE ACTUATOR" to "ROBOTIC MUSCLES").
  Copy this for future 3D beats. `remotion/actstills.mjs` renders its stills.

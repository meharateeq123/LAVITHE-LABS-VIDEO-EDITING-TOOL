---
name: shorts-technical-lines-3d
description: "In shorts, technical how-it-works lines are shown as a 3D ManimGL animation (user approved on atlasrun1), not real clips"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-11-28T14:12:10.096Z
---

When a short's VO explains how something works (actuators, motors, gearbox, joint control, sensors, balance, any internal mechanism), show that part as a full 3D animation instead of real clips.

**Why:** 2026-11-28, atlasrun1 line "The secret is powerful electric actuators, rapid joint control, and precise balance systems!" - the user asked for 3D like the earlier robot shorts, saw it, approved the render and said to remember this for every future short with this kind of technical content.

User repeated it the same day ("jab bhi script mai kahin technical baat ai tumnai 3d bnana hai") and had it saved as `D:\virus\shorts rules\ROBOT_SHORT_RULES.md` - keep that file updated with new robot-short rules.

**How to apply:**
- Follow `D:\Animated Math\manimgl\shorts\ROBOT_SHORTS_GUIDE.md` (robot_kit, BlackStage, camera pushes into the part; read-only there). Maths shorts are the quality bar for 3D.
- Working example: `D:\flick\swimming\output\atlasrun1\anim3d\atlas_anim.py` -> `remotion\public\bed-pool\anim3d.mp4`, timed to the VO words.
- No text inside the 3D render; keep the subject in y 150-1150 so the short's chips and subtitles stay below it. No speed lines ([[shorts-no-speed-lines]]).
- Related: [[robot-shorts-guide]].

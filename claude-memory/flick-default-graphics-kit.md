---
name: flick-default-graphics-kit
description: Swimming long films use the ORIGINAL graphics kit by default (face/stat/chips/headline/medals/drop/ladder/...); the ag-long timing-board kit (Lane.tsx) was a one-off
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-16T06:54:33.068Z
---

On 2026-11-16, for the Kharun film, the user said: "jo last vid mai motion graphics lagai thai wo ni laganai, jo hum starting sai lagatai arai wo walai laganai". That means: don't use the ag-long timing-board graphics, use the ones we've used from the start.

**Why:** the timing-board look in components/Lane.tsx was a one-off variation the user asked for on ag-long. The original kit is the house style.

**How to apply:**
- Build swimming long films with the original Gfx/Extra/Stamp/FaceCard types in gen.mjs, as in dw50-long and kharun-long.
- When copying from ag-long, also take Hook10.tsx from dw50-long, which has the white Slam and gold chip. ag-long's hook uses PSlam.
- Use the Lane kit or another new look only when the user asks for it.
- The variety caps in [[flick-graphics-variety]] still apply.

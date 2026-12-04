---
name: open-folder-after-render
description: "After every render finishes, open the output folder in Explorer with the final .mp4 selected"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-11-04T08:44:29.812Z
---

After a render completes, open its folder in Windows Explorer with the final file selected (`explorer.exe /select,"<file>"`), one window per rendered video.

**Why:** the user asked on 2026-11-04 ("folder open krdia krna render krk"). They want to find the finished video without searching.

**How to apply:** do it in the same turn the render log shows COMPLETE, before the final report. This applies to shorts and long films.

---
name: render-two-workers
description: "Render long films with exactly 2 workers (render.ps1 + render_w2.ps1); the user stops the 3rd/4th worker every time; check D: free space before a render"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-01T18:12:58.491Z
---

Run 2K renders with **2 workers**: render.ps1 runs forward from part 1, and render_w2.ps1 runs backward from the last part.

**Why:** on 2026-10-31 and 2026-11-01 the user cut 4 and 3 workers back to 2 ("only 2 workers chalo", "continu with two workers"). Once they briefly asked for 3, then went back to 2. More workers make the machine unusable for them.

**How to apply:**
- Start only render.ps1 and render_w2.ps1.
- Add a third only if the user asks in that session, and stop it if they say 2.
- Before rendering, check D: free space (Get-PSDrive D). The bundle, parts and final file need about 3 GB. On 2026-11-01 D: hit 0 GB (ENOSPC on the bundle copy). The parts/ and bundle/ folders of delivered films can be deleted.

Related: [[flick-render-commands]], [[nines-film]]

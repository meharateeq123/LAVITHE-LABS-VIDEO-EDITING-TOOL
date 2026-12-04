---
name: flick-no-repeated-looking-clips
description: "User (2026-10-29, on mccarthy1): too many clips repeated - unique timestamps are NOT enough; the same camera setup / same race again and again counts as repetition"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T16:51:25.340Z
---

User on mccarthy1: "buht ziada clips repeat hu thi, mainai smjhaya bhi tha k aisa ni krna hai". The film had passed my OVERLAP check: every window was a different timestamp. But 58% of the runtime was the one solo race (R), mostly the same wide lane-4 camera. Another 10% was the 800 free in the same pool. So about 68% of the film looked like the same shot over and over.

**Why:** the viewer judges by what the shot LOOKS like, not by its timestamp. The user already said this on yuzidi6 ("count shot setups, not timestamps").

**How to apply (every film):**
- **Cap any one source at about 25% of the runtime,** and any one camera setup (e.g. the wide side angle of the race) at about 8-10 beds in the whole film. Never put two beds of the same setup back to back.
- **Sum the source share before baking.** Add a per-prefix seconds table to `bake --check` and fix the plan if any source goes over the cap.
- **When footage of the subject is thin, widen the sourcing first:**
  - other meets of the same swimmer
  - their college meets and team videos
  - interviews
  - venue/city footage
  - after 2:00, licensed stills per [[flick-image-usage-rules]]

  Do this rather than stretching one race across the film. If it's still thin, tell the user before building, not after rendering.
- **Review the verify sheets for visual sameness,** not just for logos and faces.

Related: [[flick-long-film-clip-rules]], [[mccarthy1-film]], [[shot relevance|flick-shot-relevance]].

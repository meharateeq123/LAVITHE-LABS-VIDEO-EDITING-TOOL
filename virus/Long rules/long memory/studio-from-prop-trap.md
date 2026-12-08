---
name: studio-from-prop-trap
description: Remotion Studio writes a `from={N}` prop onto the root AbsoluteFill (timeline drag?) - it SHIFTS the whole film by N frames; grep before every render
metadata:
  type: feedback
---

Remotion Studio can write `from={N}` onto `<AbsoluteFill ...>` in `FinalFilm.tsx`, probably when someone drags on the Studio timeline. The source changes on disk without anyone typing it.

- In mcevoy2 (2026-11-13), `from={171}` shifted the whole film. Frames before 171 rendered blank, and frame 200 showed frame 29.
- The artsmile1 smile short was rendered with `from={-16}`. Its first 0.5s of content was cut and its last 0.5s is black. I had told the user this prop "has no effect", which was wrong.

**Why:** the prop survives into renders and silently shifts the timeline. Stills look "wrong" or blank.

**How to apply:**
- Before every still QC and every render, grep `FinalFilm.tsx` for `AbsoluteFill[^>]*from=` and remove any hit.
- If stills come out blank or show the wrong moment, check this first.
- Related: [[no-reedits-after-render]], [[artsmile1-artlift1-shorts]].

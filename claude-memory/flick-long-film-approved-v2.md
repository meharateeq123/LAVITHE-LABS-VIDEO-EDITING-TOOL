---
name: flick-long-film-approved-v2
description: "APPROVED long-film style (2026-10-29, mccarthy1 v2 in Studio): make every next long film like this"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T17:53:53.596Z
---

The user, on the mccarthy1 v2 Studio preview: "jaisi ya vid studio mai hai ok hai, ab istrah ki vid bnaya krni". This is now the template for long films.

**What it is:**
- **Hook:** the Hook10 hook.
- **Cuts:** plain hard cuts and 3-4s clips.
- **Source variety:**
  - no source over 25% and no repeated-looking setup
  - footage that fits each line: the race, the same meet, a comparable elite race, NCAA/college meets
  - place footage only when the VO names the place, never city/aerial filler under a rules line
- **Stills:** athletes only, each photo once, at most 20%, placement free. Plus the mandatory face card per named person.
- **Slow-mo:** about 4 end-of-clip ramps, on special moments only.
- **Arrows:** a tracking arrow and label only where the athlete is unclear and no graphic shares the bed.
- **Sound:** music only in the hook, no SFX.
- **Before render:** run the `bake --check` rule report.

**How to apply:** start new long films from `swimming/output/mccarthy1` (plan.mjs, bake.mjs, gen.mjs, mkphotos.mjs, commons.py, AthleteArrow.tsx). The user has one more fix pending for this film; apply it here and in the template.

Related: [[mccarthy1-film]], [[flick-no-repeated-looking-clips]], [[flick-stills-athletes-only-no-reuse]], [[flick-framing-and-athlete-arrows]], [[flick-selective-slowmo]].

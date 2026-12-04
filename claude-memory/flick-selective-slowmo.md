---
name: flick-selective-slowmo
description: "User rule (2026-10-29, long films + shorts): slow motion ONLY on special moments (start/dive, key turn, finish touch, celebration, reaction) and only on the END of the clip - ~2s normal then the last ~1s slowed with a smooth ramp; no blanket slow-mo, no ghosting"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T17:07:44.327Z
---

The user pasted this as a mandatory rule for both long films and shorts.

**The rule:**
- **Which clips:** only those with a moment worth it, such as a start, dive or jump, a key turn, the finish touch or line, a celebration, or an emotional reaction. That moment must be the one the VO is describing right then.
- **Inside a clip:** keep the start at normal speed. For a 3s clip, run about 2s at 1x, then a smooth ramp into moderate slow-mo (about 0.5x) for the final ~1s. No sudden speed jumps.
- **How often:** not on every clip, and not on routine, explanatory or transition footage. Don't make it predictable. Never break narration timing or stretch a clip to fit it.
- **Quality:** no frame-blend ghosting (`minterpolate mi_mode=blend` is out). Avoid heavy slow-mo on low-fps sources; 50/60fps sources slow cleanly.

**Why:** blanket slow-mo, or slowing whole clips (the old 0.8x chain stretch and the shorts' `speed` bake), feels sluggish. A ramp at the end adds drama only where it counts.

**How to apply:**
- In the long-film plan, mark a bed with `ramp` (e.g. `'R:989.0!'` or a RAMP set). bake.mjs builds it as 2s at 1x plus the next 0.5s of source at 0.5x (`setpts`, with a short ease), with no frame blending.
- gen.mjs must not further slow-stretch ramp beds or photo beds (cap at 1.0x).
- Use roughly 1 ramp per 40-60s of film, spread out, each on the exact moment the VO names.
- Shorts: same idea in their bake (`speed` per segment, not per whole bed).

Related: [[flick-framing-and-athlete-arrows]], [[flick-no-repeated-looking-clips]], [[clips-min-3s-graphic-matches-clip]].

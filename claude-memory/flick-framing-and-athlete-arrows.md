---
name: flick-framing-and-athlete-arrows
description: "User's STRICT rules (2026-10-29) for long films AND shorts: shot size fits the action (wide/medium/close/tracking/full-body, no random zoom-crops); a tracking arrow (+ small verified label) on the athlete being discussed whenever identification could be unclear; never on the wrong athlete"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T16:54:04.606Z
---

The user pasted these as mandatory rules for every long film and every short (2026-10-29).

**1. Framing fits the action. No random zooms or crops for drama.**

| Shot | When to use it |
|---|---|
| Wide | The whole race, several athletes, the pool or the track |
| Medium | One athlete with body and surroundings |
| Close-up | Only for a key expression, emotion or detail |
| Tracking | Moving athletes, followed naturally |
| Full-body | Whenever the action matters and the footage allows it |

- Never crop off a head, face, arms, legs or feet.
- 16:9 shots are composed for widescreen.
- 9:16 reframes keep the subject visible.

**2. A clear arrow on the athlete being discussed in race footage.**
- Place it near the body and pointing at it, never over the face or covering the action.
- Clean and contrasting, not oversized.
- Keyframe it so it follows the athlete when they or the camera move.
- Remove it when the athlete leaves the frame or it's no longer needed.
- Don't put one on every shot; use it where identification could be confusing.
- When comparing two athletes, use two distinguishable arrows or labels.

**3. A small label with the arrow when athletes look alike or are close together.**
- e.g. `NOAH LYLES`, `LANE 4`, `JAMAICA`, `WORLD RECORD HOLDER`.
- Verified facts only.
- Place it in free space, never over faces or action.

**4. The footage follows the story.**
- Introducing an athlete: show that athlete.
- The whole race: show a wide view.
- A key moment: use the clearest relevant shot.
- Switching athlete or event: change the footage and update the arrows/labels.
- Never a random close-up while the VO explains a race moment viewers need to see.

**5. QC before export, on every important race scene.**
- framing suits the action
- the athlete is clearly visible
- no body parts cropped by zoom
- each arrow is on the correct athlete and tracks them
- no arrow or label covers a face or the action
- names and lanes are verified
- wide shots wherever the full race matters

**FINAL RULE:** the viewer must never have to guess who the narration is talking about.

**Accuracy:**
- Identify the athlete from the lane (cross-checked with a start list or results graphic), the cap or suit, a bib or a broadcast lower third before placing an arrow or label.
- If you can't be sure, don't guess. Use a clearer shot or a verified label instead. See CLAUDE.md rule 6 "Never show the wrong person".

**How to apply in the pipeline:**
- Give the long-film plan a per-bed `arrow: {at: [[f, x, y], ...], label}` track, keyframed from a 4-fps sheet of that bed; keep shorts the same way.
- Have verify.mjs draw the arrow points on the sheet so they can be checked before render.
- Pick the shot size per line in plan.mjs rather than one default crop.
- The tight broadcast crop used on mccarthy1 (0.74) is acceptable only if no body part is cut. Wide-race beds should stay wide.

Related: [[flick-full-subject-in-frame]], [[flick-shot-relevance]], [[flick-no-repeated-looking-clips]], [[flick-image-usage-rules]].

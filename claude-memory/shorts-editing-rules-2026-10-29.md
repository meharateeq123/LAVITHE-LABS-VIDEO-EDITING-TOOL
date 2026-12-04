---
name: shorts-editing-rules-2026-10-29
description: "User's STRICT YouTube Shorts rules (2026-10-29): moderate zoom + full-body framing, powerful 1-3s hook, varied motion graphics, graphics never over a face, word-for-word clean subs, 10-point QC"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-10-29T16:52:15.451Z
---

The user pasted these as mandatory for every Short from 2026-10-29. They said the old style had too much zoom (bodies and faces cropped), weak openings and boring repeated graphics. These apply to **shorts only**; the stills rules in [[flick-image-usage-rules]] are for long films.

1. **Framing.** Moderate zoom only. Keep the face clear and the whole body in frame when the footage allows. Do not crop head, arms, legs or feet of an athlete in action. Close-ups only with a purpose (reaction, detail). If a clip is badly framed, pick a better clip rather than forcing a crop.
2. **Hook, first 1-3s.** Open on the most exciting visual of the story (finish, reaction, record, surprise) with a short readable hook that matches the VO. No logo, slow intro, empty screen or decorative transition. No misleading visuals.
3. **Graphics.** Varied and sport-relevant: kinetic typography on key words, animated times/records/rankings, speed or tracking lines, split-screen comparisons, arrows/circles/highlights, clean text reveals, data overlays. Not the same Slab/Stopwatch/Question every short; no random effects.
4. **Never cover a face.** Headlines, captions, arrows, numbers must sit in negative space, away from eyes/nose/mouth, and move or shrink if the person moves. Graphics support the footage, never block it.
5. **Entertaining.** Change the visual when the VO brings a new fact, person or action. Faster cuts on exciting moments, longer on key events; slow motion only for real impact; no shake, flashes or repetitive transitions.
6. **Subtitles.** Word for word with the VO, clean contrast font, inside the safe area, not over faces or key action, no bouncing or excess colour.
7. **QC before export:** opening interesting, subject framed, no extreme crops, faces uncovered, graphics modern and varied, text readable, visuals match the VO, pacing smooth, subs exact, polished start to end. Fix any failing shot before export.

**Why:** the user judged the earlier shorts (including the ones built in this pipeline) as average: too zoomed, graphics repetitive, weak openings.

**How to apply:**
- **Zoom:** the bake crop `s` of 0.7-0.8 from a 16:9 source gives a tight crop. Prefer s near 1.0 (full height) or the bake's 'fill' mode (whole 16:9 frame over a blurred copy) for wide and full-body shots, and use tight crops only for faces.
- **Graphics on top** ([[graphics-on-top]]) can sit on a head when the face is high in the frame. Check each graphic against the face position in that bed and move it to the empty side/bottom area if they collide.
- **Opening:** put the strongest shot in k1, not a neutral establishing shot.
- **Variety:** rotate graphics (comparison split, arrow/highlight, kinetic word) instead of Slab-Slab-Stopwatch-Question every time.
- **Report honestly** which checklist items were verified on frames and which were not.

Related: [[shorts-editing-rules-2026-10-12]], [[flick-full-subject-in-frame]], [[flick-shot-relevance]], [[subtitles-at-bottom]], [[flick-shorts-energy]].

**Corrections from the user on the first rebuild (mccarthy3, 2026-10-29):**
- **Full screen, not a boxed window.** A short must fill the 9:16 screen with the clip. A square/boxed window over a blurred background was rejected. Crop 9:16 full height (s about 0.78-1.0) and accept some softness; mention it.
- **No repetition.** Never show the same clip or moment twice in one short (the wall shot was used for the hook and the ending). Every bed is a different moment.
- **Stills count.** Shorts also get about 20% stills of the duration ([[flick-image-usage-rules]]).
- **Graphics.** A frosted-blur band at the top of the frame behind each graphic works (blurs only the top ~28%); keep faces below it. Gfx3.tsx in swimming/output/mccarthy3/remotion/src/components has the varied set (Name, Banner, Timer, Lanes, Versus, Chain, Kinetic).
- **Lower-thirds:** broadcast name strips sit at the bottom ~12% of the 16:9 source, so crop the bottom (s 0.78, cy 0.40) when they are on.
- **Stills are static.** A still fills the 9:16 screen and stays put: no pan, no zoom, no drift (the user rejected a pan that moved the photo back and forth). Pick the crop position so the athlete's face is in frame.
- **Stills are never back to back.** Two images must have at least one video clip between them (the user rejected two stills in a row, 2026-10-29).
- **Not every scene gets a motion graphic.** Use graphics only for the key facts (name, a time, a surprising number or question) and leave other clips clean. The 8 back-to-back graphics in mccarthy3 were rejected; it now has 5 in 24s.

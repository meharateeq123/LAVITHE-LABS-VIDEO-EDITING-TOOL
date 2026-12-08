---
name: guns-long-film
description: "5 SHTF guns before 2027 film (D:\\flick\\guns\\output\\guns-long) - first gun video; preview built 2026-11-15 without VO, Studio 3062"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-28T16:05:36.348Z
---

"Why These 5 SHTF Guns Are the Last Ones Worth Stockpiling Before 2027". The user asked for it on 2026-11-15 ("ye gun ki vid hai, buht achay clips dhoond k lagana"). This is the first non-swimming film since the swimming-only rule ([[answer-questions-dont-act]]), and the user asked for it directly.

- The user said to build it before the VO arrived ("vo k bagair hi vid bnao"). Timing is estimated in gen.mjs at 2.75 words/s.
  - When the VO arrives, write vo-lines.json as [{start}...] plus a total. gen.mjs then uses it and drops the PREVIEW caption.
- Slow internet (~250 KB/s):
  - Shots are picked from 360p proxies (proxy/) using contact sheets (sheets/).
  - Only the chosen windows are fetched in 1080p via dlhi.ps1, saved as sources/K_start.mp4.
  - gen.mjs uses a 1080p section when it exists and the proxy otherwise. Rerun it after the downloads finish.
- Shot notes and rejects are in shots.txt:
  - Rejected: Gk is AI-generated, Mo is vertical, Ea is letterboxed. The Sn GUN NEWS logo is cropped out.
  - Talking heads to avoid: Ah 40-58, Mb 226.
- New graphics kit: remotion/src/Guns.tsx, orange and gunmetal, 16 types.
- Hook music: Sports Highlights.
- 2026-11-28: added 13 3D explainer beats ([[machinery-films-3d-explainers]]) in remotion/src/Gun3D.tsx.
  - A plan shot `'3D:<name>'` becomes a bed with `three` set; gen.mjs skips window checks and Film.tsx renders `<Gun3D>`. Animation runs on u = frame/dur, so it re-times when the VO arrives.
  - Beats: rotary, trigger, parts922a/b, forged, pump, gasparts, striker, lowerA/B/C, gasA/B. That is about 14% of the runtime.
  - I dropped the old gfx on those lines (gauge, count, parts, chips, stamp, spec).
- On 11-28 the user said "3D is not realistic, card boards": the beats were rebuilt on REAL GLB models the user downloaded from Sketchfab, copied to D:\flick\guns\models and remotion/public/models. Models: ruger_1022_carbine, ak-47 (65 named parts), mossberg_590_mariner, ar-15 (named parts: Lower receiver, Bolt catch, Trigger, Bolt carrier...), shotgun_shells. Lighting is the HDRI studio_small_09 from the maths films.
  - ModelKit.tsx: useGLB, useFitted (longest axis to X, scale to len) and StudioEnv. **Trap:** ThreeCanvas does not redraw after an async load. Call `advance()` after the model lands, then continueRender, or the still comes out blank.
  - No Glock GLB exists, so the Glock is built from extruded profiles. The Mossberg fore-end is split from the furniture mesh by triangle x.
- **Mistake on 11-28:** I redid the first 30s with Sn (GUN NEWS), Sw/Sl (news reporters) and Fi (factory), all banned on 11-22 ([[guns-no-manufacturing]]). The user flagged the soft Sw shelf shot. Every swap is now Wa/Wb (Gun Warehouse) plus photos.
  - **Before any clip swap in this film, re-read guns-no-manufacturing.**
  - Good clean finds: Wa 306.5-309.5 is a crowded store with "9mm OUT OF STOCK" signs, Wa 539.0-541.4 is hands loading a magazine, Wa 1058 is bullets and brass on wood.
  - Wa 995: the bullet sits at the right edge, so the logo crop (origin 0% 100%) cuts it off. Don't use it.
- Wb 1080p sections had never finished downloading, so 10 beds played from 360p proxies. dlhi.ps1 was re-run on 11-28 (Wb_455 needed a manual retry). All real clips are now 1080p.

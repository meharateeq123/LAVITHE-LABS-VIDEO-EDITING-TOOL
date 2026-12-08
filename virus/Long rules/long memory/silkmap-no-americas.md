---
name: silkmap-no-americas
description: "SilkMap (the 'map' graphic in the swimming v2 template) has no land data for the Americas - a US map renders as a blank dark screen; use chips/headline instead or check a still first"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-05T12:26:28.634Z
---

On 2026-11-05 the Douglass film's QC stills showed that the scene 35 map (Pelham NY / Charlottesville) rendered as an empty dark screen with only the city labels. SilkMap uses silkGeo.ts, which only covers Europe, Asia and Africa. Beijing, Sweden and China render fine.

The Liebmann film (liebmann-long, delivered 2026-11-04) had an Irvine, California map in scene 36. That map was almost certainly blank in the delivered file. The user was told.

**Why:** a blank map beat looks broken, and nobody noticed because the Liebmann film had no still QC before render.

**How to apply:** never use `t: 'map'` for US, Canada or South America places in the swimming template. Use chips or a headline with the place name instead, or build a real US map component. Always render a still of every map beat. See [[no-reedits-after-render]] and [[map-animation-screen-time]].

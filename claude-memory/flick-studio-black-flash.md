---
name: flick-studio-black-flash
description: "A black flash at a clip change in Remotion Studio playback is the preview loading the next video, not a transition; check with a rendered still at the cut frame before touching code"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T17:40:46.766Z
---

On the mccarthy1 v2 preview (2026-10-29) the user saw "a black transition every time the clip changes" and asked for plain cuts.

The code already had plain cuts everywhere:
- TRANSITION_IN was all null.
- BedChain used `LinkTransition kind={null}`.
- Bed/Footage have no fade.

Rendered stills at the exact cut frames had normal brightness (YAVG about 65-127; black is about 16). The black comes from Studio's live preview mounting a new OffthreadVideo per link, which shows black until the clip decodes. It does not appear in the rendered mp4.

**How to apply:** when the user reports black between clips in Studio, measure the cut frames with `remotion still` + signalstats YAVG and show them the result. Offer a short rendered preview of a few cuts if they want to see it, rather than rewriting transitions. If the rendered frames are dark, then fix the code.

Related: [[no-cut-transitions]], [[flick-studio-blur-scrub-artifact]].

---
name: maths-board-text-qc
description: "Board text must never overlap plotted data/lines, and rotated text must not shake; user flagged both in the einstein film (2026-11-09)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-09T08:19:36.864Z
---

In the einstein film, two board mistakes slipped through. The user accepted that film as is, but neither mistake may happen in the next film.

**1. Labels overlapped the plot.** On the Hubble plot, the labels "farther → faster" and "expanding" sat on top of the dots and the red fit line. A stray ":" was also left under them.
- Place every label in empty board space: above or left of the data, or in a corner. Give it a margin from every line and dot.
- Check each label's box against each plot's path in a still at its final position.

**2. Rotated text shook.** The vertical axis label "size of the universe" (CSS rotate -90°) jittered while the board camera zoomed or panned. The cause is subpixel re-rasterising of rotated HTML text under the moving transform.
- Draw rotated or small text as SVG `<text>` inside the board SVG, or bake it into the canvas, so it moves with the board as one layer.
- Never rotate an HTML div of text on its own.
- Don't round a transform per frame in a way that makes it snap.

**Why:** both mistakes are visible to viewers and make the film look cheap. The user has a standing rule of no overlaps, right first time ([[manimgl-no-overlap-first-time]]).

**How to apply:** while building, check every board frame for overlap between labels and data. Scrub any zooming frame that has rotated text in Studio, or check two stills a few frames apart for jitter. Do this before saying a film is ready to render ([[no-reedits-after-render]]).

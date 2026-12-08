---
name: flick-graphics-variety
description: "Use the whole motion-graphics library (bar/line graphs, pie charts, timelines, comparisons, maps…) across a film, never one stamp style over and over"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-11-02T15:42:36.924Z
---

Don't build a film's graphics from one or two components. yuzidi10 (2026-10-03) used the same
RankStamp (big orange-outlined number + small label, e.g. "2:05.08 / 200 FLY — NO. 1") for almost
every fact. The user objected: "itnai zyada motion graphics hmarai pas hain… sarai use krnai — graph,
bar, pie chart, or jo bhi hain sab".

**Why:** the user likes graphics, but repeating one style looks cheap and monotonous. Earlier films
(e.g. long5 with 33 graphics) already built a big library of chart and graphic components.

**How to apply:** before wiring a film's graphics, inventory the existing components across all
flick projects (output/*/remotion/src/components, swimming/output/*/remotion/src/components). Then
match each fact to the graphic that fits its data shape:
- comparisons → bar chart or head-to-head
- progression → line graph or timeline
- share or split → pie or donut
- ranking → animated ranked list
- splits → split bars
- places → map pin
yuzidi10's final graphic set is the reference: `components/Gfx.tsx` (PieChart, LineGraph, Bars, Ring,
CheckList, Timeline, Chips, Headline, Ranks, Drop, Stat) built on top of DataViz/Elements, plus
IdCard, QuoteBar, KineticSequence. Copy that file into new films. Every graphic is window-driven
and its parts land on the VO word that names them (pie slices on each meet name, line-graph
points on each date). RingStat needs its value passed as a styled node, or the number doesn't render.
**Repeat offence (2026-11-02, yuzidi-life-long):** the user said "tum dubara sai aik hi motion graphics bar bar use kr rai ho, next film sai naho yai". That film's 52 graphics used only 7 types: 20 quote, 11 big, 7 rank, 7 ladder, 7 face, 2 bars and 2 map. Alexy and Mathias had the same problem, because the v2 template's gfx.mjs only has those few types.

**Hard caps from now on (long films):**
- At least 12 distinct graphic types per film. Bring in the yuzidi10 Gfx.tsx set (pie, line graph, ring, checklist, timeline, chips, drop, stat, head-to-head, splits) plus new ones when a fact needs them.
- No single type above about 15% of a film's graphics. Face cards are exempt, since there is one per named person.
- Quote graphic at most 5 per film; voice the other quotes over the face/footage with no graphic.
- The same type never in two consecutive graphics.
- Add a type-count report to `bake --check` (or `gen --check`) that fails when a cap is broken, and show the count in the build status before render.

Keep RankStamp to one or two moments. No graphic type should dominate a film, and the same
graphic should never appear twice in a row. Graphics still follow [[flick-graphic-exit-timing]]
and [[flick-shot-relevance]].

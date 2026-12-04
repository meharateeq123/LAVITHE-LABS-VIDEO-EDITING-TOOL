---
name: maths-shorts-page-realistic
description: "The written-page prop in the maths shorts must look like real paper, not a plastic slab with even blue bars"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 965b55a1-c203-4287-bdb0-90beabfbb7a1
  modified: 2026-11-25T09:53:18.141Z
---

The `Page` prop (`shorts/galois_kit.py`) looked fake on 2026-11-20: a flat cream
slab with a bevelled rim and eight identical blue bars, every line the same
length, weight and colour. The user's rule: **every short, wherever a document
appears, it has to look real** - not just the one that was on screen.

**Why:** real writing is ragged — a heading, uneven line ends, paragraph gaps,
ink that varies, a short last line. Even bars read as a loading placeholder,
and the glossy rim made the paper look like a plastic card.

**2026-11-25 update:** even the ragged-bar `Page` was called "khali page" again (Euclid short). Use `Manuscript` (geom_kit) from now on: real readable text in Times New Roman on parchment, heading + body + hand-drawn figure, written on line by line, camera close enough to read it. Never use the bar `Page` again. (Its bars also leaned the wrong way vs the sheet - fixed in Manuscript, not in Page.)

**How to apply:** keep lines uneven in length and weight, break them into
paragraphs, open with a heading and close with a short line or a signature;
keep the paper's gloss low so it does not shine. Same rule as
[[maths-shorts-realistic-3d]] — a prop has to read as the real object, not a
diagram of it. Used by every short that shows a letter, notes or a paper
([[godel-film]], Galois, Riemann, Lovelace, Euler shorts).

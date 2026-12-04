---
name: blur-only-where-logo-is
description: "Logo blur must be timed (only while the logo is on screen) and tight (only the logo area), never wide bands that stay"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-12-01T21:45:46.437Z
---

User (2026-12-02, after proshin-long): "logo gaib hojata phir bhi blur rhta hai... jaha logo hota srf waha blur kia kro, itni bari patia na aaye". Blurring logos is right, but in proshin the blur stayed after the logo disappeared, and the boxes were wide bands (full-width bottom strip, 0.36x0.22 corner panel).

**Why:** a blur box with no logo under it looks like a fault and wastes the frame.

**How to apply:**
- In bake.mjs, BLUR entries get optional time ranges in source seconds, e.g. [x,y,w,h,t0,t1]; use overlay enable='between(t,..)' relative to the bed window start.
- Measure each logo's on and off times on the shotgrid/bedgrid. Size the box to the logo plus a small margin, not a 10%-grid band.
- Prefer picking windows with no logo at all. Check in bedgrid QC that no blur box sits on clean footage.
- Related: [[flick-swimming-no-subtitle-clips]], [[proshin-long-film]].

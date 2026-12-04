---
name: shorts-no-whoosh-on-cuts
description: "Shorts - never put whoosh/swish SFX on cuts; user called it the background \"shain shain\" sound"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-11-27T14:54:24.924Z
---

No whoosh/swish sound effect on cuts in shorts. Only impact on slams, tick on counters, pop on graphic entries.

**Why:** 2026-11-27 the user heard the per-cut whoosh in batch-1127 as a background "shain shain" sound and asked to remove it ("wo ni lagana"). Same as the older rule in [[flick-shorts-energy]] (cuts stay silent), which agents had drifted from.

**How to apply:** when copying a base project (mcevoy3/mckeon1/wrbeijing1 FinalFilm.tsx), delete any `CUTS.map(... 'whoosh.wav' ...)` line. Also written in D:\virus\shorts rules\SHORT_RULES.md.

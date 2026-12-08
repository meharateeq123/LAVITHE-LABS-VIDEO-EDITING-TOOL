---
name: guns-no-manufacturing
description: "Gun videos - NO factory/manufacturing footage at all; clips in Gun Warehouse style (close-ups, hands, ammo boxes, range, store shelves)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-22T17:18:27.426Z
---

User 2026-11-22 (guns-long), pointing at Gun Warehouse video Ln0h9C9xLXw: "manufacturing ni dikhani bilkul, jaisi yai vid hai aisi clips lagani hain".

**Why:** the user wants the reference look: receiver/lever close-ups, hands cycling and loading, white-studio product shots, ammo boxes and rounds, range shooting, store shelves. Factory lines, machines and conveyors are out.

**How to apply:**
- In gun films, drop factory sources (S&B Fi/Fs, Glock Gf, Gk).
- Gun Warehouse ammo videos (Wa/Wb) are good, but they cut every 1-3 seconds. Check them second by second.
- Inside Wa/Wb, avoid the factory inserts, the NUMBER/caption overlays and the stock graphics (MARKET/TRADE).
- Their top-right channel logo is cropped out: CROP scale 1.12, origin 0% 100%.

2026-11-22 follow-up: the user wants a "buht clean video" and asked for images. Remove these too:
- news reporters with lower-third banners (Sl/Sw)
- the GUN NEWS source (Sn)
- talking hosts (Pg, Mb, Gt), blurry shots and empty-range shots

Where the photos come from:
- Wikimedia upload is HTTP 429 for this IP, and Pexels and Unsplash are blocked.
- **Openverse API works**: `api.openverse.org/v1/images/?q=..&source=flickr&license=by,by-sa,cc0,pdm`. Pause about 12s between calls and retry.
- Download the Flickr `_b.jpg` (1024px).
- img2clip.ps1 turns each photo into an 8s push-in over a blurred copy, saved as sources/O?_0.mp4. Credits are in img\credits.txt.
- Don't spoof a browser user agent: the classifier blocks it.

See [[guns-long-film]].

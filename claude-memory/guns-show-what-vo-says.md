---
name: guns-show-what-vo-says
description: "Gun films - every shot must show exactly what the line says; gun lines show that gun, never bullets as filler"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-22T17:24:00.042Z
---

User 2026-11-22 (guns-long): "jo script ma likha hai, jo bola ja raha hoga, wohi dikhana hai. 5 guns ki bat hui, tum bullets dikha rahe ho, aisa ni krna."

**Why:** the user noticed ammo shots filling lines that talk about the guns themselves (the five chosen guns, the AK "stock or grip", the price comparison).

**How to apply:**
- Read each line and ask: is it about a gun, about ammo or prices, or about the market or a store?
  - A line that names or describes a gun shows that exact gun.
  - Lines like "these five" and "back to the title" show the guns.
  - Ammo, rounds and boxes only go on lines about ammo, calibers or prices.
  - A caliber line shows that caliber (7.62x39 on the GF3 line, never a revolver or .38).
- Review with `node dump.cjs` (it prints line | shots) after every swap pass.

See [[guns-no-manufacturing]], [[flick-shot-relevance]].

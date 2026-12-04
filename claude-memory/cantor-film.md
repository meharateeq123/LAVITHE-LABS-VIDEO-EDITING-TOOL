---
name: cantor-film
description: "Cantor infinity film (D:\\Animated Math\\cantor), copy of the galois engine (lab room, shake fixes), 16 scenes; built 2026-11-13"
metadata:
  node_type: memory
  type: project
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-13T11:21:59.172Z
---

`D:\Animated Math\cantor\` is a copy of [[galois-film]]. It keeps the lab room, the no-breathing board, and sprite tags (see [[text-shake-pixel-snapping]]). The title is "The Shocking Discovery That Changed Infinity Forever". The script is the 8-minute narration, split into 16 scenes; every sentence is a cue.

**3D props:** `components/Cantor3D.tsx`.
- Chair, Pawn (with `walk`), and Thread (a red tube that grows).
- Hotel: 12 numbered doors. Guests do room n → n+1, then n → 2n, and blue pawns drop into the odd rooms.
- Lemniscate: a brass ∞ on a stand.
- Tower: glass slabs ℵ₀, 2^ℵ₀, ….

**Stations along x:**
- Hook: a row of tiles 1–16 running to the ∞.
- Chairs, at 20.
- The evens, tied by threads, at 31.6.
- Hotel, at 47.6.
- Tower, at 69.4.
- Last desk, at 80.6.

**Board:** row 3 is the long middle of the film: countable → ℵ₀ → integers → fraction zigzag grid → reals → diagonal (frame 7,3 holds through scenes 8–9) → continuum → lines → square → Dedekind → subsets.

**Photos:** all public domain: Cantor, Galileo, Dedekind, Kronecker, Hilbert, Turing, Gödel. Paul Cohen has no free photo, so his card is text only.

**VO:** `tts-audio - 2026-11-12T183655.339.wav` (510 s) → `public/vo/cantor.wav`.

**Status:** rendered 2026-11-13 (2K, 8:31, 392 MB) with 3 workers and TEMP on D:, in about 48 min.

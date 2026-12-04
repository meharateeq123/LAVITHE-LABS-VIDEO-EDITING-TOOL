---
name: robotbolt-long-film
description: "Robots faster than Usain Bolt long film (robotbolt-long), 12-02; Map3D globe, Robot3D run beats, timed blur, sources"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-12-01T22:26:52.523Z
---

D:\flick\output\robotbolt-long: "ROBOTS ARE NOW FASTER THAN USAIN BOLT - THIS IS ONLY THE BEGINNING!". The VO is Downloads\tts-audio 2026-12-02T142143 (411s, vo\rb.wav). 87 scenes. The pipeline is proshin-long's (setplan, chunk, resolver, bedgrid) plus westcol's Robot3D. Music: Sports Highlights at 0.035. RENDERED 12-02 (3 workers, 6:51, no freezes). QC traps: quotes text must not include its own quote marks (component adds them); Fl 24.3-27.3s has a Viral Press tag (timed blur); stat value DECATHLON overflows its box.

- NEW Map3D.tsx (`t:'map3d'`, stops[] with lat/lon/country): photoreal globe with a tilted landing, a 3D pin, a raised 3D arc and labels that never clamp. Built on the maths camera rules after the user said the last map was not good. Highlights for China and Germany were built with globe-builder. Test comps m3d-a/m3d-b come with m3dstills.mjs.
- NEW Robot3D beats `joints` (hip/knee/ankle motors, slow stride on a scrolling track) and `sprint` (trained program, balance upright). The old `balance` beat ends "BALANCE LOST", so never use it for "stays upright".
- bake.mjs BLUR boxes now take [x,y,w,h,t0,t1] (timed) and are tight ([[blur-only-where-logo-is]]). PRE crops are set for Yf (CCTV13 ticker) and Wx (burned subs).
- Sources: Xb (8.64 race, CCTV5+ bugs), Tx (crowd view of 8.86), Rt (Reuters 9.39 night + crash; text box 0-9.6), Fl (news.com.au crashes, extinguisher, stretcher), Bb, Ab, Hj (high jump), Cc, Xr (1500m, the backbone), Xh (X-Humanoid maker doc), Mm (MirrorMe 10 m/s), Uh/Ui (Unitree H1), Us (Superman), Ue/Ub (Bolt Berlin 2009), Sm/Sg (simulation), Yf (2025 Games), Wx (Wang Xingxing), Hn (Honor).
- Rejected: Vc (letterboxed inconsistently), Bl, Hk, Ml, Gf, Si. Cn, Np, Sk and Tu would not download.

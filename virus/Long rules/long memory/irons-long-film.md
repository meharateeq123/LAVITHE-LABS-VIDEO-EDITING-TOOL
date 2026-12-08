---
name: irons-long-film
description: "output/irons-long - 'Behind Andy Irons' Death: The HEARTBREAKING Story Lyndie Never Shared!' surfing long film, 2026-11-25, simplexity pipeline"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-25T10:13:42.098Z
---

Built 2026-11-25 in `D:\flick\output\irons-long` (copied from simplexity-long, node_modules junction to robots-long). VO = Downloads\tts-audio - 2026-11-25T133748.950.wav (410.04s) -> vo\ai.wav. 93 scenes (short scenes merged so clips stay 3s+). Hook = Sports Highlights (0.035).

- Whisper spells Lyndie "Lindy" and Encinitas "Incinitas" - gfx kw must use those tokens; on-screen text says LYNDIE.
- align.mjs lenient match trap: "he was a friend" matched "he was a husband" (3 of 4 tokens) - check printed scene texts after align.
- **Contact-sheet timestamps (fps=1/N tile) drift by seconds** - pick windows from `qc/shotgrid.mjs <prefix>` (one row per detected shot, 3 frames, id + a-b). Trailers (Tk = KBG teaser, Tg = KBG trailer) have fade cuts that scene-detect misses: only exact sub-windows allowed; Tk15 = Bruce Irons, Tk51 = Kelly crying (used only via '*').
- Good sources: St (Surfer tribute 5u0X3lhBHDY, letterbox, many name-strap interviews - ALLOW by shot id), Ni (Nalu Indo interview, pillarbox + text boxes top-right -> blur [0.3,0,0.7,0.38]), Li (Lyndie Inertia interview, logo after 415s), Bh (Billabong house tour w/ Lyndie + Axel, title card 6-16s), Mp (Hanalei paddle-out 2010), Ps (Pipe Masters Andy/Kelly closeups, "SHOWDOWN" text bottom), Tp (KBG premiere), Ka/En/Df/Dp/Pl location.
- Rejected: Ap (360p), Px (240p), Pz (Nalu vault watermark).

See [[simplexity-long-film]], [[flick-hook-music-rotation]].

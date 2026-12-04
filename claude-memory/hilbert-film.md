---
name: hilbert-film
description: Hilbert's 10th / OpenAI film (D:\Animated Math\hilbert): archive-hall set, hook built with draft timings, Studio 3061, VO pending
metadata:
  type: project
---

`D:\Animated Math\hilbert\` is a copy of [[cantor-film]]'s Remotion engine (node_modules is a junction to cantor's). The set is new on purpose, not the old lab: `components/Archive.tsx` (GreenTable, HallWall, Lamp) and `components/Hilbert3D.tsx` (ProblemSheet, Medal, ScoreCard, Framed, Tape).

**Status 2026-11-14:** the hook (script paragraphs 1-2, ~76 s) is built with DRAFT timings in `src/beats.ts` (one scene, estimated cues). Studio on port 3061. VO not given yet; once it arrives, run the whisper -> fit -> gen_beats pipeline and flip HAS_VO.

**Real documents:** Wikimedia 429s hard (rate limit). Got Hilbert, Fermat margin page, Wiles, Turing machine photo. Still missing: Robinson, Putnam, Davis, Matiyasevich, Fibonacci, Liber Abaci (background script `%TEMP%\dl_h10.ps1`, log `hilbert\dl.log`).

**Why:** user asked for a different look than the old lab and real documents wherever possible. Script: see scratchpad h10_script.txt (lost on cleanup; the final script is in chat).

**Trap:** PowerShell Get-Content/Set-Content turned the middle dot into mojibake; use [IO.File] with UTF8 ([[powershell-utf8-rewrite-trap]]).

**Update 2026-11-14:** the set was redesigned from archive hall to a premium research LAB (components/Lab.tsx: GlassTable, LabWall with equation glass panels, DeskLamp, Armillary, Holo; navy/teal/gold grade). Glass tops need softbox=0 and roughness ~0.34, or the key light blows out a white glare.

**Update 2026-11-15:** all 17 scenes built (draft timings from align/gen_draft.mjs, 15.2 min). 3D scenes 1,2,4,7,10,13,16,17; board stretches between. Camera-following lights (3), no per-lamp/panel lights. Board-cam needs hold() at the end of each stretch or glide drifts. Missing photos (church, davis, matiyasevich, fibonacci, sutherland) 429-blocked: placeholders; run align/gen_have.ps1 after downloads (Beats uses HAVE.includes). Next: VO -> whisper fit -> replace beats.ts, HAS_VO=true. Studio 3061.

**VO aligned 2026-11-15:** tts-audio - 2026-11-15T230201.252.wav (817.8 s) -> public/vo/hilbert.wav; align/fit_h10.py (difflib fit of script_scenes.json to words.json) wrote beats.ts (2213/2282 words matched, 17 scenes, film 13:38), HAS_VO=true. Not rendered yet; church/davis/matiyasevich photos still missing (429).

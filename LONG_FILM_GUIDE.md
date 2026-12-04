# How to make a long film (Flick pipeline)

Step-by-step workflow for 4–7 minute documentary films (swimming, robots, surfing, NASCAR).
The detailed rules live in `claude-memory/` — this file is the order of work.

## 0. Before starting
- Project folder: `D:\flick\swimming\output\<name>-long` (swimming) or `D:\flick\output\<name>-long` (others). Check it does not already exist and no other session is using it.
- Check free space on D: (a render needs ~3 GB).
- VO usually lands in `Downloads\Music` or `Downloads\tts-audio` with an ad-hoc name — copy to `vo\<x>.wav`.
- Clone the pipeline from the last finished film (align/shots/chunk/setplan/bake/gen/stills/render scripts). `remotion\node_modules` = junction, never copy.

## 1. VO → timing
1. `python -m whisper vo.wav --model small --word_timestamps True --device cpu`
2. `vo/towords.cjs` → word list.
3. `align.mjs` STARTS anchors (watch Whisper misspellings of names; numbers come as split tokens) → `cuts.json`. Scene 1 = 10 s hook.

## 2. Footage
- Download real footage only: 1080p+, no AV1, no Olympic Channel logo, no burned subtitles.
- `shots.mjs` → `library.json` → `chunk.cjs` (4 s windows).
- `qc/setplan.cjs`: ALLOW ranges per source (exclude title cards, name straps, scoreboards, wipes, other athletes), POOL per section, hints per scene.
- Rules: clip must match the line; clips 3–4 s; one source ≤25% share; never the same-looking clip back to back.
- `bake.mjs --check` then bake. BLUR boxes only where a logo is, timed to when it is on screen, tight.
- `qc/bedgrid.mjs` contact sheets → check every bed by eye, fix, rebake.

## 3. Graphics
- `gfx.mjs`: one graphic per scene max, anchored to a spoken word.
- Variety caps: 12+ types, no type >15%, never the same type twice in a row, quotes ≤5.
- Graphics sit on top of footage; exit ~1 s after they finish animating in.
- Maps = 3D globe (Map3D), 5–7 s beat over footage.
- Facts only from the script.

## 4. Hook (first 10 s)
- Boxed clip, word-timed cuts, name slam. Music-only, rotate track (check the NEXT track note).

## 5. Build + QC
- `gen.mjs` → scenes (it checks variety caps).
- `qc/qcframes.mjs` + `qc/stills.mjs` → look at every graphic/hook/map still yourself before rendering.

## 6. Render
- `render.ps1` (+ `render_w2/w3.ps1` workers), 300-frame parts, concat, then freeze check + audio check in `render.log`.
- No re-edits after render. Open folder with `explorer /select` on the final mp4.
- Write a project memory note.

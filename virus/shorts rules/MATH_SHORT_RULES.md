# MATH SHORT RULES

Every rule learned so far for maths Shorts (ManimGL, 9:16), in one place.
Last updated: 2026-12-04.

---

## 1. Workflow (every short)

1. **Check the folder is free.** Never touch another session's work (swimming / long-film folders and their VOs).
2. **Build** the scene: `<Title folder>\<xxx_s1>.py`, plus `script.txt` and `custom_config.yml`.
3. **Identify the VO by whisper transcription, never by filename.** VOs arrive in `Downloads` (sometimes `Downloads\Music`). Copy the VO in as `vo.wav` and write `words.json` (whisper word list `{"w","s","e"}`) so `Cues(folder)` times every beat to the spoken word.
4. **Framing check:** `..\_check_short.py <module>`. Worst fill must be **≤ 1.0**.
5. **Stills QC myself:** `stills.ps1` at several times, including *inside* every animated stretch, then a contact sheet. Look for empty floor, overlaps, cut-off labels and wrong glyphs.
6. **Render only after QC**, even when the user says "render". Use `render_vo4.ps1 -JobsFile jobs.json`; it renders, then muxes `vo.wav` with **loudnorm -14 LUFS**.
7. **Before rendering:** check D: free space. Use **2 workers**.
8. **After rendering:** check duration and audio, then **open the output folder** (`explorer /select,<file>`).
9. **No re-edits after render.** Do all checks before the render starts; afterwards only join.
10. A batch goes into **one folder** under `shorts\FINAL\<batch>`. Name each file after its title (Windows: no `?` or `!` in names).
11. Updates to the user: short, 1–2 lines per step.

## 2. Look and style

- **Objects are realistic; the environment stays the Manim BlackStage.** Real-looking props (globe, abacus, balance, tablets, papyrus, pyramids, telescope, compass, ruler, planets) stand on the usual dark glossy floor with its faded grid.
- **Every short has a real 3D hero object** that moves, with the camera on it. Flat glowing lines alone are rejected ("fazool"). Diagrams and labels are annotation over the real object.
- **Any document = real paper with real text.** Use `Manuscript` (geom_kit): a heading, uneven lines, paragraphs, a figure, written on line by line, and the camera close enough to read it. **Never** a blank page or bar placeholders ("khali page" was rejected twice).
- **Equations must actually appear** when the topic is mathematical, e.g. formula cards with the real equation. The user complained when Neptune had none.
- House palette (v2):
  - Background `#02050b`; glossy floor `#03091a`.
  - Grid `#1f3f78` that fades with distance (never a hard edge).
  - Blue = still to come; gold `#ffb42e` = the thing / done; cyan = answer; crimson `#ff4d6d` = wrong (use sparingly); white text.
  - Restrained glow, film grain 0.03, soft vignette.
- Final size **1080x1920**; drafts 540x960. Render natively, never upscale.

## 3. Never empty, never overlapping (hard rules)

- **Never a moment with only the empty floor or surface.** The next element arrives before the last one leaves, and something related to the spoken line is on screen every second.
- **No dead opening.** The subject is in shot from frame one, and a hook visual lands within 1 s.
- **No overlap anywhere:** label vs label, label vs headline, label vs object, card vs diagram. "Right the first time": the user should never have to screenshot an overlap.
- **Everything inside the frame.** No label half-cut at the edge. If an object is too big, fade it before the edge rather than let the frame slice it.
- **`subject_at(t)` must list the full extent of everything on screen**, labels and object tops included. The check only enforces what it is told.
- When markers show one at a time, the "which is showing" test must pick exactly one.
- Same-height labels under a row smear together. Show them one at a time, stack them, or alternate above and below.
- Cue trap: a cue phrase that also matches an earlier line fires two cards at once. Anchor it with the words that follow.

## 4. Text and labels

- Labels use the **`Callout` style** (geom_kit): bold text on a dark rounded pill with a coloured border and side bar, plus a leader line and tip to the object. It scales with frame height. (A Neptune label restyle is still owed.)
- `Word` for words placed in the world (`flat=True` lays the word on the floor; `rot` turns it along a curve).
- **Formulas, numbers and headlines go at the top of the 9:16 frame**, never in the bottom band where YouTube's UI sits. If a headline is up, the formula goes under it.
- Labels must face the camera (billboards) so they still read when the camera rises.
- Labels appear on the word the VO says.
- **Fonts and glyphs:**
  - Corbel / Times lack some glyphs (`⇒`, `÷`, `✓` turn into boxes). Use "so", `\frac` or `/` instead.
  - `\div` in TeX is broken; use `/`.
  - Consolas for grids, Nirmala UI for Devanagari, SimSun for Chinese.
  - Leading spaces are stripped from Text. To indent (e.g. calendar days), print greyed filler instead.

## 5. Camera

- **Never still:** a slow breathing push in and out plus a small drift.
- **Slow and smooth:** a move between two set-ups takes at least about 2.5 s. No snapping.
- **Front, not side:** theta is about 0, with the subject square to the viewer. Phi tilts (about 55–72°).
- **Keep close:** frame height about 12 or less. If two things need to share the shot, move them closer together rather than widen.
- **Focus Zoom:** on the word that names the key thing, ease in, hold, and ease out. Use 1–3 per short at most, with the subject and its label fully in frame while zoomed.
- **Rise when needed:** go overhead (phi about 20) only while a floor map or diagram is the point, then come back. Upright 3D subjects stay angled. Overhead Finish (end looking straight down) suits results laid on the floor.
- **Beat changes happen through camera moves, never hard cuts.**
- Framing gate: during a move between two different set-ups, return the view target. Pull-outs keep the close shot's subject.

## 6. Technical traps (ManimGL wgpu fork)

- Always set `$env:TEMP = $env:TMP = "D:\flick\tmp"`. Python: `D:\Animated Math\manimgl\.venv-gl\Scripts\`.
- **A TexturedSurface at opacity 0 still occludes** (it caused a black disc on the map). Park hidden textured objects off-stage (`Globe` and `MapBoard` park when level < 0.004).
- Globe: Earth texture with `LON0 = PI`. Egypt faces the lens at spin 1.03, the Middle East at about 1.15. MapBoard: Mercator ±82°.
- Flat fractal and grid tiles: use flat `Square` VMobjects, not 3D slabs.
- Text along a spiral: rotate each glyph along the curve with constant arc spacing.
- A broken pipe (Errno 22) during render: just re-run.
- PowerShell variables are case-insensitive (`$d` overwrites `$D`).
- Never rewrite source with `Get-Content | Set-Content` (it breaks UTF-8).

## 7. Script and content

- Each short makes **one real mathematical point** with a why, a mechanism or a checkable result. No plain anecdotes.
- Structure: hook (a question or surprise) → reasoning shown step by step → payoff line.
- **Compute the claim in code and assert it** (sieve primes, Euclid 30031 = 59 × 509, birthday 23 → 50.7%, map colouring, etc.). Never fake the maths.
- Length:
  - Standalone shorts: about 25–35 s, ending on the payoff (no CTA).
  - Shorts cut from a long film: about 20 s, ending with "Watch the full video on <topic> on the channel."
  - News shorts: end with "Subscribe to the channel for more videos."
- Audience: university and degree students.
- Robot shorts have their own rules: `ROBOT_SHORT_RULES.md` / `shorts\ROBOT_SHORTS_GUIDE.md`.

## 8. Kit (where things live)

- `D:\Animated Math\manimgl\shorts\`. Kit chain: `pyth_kit` → … → `geom_kit` (most props) → `fourier_kit` / `robot_kit`.
- **geom_kit props:**
  - Writing and labels: `Manuscript`, `Callout`, `Word`.
  - Euclid's tools: `Compass`, `Ruler`, `floor_arc`.
  - Ancient objects: `ClayTablet`, `Pyramid`, `Papyrus`.
  - Space: `Planet`, `orbit_pts`, `Telescope`, `Reticle`.
  - Other: `Abacus` / `Bead`, `Balance`, `Globe`, `MapBoard`.
- **Shorts Studio:** `shorts_studio.py` on `http://127.0.0.1:3090` (`POST /build/<folder>`). Restart it in the background when it is down.

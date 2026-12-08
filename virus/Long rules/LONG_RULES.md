# Long Video Rules

The rules we follow for every long YouTube documentary video (6–10 minutes, 16:9, voice-over driven). They come from feedback on 30+ finished films covering swimming, surfing, athletics, NASCAR and robots. Every rule here exists because a real video went wrong without it.

The pipeline is built on **Remotion** (React video), **ffmpeg**, **yt-dlp** and **Whisper**, but the editing rules apply to any editor.

---

## 1. The golden rules

1. **Show what the voice-over says.** If the VO names a person, that person is on screen. If it names a race, place or thing, show that race, place or thing. Never show "something close enough".
2. **The viewer must never have to guess** who or what the narration is about.
3. **Never show the same clip or the same photo twice** in one video. A crop, zoom or flip of the same photo counts as a repeat.
4. **Clips are 3–4 seconds long.** Never shorter than 3s, never longer than 4s.
5. **Clean footage only:** no channel logos, watermarks, burned-in subtitles (any language), or other people's name captions. Blur or crop them out, or pick another clip.
6. **Do all QC before rendering.** After the render starts, the only job left is joining the parts. No re-edit rounds.

---

## 2. Structure of a long video

| Part | Rule |
|---|---|
| **Hook (first ~8–10s)** | Uses the VO's own first sentence. Hard cuts on each phrase (every 0.7–2s). Sharp clip in a centred rounded box with the same clip blurred behind it. One kinetic text slam per beat, ending on the subject's **name**. Music only, no sound effects. |
| **Body** | One scene per sentence or idea, cut on the exact Whisper word times. Each scene is a chain of 3–4s clips. |
| **Ending** | A real moment (quote, sunset, final shot of the subject). Never a logo or title card. |

### Hook details
- Text stays **small**: a hero number of about 200px, an 80px word and a 40px label. **Text never covers a face.**
- Boxed clip: about x230 y150, 1460×822 in 1920 space, 4px white border, big shadow. The blurred copy behind is 40px blur and darkened.
- Background music sits about **11–12 dB under the VO**. Measure it with `ebur128`, never guess. Fade it out over the last 0.5s.
- **Rotate between two music tracks**, one per video, so back-to-back videos never share music.
- The hook only uses footage from the scenes it covers.

---

## 3. Footage rules

### Sourcing
- **Download the best quality:** 1080p or higher, and **h264/avc1 only**. AV1 is very slow to process.
  ```
  yt-dlp -f "bv*[height<=1080][vcodec^=avc1]/bv*[height<=1080][vcodec!^=av01]" --remux-video mp4 <url>
  ```
- **Do not add an fps filter** such as `[fps<=30]`. It silently drops you to 480p when the 1080p stream is 60fps.
- Probe every file right after downloading (`ffprobe`). Reject 240p/360p sources. Flag 720p sources honestly.
- Prefer official channels: event organisers, federations, the athlete's own channels, official film trailers.
- Avoid re-upload, reaction and compilation channels. They burn their own banners onto the footage.

### QC every source before use
- Make a **contact sheet** of the whole source, then a **per-shot grid**: one row per detected shot, with frames at start, middle and end, labelled with the shot id and its time range.
  - Contact-sheet timestamps (`fps=1/N` + `tile`) **drift by seconds**. Pick final windows from the per-shot grid.
  - Trailers use fades that scene-detection misses, so one "shot" can contain several cuts. Use exact sub-windows only.
- For every source, look at **all four edges** at full size for logos, channel bugs, event banners, score bugs and name lower-thirds.
- **Measure** each bug's position as a fraction of the frame and add a blur box or crop for that source. Don't guess: a first guess under-cropped twice.
- After blurring, **check a rendered still** of that source. Make the blur box a little bigger than the logo: a box sized exactly to the logo left the last letters ("AI") readable.
- Burned-in subtitles in any language mean **reject that range**.
- Letterbox or pillarbox sources get cropped to the real picture.

### Using footage
- **Allow-lists:** for each source, list only the time windows that are clean and relevant. Interviews with other people, title cards, end cards and name straps stay out.
- **No source over ~25%** of the runtime. **No single camera setup over ~8–10 clips.** Never two clips from the same setup back to back.
- If footage of the subject is thin, **widen the sourcing** (other events, interviews, team videos, tribute films) instead of stretching one video. If it's still thin, say so **before** building.
- **Never slice one recap video in order** (0–3s, 3–6s, 6–9s…). Pick a source and range per VO line.
- A clip must not hide a camera cut inside its 3–4s. Check several frames per clip.
- Run `freezedetect` on every baked clip. A clip with 1s+ frozen is a still photo in disguise.
- Check other films made from the same sources so you don't reuse the same ranges across videos.
- **No video-game footage** unless the line is about that exact game moment.

### Framing
- Never crop off a head, face, arms or feet. Leave headroom.
- Wide shots for whole races, medium for one person, close-ups only for emotion or detail.
- If a logo can't be removed without cutting the subject, pick a different moment.
- In race footage, add a small **tracking arrow + label** on the athlete only where it's unclear who they are. The arrow never covers the face or the action. Labels use verified facts only.

### Slow motion
- Only on special moments (start, finish, a big turn, a celebration), and only the one the VO is describing.
- For a 3s clip: about 2s at normal speed, then a smooth ramp to about 0.5x for the last ~1s.
- Roughly **one per 40–60 seconds**. No frame-blend ghosting.

---

## 4. Still photos

- **At most 20%** of the runtime (that's a ceiling, not a target). Each still stays **3s at most**.
- **Athletes or people only.** Never venues, flags, logos, trophies, maps, crowds or generic sports pictures.
- **Each photo once per video.** A crop, zoom, flip or recolour counts as a reuse.
- Stills don't pan or zoom. Never put two stills back to back; a video clip goes between them.
- Use licensed or free sources (Wikimedia Commons, official sites). Keep a licence log.
- Portrait photos in 16:9: fit to full height over a blurred copy of themselves. **Never centre-crop the face off.**
- A named person's photo goes **only under the line that names them.**

---

## 5. Motion graphics

### Variety (hard caps)
- **At least 12 different graphic types** per film.
- **No type above ~15%** of all graphics. Person cards don't count toward this.
- **Quote graphics: 5 at most** per film.
- **The same type never twice in a row.**
- Match the graphic to the shape of the data:

| Data | Graphic |
|---|---|
| Comparison | Bars, head-to-head |
| Progression over time | Line graph, timeline |
| Share or split | Pie, donut, waffle (e.g. "70–80% blocked") |
| Ranking | Ranked list |
| Before → after | Drop / arrow card |
| Place | Venue stamp, map pin |
| Big number | Stat, ring, rank stamp |
| List of names/things | Chips |
| Yes / no facts | Checklist |

### Person cards (mandatory)
- When a named person is **first introduced**, show a **box-style photo card**: big photo, first name light, surname bold, flag, and a short role line.
- The card is a **box with a large image, never a thin strip**.
- Take the photo from a clean close-up frame in the footage. Check the crop so the face is centred (adjust the `object-position`).

### Timing
- Every graphic lands on the **exact spoken word** (from Whisper word timestamps).
- **Exit timing:** when the last element finishes animating in, hold about **1 second**, then fade out over roughly the entrance time. Never let a card sit static until the scene ends.
- Graphics sit **on top** of the frame and never cover a face.
- Big graphics (cards, quotes) softly blur and dim the clip under them, about 7px blur and 22% dim. Small tags leave the action sharp.

### Less text
- Most lines get **no text at all**; the footage carries them.
- Add a graphic only for a real **person (card)** or a real **number/comparison (data card)**. Never a plain sentence repeating the VO.
- **Quotes** appear as a caption bottom-centre over a soft gradient. The clip under a quote stays sharp and bright, not blurred.
- Don't attach a label to a moving marker. Pin labels at fixed points so they never overlap.
- Maps only cover regions the map component supports. Render a still of every map beat to make sure it isn't blank.
- A map or globe gets about **5–7 seconds**, then hands over to real footage. It is never a whole scene.

---

## 6. Sound

- The VO is the main audio. Clips are **muted**.
- **Music only in the hook**, about 11–12 dB under the VO, faded out at the end. No sound effects on graphics.
- Plain **hard cuts** between clips, with no whip, glitch or flash transitions unless asked for.
- No subtitles on 16:9 long films unless asked for.

---

## 7. The pipeline (how a film gets built)

```
script.txt  ->  VO (wav)  ->  Whisper word timestamps  ->  scene cuts (align)
            ->  download sources (yt-dlp, h264)  ->  contact sheets + per-shot grids (QC)
            ->  scene-detect library  ->  shot plan (allow-lists + per-scene hints + topic fill)
            ->  bake 3-4s clips (crop + blur boxes)  ->  bed QC grids
            ->  graphics plan (word-anchored)  ->  generate Remotion scenes
            ->  stills QC  ->  chunked render  ->  join  ->  freeze + loudness check
```

1. **Whisper** the VO with word timestamps (`--word_timestamps True`). It runs on CPU if the GPU can't be used for it.
2. **Align:** each scene starts at the first word of an anchor phrase.
   - Watch for **lenient matches**: "he was a friend" matched "he was a husband". Always print each scene's first words and check them.
   - Merge scenes under ~2s into a neighbour so clips stay at 3s or more.
   - Whisper misspells names, e.g. "Lindy" for Lyndie or "Incinitas" for Encinitas. Graphic anchors must use Whisper's spelling, while on-screen text uses the correct one.
3. **Plan:** per scene, give 1–3 hints (`source:second`). A resolver finds the nearest free window inside the allow-list, never overlapping a window already used. A **fill pass** then tops up each scene from same-topic sources, with a per-source cap and skipping the previous scene's source.
   - Lock sensitive shots (another person's face, title cards) so the fill pass can't grab them by accident. Only allow them by explicit reference.
4. **Bake** every clip to its own 1920×1080 file with the source's crop and blur boxes applied.
5. **Bed QC grid:** for every clip in scene order, 4 frames each. Look for logos, captions, wrong person, cuts inside the clip, black frames and title cards. Fix, re-bake, check again.
6. **Graphics:** a single file maps scene → graphics anchored on a word. A checker enforces the variety caps and flags any anchor word that isn't heard.
7. **Stills QC:** render a still of the hook, every person card, every quote and the data graphics.
8. **Render:**
   - Bundle once, then render **chunks of 300 frames** from the bundle (never from source). Use workers going forward and backward so they resume after a crash.
   - Flags: `--gl=angle --concurrency=1 --timeout=180000 --offthreadvideo-cache-size-in-bytes=134217728`.
   - Join with `ffmpeg -f concat -safe 0 -auto_convert 0 -c copy`. Without `-auto_convert 0`, the join silently stops partway.
9. **Final checks:**
   - Check the duration with `ffprobe`. It must equal the VO length.
   - Run `freezedetect=n=-60dB:d=2` on the final file. A chunk can "succeed" and still contain a frozen stretch.
   - Run `volumedetect` for loudness.

### Machine tips (8GB RAM box)
- RAM is the bottleneck, not the GPU. Check free RAM before deciding a render is broken. Under ~1.5GB, renders can hang silently.
- Never kill `chrome.exe` by name; that also kills the user's own browser.
- Close Remotion Studio before a long render.
- Clear old Remotion temp folders before long renders, and check free disk space. A film needs about 3GB.
- Remotion Studio can silently write `from={N}` onto `FinalFilm.tsx` (for example when you drag the timeline). Grep for it before every render.
- Black flashes in the **Studio preview** between clips are a decode delay, not a bug. Check a rendered still before changing code.

---

## 8. QC checklist before every render

- [ ] Every clip shows what its line says (person, place, event).
- [ ] No clip or photo appears twice.
- [ ] Every clip is 3–4s, with no hidden camera cut and no freeze.
- [ ] No logos, watermarks, subtitles or other people's name captions.
- [ ] No source over 25%. No camera setup repeated back to back.
- [ ] Faces and bodies are fully in frame. Text never covers a face.
- [ ] Person card on the first mention of each named person, with the face centred.
- [ ] 12+ graphic types, none over 15%, at most 5 quotes, never the same type twice in a row.
- [ ] Graphics land on their words and fade out about 1s after finishing.
- [ ] Hook is about 8–10s, music only, ends on the name. Music track rotated from the last video.
- [ ] Stills rendered for the hook, cards, quotes and maps.
- [ ] VO length equals composition length.
- [ ] After render: duration check, freeze check, loudness check.

---

## 9. Honesty rules

- If the right footage **doesn't exist** (e.g. a private phone call, a hotel room, an autopsy), say so before building. Cover it with a graphic over neutral, relevant footage. Never fake it with footage of a different event.
- Facts on screen come **only from the script** or verified sources. If a name or number can't be confirmed, keep it in the VO only and leave it off the screen.
- Report what was not checked. Never claim a QC that wasn't done.

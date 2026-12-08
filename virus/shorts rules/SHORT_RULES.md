# Short Video Rules

See also: [SHORTS_MEMORY.md](SHORTS_MEMORY.md) (lessons and rejected things) and [ROBOT_SHORT_RULES.md](ROBOT_SHORT_RULES.md).

The rules we follow for every YouTube Short (9:16, 1080x1920, 30 fps, about 18–30 s, voice-over driven). They come from feedback on many finished shorts: swimming, athletics, surfing, NASCAR and robots. Where an older rule and a newer one disagree, the newer one is written here.

The sample in [`sample/`](sample/) is a finished short made with these rules.

---

## 1. The golden rules

1. **The viewer must enjoy it.** Fast, clear, exciting. Flat clip-cutting is not enough.
2. **Show what the voice-over says.** If the VO names a person, that person is on screen and verified (cap text, lower-third or video title). Never "someone who looks close".
3. **Clean work only.** No messy frames: no logos, watermarks, burned-in captions, broadcaster lower-thirds, black bars, cut-off heads or duplicated text.
4. **Never invent facts.** Every number, name and claim on screen comes from the script, or is verified from a source. Sensitive topics (doping, injuries, deaths) stay neutral and say only what the script says.
5. **Never reuse footage.** No clip twice in one short, and no source window already used in an earlier short.
6. **QC before render.** After the render, only small fixes; check the final mp4 once more.

---

## 2. Structure

| Part | Rule |
|---|---|
| **Hook (0–1.5 s)** | Open on the strongest moment (finish, celebration, reaction). A big slam word or number appears by ~0.2 s, placed away from the face. No logo, no slow intro, no empty or dark frame. |
| **Body** | A visual change every ~2–2.5 s: hard cut, push-in punch on a key word, or a quick flash/whip. Each new fact, person or action gets a new shot. |
| **One data/motion beat (~3 s)** | One satisfying animation built only from script facts: a counter, a calendar flip, a bar rising, a lane drawing in, an empty team slot "???", a glass-break "WR". |
| **Ending** | A question graphic (e.g. "WHO'S NEXT?"). Loop ending: the last ~0.7 s shows the opening shot again so the short replays smoothly. |

---

## 3. Footage

- **Real footage only:** races, training, ceremonies, interviews. **No photo-montage / Ken-Burns / slideshow videos, and never a frame-grab used as a still.**
- **Quality:** 1080p or higher, h264/avc1 (never AV1). Reject blurry, compressed, tilted phone footage, screen recordings and 480p. Flag any 720p clip in the report.
- **Framing:** full-screen 9:16 "fill" crop of the 16:9 source (keyframed pan to follow the person). **No letterbox, no blurred-fill background, no boxed window.** Subject at least ~40% of the frame height. Upscale no more than ~1.7x.
- **Faces:** never cut off a head or put a face on the frame edge. Text never covers a face.
- **Length:** beds of about 1.5–4 s. No two near-identical shots back to back. One source should not carry most of the short.
- **Logos and overlays:** first choose a window or crop where they are not visible. Only if unavoidable, use a soft feathered (Gaussian-masked) blur. **Never a hard flat blur box or smudge.**
- **Slow-mo:** only on the best ~0.5 s (the touch, the celebration).
- **Missing footage:** if the named event cannot be found clean, use fewer beds or other real footage of the same person, and say so honestly. Never pretend another race is the event.

---

### Technical lines: use 3D animation

**Robot shorts:** the full rule is in [ROBOT_SHORT_RULES.md](ROBOT_SHORT_RULES.md).

When the VO explains **how something works** (actuators, motors, gearboxes, joint control, sensors, balance, any internal mechanism), do not use ordinary clips. Show it as a realistic **3D animation**:

- Push the camera into the part being named, show a cutaway with its moving internals, then pull out to show it working on the whole machine.
- Time each action to the spoken words. Keep the camera gently moving.
- No text inside the 3D render. Keep the subject in the upper-middle of the frame so labels and subtitles sit below it.
- No logos or brand designs, and no speed lines.
- Robot shorts: ManimGL, following `D:\Animated Math\manimgl\shorts\ROBOT_SHORTS_GUIDE.md`.

---

## 4. Motion graphics

- **No speed lines / streak overlays** drawn over footage. They look like video damage and cover the subject.
- **Nothing in the corners.** No persistent HUD chip, no "FILE FOOTAGE" tag, nothing that sits on screen for the whole video. Every graphic appears, punches, and leaves.
- Graphics sit in the **centre or lower third**, in empty space (water, chest, background), never on a face.
- **Not always a card.** Prefer kinetic words, big numbers, arrows, rings, stamps straight on the footage with an outline/shadow. No frosted-blur band.
- **Use graphics only for key facts:** the hook, the name, the key number, the data beat, the question. Leave other shots clean.
- Text must stay fully inside the frame, including the overshoot of a pop-in animation (max width ~900 px).
- **No duplicates:** if a word is on screen as a punch or name chip, hide it from the subtitles at that moment.

---

## 5. Subtitles

- Every word of the VO, synced from Whisper word timings, with names spelled as in the script.
- 2–3-word chunks, lower third (about y = 1490 of 1920), white bold uppercase with a black outline. Key words yellow, and they punch (scale 1.0 → 1.12 → 1.0).
- Never over a face or the key action; hidden while a big graphic covers the same area.

---

## 6. Sound

- **VO at about -13 LUFS integrated**, true peak about -1 dBTP. Measure the final mp4 with ffmpeg `ebur128`.
- **No music bed** (unless the user asks for one).
- **Sparse SFX only:** impact on slams, a tick on counters. Keep them well under the VO.
- **No whoosh / swish sound on cuts.** Cuts stay silent.

---

## 7. Files and delivery

- File name = the title that came with the script (drop Windows-illegal characters `? : " / \ * < > |`).
- All shorts of one batch render into one folder (e.g. `batch-1127`), and that folder is opened after the render.
- Report after every short: path, duration, LUFS, footage sources (video ID + time window), and honest weak points.

---

## 8. Pipeline (Remotion + ffmpeg + Whisper + yt-dlp)

1. Copy the latest finished short project as the base (components, `bake.mjs`, `render.ps1`).
2. Identify the VO file by a quick Whisper transcript; build `words.ts` at 30 fps; timeline = VO + 0.6 s.
3. Download footage with yt-dlp (h264 itag, space calls 20–30 s apart; on a bot-block wait, never force it).
4. Bake beds with ffmpeg: 9:16 fill crops, keyframed pan, `eq` + light `unsharp`.
5. Build `FinalFilm.tsx`: beds, punches, data beat, subtitles, SFX, loop ending.
6. Check: no `from=` prop on the root `AbsoluteFill` (Remotion Studio can add one and shift the film), `tsc --noEmit` clean, no CSS `backdrop-filter` (renders blank).
7. Still QC: 10 frames covering the hook, every graphic, every bed type, subtitles and the ending. Fix everything messy.
8. Render, normalise loudness (`volume` + `alimiter`), run `freezedetect`, then check a contact sheet of the final mp4.

---

## 9. Pre-render checklist

- [ ] Hook is exciting by 0.2–1 s, no empty frame
- [ ] Every person named in the VO is on screen and verified
- [ ] All footage real, 1080p, sharp, full-screen 9:16, no letterbox
- [ ] No photo-montage, no frame-grab stills
- [ ] No logos, lower-thirds, captions or watermarks visible; no hard blur boxes
- [ ] No cut-off heads; no text on faces; text fully inside the frame
- [ ] No corner graphics; every graphic appears and leaves
- [ ] One data/motion beat from script facts only; no invented numbers
- [ ] Subtitles complete, correctly spelled, no duplicate words with punches
- [ ] No repeated clip; no window reused from an earlier short
- [ ] Question graphic + loop ending
- [ ] About -13 LUFS, no freeze, no black frames

# Shorts Memory

Lessons we learned the hard way while making Shorts. Read this together with [SHORT_RULES.md](SHORT_RULES.md) and, for robots, [ROBOT_SHORT_RULES.md](ROBOT_SHORT_RULES.md). Every line exists because a real short went wrong.

---

## 1. What the user rejected (never do this again)

| Date | What went wrong | The rule now |
|---|---|---|
| 2026-11-22 | Photo-montage clips used as "photos"; frame-grabs presented as stills | Real footage only. No montages, no frame-grabs as stills. |
| 2026-11-23 | A HUD chip and "FILE FOOTAGE" tag stayed in the corner for the whole video | No persistent corner graphics. Graphics appear, punch and leave. |
| 2026-11-23 | Hard flat blur boxes over logos looked like smudges | Choose a window or crop without the logo; otherwise a soft feathered blur. |
| 2026-11-27 | A "whoosh" sound on every cut (the "shain shain" noise) | No whoosh. Impact on slams and a tick on counters only. |
| 2026-11-28 | Speed lines drawn over a running robot looked like video damage | No speed lines or streaks over footage. |
| 2026-12-01 | Gold and white rings drawn on punch hits | No rings or circles. A short white flash is enough. |
| 2026-11-28 | One single clip (a long track shot) used for the first 9 seconds | Change the shot every 1–2.5 s and never run look-alike shots back to back. |

---

## 2. Facts and honesty

- **Never claim more than the script says.** The script said a surfer "wanted to surf again", so the graphic says "HE WANTED TO SURF AGAIN", not "HE SURFED AGAIN".
- **A company's number is a claim.** Show "UNITREE CLAIMS 12.66 M/S". Never give a number to a robot that has none, and never name a winner when there was no head-to-head test.
- **Do not invent numbers.** Every number on screen is in the script or verified from a source description.
- **Match the place.** If the script says Hong Kong and the clip is from Shenzhen, change the clip or tell the user before the upload.
- **Match the event.** If the real event footage does not exist (the real gold-belt match, a real wipeout), use honest substitutes and say so. Never present another surfer, robot or race as the event.
- **Check numbers against the VO.** If the voice says "500" and the screen says "1,500", the user must hear about it before the upload.
- **Sensitive topics** (doping, injuries, deaths): neutral, only what the script says.
- **Always report weak points.** Every report lists what is missing, soft, blurred, from another event or from another source.

---

## 3. Technical lines are 3D

When the VO explains **how something works** (actuators, motors, gearboxes, joint control, sensors, balance, a safety vest's inflation mechanism, any internal part), show a realistic **3D animation**, not ordinary clips.

- Push the camera into the part, show the cutaway, then pull out.
- No text inside the 3D render; the subject stays in the upper-middle of the frame (y about 150–1150).
- Details and the approved example: [ROBOT_SHORT_RULES.md](ROBOT_SHORT_RULES.md). Used so far on robot shorts and on the safety-vest short.

---

## 4. Retention (the viewer must not leave)

- 0–1 s: the single strongest moment, with a slow-mo ramp, a hit sound and a big slam word.
- Open loop by ~2 s ("WHO WON?", "DID HE SURVIVE?") and pay it off at the end.
- A cut every 1–2 s and a push-in punch on every key word.
- Centre cards that come and go (VS, round, calendar flip, counters, stamps, glass-break).
- End: the question, then (robot and news shorts) a centre **SUBSCRIBE** prompt for ~1.2 s, then a loop back to the opening frame.
- Graphics look: big free-standing kinetic words (white and gold, thick outline) like the swimming shorts. No pills, chips or boxes except the red subscribe button.

---

## 5. Sound and picture checks

- VO at about **-13 LUFS** (renders often land near -11.6, so lower the gain slightly and re-check). Peak about -1 dBFS.
- The raw VO file is very quiet (about -28 LUFS). Boost a copy (+15 dB with a limiter) so it is audible in Remotion Studio.
- No music bed. Impact on slams, tick on counters.
- After every render: check duration, LUFS, a freeze check, and a contact sheet of the final mp4.
- Remotion Studio can write a `from=` prop on the root `AbsoluteFill` and shift the film. Search for it before every render.
- Do not use CSS `backdrop-filter` (renders blank). Bake blurs with ffmpeg.

---

## 6. Sourcing

- 1080p or higher, h264/avc1 only. Never AV1. Flag any 720p clip.
- YouTube rate limits: space downloads 20–30 s apart, five videos at most, no browser cookies. If blocked, wait 5–8 minutes once, then build with what exists and report honestly.
- Wikimedia photos are often rate-limited (HTTP 429). Do not plan a short around them.
- Never reuse a clip window from an earlier short, even for a similar topic (for example two Samsung shorts in a row need different windows and a new 3D).
- Prefer the maker's official channel for robots; prefer the event organiser for sport.

---

## 7. Working with the user

- Keep replies short and in Roman Urdu; give a 1–2 line status after every step.
- Build, show in Remotion Studio when asked, and render only on "render".
- A batch goes into one folder named for the date (for example `batch-1204`), and the folder is opened after the render.
- Free disk space before a batch (old `bundle` folders can be deleted; they are rebuilt on render).
- File name = the title that came with the script (drop `? : " / \ * < > |`).

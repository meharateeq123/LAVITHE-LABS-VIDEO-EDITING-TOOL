---
name: kharun-long-film
description: "Ilya Kharun 19.39 50y fly film (swimming/output/kharun-long) - RENDERED 2026-11-16 (4 workers), original graphics kit; sources, crops, face-QC lessons"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-16T13:19:11.343Z
---

"Ilya Kharun JUST SHOCKED the Swimming World With an INSANE 19.39! Nobody Saw This Coming!". Rendered 2026-11-16 at 7:12, 2560x1440, -28.8 LUFS, with no freezes. It has 106 scenes and 176 beats. The user asked for 4 workers again (same as ag-long), so 4 is now the usual request.

- **VO:** Downloads\Music\tts-audio - 2026-11-14T164202.036.wav. Clean, with no writer notes.
  - Whisper spells the names "karun"/"karin", "euberko" (Kos), "bem" (Behm), "ponte" and "prelimbs".
- **Sources:** dl/<prefix>.mp4, listed in shots.mjs.
  - Prefixes are letters only, because digits break the library ids.
  - The 19.39 race is not on YouTube. Kp is the 2024 ASU quad (19.94). Qa-Qf are the Nov 2026 quad-meet heats.
  - SC Worlds 2024 is unavailable, so Sw (World Cup 2025 200 fly) stands in.
- **Card photos:** Wikipedia images are 429-blocked, so the cards are video frames:
  - Ki at 30s, Lw at 58s, Kz at 143s, Np at 32s
  - id/dressel_c.jpg is a crop of the Dressel frame
- **Final crops** are in bake.mjs PRE:
  - U* (USA trials/Nationals) [0.66,0.66,0.25,0.21]: needed to drop both the top-left clock and the lane bugs
  - Kz [0.64,0.64,0.02,0.18]: the NCAA points table and leader box
  - Cw [0.7,0.7,0.12,0.04], Pa/Pb [0.7,0.7,0.15,0.13]
- **QC lessons:**
  - Paris fly-final windows Pa 80-100 and Pb 80 are close-up FACES, so a top-right chart lands on a face. Use race footage under data graphics.
  - Uf ~52-66 is crowd/Dressel faces.
  - When you swap a shot to fix one scene, check that it hasn't stolen another scene's window ("N frames short").
- **Hook music:** Sports Highlights.
- **Graphics:** the original kit, per [[flick-default-graphics-kit]].

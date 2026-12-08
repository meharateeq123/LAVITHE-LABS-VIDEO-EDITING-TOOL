---
name: simplexity-long-film
description: "output/simplexity-long - 'China Just Created Another Billion-Dollar Robot Company!' (Simplexity Robotics / iX) long film, started 2026-11-24 on robots-long pipeline, VO pending"
metadata:
  node_type: memory
  type: project
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-24T11:24:25.357Z
---

Started 2026-11-24 in `D:\flick\output\simplexity-long`, copied from robots-long (node_modules junction). The user said: "be very careful with the footage" (buht ihtiyat). The VO comes later; build everything now and align when it arrives.

- **script.txt:** the long only. Two short blurbs pasted after it were left out ("Why Does This Humanoid Robot Have Wheels?" and "How Does a Robot Understand...").
- **Simplexity** is 至简动力 in Chinese.
  - Official YouTube: Sh (Hangcha sorting line, good) and Sc (CNC, covered in text panels, unusable).
  - Bilibili official: Sp (promo with wheeled robots in a home, 42-81s). Bilibili space listing is 412-blocked.
  - Sm (delivery ceremony, small subtitles) is from Bilibili format 30080.
  - Sn is a slide news video; only the inset at 63-72 is usable.
- **No real iX launch footage exists online.** Simplexity's own wheeled robots stand in for it.
- **YouTube bot-check:** it hit after about 5 downloads. dl.ps1 now sleeps 20s between videos.
- **Hardlinked from robots-long:** Hm, Hd, Fa, Ar.

- **VO:** Downloads\tts-audio - 2026-11-24T145838.292.wav (7:44.0), copied to vo\sx.wav. Whisper on CPU took about 50 min.
- **YouTube bot-blocks this box** after about 5-10 downloads. Bilibili works (format 30080 = 1080 avc1).
- **Source keys must be letters only.** "U2" broke the id regex; it was renamed to Ub.
- **plan.mjs fill pass:** two passes (hints first, then a per-topic POOL fill with a per-source cap of 16, or 22 after scene 70), skipping the previous scene's source. Hints alone left about 120s short.
- **Rejected sources:** By (BYD, AI-generated), Ke (Japanese TV), Rf (watermarks), Gs (duplicate of Ug), Uz (vertical repost), Sc (text panels). Xp 78-83 is an executive interview face, so it is excluded.
- **Rendered 2026-11-24 with 4 workers.** Driving Ambition hook (rotation NEXT = Sports Highlights).

See [[robots-long-film]], [[flick-hook-music-rotation]] (this film = Driving Ambition).

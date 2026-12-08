---
name: footage-quality-rules-2026-10-29
description: "User's STRICT footage-quality rules (2026-10-29) for every long film and short: highest available source (1080p+, 4K if it exists), judge real sharpness, no watermarks/screen-recordings, minimal zoom/upscale, honest about quality"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3d12fe9f-5670-4e8b-9b0e-948737411aba
  modified: 2026-10-29T16:55:16.265Z
---

The user pasted these as mandatory for every long film AND short from 2026-10-29.

1. **Download the best source.** Check the available resolutions first. Take 1080p or higher, and 1440p/4K when it exists. Never take a low-res copy when a better one exists. Only legitimate sources (official channels, event organisers, authorised libraries); no download sites that downscale or watermark.
2. **Reject poor footage:** blurry, pixelated, heavily compressed, very grainy, stretched, screen-recorded copies, watermarks or interface overlays, too dark or overexposed, or cropped so tight the athlete is unclear. If a clip looks worse than its neighbours, replace it.
3. **Verify the real file before use.** Preview it, check the resolution and sharpness, look at the face and body and the key movement, check it isn't corrupt or stretched, and check it holds up at the final resolution. A "1080p" label doesn't prove quality: judge the picture (some sites upscale 720p).
4. **Preserve quality in the edit.** Project resolution 1920x1080 for long films, 1080x1920 for Shorts. Avoid re-encoding a clip repeatedly, avoid enlarging low-res footage and aggressive digital zoom, keep a high export bitrate, and watch the exported file, not just the source.
5. **Format.** Long films want clear 16:9 footage. Shorts prefer genuine vertical footage; reframing 16:9 to 9:16 must not zoom hard or cut off the athlete. Don't trade sharpness for filling the frame.
6. **Licensing.** Public availability isn't permission; prefer licensed footage or footage the user has permission for.
7. **QC before export:** sharp clips, best reasonable source chosen, no leftover low-res clips, nothing stretched/pixelated/over-zoomed, export keeps detail, every clip looks professional next to the others.

**Standard:** never pick a poor clip just because it was easy to download. Search for a better source first. If none exists, use the best legitimate alternative and never call low-quality footage HD.

**Why:** soft footage makes the whole video look amateur to this user.

**How to apply:**
- **Check before downloading:** list formats first (`yt-dlp -F`), prefer h264/avc1 at the highest height. Also see [[flick-no-av1-source]] and [[flick-ytdlp-fps-filter-trap]].
- **Probe the file:** record its real resolution (ffmpeg -i). Open full-size frames, not only contact-sheet thumbnails, before judging sharpness.
- **Flag 720p sources:** if a 720p source is the only option, say so in the report instead of hiding it. Earlier McCarthy-film sources include 1280x720 files (950N6-23KsY, InyNLDiyaF8, q0ynYU5hoOw).
- **Shorts at 2K:** the 2K (1440x2560) renders upscale 1080p-source crops. A 16:9 1080p source cropped to 9:16 is only about 608 px wide, so a tight crop is soft even at 1080x1920. Use s near 1.0 or blur-fill ([[shorts-editing-rules-2026-10-29]]) and mention when 2K is only an upscale.
- **Report:** state which clips are below 1080p or visibly soft; don't claim a quality check that wasn't done on frames.

Related: [[flick-swimming-no-subtitle-clips]], [[flick-full-subject-in-frame]], [[olympic-channel-logo]].

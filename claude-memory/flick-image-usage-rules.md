---
name: flick-image-usage-rules
description: "User's STRICT image rules (2026-10-29) for every video: ~20% of runtime is still images, each image at most 3s, none in the first 2:00, licence-checked free sources, relevant, never reused"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-29T17:52:46.261Z
---

The user pasted these as mandatory rules for every video from 2026-10-29 on:

1. **Stills at most 20%.** The user clarified on 2026-10-29 that 20% is a ceiling, not a target ("20% sai ziada na hon, images kam chal jain gi"). Never go over 20%; fewer stills is fine. Footage makes up the rest.
   - Rough budget: an 8:00 film gets about 96s of stills, which is roughly 35-45 different images at 2-3s each.
2. **3 seconds maximum.** No single image stays on screen longer than 3s; change every 2-3s.
   - Never stretch, freeze or reuse an image to hit the 20%.
   - Each image must match the exact line being spoken.
3. **Licensed sources.** Use free, legitimate sources:
   - Wikimedia Commons / Wikipedia
   - official federation, event and athlete sites
   - other reputable free-image sites

   Check every licence (prefer public domain or licences that allow commercial use) and keep the attribution. Never assume "on Wikipedia" means free to use.
4. **RELAXED 2026-10-29: placement is free.** The user said "images tum kahi bhi laga sakte ho, no pabandi", so stills may go anywhere in the video, including the first 2:00 and shorts. The original rule, for reference: **No stills in 00:00-02:00.** The opening two minutes are footage only, even when a photo would fit the line.
5. **QC before render.** Measure the stills percentage, the longest image and the first-still timestamp (must be ≥ 2:00). Confirm relevance and licences, and that no image repeats.

**Priority:** never break rule 4 or rule 2 to reach 20%. If a video can't satisfy every rule, flag the conflict to the user instead of silently breaking one.

**Why:** the user wants the film to feel like real coverage at the open, then visual variety from real photos. They want it done legally, not with scraped images of unknown licence.

**How to apply:**
- **Plan:** in plan.mjs mark photo beds (PHOTO set, e.g. Nw). The bake check should report total photo seconds, any photo bed over 3s, and any photo before t=120s.
- **Licence log:** record each image's source URL, licence and author in the project's id/ or img/ folder.
- **Image cards are separate and mandatory (user, 2026-10-29: "yai images image card k ilawa hain, image card to use krna hi hai").** FaceCard/PhotoCard for each named person ([[flick-person-image-cards]]) is always used. It is not counted in the 20% stills budget and is not bound by the stills rules. Full-frame stills are the extra layer on top of the cards.
- **Shorts (corrected 2026-10-29, the user said so after mccarthy3 had no images):** shorts also get about 20% stills of their duration, each 2-3s. A 24s short gets two stills of about 2.4s. Rule 4 (no stills before 2:00) cannot hold in a short, so apply the 20% and say so in the report. Use licence-checked Commons images from `swimming/output/mccarthy1/img/` (licences.csv) and show a small credit line on CC BY images. Keep a licence log in the project folder.
- **Earlier work:** mccarthy1 (delivered 2026-10-28) predates these rules. It has the Gophers headshot face card at about 3:50 and one Gophers photo bed, so it is well under 20% stills.

Related: [[flick-image-fallback-when-no-clip]], [[flick-person-image-cards]], [[flick-long-film-clip-rules]].

**Two more rules added 2026-10-29 (user-pasted, non-negotiable):**
6. **Never reuse a photograph in the same video.** Each athlete appearance needs a genuinely different photo (different pose, angle, moment or setting). Keep a used-image list (file + source URL). The same photo from another site, or a crop/zoom/flip/recolour of it, counts as a reuse. If no other suitable photo exists, use video footage instead.
7. **Athletes only.** Stills must show the athlete or player being discussed, preferably the exact person in the narration, clearly visible and properly framed. No venues, pools, tracks, waves, equipment, medals, trophies, flags, logos, maps, buildings, crowds, coaches or generic sports pictures. If no suitable athlete photo can be found, use footage instead of a non-athlete image.
- **Effect on the sources used so far:** the Commons pool/starting-block/skyline/campus images in `swimming/output/mccarthy1/img/` (licences.csv) are not allowed as stills any more. Only photos of the named athlete qualify, and each needs a verified licence. The official Gophers photos (head.jpg, mc_2025.jpg, mc_ncaa.jpg, news.jpg) show McCarthy but are NOT licence-verified; flag that.
- **mccarthy3 (2026-10-29)** was built before these rules: its two stills (a para swimmer, empty starting blocks) break rule 7.
- **Stills never move:** no pan/zoom/Ken Burns on a still; fill the frame and hold it ([[shorts-editing-rules-2026-10-29]]).
- **No consecutive stills:** always put a video clip between two stills ([[shorts-editing-rules-2026-10-29]]).

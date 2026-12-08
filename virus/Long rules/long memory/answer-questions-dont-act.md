---
name: answer-questions-dont-act
description: "When the user asks a question (\"bana lo ge?\", \"kia ya pehle se thi?\"), just answer in chat; don't run tools or start work. This session = swimming only."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-09T14:33:03.571Z
---

On 2026-11-09 the user asked "can you make a video with mostly images, about 50%?" and "did you put the slow-mo in yourself?". I started running tools (search, whisper, ffprobe) instead of answering. They stopped me twice and said: "bhai mai pooch raha hu, bata ni raha... tum bs swimming pe hi kaam karo, abhi kuch ni karna".

**Why:** they wanted an answer to the question, not new work. Unrequested tool runs waste tokens (see [[low-token-use]]).

**How to apply:**
- When a message is phrased as a question, answer it briefly from what I already know. Act only when they clearly ask for it.
- Stay on swimming films.
- Don't start new projects or checks until told.

---
name: low-token-use
description: "User asked to keep token use low ('token ziada ni khanai') - lean tool calls, no re-reading big files, short replies"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-11-04T07:52:50.084Z
---

On 2026-11-04, while starting the Liebmann film, the user said "token ziada ni khanai" (don't spend too many tokens).

**Why:** long film builds were burning a lot of context through big file reads, repeated log dumps and long explanations.

**How to apply:**
- Use targeted Grep and offset reads, never whole big files.
- Tail logs with `-Tail 3`.
- No repeated verification dumps.
- Status updates stay 1 line, per [[progress-updates]].
- Reuse the previous film's scripts by copying them, not by reading them in full.

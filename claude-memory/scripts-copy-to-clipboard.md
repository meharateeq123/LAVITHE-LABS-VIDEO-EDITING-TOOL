---
name: scripts-copy-to-clipboard
description: "Whenever a script/narration is written in chat, also save it to a .txt and copy it to the clipboard"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 235ea8ac-0266-4464-b2f5-9013b8b8160a
  modified: 2026-11-17T18:01:35.356Z
---

When delivering a script in chat, also save it as a .txt (UTF-8) and run Set-Clipboard so the user can paste it directly. User said: "copy ka option bhi dia kro".

**Why:** the user pastes scripts into a VO tool; selecting from the terminal is awkward.
**How to apply:** Write file to D:\Animated Math\<topic>_script.txt, then `Set-Clipboard -Value (Get-Content -Raw -Encoding UTF8 <file>)`. Mention it in one line. Keep scripts under 10 min (~1300 words). See [[scripts-as-paragraphs]].

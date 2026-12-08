---
name: check-project-folder-free
description: "Before scaffolding a project folder, Test-Path it AND list peer sessions - several Claude sessions (swimming long / swimming shorts / robotics) build in swimming/output at once and reuse athlete names"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2e97caa6-3697-4fd1-9ecd-29ea5a4bf3bb
  modified: 2026-10-30T13:13:38.192Z
---

On 2026-10-30 I scaffolded `swimming/output/mathias1` for the Van Mathias long film. The "swimming shorts" session had created that same folder 30 minutes earlier for its Mathias short. My robocopy/Copy-Item overwrote its remotion/src, root scripts and hook.mp3. I warned it via SendMessage with the exact damage list and moved the long film to `swimming/output/mathias-long`.

**Why:** parallel sessions pick the same `<athlete>1` names, and New-Item -Force / robocopy / Copy-Item silently overwrite.

**How to apply:**
- Before creating any project folder, `Test-Path` it and pick a free name if it exists.
- Long films use a `-long` suffix (e.g. `mathias-long`) so they never collide with the shorts session's `<name>1`.
- Run ListAgents at the start of a build to see which sessions are active.
- Never robocopy or Copy-Item into a folder you didn't just create empty.

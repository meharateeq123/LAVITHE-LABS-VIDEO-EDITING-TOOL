# Robot Short Rules

Extra rules for **robot Shorts** (9:16). Follow [SHORT_RULES.md](SHORT_RULES.md) as well. This file adds what is special about robot shorts.

---

## 1. The main rule: technical lines are 3D

**Whenever the script says something technical, that part is a 3D animation, not an ordinary clip.** Do this in every future short, the same way as in the Atlas vs Unitree short.

Technical means any line about **how something works**, for example:

- electric actuators, motors, gearboxes, joints
- joint control, programmed motion sequences
- motion sensors, cameras, IMU, balance systems
- batteries, chips, any internal part or mechanism

Everything else (what happened, who did it, where) uses **real clips** of the real robot.

---

## 1b. Retention: the viewer must not leave without subscribing

- **0–1 s:** the single strongest moment (a hit landing, a robot doing the impossible) with a short slow-mo ramp and a big slam word. No setup.
- **Open loop:** by ~2 s ask the question the short answers later ("WHO WON?", "ITS BIGGEST PROBLEM?"), and pay it off with a clear reveal.
- **Fast:** a cut every 1–2 s, a push-in punch on every key word, sound only on real hits and slams.
- **Graphics look = the swimming shorts look:** big free-standing kinetic words (white + gold/yellow, thick outline/shadow, overshoot slam), number/word stamps, calendar flip, glass-break, question style. No pill/chip/box labels (only the subscribe button is a red pill). No rings/circles on hits or targets: a short white flash is enough. Reference projects: `mckeon1`, `wrbeijing1`.
- **Story beats:** rivalry cards (A vs B), round cards, counters, stamps, which appear in the centre and leave.
- **End:** the question, then a clean **centre** subscribe prompt for ~1.2 s (red SUBSCRIBE pill with a tap, plus "MORE ROBOT …" under it). Never in a corner and never over a face. Then loop back to the opening frame.

---

## 2. How the 3D part must look

- **Full realistic 3D:** round parts where real ones are round, real materials (gloss shells, machined metal, rubber, copper). No flat boxes that look like toys.
- **Dark studio stage:** black floor with a grid.
- **Generic robot:** no logos and no copied brand design.
- **Camera always moving gently.** It pushes in to the part being named, then pulls out.
- **No text inside the 3D render.** Labels and subtitles are added in the short.
- **Framing:** keep the subject in the upper-middle (about y = 150–1150 of 1920), so labels (about y = 1250) and subtitles (about y = 1490) never cover it.
- **No speed lines** or streak effects.
- Every action starts on the word that names it (use the Whisper word timings).

---

## 3. What to show for each term (the approved example)

VO line: *"The secret is powerful electric actuators, rapid joint control, and precise balance systems!"* (about 5 s)

| Spoken words | 3D action | Label in the short |
|---|---|---|
| "The secret is powerful…" | The humanoid stands on the stage and the camera moves in | none |
| "electric actuators" | Camera pushes into a joint; cutaway motor and planetary gearbox spin, with rotation arrows round the real shaft | ACTUATORS |
| "rapid joint control" | Pull out; the robot moves in a running gait, joints light one after another with signal pulses | JOINT CONTROL |
| "precise balance systems" | The robot leans and recovers; gyro (IMU) rings in the torso, centre-of-mass line over the foot support area | BALANCE |

---

## 4. How we build it

1. ManimGL, using the robot kit and rules in `D:\Animated Math\manimgl\shorts\ROBOT_SHORTS_GUIDE.md` (treat that folder as read-only from a short project).
2. Put the scene file in the short's own folder (`anim3d\`). Example: `D:\flick\swimming\output\atlasrun1\anim3d\atlas_anim.py`.
3. Check one still per beat before rendering the clip: realistic, nothing cut off, nothing hidden behind labels.
4. Render 1080x1920 at 30 fps, exactly as long as the spoken line, and place it in the short as a normal clip.
5. Check the combined frames: labels and subtitles must not cover the important part.

---

## 5. Real footage for the rest

- Prefer the robot maker's **official channel**.
- Check that the robot, the event and the **place** match the script. If the script says Hong Kong and the only clip is from another city, say so before rendering.
- A speed or record claimed by a company is shown as a **claim** ("UNITREE CLAIMS").
- Never give a number to a robot that has none, and never declare a winner when there was no head-to-head test.
- Do not run several look-alike shots of the same place one after another; change the angle, action or location every few seconds.

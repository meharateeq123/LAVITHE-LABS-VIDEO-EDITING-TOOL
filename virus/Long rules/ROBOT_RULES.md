# Machinery Film Rules (robots, guns, cars, trucks)

Extra rules for long videos about **machines**: humanoid robots, guns, cars, trucks, engines and other hardware. Everything in [LONG_RULES.md](LONG_RULES.md) still applies. This file adds one thing: **explanation parts are shown as 3D animation, the way our animated maths films do it.**

---

## 1. When to use 3D and when to use clips

| VO is about... | Show |
|---|---|
| A real event, a real machine doing something, a person, a place | **Real clips** (normal long-video rules) |
| **How something works inside**: actuators, joints, sensors (IMU), balance, gears, a gun's action, an engine cycle, suspension, a truck's drivetrain | **3D explainer animation** |
| A number or comparison | Data motion graphic (normal graphics kit) |

- Use 3D only where footage can't show the idea: inside a machine, a force, a signal or a sequence of steps.
- Story lines stay on real footage. A 3D beat never replaces footage of the real event.
- Rough share: about **15–25% of the runtime** in 3D explainer beats. The rest is clips.
- A 3D beat lasts about **5–12 seconds**, one idea per beat, then it hands back to real footage.

## 2. How the 3D must look (from the maths films)

- **Realistic, not diagrams.** The 3D model has real materials (metal, rubber, plastic), a key light plus a fill light, visible shadows, and contact with the floor. No glowing outlines or flat shapes floating on black.
- **One hero object per beat**, moving, and the camera stays on it: the robot leg, the actuator, the bolt carrier, the piston.
- **Exploded and cut-away views** are the main tool: take the part apart in the air, show the motor and gears inside, then put it back together.
- Show **motion and force**: the joint turns, a weight shifts, an arrow shows the push, a signal pulse travels down a wire from the sensor to the controller.
- Facts in the 3D come from the script only. Don't invent part names, numbers or specs.

## 3. Camera rules (from the maths films)

- **Never still.** The camera always has a slow push in/out and a small drift, so the frame never looks frozen.
- **Slow and smooth.** A move between two points takes at least about 2.5 seconds. Push in over about 1.8s, pull out over about 1.4s. No fast whips except in the hook.
- **Front-on.** The subject faces the camera straight on. No crooked side angle unless the moment needs the side view.
- **Keep close.** The object fills the frame. If two parts must be in shot, move them closer together; don't pull the camera far back.
- **Focus zoom.** When the VO names one part ("the actuator", "the IMU", "the firing pin"), the camera eases in on it, holds, then eases out. One to three per beat at most.
- **Inside a 3D beat, change view with camera moves, not cuts.** Glide from part to part along one scene. Between the 3D beat and real clips, use the film's normal cut.

## 4. Labels and text

- Every part the VO names gets a **label with an arrow** pointing to it, appearing on the spoken word (Whisper word time).
- No overlap, ever: labels never sit on the model, on each other or on other text. Check a still of every label at its final position.
- Everything stays inside the frame. Nothing is cut by the frame edge.
- No subtitle-style captions. At most one or two short headings per beat (e.g. "THE ACTUATOR", "INERTIAL MEASUREMENT UNIT").
- Small or rotated text must not shake while the camera moves. Render it inside the 3D/SVG layer, not as a separately rotated HTML div.

## 5. Tools

- **Remotion + three.js** (React Three Fiber) for the 3D beats, inside the same Remotion project as the film. It supports real materials, environment lighting and shadows.
- Use free or licensed 3D models (Sketchfab CC licences, Poly Haven) or build simple parts from primitives. Keep a licence log.
- Render a still of **every 3D beat** before the final render: check lighting, labels, framing and overlap.

## 6. Example (robot film)

VO: *"The first important component is the actuator. Think of actuators as robotic muscles. They use electric motors to move the robot's arms, legs and joints."*

1. Clip: the real robot moving (story footage).
2. 3D beat: a realistic metal robot leg, front-on. The camera eases toward the knee as the VO says "actuator". The actuator explodes into motor, gearbox and housing, each labelled with an arrow. A soft glow travels through the motor as it spins and the knee bends. Parts reassemble.
3. Back to a real clip of the robot walking.

VO: *"One important example is an IMU... It measures acceleration and rotation."*

1. 3D beat: a small IMU chip inside the robot torso (cut-away). Focus zoom on the chip. Two arrows show acceleration and rotation as the torso tilts. A signal pulse runs to the controller and the legs correct the balance.
2. Back to real footage.

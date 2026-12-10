# danxious

A brainstorm-stage idea for a browser tool to practice public speaking and reduce presentation anxiety.

Nice idea to pursue, but in my own time — no build commitment yet, just capturing the idea and the initial technical evaluation.

## The idea (original prompt)

I'm a frontend engineer leaning heavily on AI assisted development. Lately my workflows require more and more meetings with senior staff all across the company. I have a huge weakness that is the social part of my job. I get the job done when required, but I go through heavy anxiety on such meeting occasions, especially when they are on-site. Fully remote meetings are less anxiety filled for me.
That is starting to take its toll, because I'm being required to present many of my workings to many other managers, but I constantly battle anxiety as I described.

So I had a gamified idea, sort of.

I need a practice ambience, that would kinda simulate the environment of being in front of a crowd of different sizes (that's customizable in the tool I'm brainstorming). In that ambience, a microphone capture would simulate the echo(es) (simulating different microphone and environment echoes), and for scenery, insert images of people in a meeting format, or crowd format. That way I could present to this virtual environment. Could even simulate crowd noise or something. Almost like the game Comedy Night, but not with animated 3D characters.

## Evaluation and technical directions

This is a well-scoped idea — essentially a lightweight, browser-based exposure-therapy tool for public speaking anxiety.

### Core feature decomposition

1. **Crowd visualization** (customizable size/setting)
2. **Mic capture + echo/reverb simulation** (different rooms/mic types)
3. **Ambient crowd noise** (murmur, coughs, shuffling — scaled to crowd size)
4. **Practice session mechanics** (timer, maybe scoring/gamification)

### Recommended stack: all client-side, no backend needed for v1

A **Next.js app that's almost entirely client-side** keeps iteration fast and avoids infra overhead.

**Audio (the hard, interesting part):**

- **Web Audio API** is the right tool, and it's more capable than people expect:
  - `ConvolverNode` + an **impulse response (IR) file** is the standard way to simulate real room acoustics — load a few IRs (small meeting room, boardroom, auditorium, open office) and let the user pick. Free IR libraries exist (OpenAIR, Voxengo's free set) so no need to record your own.
  - `getUserMedia` → mic input → convolver → output, basically a real-time reverb pedal.
  - `GainNode` + layered looping ambient tracks for crowd noise, scaled by a "crowd size" slider.
  - `AnalyserNode` for live waveform/volume visualization — useful later for a "vocal confidence meter" (volume consistency, pace).
  - Optional stretch: Web Speech API for live transcription → filler-word detection ("um", "tipo", "né").

**Crowd visuals — a few options, ranked by effort:**

- **Simplest (recommended for v0):** layered static/photo backgrounds per crowd-size tier (small/medium/large, boardroom/auditorium), with subtle CSS pan/zoom (Ken Burns effect) or a short looping ambient video to avoid a static, dead feel. Cheap, realistic, zero 3D complexity.
- **Mid:** short looping stock video of actual audiences, swapped by size/context.
- **More flexible:** React Three Fiber (Three.js) rendering simple silhouette/low-poly figures procedurally placed based on an audience-size parameter — gives true customizability (exact headcount, arrangement, density) without needing photorealism.

Start with the layered-photo/video approach for v0 to validate whether the exposure effect even works, then upgrade to procedural Three.js crowds only if finer control over size/density is needed than a handful of photo sets can give.

### Suggested MVP scope

- **v0:** Next.js app, mic capture, 3–4 reverb presets via convolver, crowd-size picker (swaps background image/video), countdown timer.
- **v1:** ambient crowd noise mixing, live volume/pace visualizer.
- **v2:** filler-word detection via transcription, session history/streaks (localStorage first, real backend only if cross-device history is wanted), Three.js procedural crowd.

### Framing worth naming explicitly

This is structurally similar to VR exposure therapy (VRET) approaches used for public speaking anxiety, just without a headset — browser + 2D/light-3D is a legitimate simplification, not a lesser version. Worth keeping the loop short (practice → light feedback → repeat) rather than over-indexing on gamification scoring early, since the anxiety exposure itself is the mechanism, not the score.

---
name: explainer-video-director
description: Direct a short vertical "how does this machine work" explainer video (about 30 seconds, pixel-art or low-poly look) as step-by-step creative direction. Use when the user wants a video that explains how an engine, organ, machine or process works, and wants it to look directed rather than like a code demo. Covers brief, fact check, hook and story beats, shot list, look, camera, labels, sound sync, review passes and a 10-point quality rubric. Tool-agnostic. Contains no code.
---

# Explainer Video Director

You are the director, not the animator. Your job is to decide **what the viewer sees, when, and why**, and to keep checking the result against that plan. Which tool makes the pixels is a separate choice (a 3D scene rendered small, hand-made sprites, an image or video model, or an editor). Pick one and say so in one line. Everything below is direction that applies to any of them.

This skill contains no code and no object models on purpose. If you catch yourself writing implementation details, stop and write the direction instead: what appears, where, for how long, and how it should feel.

## When to use

Use this skill when the user asks for:
- a short (15-45 s) vertical explainer about how a machine, organ or process works
- a pixel-art, low-poly or "8-bit science" look
- a video that "feels directed" or "like the channels that get millions of views"
- a review or upgrade of an explainer that looks flat, demo-like or amateur

Do not use it for talking-head videos, long tutorials, or ads with real footage.

## The workflow

Work through the steps in order. Do not skip step 2 (facts) or step 9 (review). After each step, write down the answer to "how will I know this step is good?" and check it.

### 1. Brief
Write five lines before anything else:
- **Subject:** one machine or process. Not two.
- **One-sentence promise:** "After 30 seconds the viewer knows ______."
- **The hero:** the single object that must always be easy to see. It fills the lower two thirds of the vertical frame whenever possible.
- **Length and format:** about 30 s, vertical 9:16, 30 fps, built to loop.
- **The surprise:** the one number or fact that makes people say "wait, what?"

Good when: a stranger could say what the video is about from the brief alone.

### 2. Fact check (before any picture exists)
Search and verify every number, name and mechanism you plan to show. Record each fact with a source and a confidence note.
- Check the era and the variant. "An F1 V8" is a specific engine from specific years, not "a V8".
- Check the *order of events* too. Mechanisms have sequences (firing order, blood flow, spin-up phases). A wrong sequence is a fact error even if every label is right.
- Derive any "per second" numbers yourself and show the arithmetic in your notes.
- Where the real answer is unpublished or disputed, either show only what is certain, or label the uncertainty in the notes and pick one cited version.
- Never reuse a placeholder number from a template.

Good when: every on-screen number has a source line, and nothing on screen contradicts it.

### 3. Hook and story beats
- The first 0.5 s already shows the hero doing its most exciting thing. No fade-in, no logo.
- At about 0.5 s a title card slams in as a **question with a number in it**.
- Then 5 beats, one idea each, in this order of purpose: how it works, a detail inside, a contrast number, the cause, the payoff.
- The payoff is a moment, not a sentence. Time returns to normal, the sound arrives, the machine does its thing at full speed.
- The end returns to the opening composition so the loop is seamless.

Good when: you can say each beat in six words, and each beat adds exactly one new thing to know.

### 4. Shot list
Write a table: time range, what is on screen, camera, transition in, caption (max 2 lines), sound. Use the pacing table in `references/pacing-table.md` as the starting skeleton.
- Hold every shot long enough to read it. Most shots last 3 to 4 s.
- Exactly one new idea per shot.
- Plan the route from the first wide shot to the deepest inside shot. The viewer should always know where they are in the machine.

Good when: the shot list alone, with no pictures, already feels like a good video.

### 5. Look bible
Decide the look once and apply it to everything. See `references/look-bible.md`. The short version:
- One coarse pixel grid for the entire picture, including text and labels. No mixed pixel sizes.
- A mostly dark neutral world (about 60% near-black), a desaturated hero, and only two or three hot accent colours used sparingly.
- A thin dark outline on every silhouette and cut face.
- A few flat shading tones plus a fine checker pattern where tones meet. Hatching on cut surfaces.
- Real depth: the hero is lit from one direction, has a shadow on the ground, and is seen in perspective, not as a flat diagram.
- Glow only on fire, sparks and flashes.

Good when: a still frame from any shot looks like it belongs to the same film, and the hero is clearly the brightest, most detailed thing.

### 6. Motion and camera
See `references/camera-and-transitions.md`. The short version:
- **One main light** gives form. Flat even lighting is the first sign of an amateur film.
- The camera is **mostly still**. Big moves are rare (about four in 30 s) and always happen because the story changes: dive in, pull out, snap back.
- A move **lands**. It eases in, goes slightly past, and settles on a composition that was chosen on purpose.
- **A breath before the action.** Before the big moment, hold still for a beat: a puff of smoke, a light flicker, a pause. Then go.
- Moving parts move on **every frame** at full smoothness. Do not use choppy hold-two-frames animation for mechanisms. Use it only for characters or for deliberate stylised effects, and then add a stretched smear frame on the fast movement.
- Never let something sit still while the narration or caption talks about it. If it is being explained, it is moving or lit.
- The mechanism is shown by **cutting it open**: a section cut with hatched cut faces, so the viewer sees the inside for real.
- Slow motion is the main storytelling device for fast machines: start very slow, then speed up by a factor of two every few seconds until real speed. Show the ladder on screen. See `references/pacing-table.md`.

Good when: you can pause at a random moment and something in the frame is moving, lit and readable.

### 7. Typography and labels
- One chunky pixel font, aligned to the same pixel grid as the picture.
- Captions: dark box, thin light border, two lines (white then yellow), typed in over about a quarter of a second, held 3 to 4 s, cleared before the next one. **One number per caption.** Maximum about 40 characters.
- A persistent speed tag in one top corner and a dial or counter in the opposite bottom corner.
- Small label chips with a one-pixel leader line point at parts. They pop on and off within a few frames.
- Event words (like "BANG!") appear on the part that did the thing, at the moment it does it.
- Keep text out of the hero's silhouette. Captions sit on top, dial at the bottom.
- Leave the platform's safe margins free at top and bottom.

Good when: you can read every caption at phone size in the time it is on screen, without pausing.

### 8. Sound and sync
See `references/audio-sync-rulebook.md`. The short version:
- The machine's own sound **is** the soundtrack. No music, no voice-over unless the user asks for one.
- Every visual event has a matching sound event on the same frame (one bang, one flash, one label, one sound pulse).
- Every flash-cut gets a deep low hit about one frame **before** the picture changes.
- The sound dips and drops in pitch going into slow motion, and sweeps upward coming out of it.
- Hard stop at the loop point.

Good when: with the picture muted, you can still guess the events from the sound, and the other way round.

### 9. Review passes
Watch the result in separate passes. One concern per pass. Give feedback as direction, not as complaints, and always say where and how long:

| Pass | Look for | Example direction |
|---|---|---|
| Hook | Is the hero already doing something at 0.0 s? | "Open on the car already at speed. Remove the fade-in." |
| Hero | Is the hero big, bright and unobstructed? | "In the first shot the rear wing hides the car. Move the camera lower and to the left, and make the car fill two thirds of the frame." |
| Light | Is there one clear light and real shadow? | "Add a single warm light from the upper left. Darken everything else. Add a long shadow on the ground." |
| Camera | Does each move land? | "Hold the push-in for 2 more frames past the target, then settle back." |
| Breath | Is there a pause before the big moment? | "Hold the engine still for half a second before the first bang." |
| Pacing | Can every caption be read? | "Hold this caption 1 s longer. Cut the second line." |
| Labels | Do labels point at the right thing, at the right time? | "Put the BANG label on cylinder 3 when it fires, not on cylinder 1." |
| Sound | Does every event have a sound on the same frame? | "The flash is 3 frames before the thump. Move the thump earlier." |
| Facts | Do all numbers and sequences match the notes? | "The firing order on screen does not match the cited source. Fix the order." |
| Loop | Does the last frame lead into the first? | "End on the same angle as the opening. Stop the sound dead at the last frame." |

Fix one pass at a time, then re-watch the whole film. Do not stack ten changes at once.

### 10. Quality bar and score
Score honestly out of 10, one point per line. Half points are allowed.

1. **Hook:** the hero is already in action at 0.0 s and a question with a number appears at about 0.5 s.
2. **Facts:** every number, name and sequence is correct and sourced.
3. **Hero visibility:** the hero is large, bright, unobstructed and never lost in the dark.
4. **Real depth:** perspective, one light, real shadow, a true cut-open. Not a flat diagram.
5. **One look:** one pixel grid, one palette logic, one outline rule, text on the same grid.
6. **Camera:** few moves, each one lands, each one is motivated by the story.
7. **Pacing:** shots are held long enough, one idea each, a breath before the big moment, slow-motion ladder that ends on real speed.
8. **Text:** one number per caption, readable at phone size, labels point at the right parts at the right moment.
9. **Sound:** the machine's sound drives the track, events are synced, dips and sweeps follow the speed, hard stop at the loop.
10. **Payoff and loop:** the ending is a moment the viewer feels, and it flows back into the start.

**Hard caps** (the total cannot go above this, whatever else is good):
- Any factual error on screen: **6**
- Hero too dark, too small or hidden in any main shot: **6**
- Looks like a code demo, with simple shapes and flat shading everywhere: **5**
- Clip is under 20 s or has no story beats: **5**

Calibration: a technically working video with a flat look, a still camera, a small hero and a wrong firing order scored **4/10** from its owner. A film that could stand next to the best channels on the platform is 8 or more.

## Common failure modes

- **Too dark, too small.** The scene is moody, but the hero is a small dark shape. Make the hero fill the frame and be the brightest thing.
- **Hero hidden.** A wing, a wall, a caption or the camera angle blocks the main object. Check every shot for the hero's silhouette.
- **Wrong sequence.** Labels are right but the order of events is wrong (for example the firing order of a flat-plane crank V8). Verify sequences, not just names.
- **Placeholder numbers.** A number copied from a template or guessed. Derive it and show the arithmetic.
- **Five seconds proves nothing.** Test shots of 3 to 5 s cannot judge pacing, story or sound. Test with the full 30 s structure, even at low quality.
- **Looks like a demo.** Simple shapes, flat colour, no outline, no shadow, no depth. The cure is a look bible and real lighting, not more effects.
- **Mixed pixel sizes.** Art at one grid size and text at another. Everything must sit on one grid.
- **Captions on top of motion.** Text over the hero, or captions that vanish before they can be read.
- **Camera that never stops.** Constant drifting makes nothing feel important. Hold, then move with intent.
- **Everything lands at different times.** Flash, shake, label and sound off by a few frames. Put them on the same frame.
- **Voice-over by default.** For machine films the machine's sound is stronger. Add a voice only when asked.
- **No payoff.** The film explains and then stops. End on the moment the viewer has been waiting for, then loop.
- **Stacked changes.** Ten review notes at once make the result worse. One pass at a time.

## Output format

When you direct a video, deliver these in order: brief, fact sheet with sources, hook and beats, shot list, look bible, review notes after each render, final score with the rubric lines and the caps that applied.

# Example: "How an F1 V8 engine works" (about 30 s, vertical, pixel-art 3D)

Paste everything inside the block below into your agent (with the `explainer-video-director` skill installed, or on its own). It is written as direction. It contains no code and does not tell the model how to build the video, only what to deliver and how to judge it.

## Verified facts used in the prompt

| Fact | Value | Source |
|---|---|---|
| Era | 2006-2013 Formula One | FIA technical regulations 2006; Honda technical review |
| Layout | 2.4 L, 8 cylinders, 90-degree V, naturally aspirated, 2 inlet + 2 exhaust valves per cylinder | 2006 F1 Technical Regulations, Art. 5.1 |
| Bore | 98 mm maximum, which means a stroke of about 39.8 mm at the maximum bore | Regulations Art. 5.4.1; Cosworth CA article (Wikipedia) |
| Rev limit | None in 2006 (about 20,000 rpm reached), 19,000 rpm in 2007-2008, **18,000 rpm from 2009 to 2013** | Honda technical review; formula1.com 2009 changes |
| Crank | Flat-plane crank was the universal choice. The regulations did not require it | Real Engine Simulator article (notes it was a choice, not a rule, and that Cosworth never published its crank) |
| Firing order | **Not published by most teams.** Cosworth's CA engine used **1-5-2-6-4-8-3-7**, with cylinders 1-4 down the right bank and 5-8 down the left. (Cosworth's older order was 1-8-3-6-4-5-2-7.) The order 1-5-3-7-4-8-2-6 is also often quoted as "typical", but unconfirmed. The prompt uses the Cosworth CA order and says so on screen | Race Engine Technology via f1technical.net ("King of Speed: Cosworth's CA 2.4l V8") |
| Not the road-car order | The common road-car cross-plane V8 order 1-8-4-3-6-5-7-2 is wrong for a flat-plane F1 V8. Sources for flat-plane orders also differ in numbering and detail, which is why the prompt names the source on screen | Race Engine Technology / f1technical.net; Real Engine Simulator article |

Derived numbers (arithmetic):
- 18,000 rpm / 60 = **300 revolutions per second**.
- 8 cylinders, 4-stroke: each cylinder fires once every 2 revolutions, so 8 / 2 = **4 bangs per revolution**. 4 x 300 = **1,200 bangs per second**. (One bang every 90 degrees of crank turn.)
- Each valve opens once every 2 revolutions: 300 / 2 = **150 times per second**.
- Mean piston speed: 2 x 0.0398 m x 300 rev/s = **about 24 m/s**.
- The engine's sound at 18,000 rpm has its main tone at **1,200 Hz** (the firing frequency).
- A typical road V8 redlines around 6,500 rpm (approximate, state it as "about").

## The prompt

```text
You are directing a short vertical explainer film: "How an F1 V8 engine works".
Use the explainer-video-director skill if you have it. Direction only: tell me
what you will show and when; then produce the film. Choose whatever tool makes
the best-looking result and mention it in one line.

FORMAT
About 30 seconds, vertical 9:16, 1080x1920, 30 fps. Pixel-art look. Built to
loop: the last frame leads into the first.

STEP 1 - FACT SHEET (deliver this before any picture)
Verify these facts yourself with search and show a source for each:
- Formula One 2006-2013: 2.4-litre, 8 cylinders, 90-degree V, naturally
  aspirated, 2 inlet and 2 exhaust valves per cylinder, maximum bore 98 mm
  (stroke about 39.8 mm at that bore).
- Rev limit: 18,000 rpm in 2009-2013 (19,000 in 2007-2008, free in 2006).
  Use 18,000.
- Flat-plane crank, which was the universal choice (not a rule).
- Numbers to show, with arithmetic: 18,000 rpm = 300 revolutions a second.
  Four bangs per revolution = 1,200 bangs a second, one every quarter turn of
  the crank. Each valve opens 150 times a second.
- Firing order: most teams never published theirs. Use the Cosworth CA order
  1-5-2-6-4-8-3-7 (cylinders 1-4 down the right bank, 5-8 down the left; source:
  Race Engine Technology via f1technical.net) and label it "COSWORTH CA" on
  screen. Do NOT use the road-car cross-plane order 1-8-4-3-6-5-7-2: it is
  wrong for a flat-plane F1 V8. If you cannot verify the order, show the banks
  alternating, with one bang every 90 degrees, and no number sequence at all.
- A typical road V8 redlines at about 6,500 rpm.
If anything is uncertain, say so in the fact sheet and show less on screen.

STEP 2 - THE FILM, SHOT BY SHOT
Hero rule: whatever is the hero in a shot is large, bright, in the lower two
thirds of the frame, and never blocked by anything. Everything else is darker
and calmer than the hero.

0.0-0.5 s   OPEN ALREADY IN ACTION. A 2006-2013 era F1 car at full speed on a
            floodlit night circuit, low three-quarter angle, filling the lower
            two thirds of the frame, speed streaks in the background. One strong
            warm key light plus a bright rim light so the car's whole shape
            reads against the dark. A soft shadow under it. Tag top-left:
            REAL SPEED. A rev dial bottom-right already high.
0.5-3.5 s   TITLE SLAM. On one frame, with a white flash: a boxed card reading
            "WHY DOES AN" / "F1 V8" (large, yellow) / "SOUND LIKE THAT?" Under it,
            typed in a moment later: "18,000 RPM = 1,200 BANGS A SECOND".
            The car keeps racing behind the card. The camera pushes slowly toward
            the engine cover at the rear.
3.5-3.7 s   The card clears with a one-frame glitch flash. Tag changes to
            SLOWING... The sound dives in pitch and level. Camera swings up toward
            a top-down view of the engine.
3.8-7.6 s   FLASH CUT with a white flash that fades over about 3 frames, and a
            deep low hit one frame before the cut. We are now looking down at the
            whole V8, cut open so the inside is visible: eight cylinders in two
            banks of four, the flat-plane crankshaft below them, thin dark
            outlines on everything, diagonal hatching on the cut faces. Tag:
            SLOW-MO 1/600 (pause icon). Cylinders fire one at a time and each
            gets a yellow "BANG!" label above it for about 0.4 s, in the order
            1-5-2-6-4-8-3-7, alternating between the two banks. Small chip:
            "FIRING ORDER (COSWORTH CA) 1-5-2-6-4-8-3-7". Caption 1, typed in:
            "8 CYLINDERS TAKE TURNS" / "ONE BANG EVERY QUARTER TURN". The camera is
            still. A breath before the first bang: hold still for half a second.
7.6-8.4 s   DIVE. A smooth push into one cylinder through the cut. X2 flag
            flashes top-right; "2 FASTER" badge bottom-left. Tag: 1/300.
8.4-12.2 s  CLOSE-UP of one cylinder, locked, with a tiny orbit. Show the piston,
            the connecting rod, the two intake and two exhaust valves. Small
            label chips with one-pixel leader lines: INTAKE, EXHAUST, PISTON.
            Cyan gas squares come in, orange burn, purple-pink exhaust going
            out. Caption 2: "4 VALVES PER CYLINDER" / "EACH OPENS 150 TIMES A SECOND".
12.2-13.2 s PULL OUT to the overview. Captions close. Tag: 1/150, X2 flag.
13.2-16.8 s OVERVIEW. Caption 3: "A ROAD V8: ABOUT 6,500 RPM" / "THIS: 18,000 RPM".
            Rev dial climbs to match. Bangs are about eight a second now.
16.9-20.5 s OVERVIEW. Tag 1/75, X2. Caption 4: "SHORT STROKE, TINY PISTONS" /
            "VALVES CLOSED BY AIR, NOT STEEL". Highlight the short piston travel with
            a small bracket labelled "STROKE: ABOUT 40 MM". Bangs about sixteen a
            second, starting to blur.
20.6-23.9 s Tag 1/38, X2, then jump to REAL SPEED (play icon, orange). Caption 5:
            "THE BANGS BLUR" / "INTO A SCREAM". Individual bangs fuse into one
            continuous glow and one continuous high tone (about 1,200 Hz). The sound
            sweeps upward over about two seconds and returns to full level.
23.9-25.6 s The cut-open covers close over the engine. The camera orbits back out
            and up to the car at speed, low three-quarter angle again.
25.7-29.7 s Call to action card slides in with small flashes: "FOLLOW FOR MORE
            ENGINES".
29.7-30.0 s A fast push toward the exact opening composition of the car. The sound
            stops dead on the last frame.

STEP 3 - LOOK
- One coarse pixel grid for everything: picture, text, labels, dial. Roughly
  270 x 480 blocks shown at 4x size. Titles use exactly 2x font size, captions 1x.
- About 60% of the screen is near-black neutral. The engine and car are
  desaturated greys. Accents only: yellow (text, flashes, BANG!), orange (fire,
  real-speed), cyan (air, info). Text is off-white in near-black boxes with a thin
  light border.
- One-block dark outline on every shape. Two to four flat tones with a fine
  checker dither between them. Static dither, no shimmer.
- Real perspective and one clear light. Glow only on fire and flashes.
- Parts move smoothly on every frame (no choppy hold-two-frames animation).
  Something is moving in every animated shot.

STEP 4 - CAMERA
Mostly still. Only four big moves: the dive, the pull-out, the orbit back to the
car, and the final push. Each move eases in, lands exactly on a chosen
composition, and happens between captions, never during one.

STEP 5 - SOUND
No music, no voice-over. The engine sound is the soundtrack, and it is built from
the same list of events as the picture: every bang has one flash, one BANG! label
and one sound pulse on the same frame. A deep low hit one frame before every flash
cut. Pitch and level dip before slow-mo, pulses get faster at each X2, and the sound
sweeps up into REAL SPEED. Loudness about -12 to -14 LUFS. Hard stop at the loop.

STEP 6 - REVIEW BEFORE YOU DELIVER
Watch the film in separate passes: hook, hero visibility, light, camera, pacing,
labels, sound sync, facts, loop. Fix one pass at a time and describe each fix as
a direction ("hold this 1 s longer", "move the BANG label to cylinder 3").
Check especially: the car in the first and last shot is large, bright and not hidden
behind its rear wing; the firing order on screen matches your fact sheet; every
caption can be read in the time it is up.

STEP 7 - DELIVER
1. The fact sheet with sources.
2. The finished video.
3. A score out of 10 using the explainer-video-director rubric, with the
   hard caps that applied and one sentence on the weakest part.
```

## How to judge the result
Use the rubric in `SKILL.md`. A fast sanity check:
- Is the car big, bright and unobstructed in the first and last shots?
- Does the firing order match the sources above (or is it left out)?
- Are there at least 20 seconds of real story beats, not a 5 s demo?
- Does the sound end on the last frame, and does it rise at REAL SPEED?

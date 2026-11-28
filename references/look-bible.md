# Look bible (pixel-art 3D explainer)

Fill this in for every film. Write the answers down before making any picture, then judge every shot against them.

## 1. Pixel grid
- **One grid for everything.** Hero, background, particles, text, labels, dial. All of it sits on the same coarse grid.
- Vertical canvas of roughly **270 x 480** blocks, shown at four times size (each block is a 4 x 4 square on a 1080 x 1920 screen).
- Big title text uses **two grid blocks per font pixel** (exactly double). Captions and tags use **one**. Never anything in between.
- Edges are hard. No smoothing, no soft edges inside the picture.
- Glows (fire, flash, sparks) may be soft, like bloom. Everything else is hard.

## 2. Palette
- About **60% of the screen is near-black neutral** (a dark blue-grey or brown-black).
- The hero is a **desaturated** mid-grey or mauve-grey ramp, three or four tones.
- Use **two or three accent colours** and keep them sparse: yellow for key text and flashes, orange for fire and the "real" speed state, cyan for air, intake, cold, or info. Add a third only if the subject needs it (red for valve covers, teal for coolant).
- Text: off-white. Text boxes: near-black fill with a thin light border.
- Each film gets its own accent combination, but always one dark neutral base plus two or three accents.
- You do not need a locked N-colour palette. The limited feel comes from structure: flat tones, outlines, dithering.

## 3. Outline
- **One-block-wide** dark outline (a near-black warm brown works better than pure black) around every silhouette and every cut face.
- It should look like an automatic edge-detection line, not a hand-drawn sketch. Even thickness everywhere.

## 4. Shading
- **Two to four flat tones** on the lit surfaces. Light from one direction.
- Where tones meet, use a one-block **checkerboard dither** (50% mix). Static: it must not shimmer from frame to frame.
- Cut faces get **diagonal one-block hatching** in two tans, so the viewer reads "this is the inside".
- Dark backgrounds can carry a faint one-block checker so they are not dead flat.
- A soft contact shadow under the hero.

## 5. Light
- **One key light**, one rim light at most.
- The hero is the brightest, most detailed thing in every shot.
- Add glow only on events: ignition, spark, flash, a glowing hot part.

## 6. Motion density
- Animated shots are never static. In main shots, roughly 15 to 30% of the frame changes between frames: gas, sparks, flames, sliding labels, flicker.
- A static background stays perfectly static. Only the story elements move.
- Gas and particles are small squares in the accent colours (intake cyan, burn orange, exhaust purple-pink, or the equivalent for your subject).

## 7. Typography
- One chunky pixel font, capital letters only.
- Cap height for captions about 7 blocks, for titles about 14.
- Boxes: near-black fill, one-block light border.
- Colours: first line white, second line yellow (or cyan).
- Watermark: semi-transparent, top centre.

## 8. Character-based variant (low-poly)
If the film stars a character instead of a machine (a raccoon explaining coffee, for example), keep the same grid, light and palette rules and add:
- Chunky low-poly body with flat shading and sharp facets.
- Tiny textures that are visibly pixelated.
- Slightly wobbly vertices for the old-console feel.
- The character is a guide who points, reacts, and **changes pose on every sentence**.
- The subject (a machine, a heart) is sliced open so the character can stand next to the inside.

## 9. Checklist for any still frame
- [ ] I can find the hero in under half a second.
- [ ] One pixel size everywhere, including text.
- [ ] Outline is the same thickness on everything.
- [ ] I can tell where the light comes from.
- [ ] Accent colours are used on less than a fifth of the frame.
- [ ] Nothing crosses the hero's silhouette.

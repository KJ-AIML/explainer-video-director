# explainer-video-director

An agent skill that teaches an AI model to **direct** a short vertical "how does this machine work" explainer video (about 30 seconds, pixel-art / low-poly look) the way the best channels do it.

It is **direction knowledge only**: what to ask for, what to add and where, and how to judge each step. There is no code, no scene or object model, and no implementation recipe in this repo. It works with any tool that can make video: a 3D scene rendered small, sprites, an image or video model, or an editor.

It was written after a first attempt at an F1 V8 explainer scored **4/10** from its owner. The skill is the distilled list of what separated that attempt from videos that people actually finish and share: fact accuracy, a hero that is big and bright, one coherent pixel look, a camera that lands, a breath before the action, a slow-motion speed ladder, captions with one number each, and sound built from the same events as the picture.

## What is inside

```
SKILL.md                          The skill: workflow, review passes, 10-point rubric, failure modes
references/
  pacing-table.md                 30 s pacing table and the slow-motion speed ladder
  camera-and-transitions.md       Camera and transition rulebook
  look-bible.md                   Pixel grid, palette, outline, shading, text
  audio-sync-rulebook.md          Sound-driven-by-events rulebook
  shot-template-how-it-works.md   Fill-in shot template for "how a machine works"
examples/
  f1-v8-prompt.md                 Ready-to-paste prompt: how an F1 V8 works (with verified facts and sources)
  more-prompts.md                 Jet engine, heart and centrifuge prompts
LICENSE                           MIT
```

## The workflow in one glance

1. Brief 2. Fact check 3. Hook and story beats 4. Shot list 5. Look bible 6. Motion and camera 7. Typography and labels 8. Sound and sync 9. Review passes, one at a time 10. Quality bar with a score out of 10 and hard caps.

## Install

The skill is a folder with a `SKILL.md` that has `name` and `description` in its frontmatter. Copy the whole folder (keep `references/` and `examples/` next to `SKILL.md`).

**Claude Code**
```bash
# for all your projects
git clone https://github.com/KJ-AIML/explainer-video-director ~/.claude/skills/explainer-video-director
# or for one project
git clone https://github.com/KJ-AIML/explainer-video-director .claude/skills/explainer-video-director
```

**Codex**
```bash
git clone https://github.com/KJ-AIML/explainer-video-director ~/.codex/skills/explainer-video-director
# or inside a repository: .codex/skills/explainer-video-director
```
(Or put the folder wherever your Codex setup reads skills from, or reference `SKILL.md` from `AGENTS.md`.)

**Cursor**
```bash
git clone https://github.com/KJ-AIML/explainer-video-director .cursor/skills/explainer-video-director
```
If your Cursor version does not load skills from a folder, add a rule that says: "For explainer videos, read and follow `explainer-video-director/SKILL.md`", or paste `SKILL.md` into a project rule.

**Any other model or chat app:** paste `SKILL.md` (and the reference files you want) at the start of the conversation, then paste a prompt from `examples/`.

Skill folder locations differ between tools and versions. If yours differs, check its documentation; the folder contents stay the same.

## Use it

Ask in plain words, for example:

> Use the explainer-video-director skill. Make a 30 s vertical pixel-art explainer on how a turbocharger works.

Or paste a full prompt from `examples/`:
- `examples/f1-v8-prompt.md`: how an F1 V8 engine works
- `examples/more-prompts.md`: jet engine, heart, centrifuge

## A/B test models with it

The goal is to find out which model makes the better explainer from the **same direction**.

1. Pick a prompt from `examples/` (start with the F1 V8). Do not edit it between models.
2. Run it in each model or tool under the same conditions: same skill installed (or none, for a control), same prompt, no extra hints, one retry at most.
3. Ask every model for the same deliverables: the fact sheet with sources, the video, and its own rubric score.
4. Score each result yourself with the rubric in `SKILL.md` (10 points, apply the hard caps). Score blind if you can: hide which model made which video and shuffle the order.
5. Record the scores per line, not just the total: hook, facts, hero visibility, depth, one look, camera, pacing, text, sound, payoff and loop.
6. Check the **facts first**. If a model gets the flat-plane firing order, the rpm limit or the bangs per second wrong, the hard cap of 6 applies.
7. Run a second subject (for example the heart or the jet engine) to see if a model's result was a lucky one.
8. Optionally run each model both with the skill and without it, to measure how much the skill itself helps.

A simple score sheet:

| Line | Model A | Model B | Model C |
|---|---|---|---|
| 1 Hook | | | |
| 2 Facts | | | |
| 3 Hero visibility | | | |
| 4 Real depth | | | |
| 5 One look | | | |
| 6 Camera | | | |
| 7 Pacing | | | |
| 8 Text | | | |
| 9 Sound | | | |
| 10 Payoff and loop | | | |
| Caps applied | | | |
| **Total /10** | | | |

## Inspiration and credits

The direction ideas in this skill were distilled from watching and analysing public short videos by these creators. Thank you for the inspiration:

- **@visualizemy_**: the low-poly rules (low triangle counts, tiny textures, small render shown without smoothing, snapped vertices, slicing the subject open, a new pose every sentence).
- **@scienceinbit** (Science in 8bit): the five directing moves (a single light, a camera that lands, a breath before the action, smear frames on twos, the hit lands on the frame).
- **@8bitscience** (8bitScience): the centrifuge explainer used as the quality bar.
- **8bitengineering**: the engine explainers, whose pacing, slow-motion speed ladder, captions and sound-led style informed most of the pacing, camera and audio rulebooks.

This repository contains **no frames, clips, audio or other material** from their videos, only original written direction and general observations about technique. It is not affiliated with or endorsed by any of them. If you are one of the creators and want a credit changed or removed, please open an issue.

## Notes on facts

Examples include real-world facts (engine regulations, rev limits, firing orders). They were verified from the sources listed in the example files at the time of writing, and the prompts tell the model to verify them again. Where a fact is unpublished or disputed (for example the firing orders of most F1 V8s), the example says so and uses a cited version or leaves it out. Always check numbers before you publish a video.

## License

MIT. See [LICENSE](LICENSE).

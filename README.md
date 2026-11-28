<div align="center">
  <img src="assets/icon.svg" alt="explainer-video-director pixel clapperboard emblem" width="84" height="84">
  <h1>explainer-video-director</h1>
  <p><strong>Direct 30-second vertical pixel-art explainers that look like a film — not a 4/10 code demo.</strong></p>
  <p>Tool-agnostic agent skill (<code>SKILL.md</code>) with 5 craft rulebooks, a 10-point hard-capped rubric, and verified prompts.<br>Direction knowledge only — zero code, zero scene models, works with any video or rendering stack.</p>
  <p>
    <img src="https://img.shields.io/badge/Format-30s_9:16_30fps-FB923C?style=flat-square" alt="Format: 30s 9:16 30fps">
    <img src="https://img.shields.io/badge/Code-Direction_Only-111318?style=flat-square" alt="Direction Only">
    <img src="https://img.shields.io/badge/Rulebooks-5_Guides-38BDF8?style=flat-square" alt="5 Rulebooks">
    <img src="https://img.shields.io/badge/License-MIT-10B981?style=flat-square" alt="License: MIT">
  </p>
  <p>
    <a href="#install"><strong>Install</strong></a> ·
    <a href="#the-10-step-directing-loop">Workflow</a> ·
    <a href="#whats-inside">Rulebooks &amp; Prompts</a> ·
    <a href="#ab-test-models">Model A/B Test</a> ·
    <a href="#inspiration-and-credits">Credits</a>
  </p>
</div>

<br>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/storyboard-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/storyboard-light.svg">
    <img alt="30-second vertical pixel-art explainer storyboard: Hook, Promise, Inside cut-open, Speed ladder, Payoff and loop" src="assets/storyboard-dark.svg" width="840">
  </picture>
</div>

<br>

> [!NOTE]
> **Why this exists:** Written after a first F1 V8 explainer attempt scored **4/10** from its owner (flat shading, small dark hero, drifting camera, wrong firing order). This skill distills what separates watchable 8+/10 explainers from generic demos: verified facts & sequences, a bright hero filling the lower two-thirds, one coarse pixel grid, a camera that lands, a breath before action, a slow-motion speed ladder, one number per caption, and sound built from the exact same event list as the picture.

---

## The 10-Step Directing Loop

| 1–2 · Brief &amp; Facts | 3–5 · Story &amp; Look | 6–8 · Motion, Text &amp; Sound | 9–10 · Review &amp; Score |
| :--- | :--- | :--- | :--- |
| Lock one machine, one surprise number, and verify every sequence &amp; source **before any picture exists**. | Open in action at `0.0s`, slam a question+number title at `0.5s`, plan 5 beats, and lock one `270×480 @ 4x` pixel look. | Max 4 big camera moves that land, hatched cut-open views, `X2` slow-mo ladder, 1 number/caption, event-synced machine sound. | Watch in 10 isolated review passes (one concern per pass), then score `/10` with strict hard caps. |

---

## Install

Install with the skills CLI (Antigravity, Claude Code, Codex, Cursor):

```bash
npx skills add KJ-AIML/explainer-video-director
```

<details>
<summary><strong>Manual clone paths (Claude Code, Codex, Cursor, or any chat app)</strong></summary>

Keep `references/` and `examples/` next to `SKILL.md` so the agent can load the rulebooks on demand.

**Claude Code**
```bash
# Global (all projects)
git clone https://github.com/KJ-AIML/explainer-video-director ~/.claude/skills/explainer-video-director

# Single project
git clone https://github.com/KJ-AIML/explainer-video-director .claude/skills/explainer-video-director
```

**Codex**
```bash
git clone https://github.com/KJ-AIML/explainer-video-director ~/.codex/skills/explainer-video-director
# or inside a repository: .codex/skills/explainer-video-director
```
*(Or place the folder wherever your Codex setup reads skills from, or reference `SKILL.md` from `AGENTS.md`.)*

**Cursor**
```bash
git clone https://github.com/KJ-AIML/explainer-video-director .cursor/skills/explainer-video-director
```
If your Cursor version does not auto-load skill folders, add a project rule pointing to `explainer-video-director/SKILL.md`.

**Any other model or chat app:** paste [`SKILL.md`](./SKILL.md) (and the reference files you need) at the start of the conversation, then paste a prompt from [`examples/`](./examples/f1-v8-prompt.md).

</details>

### Use It

Ask in plain language:

```text
Use the explainer-video-director skill. Make a 30 s vertical pixel-art explainer on how a turbocharger works.
```

Or paste a ready-to-run prompt directly:
- [**F1 V8 Engine** (`examples/f1-v8-prompt.md`)](./examples/f1-v8-prompt.md) — full shot-by-shot direction with verified 2006–2013 FIA specs, Cosworth CA firing order (`1-5-2-6-4-8-3-7`), and arithmetic
- [**Jet Engine, Heart &amp; Centrifuge** (`examples/more-prompts.md`)](./examples/more-prompts.md) — three additional subjects covering fast machines, biological flow sequences, and spin/zoom ladders

---

## What's Inside

| File | Role |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Core 10-step workflow, 10 isolated review passes, 10-point rubric, hard caps &amp; failure modes |
| [`references/pacing-table.md`](./references/pacing-table.md) | Frame-accurate 30 s (`900`-frame) skeleton &amp; slow-motion `X2` speed ladder |
| [`references/look-bible.md`](./references/look-bible.md) | `270×480 @ 4x` pixel grid, 60% dark neutral palette, 1-block outline, checker dither &amp; low-poly variant |
| [`references/camera-and-transitions.md`](./references/camera-and-transitions.md) | 5-move camera vocabulary, 4 allowed transitions, silhouette &amp; vehicle framing rules |
| [`references/audio-sync-rulebook.md`](./references/audio-sync-rulebook.md) | Single event-list sync (flash + label + pulse on same frame), `-12` to `-14 LUFS`, hard-stop loop |
| [`references/shot-template-how-it-works.md`](./references/shot-template-how-it-works.md) | Fill-in-the-blank 13-shot template + slow-subject, character-led &amp; vehicle variants |
| [`examples/f1-v8-prompt.md`](./examples/f1-v8-prompt.md) | Benchmark F1 V8 prompt with verified sources &amp; derived math (`1,200 bangs/s`, `150 valve opens/s`) |
| [`examples/more-prompts.md`](./examples/more-prompts.md) | Ready-to-paste prompts for turbofan jet engine, human heart, and lab centrifuge |

---

## A/B Test Models

Use the same prompt to benchmark which model or video stack directs and produces the strongest explainer from identical direction:

1. Pick one prompt from `examples/` (start with [`f1-v8-prompt.md`](./examples/f1-v8-prompt.md)) — do **not** edit it between models.
2. Run each model under identical conditions: same skill installed (or none as a control), no extra hints, max 1 retry.
3. Require the same 3 deliverables: **sourced fact sheet**, **finished video**, and **self-scored rubric**.
4. **Check facts first** (wrong flat-plane firing order, rev limit, or bangs/sec triggers the hard cap of `6/10`), then score blind across all 10 lines.
5. Repeat on a second subject (heart or jet engine) to rule out a lucky single run.

<details>
<summary><strong>Copy-paste 10-point blind score sheet &amp; hard caps</strong></summary>

| # | Rubric Line | Model A | Model B | Model C |
| :-: | :--- | :---: | :---: | :---: |
| 1 | Hook (`0.0s` action + `0.5s` question/number) | | | |
| 2 | Facts (numbers, names &amp; sequence sourced) | | | |
| 3 | Hero visibility (large, bright, unobstructed) | | | |
| 4 | Real depth (perspective, 1 light, shadow, cut-open) | | | |
| 5 | One look (single grid, palette, outline &amp; font) | | | |
| 6 | Camera (few moves, motivated, every move lands) | | | |
| 7 | Pacing (long holds, breath, speed ladder → real speed) | | | |
| 8 | Text (1 number/caption, readable at phone size) | | | |
| 9 | Sound (event-synced machine audio, hard-stop loop) | | | |
| 10 | Payoff &amp; loop (felt ending, clean return to frame 0) | | | |
| — | **Hard caps applied** *(Fact error `≤6` · Dark/hidden hero `≤6` · Flat demo `≤5` · `<20s` `≤5`)* | | | |
| — | **Total / 10** | | | |

</details>

---

## Inspiration and Credits

The direction principles in this skill were distilled from watching and analysing public short videos by these creators — thank you for the craft benchmark:

- **@visualizemy_** — low-poly discipline (low triangle counts, tiny crisp textures shown without smoothing, snapped vertices, slicing the subject open, a new pose every sentence)
- **@scienceinbit** *(Science in 8bit)* — the five directing moves (single light, camera that lands, breath before action, smear frames on twos, hit lands on the frame)
- **@8bitscience** *(8bitScience)* — the centrifuge explainer used as the quality bar
- **8bitengineering** — engine explainers whose pacing, slow-motion speed ladder, captions, and sound-led rhythm informed the pacing, camera, and audio rulebooks

> [!IMPORTANT]
> This repository contains **no frames, clips, audio, or other material** from their videos — only original written direction and general technique observations. It is not affiliated with or endorsed by any of them. If you are one of the creators and want a credit changed or removed, please open an issue.

<details>
<summary><strong>Notes on verified facts</strong></summary>

Examples include real-world engineering figures (engine regulations, rev limits, firing orders) verified from the sources listed inside each example file at the time of writing, and every prompt instructs the model to verify them again. Where a fact is unpublished or disputed (such as most F1 V8 firing orders), the prompt states that explicitly and uses a cited version or omits it. Always verify numbers before publishing a video.

</details>

## License

[MIT](./LICENSE)

# REFERENCES - top-tier launch / product videos made with Astra 6.3 and Fable 5.2

Selection rule: work made **with** the top-tier model as the tool (Astra 6.3, Claude Fable 5.2), with a documented making-of or a shared prompt/recipe. Marketing roundups without a recipe were dropped.

## 1. Infera Lab 60-second launch film - made with GPT-6.3 Astra in Codex

- Source: "From Git Repo to 60-Second Product Film", dev.to - https://dev.to/killer_scofield_d2f41df11/from-git-repo-to-60-second-product-film-my-automated-video-workflow-with-gpt-63-astra-44oe
- Why top-tier: a real shipped launch film (60 s narrated, plus a 28 s music cut and 16 s horizontal/vertical cuts), built with Astra in Codex, Playwright, Kokoro ONNX and FFmpeg.
- The recipe:
  1. **Story before motion.** Every candidate shot must pass one invariant sentence: "When I do [action], [visible thing] changes, while [the anchor the viewer trusts] stays fixed." If a mute viewer can't name both within 5 s, the shot isn't ready.
  2. **A shot inventory with an honesty boundary:** for each shot, what is really captured from the app vs. what is post-production framing. Never let a 1.5 s cut imply a live generation that took longer.
  3. **Deterministic capture, not screen recording** (Playwright): block third-party traffic, pin samples locally, move the cursor off the element before every screenshot, wait on real state transitions (aria-pressed), and store click targets as fractions of the row width so 16:9 and 9:16 stay accurate.
  4. **A declarative timeline** (`story.json`): each frame resolves to the last shot whose start <= frame, so there is no second list of durations to drift.
  5. **An integer 30 fps clock with backpressure:** step `window.draw(t)` frame by frame and pipe JPEGs to FFmpeg with `drain`; tag bt601 -> bt709 explicitly.
  6. **Audio mastered offline:** local TTS, score ducked to 0.25, loudness normalised to -15 LUFS / -1.5 dBTP.
  7. **Two-pass QA:** a preview contact sheet at every cut boundary (frames before/after each cut) first, then the full encode checked with `ffprobe` (dimensions, fps, frame count) and `ffmpeg -xerror` (full decode).
  8. The same renderer was re-pointed at a second product to prove it wasn't overfitted.

## 2. Astra video gallery - 207 examples with prompts

- Source: https://github.com/GoEnhanceAI/awesome-gpt-6.3-astra-videos (also flowith-ai/awesome-gpt-6.3-astra: 2,896 Astra creations, 364 with code/demo/prompt/recipe)
- Why top-tier: made with Astra 6.3, each with its creator and, where shared, the original prompt or a paraphrase.
- What the prompts show: short, concrete shot briefs - subject, camera, material, light, duration (e.g. "Sunset forest drive from a custom-built renderer", 0:40, original prompt; "VRM avatar built from a drawing", 0:25; "Walking a rainy cyberpunk city in C++", 0:28). Most are single-idea, one-camera-move clips of 10-40 s.
- The transferable habit: **the prompt is the spec** - one action, one camera move, one material, a stated duration.

## 3. The Astra launch-video playbook (@beegnyc, provided by the user)

- 12-step editing skill for directing a launch video with Astra 6.3: brief -> reference sheet -> board to music -> coverage -> log takes -> motion pass -> assemble -> notes -> sound mix -> QC.
- Core rules worth keeping: work backward from the payoff, create the brief before touching motion, review with both eyes and ears, name what you could not check.

## 4. Claude Fable 5.2 official launch film - watched frame by frame

- Source: YouTube `6a1QSJlsYpU`. Measured: 18.548 s, 1280x720, 25 fps, 10 shots, cuts at 4.68/6.32/7.24/8.08/9.28/10.12/11.28/12.28/13.48 s.
- Shot lengths: 4.68 / 1.64 / 0.92 / 0.84 / 1.20 / 0.84 / 1.16 / 1.00 / 1.20 / 5.07 s - a 4.7 s continuous opener, a ~1.1 s montage, a 5 s end card.
- Recipe: bookend the opener and end card in the same world; one motif (a horizon) in every shot; analog texture plus technical overlays; the title only at the end, twice (model, then company mark); fast cuts between slow images.
- Same-title Sora 2 prompting guide (OpenAI) for shot craft: one camera move + one action per shot, action in beats, palette anchors, strip back when a shot misfires.

## The distilled recipe I applied

1. Story first, and each shot must name what changes and what stays fixed.
2. Hook at frame 0.
3. One camera move + one action per beat.
4. Real material over invented UI, with the captured-vs-framed boundary stated.
5. Render, then look at your own frames; fix what you see.
6. Two-pass QA: contact sheet at cut boundaries, then a full decode check.
7. One sound palette, measured loudness, headroom.
8. Give time back from setup to the payoff; land the reveal.
9. End card holds 2+ s with the real CTA.
10. Prompt-first: keep the prompt / composition source next to the output.

# REFERENCES - top-tier AI-made launch / product videos and their recipes

Selection rule: only examples whose maker and making-of are documented, and only work made with a top-tier model (OpenAI Astra 6.3, Anthropic Claude Fable 5.2, or a frontier video model). Marketing roundups without a making-of were dropped.

## 1. OpenAI GPT-6.3 Astra launch video (OpenAI, Dec 11 2026)

- Source: "How OpenAI made its Astra 6.3 launch video", Sulat AI & Tech News - https://news.sulat.com/2026/12/12/astra-launch-video/
- Why top-tier: OpenAI's own flagship launch, directed by Dominik Kundel (Codex at OpenAI), built with Codex on GPT-6.3 Astra.
- The recipe, as reported:
  1. The brief was one concept paragraph, not a script: a cursor, a zoom out to the Codex app, the model picker flipping 6.2 -> 6.3, example prompts, a finale in persistent mode.
  2. The model mined the team's Slack show-and-tell channel for material and returned 14 ideas in 18 minutes.
  3. The look came from a small, personal motion library of HyperFrames components, built by showing the model reference videos.
  4. One thread carried the whole film. Music was a separate thread.
  5. First cut: 52 s with sound effects, delivered 23 minutes after starting; final cuts 5.5 h in, 4K rendered elsewhere, ~30-40M tokens.
  6. It steered from a phone with voice dictation while the model worked in persistent mode (a 24-hour time budget instead of "stop when done").
  7. Review was visual: the model rendered contact sheets of its own frames, spotted a clipped send button and a title crossing a moving object, and fixed both.
  8. A second reviewer watched the render and gave three notes: one consistent sound palette (dry clicks for interface, rising sounds for generation, metallic for the 3D landing), less time on pickers and more on the final assembly, and a hush-rush-hit on the reveal.
  9. Loudness was measured at -16.1 LUFS with no clipping.

## 2. The 20-second self-made Astra film (reproduced loop)

- Source: same Sulat article - a repeatable run in Codex CLI 0.177.3 on gpt-6.3-astra, HyperFrames 0.10.36, 4 cores / 15 GB, 25-minute box.
- The recipe:
  1. Write the brief as the film's own voice ("as if the model had made it itself").
  2. Let the model invent the concept (a glossy orange spring that ties into a knot and reveals as the thing you were watching - closing line "I made this film").
  3. Render, then read contact sheets of your own frames, not just the code.
  4. Hand the render back to a model that can watch video for notes, paste the notes verbatim, ask for a second cut, keep v1.
  5. Measured result: 20.0 s, 1080p30, stereo SFX, second cut 14 minutes and +6M tokens.

## 3. Claude Fable 5.2 community films

- Source: rink1969/awesome-fable52-videos - https://github.com/rink1969/awesome-fable52-videos (videos, motion graphics, 3D scenes and games made with Claude Fable 5.2 in the first ~48 hours, each with the prompt the creator shared).
- Why top-tier: Anthropic's flagship generation model (Claude Fable 5.2, launched Nov 2026), and the collection is prompt-first.
- The recipe: every piece ships with its prompt. The reusable habit is prompt-first iteration - keep the prompt next to the output, change one variable at a time, and re-run.

## 4. Vendor shot-craft: Sora 2 prompting guide (OpenAI)

- Source: https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- Rules that transfer to any agent-made film:
  - Prompt like briefing a cinematographer who never saw your storyboard.
  - One camera move and one subject action per shot; describe the action in beats or counts.
  - Name framing, depth of field, lighting direction and 3-5 palette anchors.
  - Weak -> strong: "beautiful street at night" -> "wet asphalt, zebra crosswalk, neon signs reflecting in puddles".
  - Edit one change at a time on a pinned reference; if a shot misfires, strip the camera and the background before adding complexity back.
  - Dialogue and sound get their own blocks.

## The distilled recipe I applied

1. Brief is a concept paragraph with a story, not a list of features.
2. Hook at frame 0 - never an empty first frame.
3. One camera move + one action per beat; beats are counted, not adjective.
4. Real material over invented UI (the product's own screens and output).
5. Render, then look at your own frames; fix what you see, not what you intended.
6. A second pass gets a second reviewer's notes and keeps v1.
7. One consistent sound palette; measure loudness; no clipping.
8. Give back time from setup to the payoff, and land the reveal with a hush then a rush.
9. End card holds 2+ s with the CTA as the real command.
10. Prompt-first: keep the prompt / composition source next to every output.

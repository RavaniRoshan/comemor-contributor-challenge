# REVERSE-ENGINEERING - what the top-tier launch films actually do

## What I actually watched

- **Watched, frame by frame:** "Introducing Claude Fable 5.2" - Anthropic's official launch film (YouTube `6a1QSJlsYpU`). Downloaded with yt-dlp: 18.548 s, 1280x720, 25 fps, AV1/Opus, 953 KB. I extracted one frame per shot plus frames inside the opening take, and read them as images.
- **Not watched:** "Introducing GPT-6.3 Astra" (129 s) and "GPT-6.3 Astra made this entire video" (76 s). YouTube returned HTTP 403 to yt-dlp for both from this machine, so I have no frames from them. Their making-of is documented from the written breakdown in `REFERENCES.md`.

I can't play video like a person. What I can do - and did - is cut the file into frames, look at each one, and measure the edit.

## Measurements - Fable 5.2 launch

- Length 18.548 s = 464 frames at 25 fps.
- 9 cuts, at 4.68, 6.32, 7.24, 8.08, 9.28, 10.12, 11.28, 12.28, 13.48 s.
- Shot lengths: **4.68 / 1.64 / 0.92 / 0.84 / 1.20 / 0.84 / 1.16 / 1.00 / 1.20 / 5.07** seconds.
- Mean shot after the opener: **1.10 s**. The opener is 25% of the runtime; the end card is 27%.
- The opener is a continuous take: a figure walks the crest of a blue sphere horizon under a peach sky (0 s), the figure crests (1.5 s), and by 3.5 s the world has become a desert dune with two figures - no cut detected, the world changes inside the move.
- The end card has two beats: "Fable 5.2" (~15 s), then the Claude mark with "Claude" (~18 s), both over the same blue-horizon world as the opener.

## Look, read from the frames

- **One motif in every shot:** a curved horizon - the sphere, the dune, an eye-like disc, the curved chart lines, the aurora over a planet.
- **Scale:** tiny human figures against huge worlds.
- **Texture:** film grain, analog surfaces, macro bubbles, a leaf bud, translucent droplets.
- **Technical overlays on organic images:** a hex dump in the corner of a chart, a sketched coordinate plot - "model intelligence" suggested without showing a product.
- **Palette:** warm sand and peach sky against deep-space black, saturated planet blue, aurora green and magenta. From the extracted 8-colour palette (approximate): sand `#d9b98c`, peach `#e8b487`, planet blue `#3a6f9e`, cream `#efe3c8`.
- **Type:** none until the end - no captions, no feature text, no UI.
- **No product UI at all.** It is a mood film for a model, not a product demo.

## The recipe, measured

1. **Bookend.** The first and last frames share a world; the end card returns to the opener.
2. **Open long, cut fast, close long.** A 4-5 s continuous take, a montage of ~1 s shots, then a 5 s held end card.
3. **One motif per shot**, repeated until it reads as the brand.
4. **Analog texture + one technical overlay** carries the "intelligence" idea without showing the product.
5. **The title appears only at the end**, twice: the model name, then the company mark.
6. **The rhythm is in the edit**, not in camera shake - each image is slow, the cuts are quick.

## What I took into CoMemor v4

- **The recurring motif:** one underlined phrase per caption in the brand accent - my film's version of the horizon line.
- **Texture:** a deterministic SVG film-grain layer at 7% over the whole frame.
- **Rhythm:** the payoff is now two beats (2.8 s + 2.2 s) instead of one 5 s hold; average shot is ~3.6 s. A UI demo can't cut at 1.1 s and stay legible - the reference's number is the ceiling, not the target.
- **Already present:** the mark books the reveal and the end card.

## What does not transfer

The reference sells a feeling and shows no product. CoMemor's value is the console and the memory itself, so a no-UI film would hide the thing being judged. I kept its edit language and dropped its subject rule.

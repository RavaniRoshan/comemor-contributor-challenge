# REVIEW - CoMemor demo film

## v6 (final)

- Applied the Astra carrier principle: one continuous "memory spine" (an accent line with a node per scene) persists across every cut, plus the Fable bookend (the spine opens at the first memory and closes under the end card).
- `npx hyperframes check`: 0 errors.

## v5

- Music replaced after feedback that the first bed read as horror: new bed is "Hopeful" (FreePD, CC0), attenuated to 0.6. Measured on the render: -17.0 LUFS integrated, -19.2 dB mean, -4.4 dB peak, no clipping.
- Reference work deepened: watched the Astra-made 40 s telecom CM (@shota7180, continuous take with a golden-thread carrier) and the official Fable 5.2 launch film frame by frame; the written recipe is in `REFERENCES.md` and `REVERSE-ENGINEERING.md`.

## v4

- Reverse-engineered the official Claude Fable 5.2 launch film frame by frame (see `REVERSE-ENGINEERING.md`) and applied: a recurring underlined motif in every caption, a 7% deterministic film-grain layer, and a two-beat payoff (2.8 s + 2.2 s) for a faster edit rhythm.
- `npx hyperframes check`: 0 errors; MP4 probed at 32.0 s, 1920x1080, 30 fps, AAC audio at -16.6 dB mean / -1.7 dB peak.

## v3

- Applied the distilled recipe from `REFERENCES.md`: the hook (first error + session tag) is on screen at frame 0; a dry SFX palette (interface click on each cut, a whoosh into the reveal, a tonal hit as the rule draws) sits under the CC0 bed; loudness re-measured at -16.6 dB mean / -1.7 dB peak, no clipping.
- `npx hyperframes check`: 0 errors after the change.

## v2

- `npx hyperframes check`: 0 errors. Contrast 28/28 WCAG AA, layout 0 issues, motion 0 errors.
- Frames reviewed as contact sheets at 1.5, 5, 9, 14.8, 19.6, 25.5, 30.5 s.
- Rendered MP4 probed: 1920x1080, 30 fps, 32.0 s, H.264 + AAC, 4.2 MB; audio mean -16.6 dB, peak -1.7 dB.
- Fixed after looking: missing asset reference (404), empty frame 0, sub-28 px labels, short caption holds, closing URL hold, and the music level (first render peaked at -16.8 dB, raised by +6 dB on the clip).

## Open warnings and the call on each

- `nested_structure_needs_subcomposition` (x7) and `timeline_track_too_dense`: the seven scenes live in one `index.html` with one root timeline. Accepted to keep the render deterministic under a same-day deadline; each scene is a separate `<section class="clip">` with stable ids, so splitting into `compositions/` later is mechanical.
- `duplicate_media_discovery_risk`: the CoMemor mark appears in two scenes from the same file. Both are styled differently and carry distinct ids; the render shows both correctly.

## Known limits

- The Memory Console screens are real captures; the terminal panels are HTML typeset from the real session output, not a screen recording.
- No voiceover: this environment cannot synthesize speech offline. The music bed is CC0 and the only audio track.

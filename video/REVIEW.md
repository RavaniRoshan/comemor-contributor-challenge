# REVIEW - CoMemor demo film

## v2 (final)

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

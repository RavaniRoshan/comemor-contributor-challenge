# REVIEW - CoMemor demo film

## What was checked

- `npx hyperframes check` - 0 errors. Contrast 28/28 text checks pass WCAG AA; layout 0 issues across 10 samples; motion 0 errors.
- Snapshots at 1, 3.4, 6, 8.9, 11.5, 14.6, 18, 19.6, 24 and 25.75 s, read as contact sheets.

## Open warnings and the call on each

- `nested_structure_needs_subcomposition` (x5) and `timeline_track_too_dense`: the five scenes live in one `index.html` with one root timeline. Accepted for this 26 s cut to keep the render deterministic under a same-day deadline; the scenes are separate `<section class="clip">` blocks with stable ids, so splitting into `compositions/` later is mechanical.
- `film_silent`: no TTS or music-generation tooling is available in this environment (the doctor reports Kokoro, MusicGen and whisper as unavailable), and no cleared music library is installed. The film is captions-led by design; adding a bed later needs only an `<audio>` clip on its own lane.

## Things fixed after looking

- Missing dashboard asset reference (404) - asset filenames were normalized to what the composition references.
- Frame 0 was empty - the terminal is now on screen at 0 s and only its lines cascade in.
- Terminal and end-card text raised to the 28 px floor.
- Captions and the closing URL re-timed to clear the read-time floor.

## Known limits

- The dashboard screenshot is a real capture of the Memory Console on the demo workspace; the terminal panels are HTML typeset from the real session output, not a screen recording.
- No voiceover: the environment cannot synthesize speech offline.

# SPEC - CoMemor demo film (v2)

GOAL: the viewer gets that CoMemor turns a repeated error into an instantly recalled fix, and trusts it because it shows its real numbers.

OUTPUT: HyperFrames, 1920 x 1080, 30 fps, 32 s (960 frames), with a CC0 ambient music bed.

TIME: 32 s. Sound: a dry SFX palette (click on cuts, whoosh into the reveal, tonal hit on the rule) plus the music bed:  "Space Ambience" (FreePD.com, CC0 1.0, via the SoundSafari/CC0-1.0-Music archive), first 34 s trimmed to 32 s with 1.5 s fade-in and 3 s fade-out, clip gain +6 dB (rendered mean -16.6 dB, peak -1.7 dB).

LOOK:
- ground #070d18 (the Memory Console's own dark) with an 80 px technical grid at 6% opacity and an elliptical vignette; panel #0b1220, hairline #1e293b.
- ink #e5e7eb, muted #94a3b8, accent #3b82f6, success #22c55e, danger #ef4444, warn #f59e0b - status colours stay meaningful.
- display Inter 800, 52-58 px titles, tracking -0.01em; subhead Inter 500 40 px; caption Inter 500 34 px muted; terminal and metadata JetBrains Mono 28-30 px.
- medium: the product's real UI (Memory Console captures) plus terminal panels typeset from the real session output; no invented product UI.
- depth: flat UI, panel shadow 0 24px 60px rgba(0,0,0,0.38).

OBJECTS: the terminal window (mono title bar, real error text), the session tags (session 1-3), the patch (- / + lines), the record line, the exact-match card with the real fingerprint, the Memory Console screens (security, overview), the CoMemor mark, and the command `npx comemor`.

MOTION: stage entrances x 40 -> 0 with power4.out, 0.35 s; stacked lines stamp in x -12 -> 0; the match card scales 0.97 -> 1; the fingerprint underline scaleX 0 -> 1 on power2.inOut; the payoff screenshot pushes 1.05 -> 1 over 3.4 s. One hero move per scene.

SHOTS:
- 0.0-3.6 s: the same TypeError in three sessions, tagged. Caption at 1.6 s: "Same error. Third session."
- 3.6-7.0 s: reveal - mark, accent rule, "Engineering memory for AI coding agents", "local-first / deterministic / zero telemetry".
- 7.0-12.0 s: `find_fix` -> no matches; the patch stamps in; `record_failure -> rec_6c2c14839ac2`. Caption: "Fix once. Record what worked."
- 12.0-17.6 s: the error returns; `find_fix`; exact-match card, fingerprint underline, `similarity 1.00`. Caption: "Same error. The fix comes back."
- 17.6-22.6 s: the Security screen with three real numbers - 1 quarantined, 1 proposal queued, 0 commands executed. Caption: "Quarantined, audited, never executed."
- 22.6-27.6 s: the Overview screen, slow push. Caption: "The repo's memory, inspectable."
- 27.6-32.0 s: end card - mark, `npx comemor`, "Fail once. Fix once. Remember forever.", the repo URL, held 2 s.

BANNED: dark void with small floating elements; glow / neon / particles; purple or blue mesh gradients; three cards in a row as the whole film; title over a dimmed screenshot; the logo docked in a corner; everything fading and sliding up.

QA: frames at 1.5, 5, 9, 14.8, 19.6, 25.5 and 30.5 s, reviewed as a contact sheet; MP4 probed after render (1920x1080, 30 fps, 32.0 s, AAC audio, mean -16.6 dB, peak -1.7 dB).

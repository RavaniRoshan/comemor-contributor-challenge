# SPEC - CoMemor demo film

GOAL: the viewer gets that CoMemor turns a repeated error into an instantly recalled fix, and trusts it because it shows its real numbers.

OUTPUT: HyperFrames, 1920 x 1080, 30 fps, 26 s (780 frames), silent (no TTS/music tooling in this environment).

TIME: 26 s. No music. Captions carry the narration; each caption holds at least 2 s.

LOOK:
- ground #070d18 (the Memory Console's own dark), panel #0b1220, hairline #1e293b.
- ink #e5e7eb, muted #94a3b8, one accent #3b82f6 (fingerprint + one word per shot), success #22c55e (verified / exact match), danger #ef4444 (the error / quarantine) - status colours stay meaningful.
- display Inter 800, 96 px, tracking -0.02em; subhead Inter 500, 40 px; caption Inter 500, 34 px, muted; terminal JetBrains Mono 27 px / 1.6.
- medium: the product's real UI (dashboard screenshots) plus a terminal panel drawn from the product's own palette; no invented product UI.
- depth: flat UI; panel shadow 0 24px 60px rgba(0,0,0,0.35); no grain, no vignette (screens must stay legible).

OBJECTS:
- terminal window: title bar with the mono label `node calc.js`, dark body, real error text.
- the recorded fix line: `record_failure -> rec_6c2c14839ac2` in success green.
- exact-match card: `exact match`, the real fingerprint `sha256:6451cfbc...f328d`, `similarity 1.00`.
- the Memory Console screenshot (records screen, 2 of 2 loaded, verified 20.6%, quarantined 1).
- the CoMemor mark (brand file assets/logo-dark.png) and the command `npx comemor`.

MOTION:
- enter: power4.out, 14 frames. move: power2.inOut, 12 frames. exit: power2.in, 10 frames. stagger: 4 frames.
- one hero move per shot: S1 the terminal lines cascade; S2 the patch lines stamp in; S3 the fingerprint underline draws; S4 the screenshot settles 1.06 -> 1.0; S5 the mark lands.

SHOTS:
- 0.0-4.6 s: terminal, real TypeError appears line by line (red last line). Caption at 2.8 s: "Same error. Third session in a row."
- 4.6-10.0 s: `find_fix` -> `"matches": []`; the patch (- red, + green); `record_failure -> rec_6c2c14839ac2`. Caption at 8.2 s: "Fix it once. Record what worked."
- 10.0-16.0 s: the error again, `find_fix`, then the exact-match card with the fingerprint underline drawing. Caption at 13.4 s: "It comes back. Memory hands it back."
- 16.0-21.4 s: the real Memory Console records screen, 1280 px wide, settling; Caption at 18.2 s: "Verified, quarantined, audited - honestly."
- 21.4-26.0 s: end card - mark lands, `npx comemor`, "Fail once. Fix once. Remember forever.", `github.com/CoMemor/CoMemor`, held 2 s.

BANNED: dark void with small floating elements; glow / neon / particles; purple or blue mesh gradients; three cards in a row; title over a dimmed screenshot; the logo docked in a corner; everything fading and sliding up.

QA: frame at 1 s (error legible), 6 s (patch readable), 11.5 s (exact match + fingerprint), 18 s (dashboard legible at 1080p), 24 s (end card lockup), 26 s (nothing clipped).

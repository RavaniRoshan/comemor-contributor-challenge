# CoMemor Contributor Challenge - Submission

My contribution to the [CoMemor Contributor Challenge](https://unstop.com/hackathons/comemor-contributor-challenge-comemor-1825938) (Unstop, 26 Nov - 15 Dec 2026), an open-source sprint on the [CoMemor](https://github.com/CoMemor/CoMemor) MCP memory server for AI coding agents.

## The contribution

| | |
|---|---|
| Issue | [CoMemor/CoMemor#54](https://github.com/CoMemor/CoMemor/issues/54) - filed and claimed |
| Pull request | [CoMemor/CoMemor#55](https://github.com/CoMemor/CoMemor/pull/55) |
| Branch | `fix/jsonl-append-truncation` on [RavaniRoshan/CoMemor](https://github.com/RavaniRoshan/CoMemor) |
| LinkedIn post | [Published post](https://www.linkedin.com/feed/update/urn:li:activity:7538552797869428736/) |
| Patch | [`0001-fix-storage-jsonl-append.patch`](./0001-fix-storage-jsonl-append.patch) |

## The bug

The JSONL record and verification-event logs were pre-created with `fs.writeFileSync(path, '')`. The default `w` flag **truncates**, so two processes starting in a fresh workspace could interleave like this:

1. Process A checks the file: absent
2. Process B checks the file: absent
3. A creates the file, locks it, appends record 1, releases
4. B opens the file with flag `w` and truncates it - record 1 is silently lost
5. B locks it and appends record 2

The whole point of the proper-lockfile usage in this storage layer is lossless multi-process appends, so this was a real (if narrow) data-loss window.

## The fix

Create the files with append semantics, which never truncate an existing file:

```ts
fs.writeFileSync(path, '', { encoding: 'utf8', flag: 'a' });
```

Applied at all four call sites: `appendLockedJsonl`, `appendLockedJsonlSync`, the `JsonlStorage` constructor, and the `VerificationEventStore` constructor.

## Tests

Two regression tests reproduce the exact interleaving (the existence check observes the file as absent after another writer's append):

- `tests/unit/storage.test.ts` - record log via `appendLockedJsonl`
- `tests/unit/verificationEvents.test.ts` - event log via the `VerificationEventStore` constructor

Both fail on the old code with the seeded record lost, and pass with the fix.

## Verification

```
npm run check
# 40 test files, 449 tests passed (main baseline: 447)
```

## Ready-to-paste submission proof

The challenge brief asks for three things on Unstop during the submission window:

```text
GitHub username: RavaniRoshan

PR link:        https://github.com/CoMemor/CoMemor/pull/55
Issue link:     https://github.com/CoMemor/CoMemor/issues/54

LinkedIn post:  https://www.linkedin.com/feed/update/urn:li:activity:7538552797869428736/
```

The LinkedIn post tags the CoMemor page and carries `#comemor #comemorcontributor #opensource #mcp`.

## Side quest - Build & Showcase

A real CoMemor session on a tiny demo project (a Node shop calculator with a `TypeError: Cannot read properties of undefined (reading 'fee')`):

- Recorded the real failure, fixed it, recorded the fix, and reported the verification outcome (Wilson lower bound 20.6%, not a fake 100%).
- Reintroduced the bug byte-for-byte: `find_fix` returned the stored fix with an exact SHA-256 fingerprint match.
- Recorded a prompt-injection-looking fix: quarantined instead of handed back.
- Proposed `npm install` through `verify_fix`: queued in the proposal audit with the lifecycle-script reason; `rm -rf` was denied outright.

Dashboard screenshots (Overview, Memory records, Security, Proposal audit) are in [`sidequest/`](./sidequest). LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7538565330038726657/

Demo film (32 s, 1920x1080, built with HyperFrames, CC0 ambient score): [`video/comemor-demo.mp4`](./video/comemor-demo.mp4) - the error, the recorded fix, the exact-match recall and the Memory Console. Composition source, spec and review notes are in [`video/`](./video).

## Timeline

- 15 Dec 2026: issue #54 filed and claimed, PR #55 opened, CLA signed, LinkedIn post published.
- CLA check: passing. CI runs await maintainer approval for a first-time contributor.

## AI assistance

Developed with Kimi Code (Kimi) for analysis and implementation. All tests were run locally, and the browser actions (LinkedIn post) were performed through the user's own session.

## License

This contribution follows the CoMemor project's [GPL-3.0-only](https://github.com/CoMemor/CoMemor/blob/main/LICENSE) license and [CONTRIBUTING.md](https://github.com/CoMemor/CoMemor/blob/main/CONTRIBUTING.md).

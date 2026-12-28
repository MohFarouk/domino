# Testing

Testing combines deterministic harnesses, responsive checks, council/code review, and real Free4Talk room play. Simulation alone is not treated as proof of multiplayer behavior.

## Covered checks

- Rules: dealing for every mode, legal ends, doubles, drawing, passing, blocked rounds, redeal offer, team vote, scoring, and match end at 101
- Multiplayer identity: two accounts on one table with separate hands and reciprocal counts
- Privacy: targeted private hands, viewer state without hands, strict participant-seat matching
- Recovery: owner refresh, stale intent rejection, duplicate intent rejection, forged owner/controller rejection
- Interface: lobby, mode selection, control transfer, table management, turn lamp, centered hand, preserved human name frames, softened last-tile marker
- Computer pacing: readable delay in every mode, including two humans with one computer
- Responsive sizes: 720x720, 1280x720, 700x430, 320x430, and Free4Talk room-sized layouts
- Static checks: JavaScript syntax in all builds and no em dash in the game interface
- Free4Talk handshake: `READY` sent exactly once after listener registration, never re-sent while waiting or after boot

## Prepared local build (pending upload)

- Change: `READY` exactly once per Free4Talk guidance; bounded readiness retry removed from all three builds
- Free4Talk file: 381,503 bytes, 5,028 lines
- SHA-256: `221f7d410e49be49b1f75a974fd562e8571be45b1702e114464075ee5c88cc6c`
- READY-once harness: PASS (no repeat `READY` past two 3-second diagnostic intervals; boot completes on `ME` + `PARTICIPANT_LIST` + `DISPLAY_MODE` + parent `READY`)
- Comprehensive harness: PASS at 720x720, 1280x720, 700x430, 320x430
- JavaScript syntax: PASS in free4talk, production, and standalone builds; no em dash

## Last verified published build

- Commit: `792484c` on 2026-12-28 (Africa/Cairo)
- Default mode: two players
- Free4Talk file: 381,450 bytes, 5,026 lines
- SHA-256: `b60b1b352e7fcaeaa3f0abb816f53fa8e20d951d7416037bb26f65df5f35be22`
- GitHub Pages deployment: #27 successful
- Real-room check: Domino launched in Developer Mode with two players selected by default and solo play still available

## Before a release

1. Verify the exact file size, line count, commit, and SHA-256.
2. Run the comprehensive and regression harnesses.
3. Publish through GitHub Pages and confirm deployment success.
4. Remove and re-add Domino in a Developer Mode room.
5. Check the lobby and play at least one real turn sequence.
6. Record what was verified and what still needs human room testing in the commit message.

## Verification limits

Harness and simulation results verify deterministic rules, projections, and layout states; they do not by themselves prove live Free4Talk behavior. Real-room checks so far include Developer Mode launch, two-account separate hands in an earlier build, a two-human plus computer team sequence, and default two-player selection in the current published build.

Still requiring broader human room verification before claiming complete live coverage: four real humans completing vote/deal/round, viewer promotion and role switching, owner refresh and departure in the live platform, guest leave/rejoin, minimized audio, long names, and a range of real mobile devices and network conditions.

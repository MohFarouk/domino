# Changelog

All notable changes to Domino are recorded here. Dates use Africa/Cairo time.

## 2026-12-28

### Added

- Deliberate computer pacing in every mode so players can follow each move
- Professional project documentation package prepared locally: architecture notes, flowcharts, rules, privacy notes, testing notes, and screenshots (not part of commit `792484c` until uploaded)

### Changed

- Two players is now the default mode; solo play against the computer remains available
- Bottom hand is centered on the dock axis where space allows
- Human profile name frames are preserved between renders instead of being recreated after every move
- Last played tile marker is lighter and no longer uses a strong gold glow

### Fixed

- Free4Talk readiness is now sent exactly once after listener registration, with no bounded retry, per Free4Talk guidance

- Four-player vote projection when hands have not been dealt yet
- Owner refresh recovery and stale-session handling
- Intent fencing against stale, duplicate, and forged actions
- Early private-hand handling before matching public state arrives
- Strict participant-seat identity checks

### Verified

- Commit `792484c` on 2026-12-28 (Africa/Cairo), GitHub Pages deployment #27
- Real Free4Talk Developer Mode room launch with two players selected by default

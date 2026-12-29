# Domino

**Egyptian Classic Domino by Farouk**

Domino is a free, non-commercial Egyptian classic domino game built as a Free4Talk External App. It opens ready for two players, with solo play against the computer, three-player games, and four-player team games also available.

> **Status:** implemented and playable in Free4Talk Developer Mode; not yet submitted to or approved for the Free4Talk App Store. A standalone room-code version, [Domino Rooms](https://github.com/MohFarouk/domino-rooms), is also available at https://domino.mohfarouk.workers.dev/. See [Roadmap](docs/ROADMAP.md) and [Testing](docs/TESTING.md) for what has and has not been verified.

**Play:** https://mohfarouk.github.io/domino/

![Domino game in a Free4Talk-sized room](docs/screenshots/game-room.png)

## Features

- Two players by default, ready for social play in a Free4Talk room
- Solo play against the computer
- Three players, each playing alone
- Four players in two teams, with partners seated opposite each other
- Spectators can watch without receiving any player's hand
- Arabic and English interface
- Egyptian ahwa terminology and an illustrated in-game guide, **قاموس القهوة / How to Play**
- Drag a tile toward the end where it should be played
- Turn lamp, score display, round results, and match results
- Three computer levels: **مبتدئ / Beginner**, **لاعب قهوة / Café Player**, and **أسطى القهوة / Ahwa Master**
- Deliberate computer pacing so every move is easy to follow
- Synthesized table sounds with a mute control
- Responsive layout for desktop, mobile, narrow screens, and Free4Talk room sizes; on phones the whole table fits one screen with no page scroll while dragging a tile. Lobby controls (mode, players, computer level, start and similar buttons) respond only to the controller, so other players and spectators cannot change the setup. If a player leaves during a match, a 60-second grace period starts only after they have left; a computer stand-in plays their seat in the meantime and is shown as a stand-in, not under the leaver's name. The leaver's seat opens to another player only at a round boundary, never in the middle of a round. End-of-round and end-of-match card showing the result, score lines and round, with the next step button and a note when the next round starts automatically

![Domino on a mobile-sized screen](docs/screenshots/game-mobile.png)

## How to play

These are the house rules implemented in Domino, following Egyptian ahwa play as chosen for this game. Domino rules vary by place and group, so this is not a claim that every Egyptian game uses identical scoring, opening, redeal, or blocked-round rules.

The match is played to **101 points**.

| Mode | Tiles | Boneyard |
| --- | ---: | --- |
| Against the computer | 7 each | Yes |
| Two players | 7 each | Yes |
| Three players | 9 each | No; the 0-0 tile is removed |
| Four players, two teams | 7 each | No |

- Match either open end of the chain with the same number.
- Doubles are placed crosswise.
- In two-player and solo games, draw from the boneyard until you can play. Pass only when the boneyard is empty and no tile can be played.
- In three-player and team games, pass when no tile can be played.
- The player who plays the last tile scores the pips remaining in the opponents' hands.
- In team games, only the opposing team's remaining pips are scored.
- If the round is blocked, the lowest hand wins the opponents' remaining pips. A tied blocked round scores no points.
- Before the first tile, a player holding five or more doubles may ask for a redeal.
- In team games, seated players vote before the match on how a blocked round is scored.

### Egyptian names

Numbers: **أَبْيَض، يِك، دُو، سِه، جِهَار، بِيش، شِيش**

Doubles: **بَلَاطَة 0-0، هَبِيك 1-1، دُوبَارَة 2-2، دُوسَة 3-3، دُرجي 4-4، دَبْش 5-5، دُش 6-6**

## Free4Talk requirements applied

Domino was designed around Free4Talk External App requirements and conditions: root `index.html`/`icon.png`, GitHub Pages hosting, parent-origin `postMessage`, temporary participant IDs, official profile frames for names/avatars, owner-managed state with guest intents, minimized-mode muting, no separate login or personal-data collection, and free non-commercial play. The requirement-by-requirement evidence is in [Free4Talk compliance checklist](docs/COMPLIANCE.md).

- Player names and avatars come automatically from Free4Talk room profiles.
- There is no separate login or name entry in the Free4Talk version.
- The room owner's browser is the authority for the match. Other players send move intents, which are validated before they are applied. This prevents guests from directly changing state, but it is not anti-cheat against a modified or malicious owner client: the owner device necessarily holds the full match state. See [Privacy and security](docs/PRIVACY-SECURITY.md).
- Each player receives only their own hand. Spectators receive the public table state, scores, counts, and turn, never private hands or boneyard order.
- Table control starts with the player who opened the app and can be transferred explicitly.
- The app mutes when Free4Talk reports that it is minimized.

## Privacy

Domino itself has no account system, analytics, advertising, or personal-data collection backend.

- No Domino account or registration
- No ads, purchases, gifts, or paid features
- No analytics, tracking, or fingerprinting added by Domino
- No external login in the game
- Only language and computer-difficulty preferences are stored locally in the browser
- Free4Talk supplies temporary, room-scoped participant IDs and renders names/avatars through its own profile frames; Domino uses the IDs in memory for seats and message routing and does not store name text
- Free4Talk and GitHub Pages necessarily process ordinary connection and platform data under their own policies; Domino does not control that processing

## Technology

The Free4Talk build is a single self-contained `index.html` using HTML, CSS, JavaScript, inline SVG tiles, Web Audio sounds, and Free4Talk `postMessage` communication. It has no build step and makes no external font or asset requests.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Flowcharts](docs/FLOWCHARTS.md)
- [Rules](docs/RULES.md)
- [Free4Talk integration](docs/FREE4TALK.md)
- [Free4Talk compliance checklist](docs/COMPLIANCE.md)
- [Privacy and security](docs/PRIVACY-SECURITY.md)
- [Testing](docs/TESTING.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## Repository layout

```text
index.html
icon.png
README.md
CHANGELOG.md
CONTRIBUTING.md
LICENSE.md
SECURITY.md
docs/
  ARCHITECTURE.md
  FLOWCHARTS.md
  RULES.md
  FREE4TALK.md
  COMPLIANCE.md
  PRIVACY-SECURITY.md
  TESTING.md
  ROADMAP.md
  screenshots/
    game-room.png
    game-mobile.png
```

Last verified published build: commit `792484c` on 2026-12-28 (Africa/Cairo), GitHub Pages deployment #27. A prepared local build after that commit sends Free4Talk `READY` exactly once (381,503 bytes, SHA-256 `221f7d410e49be49b1f75a974fd562e8571be45b1702e114464075ee5c88cc6c`); this documentation package and that build are not part of the published deployment until they are uploaded.

`index.html` and the 48×48 `icon.png` stay at the repository root for GitHub Pages and Free4Talk.

## Creator

Created by **Farouk**.

## License and credits

Copyright © 2026 Farouk. All rights reserved. No open-source license is granted for the game code, artwork, sounds, or documentation unless Farouk adds a separate license to this repository; see [LICENSE.md](LICENSE.md).

The embedded Amiri font subset is third-party software used under the SIL Open Font License 1.1, separately from the game's copyright. Its full notice is included in `index.html`.

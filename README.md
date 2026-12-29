# Domino

**Egyptian classic domino by Farouk, for Free4Talk.** Arabic and English, phone and PC.

**Play:** https://mohfarouk.github.io/domino/

![Table gameplay](docs/screenshots/free4talk-table.png)

## What it is

A free Egyptian ahwa domino game as a Free4Talk External App. Solo against the computer, 2 players, 3 players, or 4 players in two teams with partners opposite. Spectators watch without seeing hands.

## Modes

- Computer: 7 tiles each, draw from the boneyard.
- 2 players: 7 each plus boneyard.
- 3 players: 9 each, the double blank sits out, no draw.
- 4 players teams: all 28 tiles dealt, partners opposite.
- Short game option, three computer levels, synthesized sounds with mute.

## Rules in short

- The set has 28 tiles, blank to six. Every number appears in seven halves.
- Match either open end. Doubles sit crosswise. No match: draw where the mode allows, otherwise pass.
- Finish your tiles or block the table. The lightest hand wins the round and scores the opponents' remaining pips. First to 101 wins the match.
- Cafe rules: five or more doubles in the opening hand may claim a redeal before the first tile. Five of one suit plays normally. A tied block vote locks the table.
- Egyptian names: أبيض، يك، دو، سه، جهار، بيش، شيش, and doubles بلاطة، هبيك، دوبارة، دوسة، دورجي، دبش، دش.

![How to Play catalog](docs/screenshots/free4talk-how-to-play.png)

## Table controls

- Manage: tap any two players to swap them. Every pairing is reachable and partners stay opposite.
- Team opener: either teammate may open the round. The first tile locks the opener.
- Restart is controller only, with confirmation, while waiting for players.
- A leaver is covered so the table can continue.

![Phone layout](docs/screenshots/free4talk-phone.png)

## Run and deploy

The game is the root `index.html` with `icon.png` beside it. No build step and no dependencies. Open the file in a browser, or serve the folder with any static host. This repository deploys with GitHub Pages from `main`.

## Tech and privacy

Plain HTML, CSS, and JavaScript in one file. Free4Talk provides the room and player identity. Hands are sent only to their owner. No accounts, no tracking, no ads.

Standalone room-code version: https://github.com/MohFarouk/domino-rooms

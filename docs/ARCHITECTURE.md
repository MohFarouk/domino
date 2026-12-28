# Architecture

Domino is a single-table, owner-authoritative game. The Free4Talk build is one self-contained `index.html` at the repository root; documentation and screenshots do not change the published app path.

## Components

```mermaid
flowchart LR
  F[Free4Talk room] -->|postMessage| A[Domino iframe]
  A --> O{Room role}
  O -->|Owner| E[Authoritative game engine]
  O -->|Guest| I[Move intents]
  I -->|TCP participant message| E
  E --> P[Per-recipient projection]
  P --> S[Public table state]
  P --> H[Private hand for its owner only]
  P --> V[Viewer state without hands]
  E --> U[Responsive Arabic/English UI]
```

- **Game engine:** dealing, legal moves, drawing, passing, blocked rounds, scoring to 101, team vote, redeal offer, and honest computer play.
- **Owner authority:** the Free4Talk room owner's browser validates turn, tile ownership, session, game, epoch, revision, and duplicate intent IDs before applying an action.
- **Projection:** public state is separated from private hands. A seated player receives only their own hand; viewers receive names, scores, counts, turn, chain, and boneyard count.
- **Presentation:** inline SVG tiles, CSS layout, Web Audio sounds, Arabic/English text, and the in-game **قاموس القهوة / How to Play** guide.
- **Identity:** Free4Talk supplies temporary participant IDs. Names and avatars are displayed through official Free4Talk profile frames; the app does not read or store name text.

## Invariants

1. One room session has one authoritative table.
2. Guests never deal or mutate a private copy of the match.
3. Private hands and boneyard order are never broadcast.
4. A stale, replayed, forged, or out-of-turn intent cannot change the match.
5. Table control starts with the opener and changes only by explicit transfer.
6. The board does not scroll or pan during drag; only the guide scrolls internally.

See [Flowcharts](FLOWCHARTS.md), [Free4Talk integration](FREE4TALK.md), [Free4Talk compliance checklist](COMPLIANCE.md), and [Privacy and security](PRIVACY-SECURITY.md).

## Trust boundary and limitations

Owner-authoritative play is a consistency and guest-validation model, not a complete anti-cheat system.

- Guests cannot directly deal, mutate authoritative state, or receive another player's private hand through the normal protocol.
- The owner browser holds every hand and the boneyard order so it can validate and project state. A modified or malicious owner client could therefore inspect or alter the match. Domino does not claim protection against that owner.
- Free4Talk participant IDs are temporary and room-scoped, not persistent signed identities. Domino trusts the host-provided sender and participant list; it does not add cryptographic player authentication.
- There is no Domino server to arbitrate disputes, persist a match, or transfer authority. If the owner leaves, play pauses or ends safely rather than migrating to another browser.
- Owner refresh recovery uses a newer owner epoch to reject stale state, but it is still recovery within the same platform trust model, not server-backed persistence.

## Lifecycle

Implemented lifecycle: boot and listener registration, waiting for Free4Talk identity/participants, lobby and role choice, optional computer fill confirmation, team blocked-round vote, deal, optional five-doubles redeal, play, round reveal, next round, and match end at 101. Minimized display mode mutes audio. Owner departure is a limitation of the platform model, not a host-migration feature.

Planned, not implemented: a standalone server-authoritative version with entered names and six-digit room codes. That design would move authority off a player's browser; it should not be read as a property of the current Free4Talk build.

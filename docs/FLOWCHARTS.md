# Flowcharts

## Joining and starting

```mermaid
flowchart TD
  A[Open Domino in a Free4Talk room] --> B[Register message listener]
  B --> C[Validate parent origin and source]
  C --> D[Receive ME, participants, display mode, and parent READY]
  D --> E{Owner or guest?}
  E -->|Owner| F[Create the one authoritative lobby]
  E -->|Guest| G[Join as player or viewer]
  F --> H[Controller selects mode]
  G --> H
  H --> I{Enough seated players?}
  I -->|No| J[Ask before filling seats with computer players]
  I -->|Yes| K[Start match]
  J --> K
  K --> L{Four-player teams?}
  L -->|Yes| M[Seated players vote on blocked-round scoring]
  L -->|No| N[Deal]
  M --> N
```

## Playing a turn

```mermaid
flowchart TD
  A[Current player drags a tile] --> B{Legal end chosen by drag direction?}
  B -->|No or ambiguous| C[Tile returns to hand]
  B -->|Yes| D[Send one intent]
  D --> E[Owner validates identity, turn, tile, session, revision]
  E -->|Invalid| F[Reject without changing state]
  E -->|Valid| G[Apply move once]
  G --> H[Broadcast public state]
  G --> I[Send each private hand only to its player]
  H --> J{Round or match finished?}
  I --> J
  J -->|No| K[Light next player's lamp]
  J -->|Round| L[Reveal hands and show round card]
  J -->|Match| M[Show winner at 101 or more]
```

## Computer turn

```mermaid
flowchart LR
  A[Computer turn] --> B[Deliberate readable delay]
  B --> C{Legal tile?}
  C -->|Yes| D[Choose with public information only]
  C -->|No, boneyard available| E[Draw one tile at a time]
  E --> C
  C -->|No, cannot draw| F[Pass]
  D --> G[Softly mark last played tile]
  F --> G
```

Normal computer moves take about 1.3-1.8 seconds. Consecutive computer turns are capped so the table stays readable without long dead time.

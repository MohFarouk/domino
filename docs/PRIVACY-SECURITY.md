# Privacy and security

## Privacy

Domino is free and non-commercial.

- No ads, purchases, gifts, premium features, or payment redirects
- No account, registration, email, phone, or external login
- No analytics, tracking, fingerprinting, or personal-data collection backend added by Domino
- No external font, asset, API, or analytics requests in the Free4Talk build
- Only language and computer-difficulty preferences may be stored locally in the browser, guarded with `try/catch`
- Free4Talk participant IDs are temporary, room-scoped, held in memory for seats/routing, and are not used by Domino to identify people across rooms
- Free4Talk and GitHub Pages process ordinary platform and connection data under their own policies; that processing is outside Domino's control

Names and avatars are rendered by Free4Talk profile frames. Domino does not read, scrape, or store the text of a player's name.

## Hand privacy

The owner projects state separately for every recipient:

- Public state: chain, scores, tile counts, turn, mode, round, and boneyard count
- Private state: only the recipient's own hand
- Viewer state: public state only, with no hand

Opponents' hands and boneyard order are not broadcast to guests or viewers. Hands are revealed only when a round ends. The owner browser necessarily holds the full state, so this is hand privacy from other participants in normal operation, not protection against a modified or malicious owner client.

## Intent validation

Guest actions are intents, not trusted state changes. The owner checks the host sender, participant list, controller role where required, session, owner epoch, game, revision, turn, tile ownership, legal end, and duplicate intent ID. Stale, duplicate, out-of-turn, or guest-forged actions are rejected in normal operation. This is not complete anti-cheat: there is no server authority or cryptographic player authentication, and the owner client is trusted.

The computer player uses public information and its own hand only. It does not inspect opponents' hands or boneyard order.

## Reporting a problem

Please open a GitHub issue without including private room links, personal information, passwords, or verification codes.

# Free4Talk integration

Domino is an External App built by applying Free4Talk requirements and conditions to the design: iframe hosting, fixed-origin `postMessage`, temporary room-scoped IDs, official profile frames, owner-managed state, guest intents, minimized-mode muting, privacy/storage limits, and free non-commercial content. It has been tested in Developer Mode and is intended for submission to the Free4Talk App Store; it is not yet submitted or approved. See the [compliance checklist](COMPLIANCE.md) for requirement-by-requirement evidence and open risks.

- **App name:** Domino
- **Description:** Egyptian Classic Domino
- **Creator:** Farouk
- **Endpoint:** https://mohfarouk.github.io/domino/
- **Repository:** https://github.com/MohFarouk/domino
- **App path:** `/`

## Protocol

1. The app registers its `message` listener, then sends `READY` exactly once. It never re-sends `READY`; if boot messages are missing, the waiting card only names what is missing.
2. Messages are accepted only from `window.parent` with origin `https://www.free4talk.com`.
3. Free4Talk provides temporary participant IDs, roles, participant changes, and display mode.
4. Game actions and state use reliable TCP participant messages.
5. The host-provided sender identity is trusted; sender IDs inside message data are not.
6. Dragging is local. Only the final drop becomes one intent, so the room is not flooded with pointer updates.

## Names and avatars

Names and avatars come from official Free4Talk profile frames. There is no name-entry field, separate account, or login in the Free4Talk build. Participant IDs are temporary and room-scoped.

## Roles

- The room owner's browser holds authoritative match state. This validates guest intents but cannot prevent a modified or malicious owner client from inspecting or changing state it holds.
- The player who opened Domino starts with table control.
- Control can be transferred explicitly; a new entrant does not take it automatically.
- Players may switch to viewer, and the controller may move a player to viewer. There is no kick action.
- Viewers never receive private hands.
- If the owner leaves, the match pauses safely instead of assuming an ownership transfer that Free4Talk does not provide.
- When Free4Talk reports the app as minimized, Domino mutes its sounds.

## Publishing files

`index.html` and the 48x48 `icon.png` remain at the repository root. Documentation, screenshots, and project metadata can be added around them without changing the endpoint or app path.

## Protocol limitations

- Participant IDs are temporary and room-scoped. They are suitable for seats and routing in one room session, not persistent identity or cryptographic authentication.
- Names and avatars are displayed through Free4Talk profile frames; Domino does not receive or store name text.
- Readiness is announced exactly once, after the message listener is registered, as Free4Talk guidance requires. There is no readiness retry.
- There is no ownership transfer or server persistence in the Free4Talk build. Owner departure pauses or ends the match safely.
- Targeted participant messages carry private hands, while public state is projected separately. This protects hands from other guests and viewers in normal operation, not from the owner device that holds full state.

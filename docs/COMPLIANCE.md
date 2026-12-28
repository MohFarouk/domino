# Free4Talk requirements and compliance checklist

Domino was built by applying Free4Talk's External App requirements and conditions as design constraints, not by adding a separate login, backend, or store workaround. This checklist maps each requirement to the implementation in the current Free4Talk build and the evidence available locally.

Status meanings:

- **Implemented:** present in the current build or repository package.
- **Implemented, verify live:** implemented, but final proof needs a real Free4Talk room or current-guidance recheck.
- **Planned:** not implemented in the current Free4Talk build.

Creator: **Farouk**. App name: **Domino**. Description: **Egyptian Classic Domino**. Endpoint: https://mohfarouk.github.io/domino/

## Hosting and required files

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| Publish through a public GitHub repository and GitHub Pages | Repository `MohFarouk/domino`; Pages endpoint `https://mohfarouk.github.io/domino/` | Last verified published commit `792484c` on 2026-12-28 (Africa/Cairo), Pages deployment #27 | Implemented |
| App entry file is `index.html` at the app path | Single self-contained `index.html` at repository root; app path `/` | 381,503 bytes, 5,028 lines, SHA-256 `221f7d410e49be49b1f75a974fd562e8571be45b1702e114464075ee5c88cc6c` (prepared locally, pending upload) | Implemented |
| `icon.png` is exactly 48x48 | Vertical 6-6 domino icon at repository root | PNG dimensions verified as 48x48, 4,756 bytes | Implemented |
| Do not rename or move the published app path without notifying Free4Talk | Documentation is added around root `index.html` and `icon.png`; endpoint and app path stay unchanged | Repository layout in [README](../README.md) | Implemented |

## postMessage protocol

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| Register the message listener before announcing readiness | Listener is registered immediately before the first readiness announcement | Boot sequence in `index.html`; [Flowcharts](FLOWCHARTS.md) | Implemented |
| Accept parent messages only from the Free4Talk origin and parent window | Validates `event.source === window.parent` and `event.origin === https://www.free4talk.com`; non-object/unknown messages are ignored | Origin constant and message handler in `index.html` | Implemented |
| Never use `targetOrigin: "*"` | All parent posts use the fixed Free4Talk origin | No wildcard postMessage target in the Free4Talk build | Implemented |
| Send readiness exactly once after listener registration | `READY` is sent exactly once after the listener is registered and is never re-sent; if expected boot messages do not arrive, only a waiting diagnostic names what is missing | Single `f4tSendReady()` call site in `index.html`; READY-once harness passes with no repeat posts past two diagnostic intervals | Implemented |
| Wait for Free4Talk identity, participants, display mode, and parent readiness | Boot waits for `ME`, `PARTICIPANT_LIST`, `DISPLAY_MODE`, and parent `READY`; no local fallback game is started while waiting | Waiting/boot state and [Architecture](ARCHITECTURE.md) | Implemented, verify live |
| Use reliable participant messages for game actions and state | Game intents/state use TCP participant messages; no UDP game transport | TCP message construction in `index.html` | Implemented |
| Trust host-provided sender identity, not sender IDs inside data | Owner/intent validation binds actions to host `from`, participant list, session, epoch, game, revision, and intent ID | Intent-fencing and regression checks in [Testing](TESTING.md) | Implemented |
| Keep messages lean; do not stream drag movement | Dragging is local; only the final drop becomes one intent; public state and private hands are projected separately | Drag/intent flow in [Flowcharts](FLOWCHARTS.md) | Implemented |

## Identity, names, and avatars

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| Participant IDs are temporary and room-scoped | IDs are used in memory for seats/routing only; no cross-room identity, account ID, or signed-auth assumption | [Privacy and security](PRIVACY-SECURITY.md) | Implemented |
| Show names/avatars through official Free4Talk profile frames | Name/avatar iframes use `external-app-client.html?type=name` or `type=avatar` with the participant ID and sandbox `allow-scripts allow-same-origin` | Profile-frame builder in `index.html` | Implemented |
| Do not ask for, scrape, guess, or store player names | No name-entry field in the Free4Talk build; Domino does not read or store name text | Lobby has no name entry; profile frames render names | Implemented |
| Use only allowed profile-frame style parameters | Current name frame passes size, weight, color, alignment, background, width/height, overflow, white-space, and text-overflow parameters | Parameter list in `index.html`; recheck every parameter against current official guidance before submission | Implemented, verify live |

## Roles, lifecycle, and display mode

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| Owner manages shared state; guests send intents | Owner browser is authoritative; guests send validated intents and receive per-recipient projections | [Architecture](ARCHITECTURE.md) trust boundary | Implemented |
| Do not assume automatic ownership transfer | Owner departure pauses/ends safely; no host migration is claimed | Lifecycle notes in [Free4Talk integration](FREE4TALK.md) | Implemented, verify live |
| Handle participant changes | Lobby/seats update from participant changes; viewers receive public state only; control transfer is explicit | Role/control checks in [Testing](TESTING.md) | Implemented, verify live |
| Mute audio when minimized | `DISPLAY_MODE=MINIMIZED` suspends audio; sounds are synthesized after interaction | Display-mode handler in `index.html` | Implemented, verify live |
| Test in Developer Mode before submitting | Domino has been launched and played in Developer Mode rooms; default two-player mode verified in the current published build | [Testing](TESTING.md) real-room notes | Implemented, broader room testing planned |

## Privacy, storage, monetization, and content

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| No personal-information collection, tracking, fingerprinting, or identifying accounts | No Domino account/backend/analytics/ads; temporary IDs only; Free4Talk/GitHub platform processing remains under their policies | [Privacy and security](PRIVACY-SECURITY.md) | Implemented |
| No separate login or registration collecting personal information | No login, email, phone, social sign-in, or name entry in the Free4Talk build | Lobby and profile-frame design | Implemented |
| Browser storage only for preferences, guarded against iframe restrictions | Only `classicDominoLang` and `classicDominoDiff` preferences, read/written with `try/catch` | Storage keys in `index.html` | Implemented |
| Free and non-commercial; no ads, paid features, gifts, or payment redirects | All modes/features free; no ads, purchases, premium tier, or revenue sharing | README and privacy notes | Implemented |
| Original, lawful, non-offensive content; no copied assets/branding | Original SVG tiles/UI, synthesized sounds, ahwa framing without betting/chips; Amiri font separately licensed under SIL OFL 1.1 | [LICENSE.md](../LICENSE.md) | Implemented |
| Do not harm Free4Talk performance; responsive small iframe | Single-file app, no drag streaming, no external font/asset/API requests, responsive no-scroll game layout; file size remains a review/performance consideration | Responsive checks in [Testing](TESTING.md); 381,503-byte single file | Implemented, verify live |

## Submission conditions

| Free4Talk requirement / condition | Applied implementation | Evidence | Status |
| --- | --- | --- | --- |
| App name within limit | `Domino` | 6 characters | Implemented |
| Description within limit | `Egyptian Classic Domino` | 23 characters | Implemented |
| Submit with GitHub username, repository, app path, and contact email | Prepared values: `MohFarouk`, `domino`, `/`, and Farouk's registered Free4Talk contact email to be confirmed by Farouk before sending | Submission email not yet sent | Planned |
| Approval is not guaranteed; keep repository public, Pages on, path stable, contact current | Endpoint/path are kept stable in this package; no approval is claimed | Status in [README](../README.md) | Planned |

## Known compliance risks to resolve before submission

1. **Profile-frame parameters:** confirm every style parameter currently passed to the name frame is allowed by current Free4Talk guidance.
2. **Live coverage:** broader real-room verification is still planned for four real humans, viewer promotion/switching, owner refresh/departure, guest leave/rejoin, minimized audio, long names, mobile devices, and network conditions.
3. **Owner trust:** owner-authoritative play satisfies the platform role model and guest validation, but it is not anti-cheat against a modified or malicious owner browser.

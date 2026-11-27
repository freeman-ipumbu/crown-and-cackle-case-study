# Architecture and validation

## A shared table with private hands

```mermaid
flowchart LR
    A[Browser / installed PWA] -->|Authenticated room actions| B[Cloudflare Worker]
    B -->|Versioned room records| C[(D1 database)]
    B -->|Personalized state: own hand only| A
    A -->|Solo / offline rules| D[Local game state]
    E[LAN browsers] --> F[Local Node server adapter]
    F --> G[Same authoritative rules]
```

Solo play runs locally. Hosted multiplayer sends actions to an authoritative server, which validates the turn and returns a personalized view. Opponents' card identities stay out of those responses. Conditional writes prevent two simultaneous actions from committing the same turn.

Room links and codes support private invitations. A separate public-lobby browser exposes only safe summaries of open public rooms. Private, started, full, and expired rooms are excluded from discovery. AI can occupy unused seats and take over a seat when its player explicitly leaves.

The local Node adapter provides the same game rules for a shared Wi-Fi or LAN setup. The PWA caches public game assets for offline solo use; authenticated room APIs are not cached.

## Automated verification

The published release passed **49 automated tests** across four suites:

| Suite | Scope |
| --- | --- |
| Game engine | Balanced dealing, legal sets, passing, finishing order, best-card exchanges, complete autonomous rounds, card conservation, scores, AI information boundaries, unique characters, trophies, history, championship ties, and Joker behavior. |
| Multiplayer rooms | Independent clients, private hands, authorization, stale and concurrent actions, multi-human exchanges, bot progression, leaving and host transfer, autoplay, chat, reactions, public discovery, and public Joker events. |
| Worker and storage | Schema migration and conditional writes against SQLite, persistence across Worker instances, asset routing, unavailable storage handling, and public-lobby filtering. |
| PWA | Public-asset caching, cache cleanup, offline navigation, uncached authenticated APIs, manifest icons, content types, and service-worker scope. |

Additional focused checks covered the audio library's shuffled line bags, exact recording previews, mute behavior, fallback behavior, and voice-selection options. Shipped audio files were decoded successfully, and optimized artwork exports were visually inspected.

Ten live HTTP checks also passed after publication: the served application matched the released source; installation metadata and service-worker headers were present; an actual MP3 was served; two clients created and joined a persistent room; public discovery worked; private hands stayed hidden; characters were unique; and started rooms disappeared from public discovery.

## Browser evidence and limits

Earlier browser checks exercised two independent multiplayer sessions. The final browser pass was constrained by browser-automation infrastructure availability. Automated rule and API checks do not establish that every browser, speaker, touch device, or accessibility combination behaves identically.

The project has not been described as load-tested or universally browser-tested. Broader playtesting, accessibility review, network interruption testing, and measured room-capacity testing would be the next validation steps.

## Prototype boundaries

- Players use table names and room sessions; there are no player accounts or global rankings.
- Offline mode supports solo play after the public assets have finished caching. Multiplayer requires a working connection.
- Spoken roasts use installed English system voices. Available voices, pronunciation, and autoplay restrictions vary by device.
- Sound sources carry creator-provided CC0 dedications, with source and licence records preserved. No perpetual copyright-clearance guarantee is claimed.
- This public repository contains documentation and selected artwork only. The implementation and server source are private.

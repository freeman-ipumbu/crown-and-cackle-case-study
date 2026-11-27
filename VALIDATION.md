# Architecture and evidence

## A shared table with private hands

```mermaid
flowchart LR
    Assets[Pages: public game assets] --> Client[Browser / installed PWA]
    Client -->|Authenticated room actions| API[Small authoritative Worker]
    API -->|Versioned room records| DB[(D1 database)]
    API -->|Personalized state: own hand only| Client
    Client -->|Solo / offline rules| Local[Local game state]
    LAN[LAN browsers] --> Node[Local Node adapter]
    Node --> Rules[Same authoritative game rules]
```

Solo play runs locally. Hosted multiplayer validates actions on the server and returns a personalized view: opponents' card identities are omitted. Conditional database writes prevent two concurrent actions from committing the same turn.

Room links and codes support private invitations. Public discovery exposes safe summaries of waiting public rooms; private, full, started and expired rooms are excluded. AI occupies unused seats and can take over a seat when its player explicitly leaves. The local Node adapter provides the same rules for a reachable shared Wi-Fi/LAN network.

The native Pages target separates public images, audio and browser modules from a small API Worker. Only API routes invoke the Function; normal assets use Pages delivery. The PWA caches public game files for offline solo play and keeps authenticated room responses out of that cache. Native Pages publishing and live verification of the new short URL remain **pending**.

## What was measured

The final local verification run passed **94/94 automated tests** and the following deterministic simulations with **zero failures**. It completed on **27 November 2026 at 23:42:22 UTC** (28 November at 01:42:22 in Namibia), using Node.js 24.22.3:

| Run | Measured scope |
| --- | --- |
| Automated suite | **94 tests passed, 0 failed**, covering rules, rooms, storage, delivery, cards, effects, scene kits and audio. |
| Main gameplay | **1,000 tables, 4,966 rounds, 485,053 moves**; passes, finishing, conservation, best-card transfers, hidden AI styles and championship termination. |
| Crown Sprint | **25** completed championships across **167** rounds, including stopping once the target was reached. |
| Worker and storage | **100** synthetic rooms, **200** rounds, **22,296** requests and **21,284** private-hand checks using the actual Worker handler with real SQLite through its D1 adapter. |
| Native Pages | Focused checks for public asset/voice integrity, eight-track music deferral, symlink rejection, streaming/static routing and compiled Worker room privacy. |

The combined verification took **14.54 seconds**. [Machine-readable evidence](assets/validation-evidence.json) preserves the measurement time, engine hash, counts and limitations. The simulated engine SHA-256 is:

```text
f987108599986c120e1e03d309ccca05b6ef5d3002d426e146ac128a1d796710
```

This identifies the rules revision exercised by the simulation. The measurements support the tested local behavior; they do not verify a future deployed commit or the pending native Pages URL.

## Coverage in the implementation tests

- **Rules and AI:** legal singles/sets, pass lockouts, finishing order, 54-card conservation, Joker overrides, forced best-two/best-one exchanges, scores, trophies, hidden AI styles and championship ties.
- **Rooms:** independent clients, authorization, stale/concurrent actions, multi-human exchanges, bot progression, leave/host transfer, autoplay, chat, reactions and public-lobby filtering.
- **Storage and delivery:** schema migration, conditional writes against SQLite, persistence across Worker instances, API/static separation, private-path exclusion and asset headers.
- **Presentation systems:** deck content and accessible hooks, effect sequencing, licensed-track selection and transitions, recorded sound previews/mute behavior, natural-line selection and PWA public caching.

The simulation calls real rules/API/storage code with seeded scenarios and synthetic rooms. It is not a browser rendering check, deployed-provider check or multiplayer capacity benchmark. It does not inspect real players' rooms.

The initial offline cache includes voices, scenes, effects, browser modules and metadata. Music MP3s are deferred. Complete tracks can be cached after playback online, subject to browser storage; partial range responses do not guarantee offline music. Offline solo does not require a soundtrack download.

## Audio and artwork checks

All **456** voice clips have globally unique texts, IDs and audio hashes. Every file decoded with finite nonzero signal, measured duration and level data. Selection checks cover shuffled bags, exact rank pools, same-voice selection, recent-history avoidance and context-specific Joker lines.

The **29** distinct effect recordings retain creator URLs, CC0 licence records, processing notes and source/output hashes. An aliased cue does not count as another recording. Audio verification is technical; a complete human listening review of all 456 clips has not been claimed.

Twelve setting aliases select **eight actual full instrumental recordings**; the four added settings reuse appropriate existing tracks. The **eight recordings** retain Kevin MacLeod attribution and CC BY 4.0 source/licence records, full-track durations, processing notes and hashes in the [music credits](assets/music-credits.json). Loudness normalization and re-encoding are disclosed. There is no procedural soundtrack fallback.

Production image exports were checked as image assets; native SVGs were checked for valid XML. Deck tests exercise all **648 themed faces (54 cards × 12 identities)** for unchanged card identities, real pip counts, rank/suit atlas orientation, unique generated-surface/ace/suit/font contracts and accessible interaction hooks. They verify actual font binaries and public OFL files, omit decorative microcopy and calculate both red and ordinary nominal rank-stock contrast at 4.5:1 or higher. The production-asset check deliberately fails if a referenced plate or royal atlas is missing; all twelve generated plates and all twelve royal atlases now pass that availability check. All six deck checks pass, including the minimal-layer face contract, total visible suit-count checks across every numbered face and the 24 themed Joker cell positions. Structural tests supplement visual inspection rather than proving every screen composition.

## Browser and live evidence

Observed browser checks showed the Joker reveal fitting a **375-pixel-wide phone viewport**, effect stages hiding while a dialog was open, and a comeback reveal fitting an **812 × 375** landscape viewport. These local observations are separate from rules simulation and do not verify the pending native Pages launch.

Native Pages publishing and live checks remain **pending**. No universal browser, touch-device, accessibility or production-capacity claim is made.

## Prototype boundaries

- Players use table names and room sessions; there are no player accounts, global rankings or account-based seat recovery.
- Multiplayer uses authenticated polling. Bots progress while authenticated clients poll; an absent human without autoplay can hold up the table. Closing a tab is not an explicit leave action.
- Offline solo play requires successful caching. LAN play needs a reachable local server; hosted rooms need a connection. An ordinary HTTP LAN address generally cannot install a service worker.
- Voice clips are served locally by the game. Kokoro model weights and generation tools are outside the shipped client, and browser speech synthesis is not used as a fallback. User-gesture policy, device output and sound preferences still affect playback.
- CC0 effect creators supplied the dedications retained in the credits; the Kevin MacLeod soundtrack is separately licensed and attributed under CC BY 4.0. These are documented provenance records, not a perpetual copyright-clearance guarantee.
- Broad device playtesting, accessibility review, interruption recovery and measured multiplayer load/capacity testing remain further work.
- This public repository contains design documentation and selected public assets. Game implementation, backend source, credentials and live room data remain private.

Platform references: [Pages advanced mode](https://developers.cloudflare.com/pages/functions/advanced-mode/) and [D1 bindings for Pages](https://developers.cloudflare.com/pages/functions/bindings/).

# Architecture and evidence

The live game is [crowncackle.pages.dev](https://crowncackle.pages.dev). Its implementation repository is private; this case study shares the design, selected artwork and sanitized evidence.

## Final production release — 29 November 2026

| Record | Verified value |
| --- | --- |
| Published code commit | `eab0fef3634bfca1dcbe9039500f7f3a90913bbc` |
| Release | `ba41f92c95ba` |
| Native Git deployment | `main`, `github:push`, success at `2026-11-29T12:08:34.100449Z` |
| Local automated tests | **395/395 passed**, including **11/11 focused deck checks** |
| Live HTTP checks | **144/144 passed**, 0 failed; completed `2026-11-29T12:10:11.280Z` |
| Public sharing checks | **9/9 passed** |
| Full public-asset audit | **2,038/2,038 matched**, **163,739,314 bytes**, 0 hash or length failures |

The [sanitized final receipt](assets/release-2026-11-29.json) separates deployment, local tests, browser geometry and actual HTTPS checks. The asset audit fetched complete bodies and verified decompressed bytes/SHA-256 in 39.099 seconds. Both launch MP4s, the poster and Android preview APK returned HTTP 200 with their expected hashes. All twelve test sessions left and all three test rooms were confirmed expired, with zero cleanup failures. This is release verification, not a capacity or universal-device claim.

## Earlier production release — 28 November 2026

| Record | Verified value |
| --- | --- |
| Published code commit | `398fdc2892a1f44298bcb538ea6d66b4d894b339` |
| Deployment completed UTC | `2026-11-28T20:44:49.712082Z` |
| Build release | `029d1fac0b3f` |
| Final live HTTP checks | **137/137 passed**, 0 failed; completed `2026-11-28T20:46:05.442Z` |
| Full asset hash verification | **1967/1967 matched**, 130,945,739 bytes; completed `2026-11-28T20:47:00.613Z` |

Live checks covered private/public joins, authorization, private hands, chat, reactions and autoplay; both MP3 range checks returned 206. Twelve test sessions left and all three test rooms expired, with no cleanup failures. The full asset audit matched 130,945,739 bytes in 109.243 seconds.

Deployment identity, local simulation and live checks are separate evidence. A later documentation or packaging commit does not replace the published code identity above.

## Local tests and simulation — 28 November baseline

The 28 November suite passed **323/323 automated tests**, with **zero failures**. The seeded run finished on **28 November 2026 at 20:35:27.446 UTC** using Node.js 24.22.3 and took **1936.803 seconds**.

| Run | Measured scope |
| --- | --- |
| Main gameplay | **1,000 tables, 4,963 rounds, 455,985 moves** across 4–8 seats. |
| Full Crown Sprint | **25** completed championships across **163** rounds, including stopping at the target. |
| Worker and storage | **100** synthetic room scenarios, **200** rounds, **21,145** requests and **20,133** personalized private-hand checks against real SQLite through the D1 adapter. |

<!-- simulation-counters:start -->
The main gameplay run recorded **205,441 plays**, **250,544 passes** and **9,924 Jokers**, with **527,480 pass-lockout checks**. The Worker run checked card conservation **18,540 times**, covering **8,828 automated moves** and **9,712 manual moves**. It verified **11 forced human passes with Autoplay off**.
<!-- simulation-counters:end -->

The simulation exercised this rules-engine SHA-256:

```text
0afd8d5edf02b7c58fdf728fed98ebb3f472ed4280c4e08ec889566bde7f6730
```

[Machine-readable evidence](assets/validation-evidence.json) records counters, timing, limits and the separate deployment fields. Synthetic tests use seeded randomness and virtual room clocks. They do not inspect real players' rooms or establish browser rendering, provider behavior or multiplayer capacity.

## Private hands and streamed delivery

<!-- forced-pass-feature:start -->
When a seat has no legal play, the table automatically passes it even with Autoplay off. A legal play remains your decision; forced passes are announced at the table.
<!-- forced-pass-feature:end -->

Solo rules run locally. Hosted actions use authenticated room sessions and authoritative validation. Personalized views omit opponents' card identities, and atomic version checks prevent concurrent actions from committing the same turn. Private, fully reserved and expired tables are omitted from discovery. Active public tables with an available AI seat offer a next-deal reservation; waiting views contain no private hands or legal plays.

Pages serves public browser assets separately from a small API/music Worker. Cloudflare documents full 200 responses for Pages range requests. The [official behavior reference](https://developers.cloudflare.com/pages/configuration/serving-pages/) explains the need for a dedicated adapter, which supports valid single byte ranges even when the asset provider returns a full response: it streams the selected bytes, skips the prefix and cancels the source without accumulating the full recording. It handles `If-Range`, `HEAD` and unsatisfiable ranges; malformed/multipart ranges fall back to full responses.

The 28 November build had 1967 public files totaling 130,945,739 bytes and a 172,052-byte Worker. Its initial cache contained 678 files totaling 53,569,465 bytes; eight full soundtrack MP3s were deferred. Partial 206 responses pass through without being stored in CacheStorage. Complete tracks may be cached after playback; browser storage can be evicted. Offline solo does not depend on music.

## Cards, controls and audio

The expanded 29 November suite passed **395/395 automated tests**, including **11/11 focused deck checks** exercising all **1,134 faces (54 cards × 21 identities)**. They preserve ranks, real visible pip counts, atlas orientation, separate illustrated identities, accessible actions and minimal face layers. All 21 court collections, 42 themed Joker portraits, 21 generated plates and official font/OFL records are present. Native indices remain transparent; no duplicate frame, foil sheet or portrait border is added. The final production verification for this expanded build is recorded above.

The final [browser card-layout receipt](assets/card-layout-check.json), recorded on 29 November at 12:04:09 UTC, uses the real production renderer, CSS, generated art and loaded fonts. Chromium checked all **1,134 card faces at 60px width** with **zero rank-text overflows**. The **42 printed Jokers at 60, 77.25 and 110px widths** produced **126 cases with zero index/portrait/name collisions**; their smallest portrait-to-name gap was 2.71px. Royal Ransom's final **Pirata One** font passed **54 faces × three widths = 162 rank cases**, with zero overflow; Penthouse retained Bodoni Moda. These measured layouts do not establish every physical device or browser.

Custom menus keep labels centered under their controls and support keyboard navigation, typeahead, disabled options and focused dialogs. The Play shortcut ignores held-key repeats and focused buttons, links, fields or menu controls. The table states whether everyone passed or a Joker cleared the pile, so the next lead is distinct from a new dealt round.

The soundboard has **49 actual recordings**: **29** creator-recorded CC0 effects and **20** excerpts from Kevin MacLeod's original recordings under CC BY 4.0. The excerpts add 17 newly sourced tracks and reuse three existing licensed background tracks; sources, exact cuts, processing and hashes are in the [audio credits](assets/audio-credits.json). Eight full background recordings have separate [music credits](assets/music-credits.json). The 1,736 natural voice clips remain separate; decoding and selection checks do not imply a complete human listening review.

## Practical limits

Accounts and global ranking are not implemented. Multiplayer uses authenticated polling with reserved-seat recovery and temporary AI cover, described below; bots progress while clients poll. Offline solo requires successful caching, and an ordinary HTTP LAN address generally cannot install a service worker. Device output, browser gesture policy and user preferences affect sound playback.

Observed local browser checks include 375-pixel phone and 812×375 landscape effect layouts. The separate Android preview 1.0.1 (version code 2) was installed on the paired Android phone; the user confirmed a fresh load and a 40 ms vibration test. These bounded observations do not establish universal device support, accessibility or measured production capacity. Credentials, live room records, model weights and backend source are not included in this public case study.

## Online continuity and touch audit

The 28 November release baseline passed 323 automated tests. Focused MemoryStore and real-SQLite cases cover 20-second AI cover, five-minute away status, restored manual control, acting-host continuity, heartbeat/gameplay races, late actions, waiting-hand privacy, simultaneous last-seat reservations and next-deal/rematch promotion. The main room stress run included 80 waiting reservations and safe cancellations, plus 20 fully reserved denials.

An actual local browser round confirmed Stay at table → Return to table → results → next deal → waiting human receives cards. Reload restored a reserved seat, and expired/revoked recovery returned to setup. A newcomer’s personal recent-round recap excludes prior AI results while table score/rank continuity remains visible. At 375px and 320px, quick navigation and six reaction buttons met 44px touch targets with no horizontal overflow; detailed player stats opened in the scrolling leaderboard. These are browser viewport checks, not physical iOS/Android certification.

The 28 November public HTTP checks passed 137/137, including three independent tables and private waiting views. All 1967 public files matched exact bytes/hash. The nine crawler/image/share checks covered that release's 1200×630 JPEG and canonical public metadata. WhatsApp cache refresh for previously sent messages is outside the site’s control.

## Shared sound audience

Private Preview and room Send use separate action paths. Unit and real-SQLite Worker tests cover the 49-ID catalog, unknown clip rejection, authenticated sends, global and individual cooldowns, concurrent-send conflict, unchanged cards/turn clocks, event expiry, pending-player names and cross-Worker event persistence. Client tests cover first/resume baselines, fresh-only queues, sender deduplication, muted/hidden recipients, foreground speech and stopping only owned shared playback.

Actual browser checks used two independent local human sessions: Preview was labelled only on the current device, Send returned a server acknowledgement, the other client displayed the sender/clip, and a muted listener received a muted caption. Solo Send was disabled while Preview stayed available. At 375/320px, both actions fit without horizontal dialog overflow and met 44px touch targets. This verifies controls and delivery indicators; it is not a full listening review or physical-device certification.

## Reachable touch controls

The [touch navigation notes](TOUCH_NAVIGATION.md) explain the fixed bottom controls, visible menu actions and stable card interactions. [Measured browser evidence](assets/navigation-evidence.json) records 320×740, 375×812, 844×390 and 1280×900 viewport checks, including larger text, zero horizontal overflow and a single original Play/Pass control set. These are browser checks, not physical-device certification.

## Expanded comedy cast

The [voice expansion](VOICE_EXPANSION.md) adds 1,280 distinct recordings, reaching 1,736 clips across thirteen voices. Every added MP3 passed [complete waveform decoding, source/final hashes and metadata checks](assets/voice-expansion-verification.json). Focused tests cover playback-only history commits, reload continuity, recent rank-pool exhaustion, context guards, fixed-voice preferences, one-slot expiry and effects-before-speech ordering. Technical verification does not establish a full subjective listening review.

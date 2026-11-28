# Architecture and evidence

The live game is [crowncackle.pages.dev](https://crowncackle.pages.dev). Its implementation repository is private; this case study shares the design, selected artwork and sanitized evidence.

## Production release

| Record | Verified value |
| --- | --- |
| Published code commit | `d63a57528998916aaaa7d883c74d3054ef995eb9` |
| Deployment completed UTC | `2026-11-28T12:20:23.963197Z` |
| Build release | `15aa03912c71` |
| Final live HTTP checks | **99/99 passed**, 0 failed; completed `2026-11-28T12:22:17.219Z` |
| Full asset hash verification | **673/673 matched**, 78,039,322 bytes; completed `2026-11-28T12:22:18.791Z` |

Live checks covered private/public joins, authorization, private hands, chat, reactions and autoplay; both MP3 range checks returned 206. Eight test sessions left and both test rooms expired, with no cleanup failures. The full asset audit matched 78,039,322 bytes in 42.413 seconds.

Deployment identity, local simulation and live checks are separate evidence. A later documentation or packaging commit does not replace the published code identity above.

## Local tests and simulation

The current suite passed **190/190 automated tests**, with **zero failures**. The seeded run finished on **28 November 2026 at 11:57:28.903 UTC** using Node.js 24.22.3 and took **24.813 seconds**.

| Run | Measured scope |
| --- | --- |
| Main gameplay | **1,000 tables, 4,966 rounds, 485,053 moves** across 4–8 seats. |
| Full Crown Sprint | **25** completed championships across **167** rounds, including stopping at the target. |
| Worker and storage | **100** synthetic room scenarios, **200** rounds, **22,278** requests and **21,266** personalized private-hand checks against real SQLite through the D1 adapter. |

<!-- simulation-counters:start -->
The main gameplay run recorded **206,067 plays**, **278,986 passes** and **9,932 Jokers**, with **563,927 pass-lockout checks**. The Worker run checked card conservation **19,758 times**, covering **9,632 automated moves** and **10,126 manual moves**. It verified **18 forced human passes with Autoplay off**.
<!-- simulation-counters:end -->

The simulation exercised this rules-engine SHA-256:

```text
3dad52ac2b0abf8e01b6e29715cf5bc34d6b1bedf10d1c36a2387fdcba46c04f
```

[Machine-readable evidence](assets/validation-evidence.json) records counters, timing, limits and the separate deployment fields. Synthetic tests use seeded randomness and virtual room clocks. They do not inspect real players' rooms or establish browser rendering, provider behavior or multiplayer capacity.

## Private hands and streamed delivery

<!-- forced-pass-feature:start -->
When a seat has no legal play, the table automatically passes it even with Autoplay off. A legal play remains your decision; forced passes are announced at the table.
<!-- forced-pass-feature:end -->

Solo rules run locally. Hosted actions use authenticated room sessions and authoritative validation. Personalized views omit opponents' card identities, and atomic version checks prevent concurrent actions from committing the same turn. Private/full/started/expired rooms are omitted from public lobby discovery.

Pages serves public browser assets separately from a small API/music Worker. Cloudflare documents full 200 responses for Pages range requests. The [official behavior reference](https://developers.cloudflare.com/pages/configuration/serving-pages/) explains the need for a dedicated adapter, which supports valid single byte ranges even when the asset provider returns a full response: it streams the selected bytes, skips the prefix and cancels the source without accumulating the full recording. It handles `If-Range`, `HEAD` and unsatisfiable ranges; malformed/multipart ranges fall back to full responses.

The local build has 673 public files totaling 78,039,322 bytes and an 100,388-byte Worker. The initial cache contains 664 files totaling 49,117,613 bytes; eight full soundtrack MP3s are deferred. Partial 206 responses pass through without being stored in CacheStorage. Complete tracks may be cached after playback; browser storage can be evicted. Offline solo does not depend on music.

## Cards, controls and audio

Deck checks exercise all **648 faces (54 cards × 12 identities)**, preserving ranks, real visible pip counts, atlas orientation, separate illustrated identities, accessible actions and minimal face layers. All 12 court collections, 24 themed Joker cells, 12 generated plates and official font/OFL files are present. Native indices remain transparent; no duplicate frame, foil sheet or portrait border is added.

Custom menus keep labels centered under their controls and support keyboard navigation, typeahead, disabled options and focused dialogs. The Play shortcut ignores held-key repeats and focused buttons, links, fields or menu controls. The table states whether everyone passed or a Joker cleared the pile, so the next lead is distinct from a new dealt round.

The soundboard has **49 actual recordings**: **29** creator-recorded CC0 effects and **20** excerpts from Kevin MacLeod's original recordings under CC BY 4.0. The excerpts add 17 newly sourced tracks and reuse three existing licensed background tracks; sources, exact cuts, processing and hashes are in the [audio credits](assets/audio-credits.json). Eight full background recordings have separate [music credits](assets/music-credits.json). The 456 natural voice clips remain separate; decoding and selection checks do not imply a complete human listening review.

## Practical limits

Accounts, global ranking and automatic disconnected-seat takeover are not implemented. Multiplayer uses authenticated polling; an absent manual player can hold up the table, and bots progress while clients poll. Offline solo requires successful caching, and an ordinary HTTP LAN address generally cannot install a service worker. Device output, browser gesture policy and user preferences affect sound playback.

Observed local browser checks include 375-pixel phone and 812×375 landscape effect layouts. Live smoke checks do not establish physical iOS/Android installation, universal accessibility or measured production capacity. Credentials, live room records, model weights and backend source are not included in this public case study.

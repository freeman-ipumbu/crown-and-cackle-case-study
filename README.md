<p align="center"><img src="assets/logo.png" width="640" alt="ASSHOLE! — After Hours"></p>

# A card table with a grudge

**ASSHOLE! — After Hours** turns President into a browser party game: quick to learn, full of comic rivals, and easy to share with friends. The goal was to preserve the kitchen-table rivalry while making turns, ranks and private hands work clearly on a screen.

The result combines solo AI, invite rooms, public waiting tables and an installable offline solo mode with an original cast, illustrated decks and a substantial contextual audio library.

**[Play now](https://crowncackle.pages.dev)** · [Design and artwork](DESIGN.md) · [Architecture and validation](VALIDATION.md)

> Live on Cloudflare Pages. Crown & Cackle names the private repository and hosting project; the game remains **ASSHOLE! — After Hours**. The release passed **137/137 HTTPS checks**, with all **1967 public assets** verified.

<img src="assets/world-club.jpg" width="900" alt="Original Card Club environment: emerald velvet, Art Deco brass and warm lights frame a quiet center for the live table.">

*Original environment artwork. The playable table, cards and controls are rendered separately.*

## v2: keep the rivalry going

**Live v2 — 137 HTTPS/API checks and all 1967 public asset hashes passed.** v2 adds five interactive practice lessons, a five-round Table Cup, device-saved career scores with JSON backups/CSV export, Namibia-time daily challenges and four earned cosmetic Joker editions. Slower, clearer turns, Recent turns and a live-pile band help players follow the action; direct invites and server-time room clocks keep shared tables moving.

[Read the v2 design and evidence](V2.md) · [Watch the 15-second teaser](assets/v2-teaser.mp4) · [View its poster](assets/v2-teaser-poster.png)

## What you can play

| At the table | Built behavior |
| --- | --- |
| Solo | 3–7 AI opponents, with private play styles shuffled between rounds. Their decisions use their own hand and public information. |
| With friends | Invite by link or room code, join an open public lobby, or run the local server for a shared Wi-Fi/LAN game. AI fills empty seats. |
| Two modes | Open Table continues the rivalry. Crown Sprint crowns a champion after a completed round reaches the score target. |
| Progress | Interactive leaderboard with podium, sorting, player statistics, earned trophies, recorded roasts, rank exchanges and optional personal autoplay. |
| Touch and desktop | Full-hand portrait grids without sideways swiping, precise selection feedback, Clear/Escape, focused dialogs, reduced motion and larger text. |
| Installable | A PWA with saved solo progress and offline solo play after caching completes. Hosted multiplayer requires a connection. |

On mobile, the hand uses four columns at 375px and three at 320px, flowing vertically while preserving the artwork. Move guidance explains the exact selection requirement, including the single-Joker exception. Clear selection and Escape let players reconsider before committing a play.

The original Play, Pass and Hint controls move into a fixed bottom dock on layouts up to 1024px. Hand/Table shortcuts, quick reactions and visible menu buttons keep common actions within reach. [Touch navigation](TOUCH_NAVIGATION.md) describes the behavior, keyboard handling and browser-check limits.

## The numbers behind the atmosphere

| Library | Contents |
| --- | --- |
| Comic rivals | **32** distinct characters, assigned without duplicates at a table. |
| Places to play | **12** illustrated worlds with matching furniture/material kits and interaction profiles. They share **8** licensed full instrumental recordings. |
| Complete deck identities | **12** original generated face plates, rank fonts, physical frame geometries, custom suits and ace motifs. Each location change selects its matching deck; another can be chosen within the location. |
| Painted card characters | **144** unique royal portraits across **12** illustrated collections; **24** theme-specific printed Jokers, plus **2** separate reveal heroes. Every playable deck still has two Joker cards. |
| Spoken reactions | **1,736** pre-rendered lines in **13** voices, including Themba and eight new cast members. |
| Soundboard recordings | **49** actual recordings: **29** CC0 effects and **20** excerpts from Kevin MacLeod’s original music under CC BY 4.0. The 1,736 voice clips and eight full background tracks are separate. |

The card identities now include actual pixel graphics, gothic comic print, surf screenprint, folk woodcut, jade carving, pearl, halftone street print and theatrical marquee geometry. Five use dark grounds with light ink; seven use lighter stocks. Ordinary and red rank ink both pass a calculated 4.5:1 contrast check against their intended stock colors. Tiny edition and maker copy was removed so the printed hierarchy centers on ranks, suits, pips and portraits.

## Simple rules, excellent reasons to be petty

The deck has **54 cards**, including a black and a red Joker. Lead a single or matching set; the next play must match its count and beat its rank. Normal ranks run from 3 low to 2 high. Passing sits you out until the pile clears.

A round is the whole dealt hand. Everyone passing or a Joker clearing the pile starts a new pile within that same round; the table states why the lead returns. A **single Joker beats any set and immediately clears the pile**. It can wipe out even a pair of twos. Its player leads again unless they have finished, and the reaction system knows what was actually beaten.

First out becomes President. Next round, last place must give first their **best two cards**, and second last gives second their **best one card**. The top ranks return the same number of their choosing. Jokers count as the best cards; middle players do not trade.

## Meet the bad influences

<img src="assets/rogues-gallery.jpg" width="760" alt="Sixteen comic card-club rivals with distinct silhouettes, including a crowned bulldog, raccoon, crocodile, toaster, sloth, pufferfish, rooster, penguin, gorilla, tortoise, bat, cat, donkey, pickle, octopus and pigeon.">

| | | | |
| --- | --- | --- | --- |
| Sir Pass-a-Lot | Bluffalo Bill | Duke of Nope | Professor Panic |
| The Taxman | Madam Mayhem | Captain Cluck | Sir Ice-a-Lot |
| Baron Banana | Granny Grudge | Count Snackula | Queen Sass |
| Disco Donkey | Big Dill | Doctor Drama | Lord Lastplace |

<img src="assets/rogues-gallery-2.jpg" width="760" alt="Sixteen additional rivals: beaver, armadillo, chameleon, fox, rhinoceros, owl, woodpecker, walrus, tortilla chip, rabbit, zebra, hedgehog, goose, mouse, hippopotamus and hammerhead shark, illustrated in the same navy, burgundy and brass style.">

| | | | |
| --- | --- | --- | --- |
| Chairman Chew | Count Cardula | Lord Buffering | Sir Shufflesworth |
| Baron von Bonk | Duchess Debt | Professor Peck | Uncle Fold |
| Don Nacho | Lady Luckless | Cheque Mate | Granny Gamble |
| Mother Goosebump | Captain Crumbs | Dame Double Down | The Loan Shark |

A second cohesive collection expands the roster to **32** original rivals. The first sixteen identities remain intact, and each table still assigns a different character to every seat.

A rival keeps its identity between rounds. The crown, accessories and tone change with its current rank: smug at the top, rebellious at the bottom. The jokes target cards, tactics and table status.

## Audio that follows the game

The recorded voice library covers passes, big plays, Jokers, wins, losses, comebacks, exchanges, idle moments and rank-specific banter. Selection uses shuffled bags and recent-history checks within each voice. Rank lines stay with the correct rank, and the pair-of-twos Joker joke requires that exact game context.

These are original synthesized performances, not copied celebrity or meme recordings. Themba was produced with HeyGen; the twelve Kokoro voices were rendered locally with the [Apache-licensed Kokoro model](https://huggingface.co/hexgrad/Kokoro-82M) and [MIT-licensed kokoro-onnx wrapper](https://github.com/thewh1teagle/kokoro-onnx). Gameplay downloads finished clips, with no neural model or external speech service required. There is no robotic browser speech fallback.

The **49 soundboard recordings** have source links, licence records, processing notes and hashes in the [audio credits](assets/audio-credits.json): 29 CC0 effects plus 20 excerpts of Kevin MacLeod’s actual original recordings under CC BY 4.0. The excerpts add 17 newly sourced tracks and reuse three existing background recordings. Eight separate full instrumental recordings provide the soundtrack. Music, effects, spoken banter and motion have separate controls; neither procedural music nor browser speech is used as a fallback.

### Twelve places, eight recordings

| Location | Full instrumental recording |
| --- | --- |
| The Card Club | [George Street Shuffle](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1300035) |
| Dusty Saloon | [Hyperfun](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400038) |
| The Penthouse | [Lobby Time](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1600054) |
| Cosmic Lounge | [Space Jazz](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN2100030) |
| Neon Arcade | [Carefree](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400037) |
| Haunted Hall | [Sneaky Snitch](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100772) |
| Sunset Beach | [Bossa Antigua](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700069) |
| Fireside Lodge | [Porch Blues](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100108) |

The four added settings reuse existing recordings: **Jungle → Lodge**, **Deep Blue → Cosmic**, **Rooftop → Club**, and **Carnival → Saloon**. They do not represent four additional songs.

All eight recordings are by **Kevin MacLeod (incompetech.com)** and licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). The full recordings were retained, loudness-normalized, resampled and re-encoded for delivery; their composition, melody and playback rate were not changed. [Music credits](assets/music-credits.json) preserve each attribution, source, edit note and hash. The case study includes metadata only, without copies of the soundtrack binaries.

Music MP3s are fetched when heard rather than included in the initial offline download. Complete tracks can be cached after playback, subject to browser storage; the core offline game, voice clips, art, effects and credits are precached separately.

### The leaderboard has receipts

A top-three podium follows the chosen points, wins or latest-finish sort. Tapping a rival opens actual table statistics and earned trophies. Thirty-six dealer verdicts are chosen consistently for the player and statistical category, while **Hear roast** plays an existing recording in their character voice. The commentary decorates the results; it does not invent scores. Scores also shows the five latest completed rounds, with the actual winner, your finish and earned points drawn from recorded history.

## One Joker. Zero Mercy.

<a href="assets/linkedin-launch.png"><img src="assets/linkedin-launch.png" width="900" alt="Original ASSHOLE! — After Hours launch artwork: One Joker. Zero Mercy."></a>

Original launch artwork generated with the built-in image generation tool. [View the full-size PNG](assets/linkedin-launch.png).

## A private implementation, a public design story

The implementation repository remains private. This repository contains documentation, selected optimized artwork, original art prompts and sound provenance. It shares the work for a portfolio; it does not grant an open-source licence for the game or its artwork.

The current local suite passed **323/323 tests**, with **zero failures**. The seeded simulation completed **1,000 tables, 4,963 rounds and 455,985 moves**, plus **25 full Sprint championships across 163 rounds**. A further **100 real-SQLite Worker room scenarios** completed **200 rounds, 21,145 requests and 20,133 private-hand checks**. This verification took **1936.803 seconds**, completing on 28 November 2026 at 20:35:27.446 UTC.

Centered custom menus keep option text aligned to their controls and support keyboard navigation, typeahead and focused dialogs. Enter respects focused buttons and menu controls. The table explicitly explains a new lead after everyone passes or a Joker clears the pile. The streaming music adapter supports browser byte ranges without loading an entire track into Worker memory.

The [validation notes](VALIDATION.md) separate local tests from production evidence. The production release passed **137/137 HTTPS checks**, including room privacy and music byte ranges; all **1967 public files** matched their expected hashes and 130,945,739 total bytes. Real-device installation, universal accessibility and measured multiplayer capacity are not claimed.

*November 2026. Original identity and raster artwork were developed with AI-assisted image generation; card details and interface motion include custom vector and code-authored work. Named reference games are design influences, with no affiliation.*

## Easy to bring friends

A visible Share button provides the game link or table invite, copyable room codes and optional device sharing. Invite links open a direct Join table screen; saved players return to their own seat. The new wide artwork appears in public link metadata. A Digital Experience By [SolarSpin Technologies](https://www.solarspin-namibia.xyz/).

A readable start panel, explicit Autoplay ON/OFF copy and larger portraits make the next action clearer. Portraits measure 70–80px on phones, 84px on tablets and 100px on desktop. The eight-seat layout was checked locally at 320, 375, 768 and 1280px with no nameplate overlap or page overflow. Across twelve room palettes, the opaque control panels measured at least 10.62:1 text contrast. A real solo game also displayed the forced-pass notice, advanced the turn and kept Autoplay off without discarding either remaining card.

## Table receipts and rematches

<!-- forced-pass-feature:start -->
When a seat has no legal play, the table automatically passes it even with Autoplay off. A legal play remains your decision; forced passes are announced at the table.
<!-- forced-pass-feature:end -->

Round-end awards recognize actual Joker plays, passes, four-card sets and last-to-first comebacks, including tied winners. A completed Crown Sprint can restart with the same friends, characters and invite link. The new match resets scores and ranks; authenticated room actions preserve each person’s session and hand privacy.

## Reconnecting friends

Recent own seats survive a closed tab on the same browser. Return to table and round results bring players back to the same room. Twenty-second AI cover, five-minute away status, reclaimable reservations and acting-host handoff keep a connected table moving. The AI now plans its hand with public-information pressure and distinct play styles. [Connection policy and limits](ONLINE_PLAY.md).

## A clearer WhatsApp preview

<a href="assets/share-preview-online-v2.jpg"><img src="assets/share-preview-online-v2.jpg" width="900" alt="ASSHOLE! After Hours, a crowned laughing spade character, and Play free: solo or with friends."></a>

The current link image is a 1200×630 JPEG of 233,884 bytes, generated from the game’s own brand references. New outbound shares include a public preview version; canonical metadata stays on the homepage. Previously sent previews can remain in WhatsApp’s cache.

## Clear sound sharing

Every clip has a private **Preview / Only you** action and a distinct **Send to table** action. Sending shares an approved clip ID with connected players, respecting each recipient’s sound settings. Named receipts, a device-level incoming toggle, foreground-audio queuing and an eight-second shared cooldown keep the room understandable. Music, voice previews and automatic commentary remain local. [Who hears what](SOUND_SHARING.md).

The [expanded comedy cast](VOICE_EXPANSION.md) adds 1,280 original spoken lines and eight voices. Played-line history survives a refresh; short rank pools yield fresh generic roasts, while one expiring speech request lets effects finish before a punchline. The original offline cast remains available and the expansion caches on demand.

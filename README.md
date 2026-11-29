<p align="center"><img src="assets/crown-cackle-wordmark-1024.png" width="640" alt="Crown &amp; Cackle"></p>

# Crown & Cackle

*A card table with a grudge.*

**Crown & Cackle** turns President into a party card game: quick to learn, full of comic rivals and easy to share with friends. The shared web and Android identity is free to play and intended for adults aged 18+. The goal is to preserve the kitchen-table rivalry while making turns, ranks and private hands clear on a screen.

The result combines solo AI, invite rooms, public waiting tables and an installable offline solo mode with an original cast, illustrated decks and a substantial contextual audio library.

**[Play now](https://crowncackle.pages.dev)** · [Design and artwork](DESIGN.md) · [Architecture and validation](VALIDATION.md)

> The expanded 29 November game is live on Cloudflare Pages. It passed **395/395 local tests**, **11/11 focused deck checks**, **144/144 live HTTP checks** and **9/9 sharing checks**; all **2,038 public files** matched their expected bytes and SHA-256. [Final release evidence](assets/release-2026-11-29.json). The earlier 28 November release used **ASSHOLE! — After Hours**; its dated evidence is retained below. The implementation remains private.

<img src="assets/crown-cackle-feature-1024x500.png" width="900" alt="Crown &amp; Cackle: an original laughing crowned card mascot beside the sculpted gold game title on a deep teal background.">

*Original generated identity artwork, exported as a 1024×500 feature graphic. The playable table, cards and controls are rendered separately.*

## 29 November: polish, safety and Android preparation

The original action controls now sit below a real mobile scroll viewport, so Recent turns, Sounds and Reactions stay above the dock. Dialogs separate their close-button toolbar from scrolling content; restrained glass surfaces and optional gesture haptics complete the presentation. The [polish record](WEB_POLISH_2026-11-29.md) documents 25 browser cases at five sizes, with zero document overflow or hit-tested visible control occlusions in those cases. Final header and production rechecks are separate.

The implemented [table safety controls](TABLE_SAFETY.md) include adult/conduct acceptance, player/message Report and Block, public table-name reporting without joining, a durable moderation queue and expiry cleanup. They require real operator review; they are not an automatic-moderation or Play-approval claim. Privacy and conduct pages are prepared with the update.

The signed **Android preview 1.0.1 (version code 2)** opens the same game through a Trusted Web Activity. It has been installed on the paired HONOR Android 15 phone. The user confirmed a fresh load and a 40 ms vibration test after stale game code was refreshed; no additional native permission prompt was needed. This is a bounded device check, not a claim about every phone or haptic pattern. Google Play internal testing is active for selected testers as of 29 November 2026. The public Google Play launch is pending required closed testing and Google’s review. No source code, private signing key or moderation secret is published here.

### The new launch films

[<img src="https://crowncackle.pages.dev/assets/launch/crown-cackle-launch-poster.jpg" width="900" alt="Watch the Crown &amp; Cackle launch film with the laughing crowned-card mascot and actual Android Practice gameplay.">](https://crowncackle.pages.dev/assets/launch/crown-cackle-trailer-landscape.mp4)

[Watch the landscape trailer](https://crowncackle.pages.dev/assets/launch/crown-cackle-trailer-landscape.mp4) · [WhatsApp portrait edition](https://crowncackle.pages.dev/assets/launch/crown-cackle-trailer-whatsapp.mp4) · [Android preview APK](https://crowncackle.pages.dev/assets/releases/crown-cackle-android-1.0.1.apk)

Both films run **38.5 seconds**: the landscape MP4 is **8,842,927 bytes**, and the portrait WhatsApp MP4 is **6,137,960 bytes**. They combine the game's own generated artwork with actual isolated Practice footage from the Android phone. Complete recorded Themba phrases and Kevin MacLeod's *Hyperfun* accompany the edit; the film includes music attribution. Art-directed sequences are not presented as raw gameplay captures. Both trailer URLs, the poster and Android APK returned HTTP 200 and matched their expected hashes in the final production checks.

## v2 milestone — 28 November 2026

The earlier v2 release introduced five interactive practice lessons, a five-round Table Cup, device-saved career scores with JSON backups/CSV export, Namibia-time daily challenges and four earned cosmetic Joker editions. Slower turns, Recent turns and a live-pile band help players follow the action; direct invites and server-time room clocks keep shared tables moving. Its historical title and release evidence belong to that milestone.

[Read the v2 design and evidence](V2.md) · [Watch the 15-second teaser](assets/v2-teaser.mp4) · [View its poster](assets/v2-teaser-poster.png)

## What you can play

| At the table | Built behavior |
| --- | --- |
| Solo | 3–7 AI opponents, with private play styles shuffled between rounds. Their decisions use their own hand and public information. |
| With friends | Invite by link or room code, join an open public lobby, or run the local server for a shared Wi-Fi/LAN game. AI fills empty seats. |
| Modes | Open Table continues the rivalry, Crown Sprint uses a score target, and Table Cup plays five rounds. |
| Progress | Interactive leaderboard with podium, sorting, player statistics, earned trophies, recorded roasts, rank exchanges and optional personal autoplay. |
| Touch and desktop | Full-hand portrait grids without sideways swiping, precise selection feedback, Clear/Escape, focused dialogs, reduced motion and larger text. |
| Installable | A PWA with saved solo progress and offline solo play after caching completes. Hosted multiplayer requires a connection. |

On mobile, the hand uses four columns at 375px and three at 320px, flowing vertically while preserving the artwork. Move guidance explains the exact selection requirement, including the single-Joker exception. Clear selection and Escape let players reconsider before committing a play.

The original Play, Pass and Hint controls move into a fixed bottom dock on layouts up to 1024px. The game scrollport ends above it, keeping nearby controls accessible. Hand/Table shortcuts, quick reactions and visible menu buttons keep common actions within reach. [Touch navigation](TOUCH_NAVIGATION.md) describes the earlier navigation baseline; the [29 November polish record](WEB_POLISH_2026-11-29.md) covers the structural scroll fix.

## The numbers behind the atmosphere

| Library | Contents |
| --- | --- |
| Comic rivals | **32** distinct characters, assigned without duplicates at a table. |
| Places to play | **12** illustrated worlds with matching furniture/material kits and interaction profiles. They share **8** licensed full instrumental recordings. |
| Complete deck identities | **21** original generated face plates, rank-font treatments, frame geometries, custom suits and ace motifs across **12** worlds. A location change selects its matching default; another edition can be chosen within the location. |
| Painted card characters | **252** royal portraits across **21** collections and **42** theme-specific printed Jokers, plus **2** separate reveal heroes. Every playable deck still has two Joker cards. |
| Spoken reactions | **1,736** pre-rendered lines in **13** voices, including Themba and eight new cast members. |
| Soundboard recordings | **49** actual recordings: **29** CC0 effects and **20** excerpts from Kevin MacLeod’s original music under CC BY 4.0. The 1,736 voice clips and eight full background tracks are separate. |

The nine new editions add **108 royal portraits and 18 Jokers**: Tidal Trouble, Emberwild, Abyssal Court, Snack Attack, Pixel Tyrants, Paper Riot, Royal Ransom, Moonlit Menagerie and Toybox Coup. Their surfaces range from surf screenprint and charred woodcut to bioluminescent glass, rubber-hose food cartoons, true pixel art, layered paper, engraved banknote stock, celestial woodcut and tactile vinyl toys. All twelve earlier editions remain selectable.

The renderer covers **1,134 themed faces (54 cards × 21 editions)**. Number cards retain exact visible pip counts; generated frames supply no extra suit marks or numeric labels. Ordinary and red rank ink both pass a calculated 4.5:1 contrast check against their intended stock colors. The focused deck suite passed **11/11 checks**, within the **395/395 passing local tests**. Tiny edition and maker copy was removed so the printed hierarchy centers on ranks, suits, pips and portraits.

The [final browser card check](assets/card-layout-check.json) measured all **1,134 faces at 60px card width**, with zero rank-text overflows. All **42 Jokers at three widths (126 cases)** kept their index, portrait and name areas clear; Royal Ransom's final Pirata One font passed another **162 rank cases**. These actual Chromium geometry checks complement the separate HTTPS release checks; broader device coverage remains outside their scope.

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

Music and newer voice clips load on demand. Successfully cached content can remain available offline, subject to browser storage; the core game, required artwork and other core assets are cached separately. This does not promise every unheard recording is available without a connection.

### The leaderboard has receipts

A top-three podium follows the chosen points, wins or latest-finish sort. Tapping a rival opens actual table statistics and earned trophies. Thirty-six dealer verdicts are chosen consistently for the player and statistical category, while **Hear roast** plays an existing recording in their character voice. The commentary decorates the results; it does not invent scores. Scores also shows the five latest completed rounds, with the actual winner, your finish and earned points drawn from recorded history.

## Earlier launch identity — 28 November 2026

<details>
<summary>One Joker. Zero Mercy. — original launch artwork</summary>

<a href="assets/linkedin-launch.png"><img src="assets/linkedin-launch.png" width="900" alt="Original ASSHOLE! — After Hours launch artwork: One Joker. Zero Mercy."></a>

Original artwork for the earlier ASSHOLE! — After Hours identity, generated with the built-in image generation tool. [View the full-size PNG](assets/linkedin-launch.png).

</details>

## A private implementation, a public design story

The implementation repository remains private. This repository contains documentation, selected optimized artwork, original art prompts and sound provenance. It shares the work for a portfolio; it does not grant an open-source licence for the game or its artwork.

**Historical validation, 28 November 2026:** the then-current local suite passed **323/323 tests**, with zero failures. The seeded simulation completed **1,000 tables, 4,963 rounds and 455,985 moves**, plus **25 full Sprint championships across 163 rounds**. A further **100 real-SQLite Worker room scenarios** completed **200 rounds, 21,145 requests and 20,133 private-hand checks**. That run took **1936.803 seconds**, completing at 20:35:27.446 UTC. These are not current test totals for the 29 November working build.

Centered custom menus keep option text aligned to their controls and support keyboard navigation, typeahead and focused dialogs. Enter respects focused buttons and menu controls. The table explicitly explains a new lead after everyone passes or a Joker clears the pile. The streaming music adapter supports browser byte ranges without loading an entire track into Worker memory.

The [validation notes](VALIDATION.md) retain earlier local and production evidence. The expanded **29 November 2026** build, release **`ba41f92c95ba`**, was deployed from `main` through native Git integration and passed **144/144 HTTPS checks** plus **9/9 sharing checks**. All **2,038 public files**, totaling **163,739,314 bytes**, matched their expected lengths and SHA-256 hashes. The separate 28 November evidence remains dated in the validation notes. These checks and the bounded Android installation/user-confirmed 40 ms vibration test do not establish universal accessibility, device support or measured multiplayer capacity.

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

## Earlier WhatsApp preview — 28 November 2026

<details>
<summary>Retained preview from the earlier game identity</summary>

<a href="assets/share-preview-online-v2.jpg"><img src="assets/share-preview-online-v2.jpg" width="900" alt="ASSHOLE! After Hours, a crowned laughing spade character, and Play free: solo or with friends."></a>

This historical link image is a 1200×630 JPEG of 233,884 bytes, generated from the earlier identity's own brand references. It is retained as launch history. Previously sent previews can remain in WhatsApp's cache; current share metadata needs its own release verification after an identity update.

</details>

## Clear sound sharing

Every clip has a private **Preview / Only you** action and a distinct **Send to table** action. Sending shares an approved clip ID with connected players, respecting each recipient’s sound settings. Named receipts, a device-level incoming toggle, foreground-audio queuing and an eight-second shared cooldown keep the room understandable. Music, voice previews and automatic commentary remain local. [Who hears what](SOUND_SHARING.md).

The [expanded comedy cast](VOICE_EXPANSION.md) adds 1,280 original spoken lines and eight voices. Played-line history survives a refresh; short rank pools yield fresh generic roasts, while one expiring speech request lets effects finish before a punchline. The original offline cast remains available and the expansion caches on demand.

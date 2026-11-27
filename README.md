<p align="center"><img src="assets/logo.png" width="640" alt="ASSHOLE! — After Hours"></p>

# ASSHOLE! — After Hours

A familiar kitchen-table card game, rebuilt as a lively browser party game. The challenge was to make President easy to learn, fun against computers, and simple to share with friends—while keeping every player's hand private.

The result is a playable prototype with private invite rooms, public waiting tables, a cast of sixteen comic rivals, and a card table that can follow you offline.

**[Play the game](https://asshole-after-hours-freeman.freeman-ipumbu634390.chatgpt.site)** · [Design story](DESIGN.md) · [Architecture and validation](VALIDATION.md)

## At the table

| Experience | What was built |
| --- | --- |
| Solo | Face 3–7 AI opponents. Their hidden styles vary between rounds; no difficulty picker is needed. |
| Friends | Share a room link or code, or discover an open public lobby. AI fills spare seats. |
| Two modes | **Open Table** keeps the rivalry going. **Crown Sprint** crowns the first player to reach 30 points at the end of a round. |
| Four locations | The Card Club, Dusty Saloon, The Penthouse, and Cosmic Lounge. |
| Round progression | A running leaderboard, trophies, automatic rank exchanges, and optional autoplay. |
| Party atmosphere | Reactions, table chat, spoken roasts, comic rank accessories, Joker celebrations, and comeback moments. |
| Installable | A progressive web app with offline solo play after its public files have been cached. Multiplayer requires a connection. |

## The rules with a little attitude

Everyone receives a share of **54 cards**, including two distinct Jokers. Play singles or matching sets, keep the same card count, and beat the previous rank. Normal ranks run from 3 low to 2 high. Passing sits you out until the pile clears.

A **single Joker beats any set and clears the pile**. Its player leads again, unless they have finished. Jokers are played individually.

First out becomes President. Last place gives their **best two cards** to first next round; second last gives their **best one card** to second. The top players return the same number of their choosing. Jokers count as the best cards. Middle players keep their hands.

## Meet the bad influences

<img src="assets/rogues-gallery.jpg" width="760" alt="Sixteen distinct comic card-club characters: a crowned bulldog, scheming raccoon, crocodile dealer, panicking toaster, sleepy sloth, pufferfish queen, rooster, penguin, gorilla, tortoise grandmother, bat, cat, donkey, pickle, octopus, and pigeon.">

| | | | |
| --- | --- | --- | --- |
| Sir Pass-a-Lot | Bluffalo Bill | Duke of Nope | Professor Panic |
| The Taxman | Madam Mayhem | Captain Cluck | Sir Ice-a-Lot |
| Baron Banana | Granny Grudge | Count Snackula | Queen Sass |
| Disco Donkey | Big Dill | Doctor Drama | Lord Lastplace |

Each character has a different silhouette and personality. Characters are assigned without repeats at a table and retain their identity between rounds. Their rank changes the costume and tone of their banter.

## Sound with receipts

Thirteen actual CC0 comedy recordings—trombone, boing, record scratch, rimshot, crickets, applause, laughter, gasp, airhorn, slide whistle, bass drop, dramatic boom, and fanfare—join original procedural feedback. Their creator pages, licences, and edit notes are available in the [live audio credits](https://asshole-after-hours-freeman.freeman-ipumbu634390.chatgpt.site/assets/audio/credits.json).

Short spoken lines use ordinary device speech voices. Contextual and rank-based lines use shuffled bags to avoid repeating before a category is exhausted. Sound, speech, and decorative motion have player controls.

## Built, tested, still growing

The release passed **49 automated tests** spanning rules, card conservation, AI, rooms, storage, public discovery, and PWA behavior. Earlier browser checks included two independent multiplayer sessions. Final browser automation was limited by the available browser infrastructure; broad device, accessibility, and multiplayer load testing remain future work. See the [validation notes](VALIDATION.md) for the exact scope and limits.

This repository is a portfolio case study with selected artwork. Implementation source remains private. It is a prototype, with no player accounts or global ranking, and system-voice availability varies by device.

*Published November 2026. Original brand and character artwork were developed with AI-assisted image generation and custom vector design. The reference games named in this case study are inspirations, not affiliations.*

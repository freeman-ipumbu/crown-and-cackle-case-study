# Web polish — 29 November 2026

This record covers the Crown & Cackle web update and its local browser checks. The expanded update is now deployed; its separate [final production receipt](assets/release-2026-11-29.json) records the successful native Git release, 144 HTTP checks, nine sharing checks and 2,038 matching public assets. These observations do not imply Google Play approval. Earlier release metrics remain with their dated records.

## Mobile game and action dock

On live layouts up to 1024px, the game scrolls inside `#game-scroll-view`, whose bottom ends above the measured action dock. The wrapper contains the original app and legal/credit footer nodes; it does not clone cards or controls. The original Play, Pass, Hint and Clear controls remain in the body-level dock, with Hand/Table shortcuts.

This changes clipping as well as spacing: Recent turns, Sounds and Reactions cannot paint underneath the dock. Desktop and inactive game layouts use normal document flow. Modal and keyboard hiding retain the scrollport's reserved space. Responsive transitions transfer scroll position, and teardown restores the original node order. Hand alignment corrects the active scroll container; user gestures cancel a pending correction. The live-pile HUD observes real descendant scroll events.

## Menus and surfaces

Dialogs have a separate toolbar with a 48px close control and an independently scrolling content region. The close button does not float over menu actions. Menu actions use visible filled or outlined buttons, while cards, reactions and switches retain their distinct appearance.

The illustrated worlds remain visible around restrained glass surfaces. Panels keep a mostly opaque themed backing, with solid fallbacks and reduced-transparency/forced-colour adaptations. Toasts use the dock's guidance area or a modal toolbar notice instead of covering a separate button. This is a presentation change, not a new measured contrast or universal-accessibility claim.

## Browser evidence

The root browser audit exercised **25 cases**: five viewports multiplied by game, Settings scrolled to the bottom, Soundboard, Rules and Share game.

| Browser viewport | Cases checked | Horizontal document overflow | Visible control occlusions |
| --- | ---: | ---: | ---: |
| 320×640 | 5 | 0 | 0 |
| 390×844 | 5 | 0 | 0 |
| 768×1024 | 5 | 0 | 0 |
| 1440×900 | 5 | 0 | 0 |
| 740×390 | 5 | 0 | 0 |

Occlusion checks hit-tested controls after accounting for clipping-ancestor bounds. Offscreen content remains reachable by scrolling; this does not claim the whole hand or every menu fits on one screen. A small header-logo aspect adjustment followed those 25 cases. The final header recheck and release proof remain separate sign-off steps.

The focused portrait/navigation and live-pile tests passed **19/19**, including original-node identity, exact teardown order, responsive scroll transfer, modal/keyboard reservation and Hand navigation through the actual game scrollport. These tests cover the structural behaviour, rather than substituting HTML snapshots for interaction checks.

## Haptics and Android preparation

Haptics responds to trusted user gestures on supported browsers, with brief, rate-limited card/action patterns and a persistent off switch. Programmatic clicks, bot turns, polling and audio do not trigger it. Reduced motion suppresses the optional visual press flash; vibration remains separately controlled. Unsupported browsers can use visual feedback without claiming vibration support. The haptics module passed **7/7 focused tests**.

Signed Android APK/AAB artifacts for **1.0.1 (version code 2)** have been prepared for testing, using the same Crown & Cackle game through Android Browser Helper/Trusted Web Activity. This is not an independent offline copy of the full asset library. The Play app has **not been registered, submitted or approved** through this preparation work. The confirmed distribution is free, with an intended adult audience of 18+.

The preview has been installed on the paired **HONOR Android 15 / REA-NX9** phone. The user confirmed the fresh game load and a **40 ms vibration test** after stale game code was refreshed, without an additional native permission prompt. Isolated Practice footage from the actual app records a pair beating a lower pair and a Joker clearing four twos. That evidence does not measure haptic strength, certify every pattern, establish all Back/network/audio paths or imply universal device support. Broader physical-device acceptance remains separate from the browser viewport checks.

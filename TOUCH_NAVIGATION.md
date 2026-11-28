# Touch navigation

The full hand stays in a portrait grid on phone and tablet layouts, with natural vertical scrolling. At 375px it uses four columns; at 320px it uses three. The helper explains the next action: **“Tap cards, then Play. Hand / Table switches your view.”** Selection guidance identifies the required count, rank or Joker exception, and Clear selection lets a player revise a move before committing it.

## Controls that stay within reach

At viewport widths up to 1024px, the existing Play, Pass and Hint controls move into a fixed bottom action dock. They are the original controls with their existing listeners, rather than duplicate buttons. Selection guidance and Clear remain alongside them. Measured space beneath the page accounts for the dock and device safe area so the hand can scroll above it.

The dock appears for an active hand, a required card return or round results. It hides while a dialog or text-entry keyboard is open, and returns when that interaction ends. Wider layouts keep the action bar in its normal place below the hand.

**Hand** and **Table** move to the chosen part of the game only when pressed. The nearby live-pile band keeps the latest factual turn and any authoritative turn countdown available while browsing the hand. **Recent turns**, **Sounds** and the expandable emoji tray provide quick access without placing buttons over card faces. The interface does not automatically scroll the whole page after a play.

## Clear buttons and focused dialogs

Menu actions have visible filled or outlined surfaces, centered labels and a clear primary action. Standard menu targets are at least 48px high; compact controls remain at least 44px. Disabled actions retain readable labels. Close buttons remain recognizable icon buttons; card faces, deck previews, reactions and switches retain their distinct interaction styles.

Dialogs use native modal focus handling and keep their contents scrollable. Custom select menus support arrow keys, Home/End, type-ahead and Escape. Outside dialogs and editable fields, Escape clears a selection, H requests a hint, and Enter can play. A focused button keeps its own native keyboard action, so Enter does not also submit a card play.

## Stable cards and safe leaving

Unchanged hand cards keep their DOM nodes through unrelated chat, clock and room updates. Genuine card appearance changes update as needed, with focus restored without an unsolicited scroll.

Leaving a hosted table is a single pending operation. Its confirmation stays open and its controls remain locked until the request resolves. A failed network request keeps the current seat available for retry; a late response from a previous table cannot clear a newer session.

## Verification scope

Browser checks covered 320×740, 375×812, 844×390 and 1280×900 viewports, plus larger text, with no horizontal overflow in those cases. Checks included dock placement, menu button surfaces, hand visibility and modal interactions. These are browser viewport checks, not physical Android, iPhone or installed-PWA tests. Hand/Table landing positions should be rechecked whenever header, dock or safe-area spacing changes.

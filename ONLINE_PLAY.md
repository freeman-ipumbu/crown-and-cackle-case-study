# Online tables: reconnect and competitive AI

The same table can continue across rounds, rematches, a closed tab and a short connection loss.

## Playing and returning

- Use **Return to table** on the main screen, in Settings or during setup. At the end of a round, **Results / next round** opens the existing table’s results and next-deal controls. Staying at the table keeps its scores, room code and invite link.
- This browser saves up to five recent own-seat credentials locally. Reopening a matching invite restores your seat including a table whose human seats are already reserved. Another room’s invite never silently joins the wrong saved table.
- A saved seat belongs to this browser/device. It is not a cross-device account. Clearing browser data or choosing **Forget on this device** removes that recovery route; explicit **New table / Leave** relinquishes the current seat. Room reservations expire at the server’s existing 24-hour table expiry.

## Friends arriving during play

An invite can reserve an unclaimed AI seat during a round. Waiting friends see their queue position, with no private cards or play controls. The host’s next deal promotes those reservations atomically; existing human seats remain protected. The incoming player takes over the AI seat’s table score and rank so Cups, Sprints and rank exchanges continue fairly. Their personal career starts with their first actual deal, with no inherited past rounds or newcomer comeback credit.

Public tables with an available AI seat remain discoverable with a **Join next round** action. If every seat is reserved for a person, the invite reports that the table is full. An absent host can be replaced by a connected waiting friend for the next-deal/rematch action once the current round is complete.

## Connection policy

- Authenticated contact is recorded separately from gameplay versions. Normal polling is about 900ms; heartbeat writes are throttled.
- After **20 seconds** without contact, AI covers the absent seat, including required rank returns. After **five minutes**, that seat is marked away. The original credentials remain reclaimable until the table expires.
- Returning credentials restore control before a new AI move is scheduled. Already completed plays remain part of the game. A player’s deliberately enabled Autoplay preference is preserved.
- A connected human receives host controls when the host goes away. The returning original host does not take controls away from a connected acting host.
- The table progresses while a connected participant polls it. With no connected clients it pauses; the first returning participant resumes it. There is no background scheduler claim.
- Existing server-authoritative **30-second plays** and **45-second rank returns** remain for connected manual players in multi-human tables. Covered seats use AI instead of holding up those clocks.

## Recovery and fairness

Connection failures retain the room and last confirmed table. Play controls stay locked until a fresh response arrives. Retries use bounded backoff with jitter, wake on connection/focus/visibility recovery, and time out stalled requests. A lost response never automatically resends a player action. Optimistic version checks and atomic storage guards prevent duplicate moves and stale presence decisions across workers.

Own recovery details and public connection modes are separated from credential hashes, contact timestamps and private hands. Neither share links, score exports nor rendered controls contain seat tokens. Online API responses remain uncached.

## AI strategy

The AI evaluates its own remaining sets, control cards, follow-up leads and publicly visible finishing pressure. All profiles use a competent baseline; variation comes from planning depth, risk and play style. Rivals’ hidden card identities are not consulted. Crafted strategy tests accompany legal-move, conservation and real-SQLite room simulations. No claim of perfect or unbeatable play is made.

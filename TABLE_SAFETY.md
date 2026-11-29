# Table safety

Crown & Cackle is intended for adults aged 18 and over. Its conduct rules prohibit harassment, hate, threats, sexual content, spam and exposing private information. The 29 November 2026 release adds real reporting, blocking and operator actions to the shared web/Android game. The separate [final production receipt](assets/release-2026-11-29.json) records its live release checks.

## Consent and player controls

New online hosts and guests must explicitly affirm they are 18+ and accept conduct version `2026-11-29.1`. Existing seats can resume gameplay, but must acknowledge the current rules before sending chat, emoji reactions or shared sounds. The service stores a yes/no adult affirmation, policy version and acceptance time, not a birth date or identity document.

**Players, reports & blocks** provides player controls and a table-name report. Retained chat messages have their own Report and Block buttons. The server resolves the real message and original sender; leaving or reusing a numeric seat does not redirect a report or block to its new occupant.

Blocking hides that actor's chat, reactions and shared sounds for the blocking seat. It does not change cards, turns, scores or another player's access. Blocks survive a reconnect while the saved seat remains valid. Unblock is available in the player controls.

## Reporting before joining

Public browse cards offer **Report table** alongside Join. Opening the form sends nothing; submission requires a reason and offers an optional 300-character note. A public-title report does not require taking a seat or accepting online conduct first. The server accepts only an active public table and snapshots its actual title; private and expired rooms are not exposed through this endpoint.

A dedicated cryptographically random reporter identifier is held in tab session storage, with a memory fallback. The server hashes it with a separate prefix, never stores it raw and never uses a room credential for this purpose. Public reports are limited atomically to one per reporter per 30 seconds and five per table per minute. Authenticated reports also have a 30-second reporter limit. A success message appears only after a confirmed server receipt.

## Operator review

Hosted reports are stored in a durable D1 queue, outside the room record. They include the reason, optional note, the relevant server-derived public content and internal identifiers needed for review. Other players cannot read the queue or authentication hashes. Operators must review reports and take appropriate action; the game does not promise automatic moderation or a response time.

The operator can review/dismiss a report, remove the matching message/name/title, suspend or restore a seat's social posting, or revoke that seat at the reported table. Revocation preserves gameplay by handing the cards to AI. It is a table-scoped guest-seat action, not a global verified-identity ban. An absent original author cannot be replaced with an innocent new occupant for enforcement.

## Retention and cleanup

Room access expires 24 hours after committed activity, or immediately after the last human explicitly leaves. Joins, card actions and social sends can renew it; heartbeat-only polling does not. Safety consent, reports and blocks do not renew it. Current chat retains the latest 30 messages.

Reports expire 30 days after submission, without extension by review. API-triggered cleanup removes expired room/presence/report records, throttled to once per minute per isolate; an operator can force cleanup. While the service is idle, physical deletion waits for another cleanup. The access deadline still applies. Cloudflare recovery copies may preserve earlier database states for up to 30 days after active-database deletion. Leaving or forgetting a seat cannot retract copies already delivered to another player.

## Protected setup and commands

Apply migrations `0002_table_safety.sql` and `0003_public_safety_rate.sql` alongside the existing room migrations. Configure a strong `SAFETY_ADMIN_TOKEN` environment secret separately for each hosted environment. No token is bundled in the app, placed in a URL or given a default value. Requests without a valid configured secret receive 404 from the moderation routes.

Source maintainers use `scripts/moderate.mjs`. Set `CROWN_SAFETY_TOKEN_FILE` to an owner-readable-only local token file outside Git/public assets; the tool refuses broadly readable files. `CROWN_SAFETY_BASE_URL` optionally selects a preview HTTPS origin or configured loopback server. No secret belongs in a command argument.

```sh
node scripts/moderate.mjs list
node scripts/moderate.mjs status REPORT_UUID
node scripts/moderate.mjs review REPORT_UUID --note "Review summary"
node scripts/moderate.mjs remove REPORT_UUID
node scripts/moderate.mjs mute REPORT_UUID
node scripts/moderate.mjs unmute REPORT_UUID
node scripts/moderate.mjs ban REPORT_UUID
node scripts/moderate.mjs dismiss REPORT_UUID
node scripts/moderate.mjs purge
```

Use a real report reference and review the returned `result.applied` value. A departed actor or already removed item can produce a truthful no-action result. Local/LAN memory-store administration uses the same protection, but its queue disappears on restart; hosted D1 reports persist.

Support/privacy requests go to **freeman.ipumbu@gmail.com**. Never ask a player to send a seat token or password. These controls and policy documents support a Play submission; they do not establish Google approval or replace human moderation.

# Voice expansion v4

Voice pack v4 is merged and technically verified: **1,736 recordings across 13 voices**. File and metadata verification completed at **2026-11-28T20:02:37.804Z**. These are production and source-pack results, rather than evidence of subjective audition or physical-device playback.

## A larger cast, with distinct material

The library contains **1,696 locally generated Kokoro recordings** and the **40 existing Themba recordings** from HeyGen. The expansion adds 120 original lines for each of eight new voices and 80 for each of the four existing Kokoro voices. All 456 retained recordings remain unchanged.

| Voice | Voice ID | English variety | Clips |
| --- | --- | --- | --- |
| Themba | `5b80f77e671848498b1bf2ab28bfacf8` | South African | 40 retained |
| Heart | `af_heart` | American | 184 |
| Bella | `af_bella` | American | 184 |
| Michael | `am_michael` | American | 184 |
| George | `bm_george` | British | 184 |
| Emma | `bf_emma` | British | 120 |
| Nicole | `af_nicole` | American | 120 |
| Fenrir | `am_fenrir` | American | 120 |
| Sarah | `af_sarah` | American | 120 |
| Isabella | `bf_isabella` | British | 120 |
| Fable | `bm_fable` | British | 120 |
| Puck | `am_puck` | American | 120 |
| Aoede | `af_aoede` | American | 120 |

The new scripts use short, original party-table jokes: friendly rivalry, questionable plans, snack disputes, theatrical boasting and absurd little mishaps. All 1,280 new texts contain 6–15 words and are distinct after normalization. First-person rank lines belong to their exact position. Big-play lines do not invent a card count or claim an unearned win. Pair-of-twos jokes require a real single-Joker clear of a pair ranked two.

Themba's original pack has no dedicated general-roast, idle or card-exchange buckets. The interface does not pretend every voice covers every category. No additional Themba recordings are included in this expansion.

## What selection and playback mean

Automatic dealer and human-player reactions can rotate eligible voices. AI character reactions normally use their assigned voice; automatic cast fallback can fill a missing category. Choosing a named voice in Settings pins that voice. Exact rank and Joker context guards remain in force in every mode, so missing material never becomes a false rank claim.

The director shuffles eligible phrase pools and remembers up to **80 distinct normalized texts** and the **40 most recent played voice entries**. History advances when audio starts, rather than when a candidate is selected. Blocked, muted or discarded selections therefore do not consume a joke. Bounded history and remaining shuffle cycles survive reload through this tab's session storage; blocked storage falls back to in-memory rotation. This is local playback history, not a shared account or cross-player record.

Automatic banter uses `avoidRecent: true`. When a small exact-rank pool has no fresh eligible phrase, it first tries a fresh context-free roast or meme line in the same voice. Only then can an allowed automatic cast fallback rotate to another eligible voice. It never substitutes a different rank's boast. A deliberately pinned voice stays pinned, and a depleted pool can remain silent instead of repeating recent material.

Only one spoken recording plays at a time. A single pending speech request can wait for the current foreground recording or cooldown; it expires within ten seconds and is cancelled when its game context becomes stale, a relevant modal opens or the page is hidden. There is no growing backlog of old commentary. Settings continue to control sound and spoken reactions separately, and named-voice previews remain local to the device.

## Production and evidence

The new Kokoro clips use natural 1.0× speed and pitch. Each is one complete local utterance, encoded as mono 24 kHz / 64 kbps MP3. Production applies fixed gain toward a 0.80 PCM peak, 80 ms leading and 120 ms trailing silence, and short margin fades.

| Verified scope | Recordings | Audio seconds | Bytes |
| --- | ---: | ---: | ---: |
| New v4 recordings | 1,280 | 5,945.82 | 48,453,952 |
| All Kokoro recordings | 1,696 | 7,798.04 | 63,559,040 |
| Complete library, including Themba | 1,736 | 7,908.72 | 64,467,711 |

The new MP3s' measured peak range is **−4.942 to −1.260 dBFS**. The full decode report was written at **2026-11-28T19:57:23.640Z**; the merger subsequently rechecked every retained and new file. The frozen authored-plan SHA-256 is `d1a5db8f756cba40c2bc10d5e71f12218ff2cb719fcbf3235c48cd992fb885bd`; the complete decode report's SHA-256 is `ca10a03984eeb6f67fb03d2c250592b24aa017c6d069d196c30633c1091dbbfa`.

The model is [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), under Apache 2.0; voice identities are documented in its [official voice catalogue](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md). Local inference uses the [MIT-licensed kokoro-onnx wrapper](https://github.com/thewh1teagle/kokoro-onnx). Pinned model revisions, weight hashes and runtime versions are retained with the production receipts. Gameplay serves finished recordings from its own origin; no model, runtime inference, browser speech or celebrity impersonation is used.

Every new clip passed full PCM decoding, finite/nonempty waveform and level checks, exact authored metadata matching, source WAV/request-sidecar checks and final file byte/SHA-256 checks. The merger also verified all retained files, unique IDs and normalized text, expected per-voice counts and strict role/context metadata. It replaced only generated voice data, preserving the selection functions. The public manifest records measured values; private source WAVs remain outside the game.

Technical checks do not establish a subjective listening review of all recordings, physical-device audibility or every pronunciation. No full-library listening review is claimed.

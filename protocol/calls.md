---
title: "Voice calls"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Voice calls

A call from the iPhone app is a series of small authenticated JSON requests on one route, `<root>/chat/duplex`: an offer (`GET`), then `POST` with `action` set to `start`, `exchange` (about every 100 ms) and `stop`. Your server owns speech recognition, the voice model or synthesis, echo handling and any voice provider; the phone never opens a socket to one. Audio both ways is PCM16: 16-bit signed, mono, 24,000 samples a second (48 bytes per millisecond), little-endian, as standard base64. Incoming calls are first-party and not covered here. SDK helpers (`serveCalls`, `callRegistry`, the call session) are in SDK 0.5.0.

## Summary

- Advertise `chat-duplex-v1` in `/health` only while `GET` and `POST <root>/chat/duplex` are served ([capabilities-and-health.md](capabilities-and-health.md)). Every request carries the chat's bearer token ([transport-and-auth.md](transport-and-auth.md)).
- Any answer other than `200` to `start` or `exchange` ends the call. Only the person hanging up ends a call cleanly. A server restart ends all calls; the app does not reconnect.

## Call model

1. **Offer** (`GET`) when a chat opens; the call button shows only with `available: true`. Discovery never starts audio.
2. **Start** on tap. Answer with a call id (UUID) and start connecting your voice service.
3. **Ready.** Queue a `ready` event when your voice service can hear, within 15 s. The app opens microphone and speaker only then.
4. **Exchange** about every 100 ms: a packet with `sequence`, `after` and audio, answered with a page of waiting events. `after` acknowledges events; resend unacknowledged ones on the next page.
5. **Stop** when the person hangs up. Release the voice service.

## Get the offer

**Method and path:** `GET <root>/chat/duplex`

**Auth:** Bearer token of the paired person, as for the chat.

**Capability:** `chat-duplex-v1`. The app sends this request only when `/health` lists it.

**Request:** No body and no query string. The SDK answers `400` to a query string.

**Response:** `200`, a JSON object of at most 200,000 bytes, `Cache-Control: no-store`. A non-`200` status, a larger body or a non-object means "no calls".

| Field | Type | Default when absent | Meaning |
|---|---|---|---|
| `available` | boolean | `false` | This person may call now. Send `true` only when a call can really start. |
| `reason` | string | `""` | A short word of your own, for example `ready`. The app keeps the first 64 characters. With `available: false`, `invalid_settings` makes the app say the server's voice settings keep calls from working; other values are not shown. |
| `provider` | string | `""` | Voice service name the app may show. At most 200 characters. |
| `audioState` | boolean | `false` | The app sends `playing` and `speaking` in every packet. |
| `greeting` | boolean | `false` | The app sends `audioReady: true` once it plays sound. |
| `language` | boolean | `false` | The app sends the person's language with `start`. |
| `clientDiagnostics` | boolean | `false` | The app sends `clientError` and `clientCode` with `stop` after a failure. |
| `automaticInterruptions` | boolean | `true` | The person's voice may interrupt yours. With `false`, the microphone stays closed while you speak or work. |
| `manualInterrupt` | boolean | `false` | The app shows an interrupt button, sent as `manualInterrupt: true`. |
| `voiceOnly` | boolean | `false` | A call with no chat may be placed (`destination: "voice"`). |
| `destinations` | boolean | `false` | Calls may go to a new feed thread or one of `threads`. Needs `feed-v1`. |
| `defaultDestination` | `"chat"`, `"new"`, `"voice"` or `null` | `null` (the chat) | Where a call goes when the person did not choose. |
| `threads` | array | `[]` | Threads a call may go to, at most 100. Read only with `destinations: true`. |
| `threads[].id` | string | | `t` followed by 26 characters of `a-z2-7`. |
| `threads[].title` | string | | 1 to 200 characters. |
| `incomingCalls` | boolean | `false` | Always `false` or absent on your server ([first-party keys](#offer-keys-that-are-first-party)). |

Rules:

- `defaultDestination`, when present and not `null`, must be exactly `"chat"`, `"new"` or `"voice"`; anything else (a thread id, a wrong type) makes the app refuse the whole offer. `"new"` needs `destinations: true` and `"voice"` needs `voiceOnly: true`, or the app shows "destination unavailable" instead of calling. The SDK refuses to build an offer that breaks either rule.
- More than 100 `threads` drops the whole list. An entry with an invalid or repeated id, or an empty or too long title, is skipped.

**Errors:** Authentication errors as in [transport-and-auth.md](transport-and-auth.md). Any non-`200` hides the call button. `405` for other methods.

**Example:**

```json
{
  "available": true,
  "reason": "ready",
  "provider": "Example Voice",
  "audioState": true,
  "destinations": true,
  "defaultDestination": "chat",
  "threads": [{ "id": "tabcdefghijklmnopqrstuvwxyz", "title": "Weekend plans" }]
}
```

## Destinations

| Destination | Sent in `start` as | Offer needs | Transcripts and replies |
|---|---|---|---|
| The chat | no `destination` key (or `"chat"`) | nothing | The app imports them into the chat: each transcript becomes a message, each reply is handled like any chat reply. |
| A new thread | `"new"` | `destinations: true` (and `feed-v1`) | Your server creates the thread and writes into it; the app refreshes the feed. |
| An existing thread | the thread id | `destinations: true` and the id in `threads` | Your server writes into that thread; the app refreshes the feed. |
| Voice only | `"voice"` | `voiceOnly: true` | Nothing is imported. |

The person's choice is stored per server on the device; the initial "server default" resolves to `defaultDestination` (the chat when `null` or absent), and an unreadable stored value falls back to the chat. The app checks the destination against the current offer before `start` and shows an error instead of calling if it is not allowed. In thread destinations, write the exchange into the thread before sending its transcript or reply events. Threads: [feed-writing-and-visibility.md](feed-writing-and-visibility.md).

## Start a call

**Method and path:** `POST <root>/chat/duplex` with `action: "start"`

**Auth:** Bearer token of the paired person.

**Capability:** `chat-duplex-v1`.

**Request:** JSON object, `Content-Type: application/json`. Each action takes only its own keys; the SDK refuses unknown keys with `400`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `action` | `"start"` | yes | |
| `sessionId` | string (UUID) | yes | The chat session the call starts from. |
| `language` | string | no | Language tag, for example `en-US`; only with `language: true` in the offer. The SDK answers `400` when its first part is not 2 or 3 letters. |
| `destination` | string | no | `"new"`, `"voice"` or a thread id. Absent means the chat. |

Read the offer again for this person: answer `403` if not `available`, `400` if the destination is not allowed. For `"new"`, create the thread; for a thread id, check the person may use it. Start connecting the voice service without waiting, and answer.

**Response:** `200` JSON, `Cache-Control: no-store`.

| Field | Type | Meaning |
|---|---|---|
| `call` | string (UUID) | The call id, carried by every later packet. |
| `sessionId` | string (UUID) | Must equal the request's. |
| `sampleRate` | number | Must be exactly `24000`. |
| `maximumMinutes` | number | Optional, whole number 1 to 60; the app shows a countdown near it. Missing or invalid means no limit shown. SDK default 30. |
| `destination` | `"chat"`, `"thread"` or `"voice"` | Where the call goes. |
| `threadId` | string or `null` | The thread id when `destination` is `"thread"`, else `null`. |
| `provider` | string | Optional. Voice service name. |

The app ends the call on a mismatch: for the chat and voice only, `threadId` must not be a string (and voice only needs `destination: "voice"`); for a new thread, `threadId` must be a valid thread id; for an existing thread, it must equal the one asked. If the person hangs up while `start` is pending, the app still sends `stop` for the call the answer names.

**Errors:** in the envelope of [errors.md](errors.md). The app ends the call on any of them.

| Status | SDK error code | When |
|---|---|---|
| `400` | `BAD_REQUEST` | The body breaks the rules, a query string is present, the body is too large, or the destination is not allowed by the offer. |
| `403` | `CALLS_UNAVAILABLE` | This person may not call now. |
| `409` | `BUSY` | This person already has an open call, or the server is at its call limit (SDK default: 1 per person, 8 per process). |
| `410` | `CALL_ENDED` | Your start handling ended the call before the answer (in the SDK, the session was closed inside `onStart`). |

**Example:**

```json
{ "action": "start", "sessionId": "3f1c6a52-8f0e-4c4b-9d0a-2b7e5c1d9a10", "language": "en-US" }
```

```json
{
  "call": "a6e2b1c4-7d3f-4e5a-8b9c-0d1e2f3a4b5c",
  "sessionId": "3f1c6a52-8f0e-4c4b-9d0a-2b7e5c1d9a10",
  "sampleRate": 24000,
  "maximumMinutes": 30,
  "destination": "chat",
  "threadId": null
}
```

## Exchange packets

**Method and path:** `POST <root>/chat/duplex` with `action: "exchange"`

**Auth:** Bearer token of the paired person.

**Capability:** `chat-duplex-v1`.

**Request:** JSON object of at most 132,096 bytes.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `action` | `"exchange"` | yes | |
| `call` | string (UUID) | yes | The call id from `start`. |
| `sessionId` | string (UUID) | yes | The session id of `start`. |
| `sequence` | number | yes | 1 first, then up by one. A repeat asks for the page again and changes nothing. A gap, 0 or a negative number is `400`. |
| `after` | number | yes | Last event id the app fully handled (0 before any); acknowledges all up to it. Must lie between the last acknowledged id and the last id sent, else `400`. |
| `audio` | string | no | PCM16 mono 24 kHz little-endian, strict base64 (padding only at the end, no line breaks, no URL-safe letters), even byte count, at most 48,000 bytes (1 s). Absent while muted. Audio before `ready` is `400`. |
| `muted` | boolean | no | `true` while muted or while the app holds its microphone. Sent in every packet. |
| `playing` | boolean | no | With `audioState`: the app is playing your audio; `false` means nothing waits to be heard. |
| `speaking` | boolean | no | With `audioState`: the person seems to be speaking. |
| `audioReady` | boolean | no | With `greeting`: the app plays sound now. |
| `interruptItem` | string | no | After an `interrupt` event: the item whose playback stopped. |
| `playedMilliseconds` | number | no | With `interruptItem`: how much played, 0 to 3,600,000 ms. |
| `manualInterrupt` | boolean | no | The person pressed the interrupt button; stop speaking. `400` if the offer did not allow it. |

**Response:** `200` JSON, `Cache-Control: no-store`, at most 2,000,000 bytes. The app ends the call on a page that breaks these rules.

| Field | Type | Meaning |
|---|---|---|
| `call` | string | Must match the packet. |
| `events` | array | At most 128 events, increasing ids, each above the packet's `after`. |
| `cursor` | number | Id of the last event on the page, or the packet's `after` when empty. |
| `closed` | boolean | The call is over; the app handles the page, then ends. Set it only on a page carrying every event left. |

Handle each fresh packet once; answer `409` to a packet that arrives while the previous one is still handled. Forward audio and return; never do slow work in the answer.

**Errors:**

| Status | SDK error code | When |
|---|---|---|
| `400` | `BAD_REQUEST` | The packet breaks a rule in the request table. |
| `409` | `BUSY` | The previous packet is still being handled. |
| `410` | `CALL_ENDED` | The call is not this person's, belongs to another session, or ended more than 12 s ago. Also when handling the packet failed and you ended the call. |

**Example:**

```json
{ "action": "exchange", "call": "a6e2b1c4-7d3f-4e5a-8b9c-0d1e2f3a4b5c", "sessionId": "3f1c6a52-8f0e-4c4b-9d0a-2b7e5c1d9a10", "sequence": 42, "after": 17, "audio": "AAABAAIA/v8=", "muted": false }
```

```json
{
  "call": "a6e2b1c4-7d3f-4e5a-8b9c-0d1e2f3a4b5c",
  "events": [
    { "id": 18, "kind": "assistant", "item": "r7", "text": "It is sunny today.", "audio": "", "payload": "", "turn": "u7" }
  ],
  "cursor": 18,
  "closed": false
}
```

## Stop a call

**Method and path:** `POST <root>/chat/duplex` with `action: "stop"`

**Auth:** Bearer token of the paired person.

**Capability:** `chat-duplex-v1`.

**Request:**

| Field | Type | Required | Meaning |
|---|---|---|---|
| `action` | `"stop"` | yes | |
| `call` | string (UUID) | yes | The call id. |
| `sessionId` | string (UUID) | yes | The session id of `start`. |
| `clientError` | string | no | Only with `clientDiagnostics`, after a failure on the app's side: `audioStart`, `captureOverflow`, `audioEngine`, `exchange`, `eventPage`, `playback`, `chatImport`, `changed` or `provider`. |
| `clientCode` | number | no | Only with `clientError`: a whole number within 100,000 of 0, such as an HTTP status. |

End the call and release the voice service if it is this person's and session's.

**Response:** `200`; the app does not read the body. The SDK answers `{"stopped": true}` whatever the call's state.

**Errors:** `400` for a body that breaks the rules; the app ignores it. Any other `action` is `400`. Methods other than `GET` and `POST` are `405`.

**Example:**

```json
{ "action": "stop", "call": "a6e2b1c4-7d3f-4e5a-8b9c-0d1e2f3a4b5c", "sessionId": "3f1c6a52-8f0e-4c4b-9d0a-2b7e5c1d9a10" }
```

## Timing and ending rules

| Rule | Value | What happens |
|---|---|---|
| Request timeout | about 10 s | The app gives up on any call request, which ends the call. |
| Ready | 15 s | No `ready` within 15 s of the exchange loop starting after `start` ends the call. |
| Packet pace | about 100 ms | The next packet goes only after the previous answer. |
| Idle | 12 s | A call with no packet for 12 s should end on the server. |
| Forgotten | 12 s after the end | An ended call still answers pages for 12 s, then `410`. |
| Maximum length | `maximumMinutes`, 1 to 60 | A hard cut that shows as a failure; leave headroom. |

- **The server ends it:** put the last events on the page with `closed: true`. The app shows a failed call whatever the reason, so do not close after a goodbye; let the person hang up. End only when you must (access removed, voice service down), preferably with an `error` event ([failure codes](#failure-codes)).
- **The chat changes:** switching server, starting a new session or clearing the chat ends the call on the app.
- **Access changes:** the offer is read for each `start`, not each packet. End the call yourself when access ends.

## Events

Every event has all seven keys; unused ones are empty strings.

| Key | Type | Meaning |
|---|---|---|
| `id` | number | Whole number above 0, increasing across the call. |
| `kind` | string | One of the kinds below. |
| `item` | string | Your id for a piece of speech or a message, at most 256 UTF-8 bytes. |
| `text` | string | Transcript text, or the failure code of an `error`. |
| `audio` | string | Base64 PCM16, at most 192,000 bytes decoded (4 s). |
| `payload` | string | For `reply`: JSON of chat reply items, at most 800,000 UTF-8 bytes. |
| `turn` | string | For server transcripts: the turn they answer, at most 256 UTF-8 bytes. |

| Kind | Fields used | What the app does |
|---|---|---|
| `ready` | none | Starts microphone and speaker. Send once, first, within 15 s. |
| `turn` | `item` (1 to 256 bytes) | Marks a turn start; transcripts are ordered by turns. More than 512 turns, or an empty or too long `item`, ends the call. |
| `audio` | `item`, `audio` | Plays the audio. |
| `audioEnd` | `item` | The audio of `item` is complete. Also ends a `working` phase. |
| `interrupt` | `item` (may be empty) | Stops playback; the next packet carries `interruptItem` and `playedMilliseconds`. Ignored with `automaticInterruptions: false` unless the button was pressed. |
| `working` | none | Shows the server is working. With `automaticInterruptions: false` the microphone stays closed. End every `working` with an `audioEnd` (any `item` of 1 to 256 bytes); `reply` and transcripts do not end it. |
| `user` | `item`, `text` | The person's words, 1 to 10,000 characters. In the chat destination, one message from the person per kind and item. |
| `assistant` | `item`, `text`, `turn` | Your words, 1 to 10,000 characters. In the chat destination, a server message placed after the turn named in `turn`. |
| `assistantInterrupted` | `item`, `text`, `turn` | Your words when cut off; the app notes some may not have played. |
| `reply` | `item` (may be empty), `payload` | A JSON array of reply items, each with `msg` ([reply-items.md](reply-items.md)), handled like any chat reply in the chat destination. The SDK gives each item without a `messageId` one. |
| `error` | `text` | The voice service failed; the app shows a message for the code and ends the call. |

- **Unknown kinds end the call.** Send only the eleven kinds above.
- With `closed: true`, the app skips `ready`, `audio` and `working` but still saves transcripts and replies.
- In the chat destination a transcript or reply is acknowledged only after it is saved; keep resending until then.
- **Audio pace:** the app holds at most 20 s of unplayed audio and ends the call beyond it. Release audio a few seconds ahead (the SDK uses 5 s).
- **Saving pace:** the app holds at most 32 unsaved transcripts and replies, and 1,600,000 bytes of them (UTF-8 length of `kind`, `item`, `turn`, `text`, `audio` and `payload`). One more ends the call.
- Thinking or tool work goes between `working` and `audioEnd`; send the result with `reply`.

## Failure codes

An `error` event carries its code in `text` (1 to 256 bytes). The SDK's `session.fail(code)` queues it and ends the call.

| Code | Message the app shows |
|---|---|
| `provider_auth` | The voice service rejected its credentials. |
| `provider_quota` | The voice service reached a quota or usage limit. |
| `provider_configuration` | The voice service rejected the audio configuration. |
| any other, for example `provider_unavailable` | The voice service is unavailable. |

## Limits

The app-side limits are in the tables above and in [reference/limits.yaml](../reference/limits.yaml). SDK server-side limits: one open call per person and 8 per process (`callRegistry({ maxPerOwner, maxCalls })`), 2,000,000 bytes waiting per call (`maxQueuedBytes`) and 512 events waiting per call (fixed); beyond these the SDK ends the call.

## SDK support

In SDK 0.5.0, `serveCalls()` answers the whole route, `callRegistry()` keeps a process's calls, and a call session paces and resends events within the limits above. PCM16 helpers convert, resample and split audio. See [sdk/feed-direct-and-calls.md](../sdk/feed-direct-and-calls.md).

## Offer keys that are first-party

The Mac Server's offer carries extra keys for incoming calls, approving by voice while the iPhone is locked, and a read-only summary of the call's voice and language. They are not public. Send only the keys in [Get the offer](#get-the-offer), with `incomingCalls` only `false` or absent. See [first-party-features.md](first-party-features.md).

## Related pages

- [capabilities-and-health.md](capabilities-and-health.md), [errors.md](errors.md), [feed-writing-and-visibility.md](feed-writing-and-visibility.md)
- [ios/feed-people-and-calls.md](../ios/feed-people-and-calls.md): calls as the person sees them.
- [mac-server/voice-mail-and-threads.md](../mac-server/voice-mail-and-threads.md): voice on the Mac Server.

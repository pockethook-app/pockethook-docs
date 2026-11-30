---
title: Later replies and messages that are never lost
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Later replies and messages that are never lost

Anything a server says later (a scheduled result, a reminder, a notice, the reply to a message accepted with `202 Accepted`) is a **delivery**: reply items stamped with `deliveryId`, `deliveryCount` and `messageId`, kept on the server until the iPhone app confirms them. The app learns that something waits from a tokenless polling URL, picks it up with the fetch message (an ordinary chat `POST`) and confirms with `POST /deliveries/ack`. With `chat-requests-v1`, each chat message carries `x-pockethook-request-id` (with `x-pockethook-result-acks: 1`); the server keeps it, runs it exactly once, stops it on `POST /chat-requests/cancel` and reports it on `POST /intent-jobs/status`.

The app sends `x-pockethook-result-acks: 1` on every chat request (chat screen, Siri, Shortcuts) without checking for `result-acks-v1`; advertise it anyway ([capabilities-and-health.md](capabilities-and-health.md)). URL building: [transport-and-auth.md](transport-and-auth.md). Terms: [glossary](../reference/glossary.md).

## Deliveries (result-acks-v1)

### Stamping rules

To a client that sent `x-pockethook-result-acks: 1`, add three fields to every item of a delivery. The rest is an ordinary reply item ([reply-items.md](reply-items.md)).

| Field | Type | Rule |
|-------|------|------|
| `deliveryId` | string | The id of the delivery, the same on every item of it, chosen by the server. The SDK uses a random UUID and accepts 1 to 128 visible ASCII characters without `/`. The Mac Server uses lowercase UUIDs |
| `deliveryCount` | integer | The number of items that carry this `deliveryId` |
| `messageId` | string | SHA-256 hex of `"<deliveryId>:<index>"`, `index` being the item's 0-based position. 64 lowercase hexadecimal characters |

- The app accepts a delivery only when `deliveryCount` equals the number of items with that id and all `messageId`s differ.
- If any item of an answer carries a `deliveryId`, the app drops every item without one. Stamp all items or none.
- The app stores each message once by `messageId` (it does not recompute it, and other features expect the 64-character hex shape). Use the formula so ids stay the same on every re-send.
- Reuse a `deliveryId` only to send the same content again.
- Keep a delivery and offer it again, with the same `messageId`s, until its receipt arrives. The app does not retry a failed receipt; the next offer is the retry.

### Pickup through the fetch message

The app sends the fetch message (`fetchPendingTasks` unless the person changed it) as an ordinary chat `POST` with the current `sessionId`. See [chat-request.md](chat-request.md#the-fetch-message-picking-up-pending-results).

| Situation | Answer |
|-----------|--------|
| Nothing is waiting | `200` with `[{"msg":"false"}]`. The app shows nothing |
| Something is waiting, request has `x-pockethook-result-acks: 1` | `200` with the items of every waiting delivery, oldest first, each stamped. They stay waiting until their receipts arrive |
| Something is waiting, no `x-pockethook-result-acks` header | `200` with the same items unstamped. Count them as delivered when handed over |

The app skips an unstamped item whose `msg` is `false` or empty; a stamped item is always processed. A server that never delivers later can answer `[{"msg":"false"}]` and serve an empty poll, as in [quickstart/minimal-server.md](../quickstart/minimal-server.md).

## POST /deliveries/ack

- **Method and path:** `POST <server URL>/deliveries/ack`
- **Auth:** `Authorization: Bearer <token>`. Confirm only the deliveries of the person behind the token.
- **Capability:** `result-acks-v1`

### Request

Headers: `Authorization`, `Content-Type: application/json`. The app sends one receipt per delivery right after storing it, with a 10 second timeout, never an empty list, and in batches of 100.

| Field | Type | Rule |
|-------|------|------|
| `ids` | array of strings | 1 to 100 delivery ids, each a non-empty string of at most 128 characters. The whole body is at most 16,384 bytes |

### Response

`200` with `Content-Type: application/json`.

| Field | Type | Meaning |
|-------|------|---------|
| `acknowledged` | boolean | Always `true` |

The app needs any `2xx` and ignores the body. Unknown, already confirmed and foreign ids are skipped silently, still `200`. Never tell a foreign id from an unknown one.

### Errors

| Status | When |
|--------|------|
| `400` | The body is not JSON, `ids` is missing or empty, has more than 100 entries, or holds something other than non-empty strings of at most 128 characters |
| `401` | The token is wrong |
| `413` | The body is over 16,384 bytes. The SDK's `parseAck` answers `400` instead when it is handed the body as text |

### Example

```bash
curl -X POST https://example.com/deliveries/ack \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ids":["0b6f1d1e-6a3b-4c51-9f0e-2d7c8a1e4b90"]}'
```

```json
{"acknowledged":true}
```

## GET <polling URL>

- **Method and path:** `GET <polling URL>`. A separate HTTPS address in the app's server settings, or received by pairing ([pairing-and-setup.md](pairing-and-setup.md)). The SDK and the Mac Server serve it at `<server URL>/jobs/<pollKey>`, the poll key being a long random secret per device.
- **Auth:** none. The key in the path is the credential and decides whose deliveries are counted.
- **Capability:** `result-acks-v1`

### Request

No body and no query. HTTPS only: the app polls no other scheme. It sends `Accept: application/json`, bypasses the HTTP cache, and uses the person's request timeout (60 seconds by default).

### Response

| `Accept` contains `application/json` | Status | Content-Type | Body |
|--------------------------------------|--------|--------------|------|
| Yes | `200` | `application/json` | The JSON object below |
| No | `200` | `text/plain; charset=utf-8` | `true` when something is waiting, otherwise `false` |

Send `Cache-Control: no-store` on both. Serve both forms, chosen by `Accept`.

| Field | Type | Meaning |
|-------|------|---------|
| `pending` | boolean | `true` when `jobs` is not empty |
| `jobs` | array | One object per waiting delivery, below |
| `feed` | object, optional | Feed summary, see [Poll JSON extras](#poll-json-extras) |
| `direct` | object, optional | Direct message summary, see [Poll JSON extras](#poll-json-extras) |

Job object:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `id` | integer | yes | The delivery's job number. Notifications are told apart by it, so one job per id |
| `name` | string | yes | A short notification label, at most 120 characters. Never the content |
| `ok` | boolean | yes | Whether the work went well |
| `completed_at` | integer or `null` | no | When it was ready, in epoch milliseconds |
| `kind` | string | no | `result` (scheduled or background work), `reply` (to a message the app handed over), `reminder`, `notice` (said by the server by itself), `question` (asks a question with an id), `conversation` (an exchange held elsewhere) |
| `questionId` | string | no | With `kind: "question"` only: the question it asks |
| `questionExpiresAt` | string | no | With `kind: "question"` only: until when it waits, ISO 8601 with time and zone, such as `2026-11-19T10:00:00Z`. Without time or zone it is ignored |
| `questionRole` | string | no | With `kind: "question"` only: `undo` or `coordination` |
| `late` | boolean | no | `true` when the work ran later than due (server off or asleep). The app labels it late with the due time |
| `scheduled_at` | number | no | With `late: true` only: when it was due. Epoch seconds; a value above 100,000,000,000 is read as epoch milliseconds. The Mac Server sends milliseconds |

- Validate every job: one wrong type in `id`, `name`, `ok`, `completed_at`, `kind` or `questionId` makes the app read the body as text, so nothing shows as waiting. A malformed `late`, `scheduled_at`, `questionRole` or `questionExpiresAt` is only ignored. Questions: [questions.md](questions.md).
- A text body is trimmed and compared without case: `true` means waiting (one generic notification).

Nothing in the poll may reveal what a delivery says. For an unknown key answer exactly as for an empty queue (`false`, or `{"pending":false,"jobs":[]}`), never `404`.

### Errors

None of its own: answer `200` for every key. Any non-`2xx` or no answer counts as a failed check, tried again at the next poll.

### Example

```bash
curl https://example.com/jobs/k3JdT9... -H "Accept: application/json"
```

```json
{"pending":true,"jobs":[{"id":18,"name":"Reply","ok":true,"completed_at":1763719260000,"kind":"reply"}]}
```

## Poll JSON extras

| Field | Shape | Add it when |
|-------|-------|-------------|
| `feed` | `{"token", "unread", "pending", "attention"?}` | The person uses the feed (`feed-v1`) |
| `direct` | `{"token", "unread"}` | The person has direct messages on (`direct-v1`) |

`token` is opaque, 1 to 200 visible ASCII characters without `"` or `\`; counts are whole numbers of 0 or more. When a token changes, the app reads those routes again. `pending` still counts jobs only. Meanings: [feed-reading.md](feed-reading.md), [direct-messages.md](direct-messages.md). SDK 0.5.0: `pollBodyWith()`, `pollResponseWith()`.

## App polling cadence

Only for a server with background tasks on and a valid polling URL.

| When | What the app does |
|------|-------------------|
| App comes to the front, or a server is selected | Polls, and picks up if something is waiting |
| Foreground | Every 30 seconds, one loop per server. For the selected server: `POST /intent-jobs/status` for its pending ids, then poll and pickup. Other servers are only polled, for notifications |
| Foreground, with live updates | The 30 second poll is skipped while the event stream covers deliveries ([live-events-and-activity.md](live-events-and-activity.md)) |
| Background | iOS background app refresh, no earlier than the shortest interval among servers with background tasks on: 5, 15, 30, 60 or 120 minutes (15 by default). Only posts notifications, one per new job id; items are picked up when that server's chat opens, on iPhone or Apple Watch |

Notifications and `question` buttons for the person: [ios/notifications-siri-and-shortcuts.md](../ios/notifications-siri-and-shortcuts.md).

## Durable requests (chat-requests-v1)

### Request id headers

When the server advertises `chat-requests-v1` and the per-server setting on this device is on (on by default, never synced), each chat message adds these headers ([chat-request.md](chat-request.md#headers)):

| Header | Value | Meaning |
|--------|-------|---------|
| `x-pockethook-result-acks` | `1` | Required. Without it, ignore the request id |
| `x-pockethook-request-id` | 1 to 128 visible ASCII characters | The id of this message. The app uses the message's own UUID |
| `x-pockethook-wait` | `0` or `1` | `0`: answer at once. Anything else: hold until the reply or the wait ends |

A re-sent id always carries the same body (`chatInput`, `sessionId`, `origin`, sorted keys).

Rules for the server:

- Keep the request under its id before any work starts.
- Same id, same content: the same request, never run again. The SDK compares the person, `sessionId`, `chatInput`, the sender (chat, Siri and Shortcuts, share) and, for Siri and Shortcuts only, the silent flag; it keeps `origin` but does not compare it.
- Same id, different content, or an id of another person (ids are unique server-wide): `409`, revealing nothing about the other request.
- Advertise `chat-requests-v1` only while you really keep requests.

Answer as an ordinary reply, keeping nothing, when the request id is missing or empty, `x-pockethook-result-acks: 1` is missing, or the server cannot keep requests right now. The ping and the fetch message are never requests. On a `200` without `deliveryId`, the app treats it as ordinary and asks `GET /health` again.

Siri and Shortcuts (`x-pockethook-intent: 1`, `intent-jobs-v1`) and the Share Extension (`x-pockethook-share: 1`) use the same ids and `202` with their own wait rules: [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md).

### Answers

| Status | When | Body |
|--------|------|------|
| `202` | Kept and not finished (also after a wait that ended first) | `{"accepted": true, "requestId", "jobId", "status"}`, below |
| `200` | Finished | Its delivery, each item stamped. Answer this every time the id comes again, also after the receipt, with the same `messageId`s |
| `409` | The id was already used for other content | `{"error": {"code": "REQUEST_ID_CONFLICT", "message": "..."}}` |
| `400` | The Mac Server: the request id is longer than 128 characters | `{"error": {"code": "BAD_REQUEST", "message": "..."}}` |

The SDK instead reads an over-long or non-visible-ASCII id as absent and answers as an ordinary reply.

| `202` field | Type | Meaning |
|-------|------|---------|
| `accepted` | boolean | `true`. Required: a `202` without it is invalid |
| `requestId` | string | The request id |
| `jobId` | integer | The job number, the poll's `id` for its delivery. Must be an integer: Siri and Shortcuts cannot read a `202` without one |
| `status` | string, optional | `pending` or `running`. Not read from this body |

The Mac Server also sends `X-PocketHook-Capabilities` on a `202`. A finished request has exactly one delivery, shown in the poll and pickup only once finished, and the same one the `200` hands over. On `409 REQUEST_ID_CONFLICT` the app marks the message Failed and never resends it by itself; other codes follow [errors.md](errors.md).

### Waits and timeouts

| Setting | Value | Where |
|---------|-------|-------|
| Server holds a waiting chat request | at most 25 seconds, then `202` again | Server (SDK `CHAT_REQUEST_WAIT_MS`, Mac Server) |
| First request (`x-pockethook-wait: 0`) | the person's request timeout, 60 seconds by default (1 to 600) | App server settings |
| Each waiting request (`x-pockethook-wait: 1`) | 40 seconds, or less if the overall limit is nearer | App |
| Shortest gap between two waiting requests when a `202` comes back quickly | 2 seconds | App |
| Overall wait for one reply, app in the foreground | 15 minutes | App |
| Overall wait for one reply from a notification reply or the Apple Watch | 20 seconds | App |
| Pauses after failed waits | 1, 2 and 4 seconds; one more failure ends the wait | App |
| Typing indicator after the server last said "running" | 120 seconds | App |
| Longest run of one chat request | the server's own limit; on the Mac Server «Time limit of a background task» (30 minutes by default), after which the reply says «The reply could not be finished in time (30 min). Anything already done is not undone.» | Server |

On `202` the app marks the message Sent and repeats it with `x-pockethook-wait: 1`. A wait is retried after a timeout, a connection failure, a `5xx`, an unreadable answer, a `408` or a `429`; any other failure ends it. Ending a wait never stops the work: the reply arrives later by poll, pickup or a later wait.

For a server:

- Set the idle timeout of your HTTP server and any proxy above 25 seconds.
- Keep work alive past the HTTP response yourself (on serverless, `waitUntil` or a queue).
- After a restart, run requests that had not started, and finish running ones with a note that their outcome is unknown rather than run them twice. SDK 0.5.0: `unfinishedRequests(store)`.

## POST /chat-requests/cancel

- **Method and path:** `POST <server URL>/chat-requests/cancel`
- **Auth:** `Authorization: Bearer <token>`. Stop only a request of the person behind the token.
- **Capability:** `chat-requests-v1`

The Stop button. Only chat requests can be stopped, not those from Siri, Shortcuts or the Share Extension.

### Request

Headers: `Authorization`, `Content-Type: application/json`, `Accept: application/json`. 15 second timeout.

| Field | Type | Rule |
|-------|------|------|
| `requestId` | string | The request to stop. 1 to 128 characters after trimming spaces. The whole body is at most 4,096 bytes |

| State of the request | Action | Answer |
|----------------------|--------|--------|
| Not started | End it now with a note that it stopped. It never starts | `200` cancelled |
| Running | Record the stop. The work checks between steps and ends with its own note | `200` cancelled |
| Already stopped | Nothing | `200` cancelled |
| Finished by itself | Nothing. Its reply arrives as usual | `409` |
| Unknown, someone else's, or not a chat request | Nothing | `404`, the same for all three |

A stopped request always ends with a delivery: the stop note, in the person's language, shown as the reply. Nothing is undone; the Mac Server's note says what tools had already changed. In the SDK a stopped request ends with status `completed`.

### Response

| Field | Type | Meaning |
|-------|------|---------|
| `requestId` | string | The request id |
| `state` | string | `cancelled` |

### Errors

| Status | Body |
|--------|------|
| `400` | `{"error": {"code": "BAD_REQUEST", "message": "..."}}`: the body is not `{"requestId": "..."}`, the id is empty or longer than 128 characters, or the body is over 4,096 bytes |
| `401` | Wrong token |
| `404` | `{"error": {"code": "NOT_FOUND", "message": "No such request"}}` |
| `409` | `{"error": {"code": "ALREADY_FINISHED", "message": "..."}, "state": "completed"}` (or `"failed"`) |

The app goes by status alone: `409` and `404` show nothing; another failure lets the person tap Stop again.

### Example

```bash
curl -X POST https://example.com/chat-requests/cancel \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"requestId":"3F2504E0-4F89-11D3-9A0C-0305E82C3301"}'
```

```json
{"requestId":"3F2504E0-4F89-11D3-9A0C-0305E82C3301","state":"cancelled"}
```

## POST /intent-jobs/status

- **Method and path:** `POST <server URL>/intent-jobs/status`
- **Auth:** `Authorization: Bearer <token>`. Report only requests of the person behind the token.
- **Capability:** `chat-requests-v1` or `intent-jobs-v1`. The app asks it for chat and Siri or Shortcuts requests alike, so serve it with either.

Asked during the 30 second foreground poll for this device's ids without a reply, skipped only for a server known to advertise neither capability.

### Request

Headers: `Authorization`, `Content-Type: application/json`, `x-pockethook-result-acks: 1`, `x-pockethook-shortcut-claims: 1`. 5 second timeout, batches of at most 50.

| Field | Type | Rule |
|-------|------|------|
| `requestIds` | array of strings | At most 50 ids, each 1 to 128 characters. The whole body is at most 16,384 bytes |

### Response

`200` with `Content-Type: application/json`.

| Field | Type | Meaning |
|-------|------|---------|
| `jobs` | array | One entry per id the server keeps for this person |
| `jobs[].requestId` | string | The id |
| `jobs[].status` | string | `pending`, `running`, `completed` or `failed`. `completed` and `failed` are final |
| `jobs[].delivered` | boolean | Whether its result reached the app: delivery confirmed, or handed over without receipts |

All three fields are required on every entry. Leave out unknown and foreign ids alike; the app reads a missing id as never kept.

| Answer for an id | App |
|------------------|-----|
| `pending` or `running` | Message stays Sent with the typing indicator. In the foreground it reattaches to the most recent running request with a waiting request (same id) |
| Final and `delivered: true` | Done |
| Final and `delivered: false` | The reply comes with the next pickup |
| Missing | One automatic resend with the same id, if allowed ([below](#app-retry-and-offline-queue-behaviour)); otherwise Failed, with Retry |

### Errors

| Status | When |
|--------|------|
| `400` | The body is not JSON, `requestIds` is not an array, has more than 50 entries, or holds something other than strings of 1 to 128 characters |
| `401` | Wrong token. The app reports an authentication failure |
| `413` | The body is over 16,384 bytes (the Mac Server). The SDK's `parseStatusRequest` answers `400` when it is handed the body as text |

Any other non-`2xx`, or no valid `jobs` array, fails the check for this round.

### Example

```bash
curl -X POST https://example.com/intent-jobs/status \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-pockethook-result-acks: 1" \
  -d '{"requestIds":["3F2504E0-4F89-11D3-9A0C-0305E82C3301"]}'
```

```json
{"jobs":[{"requestId":"3F2504E0-4F89-11D3-9A0C-0305E82C3301","status":"running","delivered":false}]}
```

## App retry and offline queue behaviour

| Case | What the app does |
|------|-------------------|
| Never reached the server (no internet connection, host not found, DNS lookup failed, cannot connect to host, international roaming off, mobile data not allowed, a phone call blocking data) | Queued on this device, sent once when the connection returns, in writing order, each to its own conversation, stopping at the first that cannot go out. Only within 30 minutes; older ones wait for Retry |
| Might have reached it (timeout, cut connection), with `chat-requests-v1` | Asks `GET /health` again and resends only if `chat-requests-v1` is still advertised: one automatic resend with the same id and conversation, plus one extra queue try 5 seconds later. Same for an id the status check reports missing. A new message or Retry allows one more; the queue's own resends do not |
| Might have reached it, without `chat-requests-v1` | Never resent by itself. Failed, with Retry |

With `chat-requests-v1` the app sends one message per server at a time until its reply is in, showing Stop; the person can still type, dictate and attach. Without it, the next message waits only while the previous body uploads. Message states for the person: [ios/chat-and-attachments.md](../ios/chat-and-attachments.md).

## SDK

All of this is in SDK 0.5.0.

| Need | Functions |
|------|-----------|
| Stamp items, build a `202` | `deliveryItems(deliveryId, items)`, `messageId(deliveryId, index)`, `accepted(...)`, `acceptedResponse(...)` |
| Keep and hand over deliveries | `createDelivery`, `pickup`, `parseAck`, `acknowledgeDeliveries`, `ackResponse`, `pruneDeliveries` |
| The poll | `pendingDeliveries`, `pollJobs`, `pollBody`, `pollResponse`, `pollBodyWith`, `pollResponseWith` |
| Durable requests | `requestSource`, `claimRequest`, `startRequest`, `finishRequest`, `respondToRequest`, `waitForRequest`, `unfinishedRequests` |
| Stop and status | `parseCancel`, `stopRequest`, `isStopRequested`, `cancelResponse`, `parseStatusRequest`, `requestStatuses`, `statusResponse` |

The poll helpers do not write `late` or `scheduled_at`; add them yourself. Wiring and storage: [sdk/deliveries-questions-and-shortcuts.md](../sdk/deliveries-questions-and-shortcuts.md), [sdk/state-stores-and-pairing.md](../sdk/state-stores-and-pairing.md).

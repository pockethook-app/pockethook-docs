---
title: "Live notices, chat activity and clearing a chat"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Live notices, chat activity and clearing a chat

Three optional parts that make a chat feel live without streaming the reply (replies are never streamed):

- `GET /events` (`events-v1`): a Server-Sent Events stream that only names changed topics. It never carries content; the app then fetches through its usual routes.
- `POST /chat/activity` and `POST /chat/progress` (`chat-activity-v1`, `after-yes-activity-v1`): what the server is doing for the chat, shown in place of the app's own typing dots, plus optional progress lines.
- `POST /chat/closing` (`chat-closing-v1`): save what a conversation should remember before the app clears the chat and starts a new `sessionId`.

Capabilities: [capabilities-and-health.md](capabilities-and-health.md). Auth and URL roots: [transport-and-auth.md](transport-and-auth.md). Terms: [../reference/glossary.md](../reference/glossary.md).

## GET /events (events-v1)

- **Method and path:** `GET <root>/events` (`<root>` is the configured server URL; the app appends `events`).
- **Auth:** `Authorization: Bearer <token>`, never in the URL. The URL must be `https`, with no query, user info or fragment.
- **Capability:** `events-v1` on `/health`. The app opens a stream only for connections that advertise it.
- **Request:** no body, no query.

| Header | Value | When the app sends it |
|--------|-------|-----------------------|
| `Authorization` | `Bearer <token>` | Always |
| `Accept` | `text/event-stream` | Always |
| `X-PocketHook-Chat-Activity` | `1` | When the server advertises `chat-activity-v1`. The server may then also notify activity changes. |
| `X-PocketHook-Identity-Events` | `1` | When the server advertises `identity-events-v1` (see [Identity topic](#identity-topic-identity-events-v1)) |

Ignore other headers you do not know.

- **Response:** `200`, a body that stays open.

| Header | Value |
|--------|-------|
| `Content-Type` | `text/event-stream` (parameters such as `; charset=utf-8` allowed; any other media type ends the attempt) |
| `Cache-Control` | `no-store` |
| `X-Accel-Buffering` | `no` (stops nginx-family proxies buffering) |
| `Content-Length` | Absent: chunked or streamed |

- **Errors:** see [Limits and refusals](#limits-and-refusals).
- **Example:**

```bash
curl -N https://home.example.com/events \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/event-stream"
```

```text
retry: 3000
event: ready
data: {"version":1}

: ping

event: changed
data: {"topics":["deliveries"]}

```

## Frames

Server-Sent Events format: lines end with `\n`, `\r\n` or `\r`; a blank line ends an event; a UTF-8 byte order mark on the first line is dropped.

| Frame | Meaning |
|-------|---------|
| `retry: 3000` | Optional. The app ignores `retry:` and `id:` lines and uses its own reconnect rules. |
| `event: ready` + `data: {"version":1}` | Must be the first event, sent at once. The app then reconciles every topic it knows. A `version` other than the number `1` ends the stream. |
| `event: changed` + `data: {"topics":[...]}` | Something changed in these topics, never what. |
| `: ping` | Heartbeat comment. About every 15 seconds, never more than 40 seconds apart. |

- A `changed` before the first `ready` ends the stream. Events with other names are ignored.
- No event ids, no `Last-Event-ID` replay. Notices may be batched; a lost one is covered by the next `ready` and by polling.
- Never put content, ids, model text or tool output on the stream.

## Topics and the strictness rule

| Topic | What the app does | Capability |
|-------|-------------------|------------|
| `deliveries` | Fetches waiting deliveries ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)) and, with `chat-activity-v1`, rereads activity | `events-v1` |
| `feed` | Rereads the feed ([feed-reading.md](feed-reading.md)) | `feed-v1` |
| `direct` | Rereads direct messages ([direct-messages.md](direct-messages.md)) | `direct-v1` |
| `identity` | Rereads `/health` | `identity-events-v1`, only on streams opened with `X-PocketHook-Identity-Events: 1` |

**Strictness rule.** `topics` must be a non-empty JSON array of strings from the table. An unknown topic, an empty list, a non-list, or data that is not a JSON object ends the stream (the app reconnects with backoff; polling continues). Name each topic once: app 2.0 refuses more than four entries, repeats included. Older apps do not know `identity`, so a stream that did not ask for it gets at most `deliveries`, `feed`, `direct`.

Activity has no topic: on a stream opened with `X-PocketHook-Chat-Activity: 1`, an activity change goes out as `{"topics":["deliveries"]}`. `{"topics":["activity"]}` ends the stream.

## Limits and refusals

| Limit (app) | Value | When exceeded |
|-------------|-------|---------------|
| Time to `ready` | 8 seconds from the request | Attempt cancelled. Write `ready` as the first bytes. |
| One line, or all field lines of one event | 16,384 bytes | Stream ends |
| Silence (no byte) | 45 seconds | Stream ends |
| Bytes per stream | 4 MiB (4,194,304 bytes) | Stream ends |
| Age of one stream | 1 hour | Stream ends |
| Non-UTF-8 bytes | none allowed | Stream ends |

The app reconnects by itself, so a server may end streams freely. The SDK's stream ends itself first: after 3,500,000 bytes and 55 minutes by default, when the request is aborted, and when 65,536 bytes are waiting for a client that stopped reading.

Refuse with any status other than `200`; the app does not read the body. SDK bodies use the error object of [errors.md](errors.md).

| Status | Body (SDK) | When | What the app does |
|--------|------------|------|-------------------|
| `401`, `403` | standard error | Token refused | Stops until the app becomes active again, the credentials change or the network path changes |
| `404` | `{"error":{"code":"NOT_FOUND",...}}` | Live notices off | Same as `401` |
| `3xx` | any | Never send one | Does not follow redirects with the token; stops, as for `404` |
| `429` + `Retry-After` | `{"error":{"code":"BUSY",...}}` | Too many streams for this owner | Waits at least `Retry-After`, then retries |
| `503` + `Retry-After` | `{"error":{"code":"BUSY",...}}` | Too many streams on the server | Same as `429` |
| other | any | Any other failure. The Mac Server answers `406` when `Accept` lacks `text/event-stream`, or there is a query or a body. | Retries with backoff |

`Retry-After` is seconds, clamped to 1 to 300; missing or not a number counts as 30. The SDK hub answers `429` at 4 open streams per owner and `503` at 16 per process, both with `Retry-After: 30` (configurable defaults).

## Client behaviour

- **Only while active.** One stream per server connection while the app is in the foreground; all close when it leaves. A network change, returning to the foreground or new credentials reopen them at once.
- **Ready wait.** An attempt without `ready` within 8 seconds is abandoned; `ready` makes the stream connected.
- **Reconciliation.** On `ready`, every topic. After a notice, the named topics in the order `deliveries`, `feed`, `direct`, `identity`, then a 5-second wait before the next batch.
- **Backoff.** 1, 2, then 4 seconds plus up to 0.5 seconds of jitter; after the fourth failure in a row, every 60 seconds; never less than `Retry-After`. A stream connected for at least a minute after `ready` resets the count. `401`, `403`, `404` and redirects stop retrying.
- **Polling.** Ordinary polling never stops. While connected, the app still polls each topic at most once every 120 seconds, so a lost notice costs at most about two minutes.

Everything must work through polling alone; the stream is a hint.

## Identity topic (identity-events-v1)

Tells the app the name or picture announced in `server` of `/health` changed, so it updates name, avatar and mention suggestions at once. See [capabilities-and-health.md](capabilities-and-health.md) and [links-mentions-and-avatars.md](links-mentions-and-avatars.md).

- Send the `identity` topic only on streams opened with `X-PocketHook-Identity-Events: 1` (sent only when `/health` advertises `identity-events-v1`).
- `ready` may carry a stamp: `data: {"version":1,"identity":"<stamp>"}`, 1 to 64 lowercase hex characters (`0-9`, `a-f`), derived from the name and picture version so it changes when either does. Never shown. An invalid stamp counts as absent; the stream goes on.
- On a change while open, send `changed` with a list that includes `identity`.
- The app rereads `/health` (once more if a read is under way, then refreshes the mention directory if it has one) on a `changed` with `identity`, and on a `ready` whose stamp differs from the previous stream's or is the first it sees for this connection. With the same stamp or none, it rereads only if its last answer is older than 60 seconds.

## Proxy notes

For a reverse proxy or tunnel ([../quickstart/https-for-your-server.md](../quickstart/https-for-your-server.md)):

- Turn off buffering and compression for `/events` (`X-Accel-Buffering: no` covers nginx); otherwise `ready` arrives after the 8-second limit.
- Idle or read timeout at least 60 seconds; allow responses of up to an hour.
- Never redirect `/events`, including `http` to `https` or a trailing slash.
- Streams live in one process (the SDK hub keeps them in memory). With several processes, notify in each, or rely on polling.
- Count streams separately from ordinary requests when sizing connection limits.

SDK helpers (SDK 0.5.0): `eventStream()`, `eventHub()` (only `deliveries`), `liveHub()` (`deliveries`, `feed`, `direct` and activity notices), `eventsRefusal()`, `readEventStream()` for tests. See [../sdk/deliveries-questions-and-shortcuts.md](../sdk/deliveries-questions-and-shortcuts.md).

## Chat activity (chat-activity-v1)

The app reads the server's activity instead of its own dots only when `/health` advertises both `chat-activity-v1` and `chat-requests-v1`, the message carried a request id (`x-pockethook-request-id`, see [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)), and the app is in the foreground with this server's chat selected. It shows activity for the latest message the person sent, for `background` items and for after-yes work. Activity is phases only, never model text.

### POST /chat/activity

- **Method and path:** `POST <root>/chat/activity`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-activity-v1`, together with `chat-requests-v1`.
- **Request:** `Content-Type: application/json`, `Accept: application/json`, exactly one key; the app times out after 10 seconds. The SDK reads up to 4,096 bytes and ignores other fields; the Mac Server accepts at most 1,024 bytes and only this key.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string (UUID) | Yes | The chat |

- **Response:** `200`, `Content-Type: application/json`, `Cache-Control: no-store`, at most 16,384 bytes (a larger body is ignored).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | number | Yes | Always `1` |
| `epoch` | string (UUID) | Yes | Changes when the counter starts over, for example after a restart |
| `sequence` | integer > 0 | Yes | Grows per snapshot within an epoch; a snapshot not above the last one taken is ignored |
| `sessionId` | string (UUID) | Yes | Exactly the value sent, letter case included |
| `sampledAt` | integer > 0 | Yes | Milliseconds since the Unix epoch |
| `items` | array | Yes | At most 16, in phase-table order; may be empty |
| `verbose` | boolean | No | `true` makes the app also read `POST /chat/progress` |

Each item (one invalid item drops the whole snapshot):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | 1 to 200 UTF-8 bytes, unique in the snapshot (compared by canonical Unicode equivalence). Usually the request id of the person's message, or `after-yes:<questionId>`. |
| `phase` | string | Yes | See [Phases](#phases) |
| `background` | boolean | Yes | `true` for work that goes on whatever the person sends next; the app keeps showing it |
| `updatedAt` | integer > 0 | Yes | Last change, in milliseconds |
| `questionIds` | array of strings | No | For `waiting`: every question waited on. At most 32, unique, each 1 to 128 bytes; omit when there are more. Only a complete set lets the app hide the item. |
| `continues` | string | No | The question whose "yes" this work continues, 1 to 128 bytes; `id` must then be `after-yes:` plus this value |

- **Errors:**

| Status | Body | What the app does |
|--------|------|-------------------|
| `400` | `{"error":{"code":"BAD_REQUEST","message":"Expected a chat sessionId"}}` | "Not now" |
| `401`, `403` | standard error | Stops reading activity for this connection and clears what it showed |
| `404`, `405` | any | Withdraws `chat-activity-v1` until `/health` advertises it again. The Mac Server answers `404` when it does not keep chat requests. |
| other `4xx` | any | "Not now"; retries at the next read |
| `5xx`, or an invalid or too large `200` | any | Changes nothing; the lease runs out |

- **Example:**

```bash
curl https://home.example.com/chat/activity \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"550e8400-e29b-41d4-a716-446655440000"}'
```

```json
{
  "version": 1,
  "epoch": "3f2b8c1e-7a4d-4e9b-9c2a-1d5e6f708192",
  "sequence": 42,
  "sessionId": "550e8400-e29b-41d4-a716-446655440000",
  "sampledAt": 1763712000000,
  "items": [
    { "id": "6c1e2f3a-0b4d-4c5e-8f9a-0b1c2d3e4f50", "phase": "tools", "background": false, "updatedAt": 1763711998500 }
  ],
  "verbose": false
}
```

### Phases

| Phase | Meaning | Shown as |
|-------|---------|----------|
| `received` | The message arrived | Typing indicator |
| `preparing` | Preparing the answer | Typing indicator |
| `tools` | Using tools | Typing indicator with a detail |
| `background` | Work goes on in the background | Typing indicator with a detail |
| `waiting` | Waiting for answers to `questionIds` | A waiting detail, hidden once every listed question is answered, ignored or deleted on the device |
| `completed` | Done | Never shown; the delivered reply is the completion |
| `failed` | Failed | About 2 seconds, only as the first item |
| `cancelled` | Stopped | About 2 seconds, only as the first item |

The app shows the first running non-background item, else the first running item, with a count of running items. An ended item stays ended once its reply is delivered. `failed` and `cancelled` show only when `updatedAt` is less than 2 seconds before `sampledAt`. List the person's message from receipt until its reply is delivered, then mark it `completed`, `failed` or `cancelled`.

### Lease and staleness

The lease is 30 seconds. If running items are listed and more than 30 seconds pass after the last accepted snapshot, the app stops the dots and shows the signal as lost. It never invents progress or success. Keep the signal fresh by answering each read.

### Read timing

The app reads `POST /chat/activity` every 0.3 seconds while the last progress page said `more: true`, every 3 seconds while busy (a running item, a send in flight, or a question awaiting an answer) and every 30 seconds while idle. It also reads at once after a send is accepted, when deliveries are fetched, about a second after an answer tap, and when that answer returns with `continues`. Overlapping reads join; a read never resends or runs anything. After each snapshot an expiry timer (30 seconds with running items, else 2 seconds) redraws, so stale and brief notices clear even while a read hangs.

## POST /chat/progress (while verbose: true)

Short lines such as "Reading your calendar", read only while the last snapshot said `verbose: true`. The Mac Server sets `verbose` from the assistant's verbose replies setting.

- **Method and path:** `POST <root>/chat/progress`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-activity-v1` with `chat-requests-v1`, and `verbose: true` in the last snapshot.
- **Request:** `Content-Type: application/json`, exactly these three keys; the app times out after 10 seconds.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string (UUID) | Yes | The chat |
| `epoch` | string | Yes | `epoch` of the last page taken for this chat, or `""` first. At most 200 characters (SDK). |
| `after` | integer ≥ 0 | Yes | `cursor` of the last page taken, or `0` |

- **Response:** `200`, `Content-Type: application/json`, `Cache-Control: no-store`, at most 65,536 bytes.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `epoch` | string (UUID) | Yes | If it differs from the one asked for, the app restarts its cursor from this page |
| `sessionId` | string (UUID) | Yes | Exactly the value sent |
| `sampledAt` | integer > 0 | Yes | Milliseconds since the Unix epoch |
| `entries` | array | Yes | At most 64, growing `row` order; empty when nothing is new |
| `cursor` | integer ≥ 0 | Yes | Row to ask after next. Never below the last row on the page; in the same epoch, never below `after`. |
| `more` | boolean | Yes | `true` when more lines wait; requires at least one entry |

Each entry:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | `native-progress:<uuid>:<row>`, unique |
| `row` | integer > 0 | Grows within the page; in the same epoch, above `after` |
| `at` | integer > 0 | Milliseconds, not after `sampledAt` |
| `text` | string | 1 to 512 UTF-8 bytes, one line, no line break of any kind |

- **Errors:** anything but a valid `200` is "no progress now" until the next activity read. The Mac Server answers `400` for a body it does not accept, `401` for a refused token and `503` when progress is unavailable.
- **Example:** request `{"sessionId":"550e8400-e29b-41d4-a716-446655440000","epoch":"","after":0}`, response:

```json
{
  "epoch": "3f2b8c1e-7a4d-4e9b-9c2a-1d5e6f708192",
  "sessionId": "550e8400-e29b-41d4-a716-446655440000",
  "sampledAt": 1763712000000,
  "entries": [
    { "id": "native-progress:3f2b8c1e-7a4d-4e9b-9c2a-1d5e6f708192:1", "row": 1, "at": 1763711999000, "text": "Reading your calendar" }
  ],
  "cursor": 1,
  "more": false
}
```

While `more` is `true` the app asks again at once, up to four pages per read. It keeps each line in the chat as a message from the server (newest 100 progress lines) and remembers the chat's epoch and cursor across launches. A progress line never settles a request, runs an action or shortcut, or raises a notification. A server with no lines answers empty pages.

### Content policy for progress lines

- Words for a person, in the person's language ("Checking the weather for tomorrow"), one sentence per line.
- Never a tool's arguments, raw tool output, file paths, tokens, keys or anything secret. Lines stay in the chat history on the device.

## After-yes activity (after-yes-activity-v1) and continues

Keeps the dots visible while work continues after the person taps "yes". Questions: [questions.md](questions.md).

1. `POST /questions/<id>/answer` returns `200` with a holding line and `"continues": true`:

   ```json
   {"id":"qabcdefghijklmnopqrstuvwxyz","state":"answered","answer":"yes","msg":"On it.","continues":true}
   ```

2. Until the reply is delivered, list first an item with `"id":"after-yes:<questionId>"`, `"continues":"<questionId>"` and a running phase such as `preparing`.
3. Deliver the reply with a reply item carrying `"continues":"<questionId>"` ([reply-items.md](reply-items.md)). The dots end when that delivery lands, even if an earlier snapshot still lists the item. Then mark it `completed`.

Without `after-yes-activity-v1` or `chat-activity-v1`, the app still reads `continues` on the answer and keeps its own dots until the delivery with `continues` arrives. With any server it shows dots from the tap until the answer returns.

SDK helpers (SDK 0.5.0): `activityReport()`, `activityResponse()`, `parseActivityQuery()`, `parseProgressQuery()`, `progressResponse()`, `afterYesItemId()`, `continuingAnswerResponse()`, and a store-backed layer (`setActivity()`, `endActivity()`, `readActivity()`, `appendProgress()`, `readProgress()`). See [../sdk/uploads-activity-links-and-mentions.md](../sdk/uploads-activity-links-and-mentions.md).

## Clearing a chat (chat-closing-v1)

> Status: `chat-closing-v1` is a first-party name served only by the Mac Server. The SDK has no helper for it and [capabilities-and-health.md](capabilities-and-health.md) says other servers should not advertise it. Treat this section as information, not a contract.

"Clear chat" in the chat's options menu removes the current chat's messages from the device and starts a fresh `sessionId`. Clearing direct messages is `direct-clear-v1` ([direct-messages.md](direct-messages.md)).

**Without the capability** the clear is local only: the app sends nothing, and the confirmation says memory saved on the server is unchanged. Treat an unknown `sessionId` as a new conversation.

### POST /chat/closing

With the capability, the app clears only after the server confirms it saved what to remember.

- **Method and path:** `POST <root>/chat/closing`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-closing-v1`.
- **Request:** `Content-Type: application/json` and `X-PocketHook-Chat-Closing: deferred-v1` (answer once the conversation is stored, summarise afterwards). The app waits up to 150 seconds. The Mac Server accepts at most 1,024 bytes, no query, and only these keys.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string (UUID) | Yes | The chat being cleared |
| `withoutMemory` | boolean | No | `true`: clear even if it cannot be remembered. App 2.0 sends `true` from its confirmation. |

- **Response:** `200`, `Cache-Control: no-store`, at most 4,096 bytes (larger is a failure).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string | Yes | Exactly the value sent |
| `saved` | boolean | Yes | `true` when stored for memory |
| `receipt` | string (UUID) | When `saved` is `true` | Identifies what was stored |
| `reason` | string | When `saved` is `false` | `"disabled"`: memory off; accepted only after `withoutMemory: true` |
| `summary` | string | No | `"pending"` in deferred mode (Mac Server); ignored |

The app accepts only `saved: true` with a UUID `receipt`, or `saved: false` with `reason: "disabled"` after `withoutMemory: true`.

- **Errors:** body `{"error":{"code":"...","message":"..."}}`.

| Status | Code | When | What the app does |
|--------|------|------|-------------------|
| `400` | `BAD_REQUEST` | Not a JSON object, an extra key, `sessionId` not a UUID, `withoutMemory` not a boolean, a query, or too large | Keeps the chat; says memory could not be confirmed |
| `401` | | Token refused | Authentication failed; keeps the chat |
| `409` | `MEMORY_DISABLED` | Memory off and `withoutMemory` not `true` | Explains and offers «Clear without a summary» |
| `409` | `BUSY` | A reply for this chat is still in progress | Keeps the chat; says memory could not be confirmed |
| `503` | `UNAVAILABLE` | Cannot take it now (the Mac Server in safe mode, where it does not advertise the capability) | Keeps the chat |
| `503` | `MEMORY_NOT_SAVED` | Storing failed, or the conversation changed while saving | Keeps the chat |

- **Example:**

```bash
curl https://home.example.com/chat/closing \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-PocketHook-Chat-Closing: deferred-v1" \
  -d '{"sessionId":"550e8400-e29b-41d4-a716-446655440000","withoutMemory":true}'
```

```json
{"sessionId":"550e8400-e29b-41d4-a716-446655440000","saved":true,"receipt":"9a7c3e21-4b5d-4f60-8e1a-2b3c4d5e6f70","summary":"pending"}
```

### App behaviour

- It refuses to start while a message is sending, the offline queue is processing or a reply is awaited.
- After the answer it checks nothing moved (same `sessionId`, messages, server address and token, no new send); otherwise it keeps the chat and asks the person to try again.
- It deletes the chat's messages and this connection's queued sends and writes a new `sessionId` in one local transaction, rolled back entirely on failure. Other connections are untouched.
- With `chat-closing-v1`, a network or server failure never falls back to a local-only clear.

Mac Server memory: [../mac-server/voice-mail-and-threads.md](../mac-server/voice-mail-and-threads.md), [../mac-server/people-assistants-and-profiles.md](../mac-server/people-assistants-and-profiles.md).

A server outline using these helpers is in [../sdk/uploads-activity-links-and-mentions.md](../sdk/uploads-activity-links-and-mentions.md). Tests before advertising: [../quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md).

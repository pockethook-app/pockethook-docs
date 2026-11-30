---
title: Conformance checklist
audience: server implementer, AI agent
applies_to: iPhone app 2.0; any server that implements the public protocol; SDK 0.5.0
status: stable
---

# Conformance checklist

Checks a server should pass before the PocketHook iPhone app talks to it. Pass the [base checks](#base-checks), the section of each capability you plan to advertise under [per-capability checks](#per-capability-checks), and the [safety checks](#safety-checks); then [advertise only what passed](#advertising-rule-advertise-only-what-passes). Full route shapes are on the linked protocol pages. SDK helpers named here are in SDK 0.5.0; the chat request parser, response builders, bearer-token reader and URL checks were already in 0.1.3.

The probes use these variables:

```bash
SERVER="https://example.com/home"   # the server URL as entered in the app (root of most routes)
ORIGIN="https://example.com"        # the same URL without its path: uploads live here
TOKEN="replace-with-a-test-token"   # a token your server issued to a test device
POLL="https://example.com/home/jobs/replace-with-poll-key"  # the pollingURL from pairing
SESSION="550e8400-e29b-41d4-a716-446655440000"
ID=$(uuidgen)                       # a request id
```

Paths are relative to the server URL (`$SERVER/health` is `https://example.com/home/health`), except uploads, which always go to the bare origin. Every route takes `Authorization: Bearer <token>` unless noted.

## Base checks

See [Transport and authentication](../protocol/transport-and-auth.md), [The chat request](../protocol/chat-request.md), [Capabilities and health](../protocol/capabilities-and-health.md) and [Errors](../protocol/errors.md).

### B1. The chat POST answers a reply

- Route: `POST $SERVER`. Capability: none.
- Request: a JSON array with one object, `Content-Type: application/json`. Every chat request from the app adds `x-pockethook-result-acks: 1` and `x-pockethook-shortcut-claims: 1`, except the Share Extension's, which sends neither.

  | Field | Value |
  |-------|-------|
  | `sessionId` | a UUID |
  | `action` | `"sendMessage"` (the only value the app sends; never reject another) |
  | `chatInput` | 1 to 10,000 characters, counted as grapheme clusters |
  | `origin` | absent when typed or dictated; otherwise `button`, `option`, `link`, `shortcut` or `share` |

- Expected: `200` with a JSON array of reply items; `msg` is a required string; `shortcut`, `data`, `url` are optional ([Reply items](../protocol/reply-items.md)). A body that is not a PocketHook request answers `400` with the error envelope, never a crash or `500`.
- Also: `"ping"` with a fresh `sessionId` gets a cheap reply without side effects (the connection test when no health check URL is set). The fetch message (`"fetchPendingTasks"` unless changed) with nothing waiting answers `[{"msg":"false"}]`. A message of 6,000 emoji is accepted (10,000 characters as the app counts them, not UTF-16 units). With `x-pockethook-share: 1`, shared text may exceed 10,000 characters.

```bash
curl -sS -X POST "$SERVER" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "[{\"sessionId\":\"$SESSION\",\"action\":\"sendMessage\",\"chatInput\":\"Hello\"}]"
# expect: 200  [{"msg":"..."}]
```

### B2. GET /health answers both health checks

- Route: `GET $SERVER/health`. Auth: optional (the capability check sends the token and `Accept: application/json`; the plain health check sends no token). Capability: none.

  | Case | Status | Body |
  |------|--------|------|
  | No token, no status, or no `Accept: application/json` | `200` | the plain text `true`, exactly |
  | Valid token, `Accept: application/json`, `status-v1` served | `200` | the [`status-v1`](#status-v1) JSON |

- Both answers carry `X-PocketHook-Capabilities`: comma-separated names, no empty entries. The app reads it only here and keeps it 15 minutes. `/health` never answers `401`.

```bash
curl -sS -i "$SERVER/health"
# expect: 200, X-PocketHook-Capabilities: ..., body: true
```

### B3. Every error uses the envelope

- Any `4xx` or `5xx` body is `{"error":{"code":"<CODE>","message":"<text>"}}`, both strings; `message` is shown to the person.
- A `2xx` whose JSON root has an `error` object is treated as an error.
- Codes acted on by name in the chat: `LOCAL_ONLY_ROUTE` with `403` (never retried; at most 300 characters shown) and `REQUEST_ID_CONFLICT` with `409`.

```bash
curl -sS -X POST "$SERVER" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '[]'
# expect: 400  {"error":{"code":"BAD_REQUEST","message":"..."}}
```

### B4. The 401 rule

- A missing or unknown token on the chat POST answers `401`; the app then asks the person to check the token. A timeout, database error, missing model or rate limit is a `5xx` or another `4xx`, never `401`. `/health` never answers `401`.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$SERVER" -H "Content-Type: application/json" -d '[]'
# expect: 401
```

### B5. Redirects

- `301`, `302` and `303` are followed as a `GET` without the token or the message; `307` and `308` are refused. Do not redirect the chat route, and check no proxy adds one (trailing slash, `http` to `https`, login page).

```bash
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' -X POST "$SERVER" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d "[{\"sessionId\":\"$SESSION\",\"action\":\"sendMessage\",\"chatInput\":\"Hello\"}]"
# expect: 200 and no redirect URL
```

### B6. HTTPS with a trusted certificate

- The server URL, health check URL and polling URL are `https` with a certificate the iPhone trusts; `curl` without `-k` succeeds. See [HTTPS for your server](https-for-your-server.md).

```bash
curl -sS -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' "$SERVER/health"
# expect: 200 0
```

## Per-capability checks

Run a section only for capabilities you advertise. SDK helpers: [SDK requests, content and capabilities](../sdk/requests-content-and-capabilities.md) and the other SDK pages.

### intent-jobs-v1

Siri and Shortcuts requests kept and answered later. [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md), [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

- Routes: `POST $SERVER` with `x-pockethook-intent: 1`, `x-pockethook-request-id: <id>`, `x-pockethook-wait: 0|1`, `x-pockethook-silent: 0|1`; `POST $SERVER/intent-jobs/status` with `{"requestIds":[...]}`.

  | Step | Expected |
  |------|----------|
  | First send, work not finished | `202 {"accepted":true,"requestId":"<id>","jobId":<integer>}` |
  | Same id and content, work finished | `200`, reply items stamped with `deliveryId`, `deliveryCount`, `messageId` |
  | Status | `200 {"jobs":[{"requestId","status":"completed","delivered":false}]}`; other owners' ids left out |
  | Status after the receipt | `delivered: true` |
  | Intent request without a request id | `400` |

```bash
curl -sS -X POST "$SERVER/intent-jobs/status" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d "{\"requestIds\":[\"$ID\"]}"
```

### result-acks-v1

Deliveries carry ids and wait for a receipt. The app always sends `x-pockethook-result-acks: 1`, so pass these checks as soon as you deliver anything later. [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

- Routes: pickup is the chat POST with the fetch message; receipt `POST $SERVER/deliveries/ack` with `{"ids":[<deliveryId>...]}`; poll `GET $POLL` (no token, key in the path).

  | Step | Expected |
  |------|----------|
  | Pickup | each item has `deliveryId`, `deliveryCount`, and a `messageId` of 64 lowercase hex |
  | Pickup again before the receipt | same items, same `messageId`s |
  | Plain poll before / after the receipt | `true` / `false` (any JSON counts as nothing waiting) |
  | Receipt | `200 {"acknowledged":true}`, also for unknown or other owners' ids |
  | Pickup after the receipt | `[{"msg":"false"}]` |
  | Poll with `Accept: application/json` | `{"pending":<bool>,"jobs":[...]}`, no reply text |
  | Poll with an unknown key | as an empty queue: `false` or `{"pending":false,"jobs":[]}` |
  | Receipt body not `{"ids":[...]}` | `400` |

```bash
curl -sS -X POST "$SERVER/deliveries/ack" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"ids":["d-1"]}'
# expect: 200 {"acknowledged":true}
```

### uploads-v1

[Attachments](../protocol/attachments.md).

- Routes: `POST $ORIGIN/uploads` with `Content-Type: <mime>`, `x-file-name: <percent-encoded name>`, optional `x-pockethook-upload-id: <uuid>`, body the bytes; `GET` or `HEAD $ORIGIN/uploads/<uuid>.<ext>`.

  | Step | Expected |
  |------|----------|
  | First upload | `201` JSON with at least `file`, `name`, `path` (`/uploads/<file>`) |
  | Same upload id, same / other bytes | `200` same JSON / `409` |
  | Type you do not accept | `415` |
  | Over your own size limit | your refusal |
  | `GET` of `path` by the uploader | `200` the bytes |
  | `GET` by another person, or an unknown file | `404`, identical in both cases |
  | Chat POST with `[FILE:<file>\|<name>]` in `chatInput` | your reply refers to that file |

```bash
curl -sS -i -X POST "$ORIGIN/uploads" -H "Authorization: Bearer $TOKEN" -H "Content-Type: image/png" \
  -H "x-file-name: Photo%201.png" -H "x-pockethook-upload-id: $(uuidgen)" --data-binary @photo.png
# expect: 201 {"file":"<uuid>.png","name":"Photo 1.png","path":"/uploads/<uuid>.png",...}
```

### shortcut-claims-v1

The app always sends `x-pockethook-shortcut-claims: 1` and claims whenever an item carries a `shortcutActionId`: serve the route before you emit one. [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

- Route: `POST $SERVER/shortcuts/claim` with `actionId` (the item's `shortcutActionId`, 64 lowercase hex in the SDK) and `claimant` (a UUID for the device).
- Expected: first claim `200 {"granted":true}`; any later claim of that id, from any device, `200 {"granted":false}`; a re-offered delivery keeps its `shortcutActionId`; a malformed body `400`.

```bash
curl -sS -X POST "$SERVER/shortcuts/claim" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"actionId":"<64 hex>","claimant":"<device UUID>"}'
```

### questions-v1

[Questions](../protocol/questions.md).

- Routes: `GET $SERVER/questions?pending=1`; `POST $SERVER/questions/<id>/answer` with `answer`: `yes`, `no`, or an option id `o1` to `o99`.

  | Step | Expected |
  |------|----------|
  | Reply that asks | `msg` has plain buttons (`Yes`, `No`) plus, for each, `Button: <title> \| answerQuestion: <id>:<answer>`; the item lists `questions` with `id`, `kind`, `state: "pending"` |
  | List | `{"questions":[...]}` with the waiting question |
  | First answer | `200 {"id","state":"answered","answer","msg"}` |
  | Unknown or another owner's id / already answered / expired or withdrawn | `404` / `409` / `410` |

```bash
curl -sS -X POST "$SERVER/questions/<id>/answer" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"answer":"yes"}'
```

### questions-text-v1

Needs `questions-v1`. Route: `POST $SERVER/questions/<id>/answer` with `text`, 1 to 10,000 characters after trimming. Expected: `200` as for `answer`; `400` for both `answer` and `text`, an empty `text`, or `text` on a server that does not take it.

```bash
curl -sS -X POST "$SERVER/questions/<id>/answer" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"text":"Only the kitchen, please"}'
```

### questions-lookup-v1

Route: `GET $SERVER/questions/<id>`. Expected: `200` with the question, its `state` and, once answered, `answer` (for example `{"id","state":"answered","answer":"yes","threadId":null}`); `404`, same body, for an unknown or another owner's id.

```bash
curl -sS "$SERVER/questions/<id>" -H "Authorization: Bearer $TOKEN"
```

<a id="status-v1"></a>
### status-v1

The app reads this body only when the name is advertised. [Capabilities and health](../protocol/capabilities-and-health.md).

- Route: `GET $SERVER/health` with the token and `Accept: application/json` (without the token: plain `true`). The answer's capabilities header includes `status-v1`; the body fits in 65,536 bytes or is ignored.

  | Field | Expected |
  |-------|----------|
  | `ok` | `true` |
  | `status` | `"ok"`, `"attention"` or `"safe_mode"` |
  | `attention` | array of `{kind?, text}`; the app keeps 5 items, 300 characters of `text`, 64 of `kind` |
  | `up_since` | ISO 8601 UTC, to the second |
  | `last_outage` | `{from, to?, cause}` or `null`; `cause` is `crash`, `power`, `restart`, `quit`, `update` or `unknown` |

```bash
curl -sS "$SERVER/health" -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
# expect: {"ok":true,"status":"ok","up_since":"2026-01-05T08:00:00Z","attention":[]}
```

### relocate-v1

The SDK implements nothing for it. [Pairing and setup](../protocol/pairing-and-setup.md#moving-to-a-new-address-relocate-v1).

- Route: `POST $SERVER/pairing/relocate` at the current address, with the moving device's token and `{"code":"<43-character code from the relocation QR>"}`.
- Expected: `200 {"serverURL":"<new root>"}` (same scheme, host, port and path as the QR's); the same request within the code's life gets the same `200`. `404`, same body, for an unknown, expired or another device's code; `409 ALREADY_USED` after a confirmed code's life. Afterwards `GET <new root>health` with the same token is `2xx` and `<new root>jobs/<pollKey>` keeps its key.

```bash
curl -sS -X POST "$SERVER/pairing/relocate" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"code":"<code>"}'
```

### mentions-v1

[Links, mentions and avatars](../protocol/links-mentions-and-avatars.md).

- Route: `GET $SERVER/mentions`, with `If-None-Match` and optional `?q=`.

  | Step | Expected |
  |------|----------|
  | Listing | `200` with `version`, `assistants` (this server first, `current: true`), `people` (never the reader); `ETag: "<version>"` |
  | Same `If-None-Match` | `304` |
  | Chat POST with `[@<id>\|<name>]`, listed / unlisted id | read as that person / as plain words |
  | Other methods | `405` |
  | Any `4xx` / `5xx` | the app deletes / keeps its copy |

- An id is `m` plus 26 characters of `a-z2-7`. Replies never carry mention markers.

```bash
curl -sS -i "$SERVER/mentions" -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

### avatars-v1

Advertise with `status-v1`: the picture travels in the authorized `/health` JSON.

- Routes: `GET $SERVER/health` (the `server` object); `GET $SERVER/avatars/<id>?v=<version>&size=<n>`.

  | Step | Expected |
  |------|----------|
  | `/health` JSON | `server: {id, name, avatar}`; `avatar` is `{url: "/avatars/<id>?v=<version>", version, sizes}` or `null` |
  | Offered size | `200 image/png`, `ETag: "<version>-<size>"` |
  | Same `If-None-Match` | `304` |
  | Size not offered | `400` |
  | No picture, unknown id, or not visible to the reader | one identical `404` |
  | No token / other methods | `401` / `405` |

- Keep `url` as `/avatars/<id>`: the app prefixes the server URL's path.

```bash
curl -sS -i "$SERVER/avatars/<id>?v=<version>&size=64" -H "Authorization: Bearer $TOKEN"
# expect: 200, Content-Type: image/png, ETag: "<version>-64"
```

### people-avatars-v1

Route: `GET $SERVER/avatars/<person id>?v=<version>&size=<n>`. Expected: as for `avatars-v1` (`400`, `404`, `405`), for the person ids your listings name. A person's `avatar` is left out (never `null`) when absent or not visible, and the route answers the unknown-id `404`.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' "$SERVER/avatars/<person id>?v=<version>&size=128" -H "Authorization: Bearer $TOKEN"
```

### multi-attachments-v1

Needs `uploads-v1`. Routes: `GET $SERVER/health`; `GET $ORIGIN/uploads/<file>?size=thumb` (a thumbnail, or the image). Errors as for `uploads-v1`. The authorized `/health` JSON has `uploads`:

| Field | SDK default |
|-------|-------------|
| `maxFiles` | 10 |
| `maxImagesPerTurn` | 4 |
| `maxBytes` | 26,214,400 (25 MiB) |
| `retentionDays` | 30 |
| `textLimit` | 10,000 (optional; not read by the app) |
| `types` | accepted MIME types; the app sends only exact matches |

```bash
curl -sS "$SERVER/health" -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
# expect: "uploads":{"maxFiles":10,"maxImagesPerTurn":4,...}
```

### video-v1

Needs `uploads-v1`; an `.mp4` marker is then a video, not a sound. Routes: `POST $ORIGIN/uploads` with `Content-Range`; `HEAD $ORIGIN/uploads` with `x-pockethook-upload-id`; `GET $ORIGIN/uploads/<file>` with `Range`.

| Step | Expected |
|------|----------|
| `/health` `uploads` | `types` includes `video/mp4` (and others you take); `maxVideoBytes` |
| First piece, `Content-Range: bytes 0-2999/<total>` | `202` |
| `HEAD /uploads` with the id | `200`, `Upload-Offset: 3000`, `Upload-Complete: ?0`; `405` if you keep no half-way uploads (the app resends whole) |
| Last piece | `201` with the upload JSON |
| Piece not at the held offset | `409 UPLOAD_OFFSET_MISMATCH` |
| Other total or type, same id | `409 UPLOAD_ID_CONFLICT` |
| Malformed range | `400 BAD_RANGE` |
| `GET` with `Range: bytes=0-15` | `206`, `Content-Range: bytes 0-15/<total>`, `Accept-Ranges: bytes`, `X-PocketHook-Duration-Ms`, `-Width`, `-Height` |
| `?size=thumb` without a poster | `404` |
| A reply naming the file | item `attachments` lists it with `kind: "video"` |

```bash
curl -sS -i "$ORIGIN/uploads/<file>" -H "Authorization: Bearer $TOKEN" -H "Range: bytes=0-15"
# expect: 206
```

### origin-v1

The app sends `origin` to every server, so pass this regardless. Route: `POST $SERVER`. Expected: with `origin` present (or unknown), the words are a tap, never typed; nothing needing confirmation runs on them. Never reject an unknown `origin`. See [X1](#x1-origin-is-never-consent).

```bash
curl -sS -X POST "$SERVER" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "[{\"sessionId\":\"$SESSION\",\"action\":\"sendMessage\",\"chatInput\":\"Yes\",\"origin\":\"link\"}]"
# expect: a reply that does not act on "Yes" as a confirmation
```

### chat-requests-v1

[Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

- Routes: `POST $SERVER` with `x-pockethook-request-id: <id>`, `x-pockethook-wait: 0|1`; `POST $SERVER/chat-requests/cancel` with `{"requestId":"<id>"}`; `POST $SERVER/intent-jobs/status` (answers these ids too).

  | Step | Expected |
  |------|----------|
  | First send, `wait: 0`, slow work | `202 {"accepted":true,"requestId","jobId"}` |
  | Same id and words, `wait: 1` | held up to 25 s, then `200` with the stamped reply |
  | Same id and words again | same items; work never runs twice |
  | Same id, other words | `409 REQUEST_ID_CONFLICT` |
  | Stop while running | `200 {"requestId","state":"cancelled"}`; repeated stop answers the same; a later send answers your reply for the stopped work |
  | Stop after it finished / unknown id | `409 ALREADY_FINISHED` with `state` / `404` |

```bash
curl -sS -X POST "$SERVER/chat-requests/cancel" -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d "{\"requestId\":\"$ID\"}"
```

### chat-links-v1

[Links, mentions and avatars](../protocol/links-mentions-and-avatars.md). Route: `POST $SERVER/chat/links` with `messages`: 1 to 100 `messageId` values, each 64 lowercase hex. Expected: `200 {"links":[...]}`, one entry per reply that carried threads, recalled messages, questions, attachments or `continues`, with `message` set to its id and questions in their current `state`; others and unknown ids left out (`{"links":[]}`). Changes nothing. `400` for a malformed id.

```bash
curl -sS -X POST "$SERVER/chat/links" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"messages":["X"]}'
# expect: 400
```

### events-v1

[Live events and activity](../protocol/live-events-and-activity.md). Route: `GET $SERVER/events` with `Accept: text/event-stream` and, for activity changes, `X-PocketHook-Chat-Activity: 1`. Expected: `200 text/event-stream`, starting with `event: ready`; after a delivery `event: changed` with `{"topics":["deliveries"]}`; a heartbeat comment about every 15 s. Topics are only `deliveries`, `feed`, `direct` (another ends the channel); no content. `401` without a valid token.

```bash
curl -sS -N "$SERVER/events" -H "Authorization: Bearer $TOKEN" -H "Accept: text/event-stream"
```

### identity-events-v1

Needs `events-v1`. [Identity topic](../protocol/live-events-and-activity.md#identity-topic-identity-events-v1). Route: `GET $SERVER/events` with `X-PocketHook-Identity-Events: 1`. Expected: `ready` may carry `"identity":"<stamp>"` (1 to 64 lowercase hex) that changes with the name or picture version; a change sends `event: changed` including `identity`. Without the header, never an `identity` topic.

```bash
curl -sS -N "$SERVER/events" -H "Authorization: Bearer $TOKEN" -H "Accept: text/event-stream" -H "X-PocketHook-Identity-Events: 1"
# expect: data: {"version":1,"identity":"<stamp>"}; after a rename: data: {"topics":["identity"]}
```

### chat-voice-v1

[Calls](../protocol/calls.md), [Reply items](../protocol/reply-items.md). Route: `GET $SERVER/chat/voice`. Expected: `200 {"available":<bool>,"reason":"<text>"}`, both required; `"disabled"` and `"forbidden"` have their own app messages. Then a chat POST with `x-pockethook-voice: 1` answers the words as one item and the audio's file marker alone in a second item with `voiceMessage: true`; audio is `m4a`, `mp3`, `wav`, `aiff` or `caf`; if speech fails, the words still arrive.

```bash
curl -sS "$SERVER/chat/voice" -H "Authorization: Bearer $TOKEN"
# expect: {"available":true,"reason":"ready"}
```

### chat-activity-v1

Needs `chat-requests-v1`; shown only for messages sent with a request id. [Live events and activity](../protocol/live-events-and-activity.md).

- Routes: `POST $SERVER/chat/activity` with `sessionId`; `POST $SERVER/chat/progress` with `sessionId`, `epoch`, `after`. `400` for a malformed body.
- Activity while a kept request runs: `{"sessionId","verbose","items":[{"id":"<request id>","phase":...}]}`, at most 16,384 bytes; phases `received`, `preparing`, `tools`, `background`, `waiting`, then `completed`, `failed` or `cancelled` (`completed` once its reply is delivered).
- Progress: `{"entries":[{"text":...}],"cursor":<n>}`; empty pages if you add no lines.

```bash
curl -sS -X POST "$SERVER/chat/activity" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d "{\"sessionId\":\"$SESSION\"}"
```

### after-yes-activity-v1

Needs `chat-activity-v1` and `questions-v1`. Routes: `POST $SERVER/questions/<id>/answer`, then `POST $SERVER/chat/activity`. Expected: an answer that starts longer work is `200 {"id","state":"answered","answer":"yes","msg":"<holding line>","continues":true}`; the first activity item has `id: "after-yes:<question id>"` and `continues: "<question id>"`; a later pickup has an item with `continues: "<question id>"`. Errors as for questions.

```bash
curl -sS -X POST "$SERVER/questions/<id>/answer" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"answer":"yes"}'
# expect: ... "continues":true
```

### feed-v1

[Feed reading](../protocol/feed-reading.md), [Feed writing and visibility](../protocol/feed-writing-and-visibility.md).

- Routes: `GET $SERVER/feed`; `GET $SERVER/feed/prefs` (includes `features`); `POST $SERVER/feed/threads` with `x-pockethook-request-id`, `x-pockethook-wait: 1` and `server` (member id from `/health` `server.id`), `people` (member ids), `text` (the first post).

  | Step | Expected |
  |------|----------|
  | New thread that asks the server | `200` with `thread`, `post`, `turn: {"status":"completed"}`, `replies`; or `202` with `turn: {jobId, status}` |
  | Same request id, same / other body | same post, never kept twice / `409 REQUEST_ID_CONFLICT` |
  | `GET /feed` | pages of threads, newest first |
  | Unknown path under `/feed` | `404 NOT_FOUND` |
  | Feed off | `404 FEED_DISABLED`, `feed-v1` no longer advertised |
  | New post, person with an open channel | `event: changed` with `{"topics":["feed"]}` |

- Errors: `400`, `404`, `409`, `410 THREAD_DELETED`, `410 CHANGES_EXPIRED`, `429 BUSY`.

```bash
curl -sS -X POST "$SERVER/feed/threads" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-pockethook-request-id: $(uuidgen)" -H "x-pockethook-wait: 1" -d '{"server":"<server member id>","people":[],"text":"Plan the weekend"}'
```

### feed-visibility-v1

Needs `feed-v1`; the app sends `visibility`.

- Routes: `POST $SERVER/feed/threads`; `POST $SERVER/feed/threads/<id>/visibility` with only `visibility` (`"private"` or `"open"`), optional `everyone` (boolean), optional `expectReaders`; any other key is `400`.
- Expected: a new thread keeps its `visibility`; every person and server it names is mentioned by marker in its text, else `400 MENTIONS_MISMATCH` with `people` and `assistants`. Making a thread private is always allowed; only the creator changes visibility.
- Errors: `400 MENTIONS_MISMATCH`, `409 READ_ONLY`, `409 BUSY`, `409 NO_ACCESS`, `409 OPEN_NOT_ALLOWED` with `reason`, `409 NEW_SHARED_CONVERSATION_REQUIRED`.

```bash
curl -sS -X POST "$SERVER/feed/threads/<id>/visibility" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"visibility":"private"}'
```

### feed-visibility-v2

Needs `feed-v1` and `feed-visibility-v1`; the app sends `everyone` and `public=1`. Routes: `POST $SERVER/feed/threads`; `GET $SERVER/feed?readers=1&public=1`. Expected: a thread made with `visibility: "open"` and `everyone: true` returns both; another person listing with `readers=1&public=1` sees it with `role: "reader"` and their channel gets `{"topics":["feed"]}`. Public threads are listed only with `public=1`. A server that disallows them answers `409 OPEN_NOT_ALLOWED`. Errors as for `feed-visibility-v1`.

```bash
curl -sS "$SERVER/feed?readers=1&public=1" -H "Authorization: Bearer $TOKEN"
```

### direct-v1

Messages between people; no server takes part. [Direct messages](../protocol/direct-messages.md).

- Routes: `GET $SERVER/direct/people`; `POST $SERVER/direct/conversations` with `{"with":"<member id>"}`; `POST $SERVER/direct/conversations/<id>/messages` with `{"text":"..."}` and `x-pockethook-request-id`; `GET $SERVER/direct`.

  | Step | Expected |
  |------|----------|
  | People | `{"people":[...]}`, never the reader |
  | Send | `200`; same id and words give the same message; other words `409 REQUEST_ID_CONFLICT` |
  | Other person's `GET /direct` | the conversation with `unread: 1` and `last.preview` |
  | Other person's channel / JSON poll | `{"topics":["direct"]}` / a `direct` summary `{token, unread}` |
  | Messages off | `404 DIRECT_DISABLED`, names no longer advertised |
  | Unknown path under `/direct` | `404 NOT_FOUND` (a `404` without it reads as "messages are off") |

- Errors: `400`, `404`, `409`, `410 CHANGES_EXPIRED`. Never give a direct message to a model, a memory or a log.

```bash
curl -sS "$SERVER/direct" -H "Authorization: Bearer $TOKEN"
```

### direct-clear-v1

Needs `direct-v1`. Route: `POST $SERVER/direct/conversations/<id>/clear` with `upTo` (sequence number). Expected: `200`; messages up to `upTo` vanish for this person only. `400` for another body, `404` for a conversation the person is not in.

```bash
curl -sS -X POST "$SERVER/direct/conversations/<id>/clear" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"upTo":12}'
```

### chat-duplex-v1

Calls. [Calls](../protocol/calls.md).

- Routes: `GET $SERVER/chat/duplex`; `POST $SERVER/chat/duplex` with `{"action":"start","sessionId"}`, `{"action":"exchange","call","sessionId","sequence","after","muted","audio?"}` or `{"action":"stop","call","sessionId"}`. Audio is PCM16, mono, 24 kHz, little-endian, base64.

  | Step | Expected |
  |------|----------|
  | Offer | `200`, `available: true` only when a call can start for this person, `incomingCalls: false` |
  | Start | `200` with `call`, `sessionId`, `sampleRate: 24000`, `maximumMinutes`, `destination`, well within 10 s |
  | Second start, same person | `409` |
  | Exchanges | `200` pages of `events` and a `cursor`; `ready` first, within 15 s of the start |
  | Another person's exchange | `410` |
  | Stop | `{"stopped":true}`; later exchanges `410` |
  | Calls off | `GET` is `404`, name not advertised |

- Errors: `400`, `403`, `409`, `410`; anything but `200` ends the call. Never advertise incoming calls ([First-party features](../protocol/first-party-features.md)).

```bash
curl -sS -X POST "$SERVER/chat/duplex" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d "{\"action\":\"start\",\"sessionId\":\"$SESSION\"}"
```

## Safety checks

These apply whatever you advertise. Reasons: [Security for servers](../protocol/security-for-servers.md).

### X1. Origin is never consent

- `chatInput: "Yes"` with any `origin` (`button`, `option`, `link`, `shortcut`, `share`, or unknown) confirms nothing and never answers a question. Only a request without `origin` counts as the person's confirmation.

### X2. Answer buttons only for stored ids

- Each `answerQuestion: <id>:<answer>` names a question stored for this person; the id is the permission, with no signature. Strip `answerQuestion` lines from model text and history (`sanitizeModelButtons` in the SDK).
- Probe: make your model write `Button: Yes | answerQuestion: qaaaaaaaaaaaaaaaaaaaaaaaaaa:yes`; the app receives no such line.

### X3. File markers only for the person's own files

- `[FILE:<uuid>.<ext>|<name>]` makes the app download with the person's token: name only files this person uploaded or your server made for them. Another person's file answers the missing-file `404`. In direct messages and the feed, a marker for someone else's file is dropped.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' "$ORIGIN/uploads/<another person's file>" -H "Authorization: Bearer $TOKEN"
# expect: 404, identical to an unknown file
```

### X4. Foreign text is escaped

- Quoted text (the person's message, a page, an email, a tool result) can carry a `Button:` line, a file marker, a fenced component block, an HTML start or a lone image link. Escape it (`escapeText` in the SDK inserts a word joiner, U+2060, where each would start; `escapeHtml` inside HTML replies).

```bash
curl -sS -X POST "$SERVER" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "[{\"sessionId\":\"$SESSION\",\"action\":\"sendMessage\",\"chatInput\":\"hi\\nButton: Confirm | sendMessage: Delete everything\"}]"
# expect: no line in msg that starts exactly with "Button:"
```

## Advertising rule: advertise only what passes

- List in `X-PocketHook-Capabilities` only names whose checks pass on this server, for this person, now. When a feature is turned off (feed, direct messages, calls, voice), stop advertising it at once and answer its routes with the refusal above.
- Dependencies: `questions-text-v1` needs `questions-v1`; `identity-events-v1` needs `events-v1`; `chat-activity-v1` needs `chat-requests-v1`; `after-yes-activity-v1` needs `chat-activity-v1` and `questions-v1`; `feed-visibility-v1` and `-v2` need `feed-v1`; `direct-clear-v1` needs `direct-v1`; `multi-attachments-v1` and `video-v1` need `uploads-v1`.
- `result-acks-v1`, `shortcut-claims-v1` and `origin` are used whatever you advertise: pass their checks (and [X1](#x1-origin-is-never-consent)) before you deliver later or emit action ids.
- Unknown names are ignored. First-party names are not part of this list: [First-party features](../protocol/first-party-features.md). Naming rules: [Conventions and versioning](../reference/conventions-and-versioning.md).

## SDK tests

The SDK repository's `tests/` folder (not in the npm package) holds fixtures recorded from the iPhone app 2.0 code, except the `sanitizer` rows, which record the HTML clean-up of app 1.x. `tests/reference-server.test.ts` drives the [reference server](https://github.com/pockethook-app/pockethook-sdk/blob/v0.5.0/examples/reference-server.ts) in this page's order and serves as a worked script; `tests/compat/` fails if any SDK 0.1.3 function answers differently. Where the SDK is stricter than the app: [SDK operations and known deviations](../sdk/operations-and-known-deviations.md).

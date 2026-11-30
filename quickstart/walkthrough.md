---
title: "Walkthrough: one session over HTTP"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Walkthrough: one session over HTTP

One session with one server, request by request, in the order the iPhone app makes them, matching the SDK's reference server (`examples/reference-server.ts`). The protocol page in the Rules column owns each step's rules.

## Summary

| Step | The app does | Routes | Capability | Rules |
|------|--------------|--------|------------|-------|
| 1 | Scans the pairing QR | none (QR text) | none | [pairing-and-setup](../protocol/pairing-and-setup.md) |
| 2 | Redeems the code | `POST /app-pairing/redeem` | none | [pairing-and-setup](../protocol/pairing-and-setup.md) |
| 3 | Reads capabilities and status | `GET /health` | none; `status-v1` for the JSON body | [capabilities-and-health](../protocol/capabilities-and-health.md) |
| 4 | Sends a durable message | `POST /`, also `POST /intent-jobs/status`, `POST /chat-requests/cancel` | `chat-requests-v1` | [chat-request](../protocol/chat-request.md), [deliveries-and-durable-requests](../protocol/deliveries-and-durable-requests.md) |
| 5 | Hears a notice, checks, polls | `GET /events`, `POST /intent-jobs/status`, `GET /jobs/<pollKey>` | `events-v1`, `chat-requests-v1` | [live-events-and-activity](../protocol/live-events-and-activity.md) |
| 6 | Picks up stamped items | `POST /` with the fetch message | none | [deliveries-and-durable-requests](../protocol/deliveries-and-durable-requests.md) |
| 7 | Confirms the delivery | `POST /deliveries/ack` | none; `result-acks-v1` is advertised (the app does not check it) | [deliveries-and-durable-requests](../protocol/deliveries-and-durable-requests.md) |
| 8 | Answers a question by id | `POST /questions/<id>/answer`, also `GET /questions?pending=1` | `questions-v1`; `questions-text-v1` for text answers | [questions](../protocol/questions.md) |
| 9 | Uploads a photo | `POST /uploads`, `GET /uploads/<file>`, `POST /` | `uploads-v1`; `multi-attachments-v1` for limits and upload ids | [attachments](../protocol/attachments.md) |

Three rules:

- **A request id needs receipts.** A chat message is a durable request only when it carries `x-pockethook-request-id` together with `x-pockethook-result-acks: 1`. Without receipts it is an ordinary chat message (no `202`, no `deliveryId`), as in the SDK (`requestSource()`) and the Mac Server.
- **Notices are hints, never content.** An `/events` notice carries no text and no ids; it only makes the app check sooner. The app picks up a delivery only after the poll says something waits.
- **Stamped items are stored once.** The SDK and the Mac Server write `messageId` as the lowercase hex SHA-256 of `"<deliveryId>:<index>"`; the app checks only the shape and that the ids differ.

## Cast and setup

| Who or what | Value |
|-------------|-------|
| Person | Alex, with the iPhone app 2.0 |
| Server | "Home", at `https://home.example.com/` |
| Token / polling key issued at pairing | `tok_example` / `pk_example` |
| Conversation (`sessionId`) | `3f1c2a9e-7b4d-4e8a-9c1f-2d6b8e0a5c47` |

A server that pairs by QR lives at the root of its origin (`https://host/` or `https://host:port/`); one with a path is added by hand ([pairing-and-setup](../protocol/pairing-and-setup.md)). Uploads always go to the origin.

"Home" advertises exactly `result-acks-v1`, `chat-requests-v1`, `questions-v1`, `uploads-v1`, `multi-attachments-v1`, `events-v1` and `status-v1`. Advertise only what you serve: the app calls the routes behind every capability it sees. All ids, codes and tokens here are made up; real ones are secrets and stay out of logs.

## Step 1: scan the pairing QR

The QR text is a JSON object with sorted keys, at most 4,096 bytes:

```json
{"code":"ExampleCodeExampleCodeExampleCodeExampleCod","serverURL":"https://home.example.com/","type":"pockethook-pairing","version":1}
```

| Field | Value | Rule |
|-------|-------|------|
| `type` | `"pockethook-pairing"` | Exactly this. |
| `version` | `1` | Exactly this. |
| `code` | 43 characters of `A-Z a-z 0-9 - _` | 32 random bytes in base64url. Used once. |
| `serverURL` | `https://home.example.com/` | HTTPS, a host, no path, query or fragment. |

The QR carries no token. The code expires (the SDK's `createPairingCode()` uses 10 minutes; the lifetime is the server's choice).

## Step 2: POST /app-pairing/redeem and the configuration answer

- **Method and path:** `POST <serverURL>app-pairing/redeem`
- **Auth:** none. The code is the credential.
- **Capability:** none.
- **Request:** JSON, at most 4,096 bytes: `code` (string), the code from the QR.
- **Response:** `200`, `Content-Type: application/json`, `Cache-Control: no-store`, at most 16,384 bytes.

| Field | Type | Description |
|-------|------|-------------|
| `version` | integer | `1`. |
| `name` | string | The server's name in the app, 1 to 80 characters. |
| `serverURL` | string | The same string the QR carried, character for character. |
| `authToken` | string | This installation's Bearer token, 8 to 1,000 visible ASCII characters. |
| `healthCheckURL` | string | `<serverURL>health`, same host and port. |
| `pollingURL` | string | `<serverURL>jobs/<pollKey>`, same host and port. The key is in the path because the poll carries no token. |
| `fetchMessage` | string | The `chatInput` that picks up deliveries (step 6). 1 to 10,000 characters, never `ping`. |
| `personalUIURL` | string, optional | A server page the app can show in its own tab. Not used here. |

- **Errors:** flat bodies `{"error":"<text>"}`, not the usual envelope. `400` for a body that is not a redeem request. `410` for a code that is unknown, expired, already used or malformed. `429` for too many attempts. The app reads `410` as "expired or already used" and any other non-`200` as "could not connect".
- **Example:**

```http
POST /app-pairing/redeem HTTP/1.1
Host: home.example.com
Content-Type: application/json

{"code":"ExampleCodeExampleCodeExampleCodeExampleCod"}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"version":1,"name":"Home","serverURL":"https://home.example.com/","authToken":"tok_example","healthCheckURL":"https://home.example.com/health","pollingURL":"https://home.example.com/jobs/pk_example","fetchMessage":"fetchPendingTasks"}
```

The app discards the answer if `serverURL` differs from the QR's, or if the health or polling URL is on another host or port or has a query. The code is spent by then, so check the answer before sending it (the SDK's `pairedServerSettings()` makes every check the app makes). `fetchPendingTasks` is the SDK's default. From here on, every request except the poll carries `Authorization: Bearer tok_example`.

## Step 3: GET /health plain, then GET /health with token and Accept: application/json

- **Method and path:** `GET <serverURL>health`
- **Auth:** none for the plain check. `Authorization: Bearer <token>` for the capability check, which the app sends after pairing and from time to time, with a 5-second timeout.
- **Capability:** none. The JSON status fields are read only with `status-v1`, the `uploads` object only with `multi-attachments-v1`.
- **Request:** no body. The capability check also sends `Accept: application/json`, `Accept-Language`, `x-pockethook-result-acks: 1` and `x-pockethook-shortcut-claims: 1`.
- **Response:** `200`, always with `X-PocketHook-Capabilities` (comma-separated), the only place the app reads capabilities from.

| Case | Body |
|------|------|
| No valid token, no `Accept: application/json`, or nothing to put in JSON | `text/plain`, exactly `true` |
| Valid token, `Accept: application/json`, and `status-v1` or `multi-attachments-v1` advertised | `application/json` |

| Field | Type | Description |
|-------|------|-------------|
| `ok` | boolean | `true`. |
| `status` | string | `ok`, `attention` or `safe_mode`. |
| `attention` | array | Up to 5 items the app shows. |
| `uploads` | object | Upload limits (step 9): `maxFiles`, `maxImagesPerTurn`, `maxBytes`, `retentionDays`, `types` (and `textLimit`, which the SDK writes and the app does not read). |

- **Errors:** never `401` on this route. For the capability check, `404`, `405` or another 4xx except `408` and `429` means "no capabilities"; any other failure keeps what the app knew.
- **Example:** the capability check, with the SDK's default limits (`uploadLimits()`).

```http
GET /health HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Accept: application/json
Accept-Language: en
x-pockethook-result-acks: 1
x-pockethook-shortcut-claims: 1
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
X-PocketHook-Capabilities: result-acks-v1,chat-requests-v1,questions-v1,uploads-v1,multi-attachments-v1,events-v1,status-v1

{"uploads":{"maxFiles":10,"maxImagesPerTurn":4,"maxBytes":26214400,"retentionDays":30,"textLimit":10000,"types":["image/png","image/jpeg","image/gif","image/webp","image/heic","application/pdf","text/plain","text/markdown","text/csv","application/json","audio/mp4","audio/x-m4a","audio/m4a","audio/mpeg","audio/wav","audio/x-wav","audio/wave","audio/vnd.wave","audio/aiff","audio/x-aiff","audio/x-caf"]},"ok":true,"status":"ok","attention":[]}
```

Because `events-v1` is listed, the app now keeps the live channel open while in the foreground (step 5).

## Step 4: chat POST with a request id and x-pockethook-result-acks, answered 202

Alex writes "Summarize this week's notes". With the per-server durable messages setting on (the default), the app uses its message id as the request id.

- **Method and path:** `POST <serverURL>`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `chat-requests-v1` (the app sends the request id and wait headers only to a server that lists it).
- **Request:** a JSON array with one object, sorted keys; the same bytes on every repeat of the id.

| Header or field | Value | Description |
|-----------------|-------|-------------|
| `x-pockethook-result-acks` | `1` | Required for the id to count. Sent on every chat request. |
| `x-pockethook-request-id` | 1 to 128 visible ASCII characters | The same id with the same message is the same request. |
| `x-pockethook-wait` | `0` or `1` | `0`: answer at once. `1`: hold until the reply or about 25 seconds. |
| `x-pockethook-shortcut-claims` | `1` | Sent on every chat request. Not used here. |
| `sessionId` | UUID string | The conversation. |
| `action` | `"sendMessage"` | Always. |
| `chatInput` | string | The words. |

- **Response:** `202` while pending or running; `200` with the stamped items once finished.

| Field (202) | Type | Description |
|-------------|------|-------------|
| `accepted` | boolean | `true`. Required. |
| `requestId` | string | The id from the header. |
| `jobId` | integer | The server's number for this request. |
| `status` | string, optional | `pending` or `running`. |

- **Errors:** `409` `REQUEST_ID_CONFLICT` when the id was used for another message. `400` `BAD_REQUEST` for a malformed id or body. `401` for a bad token.
- **Example:**

```http
POST / HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Content-Type: application/json
x-pockethook-result-acks: 1
x-pockethook-shortcut-claims: 1
x-pockethook-request-id: 9c4e2b7a-1d3f-4a5b-8c6d-7e8f9a0b1c2d
x-pockethook-wait: 0

[{"action":"sendMessage","chatInput":"Summarize this week's notes","sessionId":"3f1c2a9e-7b4d-4e8a-9c1f-2d6b8e0a5c47"}]
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"accepted":true,"requestId":"9c4e2b7a-1d3f-4a5b-8c6d-7e8f9a0b1c2d","jobId":1,"status":"pending"}
```

The app then repeats the same request with `x-pockethook-wait: 1`, for up to 15 minutes in the foreground. Each repeat is held up to 25 seconds and answers `200` with the stamped items or another `202`; it never runs the work again. The reply arrives on a held wait or as a delivery, with the same `messageId`s. The rest of this page follows the delivery.

## Step 5: GET /events receives a 'changed' notice for deliveries

- **Method and path:** `GET <serverURL>events`
- **Auth:** `Authorization: Bearer <token>`, never in the URL.
- **Capability:** `events-v1`
- **Request:** `Accept: text/event-stream`, no query, no body.
- **Response:** `200`, `Content-Type: text/event-stream`, `Cache-Control: no-store`, `X-Accel-Buffering: no`, kept open.

| Frame | Meaning |
|-------|---------|
| `retry: 3000` | Optional reconnect hint. |
| `event: ready` + `data: {"version":1}` | The channel is open. The app checks every topic. |
| `event: changed` + `data: {"topics":[...]}` | These topics changed. Here: `deliveries`. |
| `: ping` | Heartbeat, about every 15 seconds. |

- **Errors:** `404` when live notices are off. `429` or `503` with `Retry-After` when there is no room for another channel. The app then falls back to polling.
- **Example:**

```http
GET /events HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Accept: text/event-stream
```

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-store
X-Accel-Buffering: no

event: changed
data: {"topics":["deliveries"]}

```

On a `deliveries` notice the app does what its foreground poll does: it asks where this device's unanswered requests stand, then polls.

### POST /intent-jobs/status

- **Method and path:** `POST <serverURL>intent-jobs/status`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `chat-requests-v1` or `intent-jobs-v1`
- **Request:** JSON, at most 16,384 bytes: `requestIds` (array of strings), at most 50 ids, each 1 to 128 characters.
- **Response:** `200`: `jobs` (array), one entry per id the server kept for this person, with `requestId`, `status` (`pending`, `running`, `completed` or `failed`) and `delivered` (boolean). A missing id was never stored.
- **Errors:** `400` for a body of any other shape.
- **Example:**

```http
POST /intent-jobs/status HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Content-Type: application/json

{"requestIds":["9c4e2b7a-1d3f-4a5b-8c6d-7e8f9a0b1c2d"]}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"jobs":[{"requestId":"9c4e2b7a-1d3f-4a5b-8c6d-7e8f9a0b1c2d","status":"completed","delivered":false}]}
```

### GET /jobs/\<pollKey\>

- **Method and path:** `GET <pollingURL>`, here `GET /jobs/pk_example`
- **Auth:** none. The key in the path decides whose jobs these are.
- **Capability:** none.
- **Request:** no body. With `Accept: application/json` (foreground poll) the answer is JSON; without it (background poll) it is the text `true` or `false`.
- **Response:** `200`, with no content: `name` is a short label, never the message.

| Field | Type | Description |
|-------|------|-------------|
| `pending` | boolean | Whether anything waits. |
| `jobs` | array | Each entry: `id` (integer), `name` (at most 120 characters), `ok` (boolean), `completed_at` (epoch milliseconds or `null`), optional `kind` (`result`, `reply`, `reminder`, `notice`, `question` or `conversation`). |

- **Errors:** none. An unknown key gets exactly the empty-queue answer.
- **Example:**

```http
GET /jobs/pk_example HTTP/1.1
Host: home.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"pending":true,"jobs":[{"id":1,"name":"Reply","ok":true,"completed_at":1795299642000,"kind":"reply"}]}
```

## Step 6: the fetch message picks up the stamped items

- **Method and path:** `POST <serverURL>`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** none.
- **Request:** a chat request whose `chatInput` is the `fetchMessage`, with `x-pockethook-result-acks: 1` and no request id (a pickup is never durable).
- **Response:** `200` with every pending item, each stamped. With nothing pending: `[{"msg":"false"}]`, which the app discards silently.

| Field | Type | Description |
|-------|------|-------------|
| `msg` and other reply fields | | The reply. See [reply-items](../protocol/reply-items.md). |
| `deliveryId` | string | The delivery this item belongs to. |
| `deliveryCount` | integer | Items in that delivery. The app accepts it only when it received that many. |
| `messageId` | string | 64 lowercase hex characters. The app stores each message once by this id. |

- **Errors:** as for any chat request. If any item has a `deliveryId`, the app drops every item that has none: stamp all items of an answer, or none.
- **Example:** the response (the request is the step 4 shape with `"chatInput":"fetchPendingTasks"`).

```http
HTTP/1.1 200 OK
Content-Type: application/json

[{"msg":"This week: three notes about the garden and one about the boiler.","deliveryId":"6f2b9c1e-3a4d-4b5e-8f7a-9c0d1e2f3a4b","deliveryCount":1,"messageId":"30adf374e961f8504d60a3e557b031b26eeaf2bfe2f52a6e9f8de6926ed9dfdc"}]
```

The `messageId` is the SHA-256 of `6f2b9c1e-3a4d-4b5e-8f7a-9c0d1e2f3a4b:0`. Until confirmed, the server offers the delivery again on every pickup and every repeat of the request id, with the same ids.

## Step 7: POST /deliveries/ack

- **Method and path:** `POST <serverURL>deliveries/ack`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** none. The app always sends receipts.
- **Request:** JSON, at most 16,384 bytes: `ids` (array of strings), 1 to 100 delivery ids, each at most 128 characters. The app sends batches of up to 100.
- **Response:** `200` `{"acknowledged":true}`. The app needs any 2xx and ignores the body. An unknown id, or one that belongs to someone else, is skipped, not refused.
- **Errors:** `400` for a body of another shape; `413` `PAYLOAD_TOO_LARGE` for one over 16,384 bytes. The app ignores a failed confirmation; the server offers the delivery again.
- **Example:**

```http
POST /deliveries/ack HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Content-Type: application/json

{"ids":["6f2b9c1e-3a4d-4b5e-8f7a-9c0d1e2f3a4b"]}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"acknowledged":true}
```

Afterwards the plain poll answers `false`, a pickup answers `[{"msg":"false"}]`, and status says `"delivered":true`.

## Step 8: a question with twin buttons, answered by id with POST /questions/\<id\>/answer

Alex writes "Lights" (sent as in step 4). The held wait returns a question: each answer has a plain `sendMessage` button and an `answerQuestion` twin with the same title; the app shows one per pair and answers by id, and other clients send the plain button's words. A question id is `q` and 26 characters of `a-z2-7`.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

[{"msg":"Turn on the hall lights?\nButton: Yes | sendMessage: Yes\nButton: Yes | answerQuestion: qexampleexampleexampleexamp:yes\nButton: No | sendMessage: No\nButton: No | answerQuestion: qexampleexampleexampleexamp:no","questions":[{"id":"qexampleexampleexampleexamp","kind":"confirmation","state":"pending","expiresAt":"2026-11-21T22:30:00Z"}],"deliveryId":"c3a1e5b7-2d4f-4a6c-9e8b-1f3d5a7c9e2b","deliveryCount":1,"messageId":"a97700cda4f941f65ae12d397214e61ff405ae719ed47c8fefd985d9ddb9bce1"}]
```

The app confirms the delivery (step 7); Alex taps Yes.

- **Method and path:** `POST <serverURL>questions/<id>/answer`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `questions-v1` (`questions-text-v1` for answers in the person's own words)
- **Request:** JSON, at most 160,000 bytes, exactly one of:

| Field | Type | Description |
|-------|------|-------------|
| `answer` | string | `yes`, `no`, or an option id `o1` to `o99`: a tap on a button or a notification. |
| `text` | string | The person's own words, only to a server that lists `questions-text-v1`. |

- **Response:** `200`.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The question id. |
| `state` | string | `answered`, or `pending` for a text answer that was neither yes nor no. |
| `answer` | string, optional | Applied as `yes`, `no`, an option id, or `text`. Absent when `state` is `pending`. |
| `msg` | string | What the chat shows as the server's reply. |

- **Errors:** `409` `ALREADY_ANSWERED` (the first answer wins), `410` `EXPIRED` or `WITHDRAWN`, `404` `NOT_FOUND`, `400` `BAD_REQUEST` for a body of another shape or an answer that does not fit. A server may answer `429` `BUSY` ("try later, nothing was done").
- **Example:**

```http
POST /questions/qexampleexampleexampleexamp/answer HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Content-Type: application/json

{"answer":"yes"}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id":"qexampleexampleexampleexamp","state":"answered","answer":"yes","msg":"The hall lights are on."}
```

After a `200` the app adds the answer and `msg` to the chat itself: do not deliver them again. The app takes every `200` to a tap as "answered", so refuse a tap you could not apply. Write `answerQuestion` lines only for ids your server stored, and never count a message whose `origin` is set as a typed answer ([security-for-servers](../protocol/security-for-servers.md)).

## Step 9: POST /uploads then a chat message carrying a [FILE:] marker

Alex attaches a photo (re-encoded as JPEG) and writes "What is this?".

- **Method and path:** `POST <origin>/uploads`, the origin of the server URL, ignoring any path.
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `uploads-v1`. `multi-attachments-v1` adds the limits in `/health`, the upload id, error codes, thumbnails and `HEAD`.
- **Request:** the raw file bytes. The app never follows a redirect for an upload.

| Header | Description |
|--------|-------------|
| `Content-Type` | The media type; must be one of `uploads.types`. |
| `x-file-name` | The file name, percent-encoded. Decode it. |
| `x-pockethook-upload-id` | Optional, 1 to 128 characters of `A-Z a-z 0-9 . _ : -`. Same id and bytes is a replay. |
| `Content-Length` | The size. |

- **Response:** `201` for a new file, `200` for a replay.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The file's id (in the SDK, the lowercase UUID of its stored name). |
| `file` | string | Stored name: a UUID, a dot, an extension. |
| `path` | string | `/uploads/<file>`. Only the uploader can read it back. |
| `name` | string | The decoded original name. |

- **Errors:** flat body `{"error":"<text>","code":"<CODE>"}`, not the usual envelope. `415` `UNSUPPORTED_TYPE`, `400` `EMPTY_FILE`, `413` `TOO_LARGE` or `QUOTA`, `507` `DISK_FULL`, `400` `BAD_UPLOAD_ID`, `409` `UPLOAD_ID_CONFLICT`. The app retries by itself only after `DISK_FULL` or a failure that explains nothing.
- **Example:**

```http
POST /uploads HTTP/1.1
Host: home.example.com
Authorization: Bearer tok_example
Content-Type: image/jpeg
x-file-name: Garden%20photo.jpg
x-pockethook-upload-id: 5d1a7c3e-2b4f-4e6a-9d8c-0f1e2d3c4b5a
Content-Length: 284113

<284113 bytes of JPEG>
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Cache-Control: no-store

{"id":"0b7e5c2a-9f41-4d3e-8a6b-1c2d3e4f5a6b","file":"0b7e5c2a-9f41-4d3e-8a6b-1c2d3e4f5a6b.jpg","path":"/uploads/0b7e5c2a-9f41-4d3e-8a6b-1c2d3e4f5a6b.jpg","name":"Garden photo.jpg"}
```

The message then goes out as in step 4 with the marker `[FILE:<file>|<name>]` in `chatInput`, here `"[FILE:0b7e5c2a-9f41-4d3e-8a6b-1c2d3e4f5a6b.jpg|Garden photo.jpg] What is this?"`, and the stamped reply is confirmed as in step 7. The server resolves the marker only to the owner's own files (the SDK's `resolveFileMarkers()`). With `uploads-v1` (or `intent-jobs-v1`) listed, one message can carry several markers: up to `maxFiles` files and `maxImagesPerTurn` images.

## Next

Build from [minimal-server.md](minimal-server.md), add HTTPS with [https-for-your-server.md](https-for-your-server.md), check with [conformance-checklist.md](conformance-checklist.md). SDK functions: [state-stores-and-pairing](../sdk/state-stores-and-pairing.md), [deliveries-questions-and-shortcuts](../sdk/deliveries-questions-and-shortcuts.md), [uploads-activity-links-and-mentions](../sdk/uploads-activity-links-and-mentions.md). Terms: [glossary](../reference/glossary.md).

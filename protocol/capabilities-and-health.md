---
title: "Capability discovery and server status: GET /health"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Capability discovery and server status: GET /health

`GET <server URL>/health` tells the iPhone app what your server can do, through the `X-PocketHook-Capabilities` header. The header plus the plain body `true` is a complete answer. An authorized request can also get a JSON body with the server's status (`status-v1`), upload limits (`multi-attachments-v1`) and its own name and picture (`avatars-v1`). This page also lists every public capability name. The capability model is in [overview.md](overview.md); naming and versioning rules are in [reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md).

## GET /health

- **Method and path:** `GET <server URL>/health`. The app removes a trailing slash from the server URL, then adds `/health`.
- **Auth:** the app sends `Authorization: Bearer <token>`. The endpoint must also answer without a token (a plain health check sends none and expects exactly `true`). Never answer `401` here. Token rules: [transport-and-auth.md](transport-and-auth.md).
- **Capability:** none for the plain answer; `status-v1` for the JSON answer.

### Request

No body. The app bypasses any HTTP cache and sends:

| Header | Value | Meaning |
|--------|-------|---------|
| `Authorization` | `Bearer <token>` | The device's token. |
| `Accept` | `application/json` | The app can read a JSON status. |
| `Accept-Language` | for example `en` or `es, de;q=0.8` | The language the app shows, then the person's preferred language. Write attention texts in it. |
| `x-pockethook-result-acks` | `1` | Always sent. See [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md). |
| `x-pockethook-shortcut-claims` | `1` | Always sent. See [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md). |

Two other parts of the app send a simpler request:

- Siri and Shortcuts: token, no `Accept`, 5 second timeout; reads only whether the header lists `intent-jobs-v1`.
- Share extension: token and `Accept: application/json`, 15 second timeout; reads the video limits before sending a shared video.

### Response

| Condition | Status | Content-Type | Body |
|-----------|--------|--------------|------|
| The server advertises `status-v1`, `multi-attachments-v1` or `avatars-v1`, the Bearer token is valid, and `Accept` contains `application/json` | `200` | `application/json` | The JSON described in [JSON fields](#json-fields), with the groups of the names advertised |
| Anything else (no token, wrong token, no `Accept`, none of those names) | `200` | `text/plain; charset=utf-8` | `true` |

The app reads each JSON group only when its own name is in the header of the same answer. Give the JSON only to a valid token, and only what that token's person may see.

Headers on every answer:

| Header | Value |
|--------|-------|
| `X-PocketHook-Capabilities` | The capability names this server serves now. See [The capabilities header](#the-capabilities-header). |

Headers recommended on the JSON answer:

| Header | Value | Why |
|--------|-------|-----|
| `Cache-Control` | `no-store` | The status is per device and changes. |
| `Vary` | `Authorization, Accept, Accept-Language` | The body depends on all three. |
| `Content-Language` | the language of the attention texts | Informational. |

### Errors

`/health` itself should not fail; how the app reads a failure is in [How the app asks](#how-the-app-asks). One error body is recognised: `403` with `{"error":{"code":"LOCAL_ONLY_ROUTE","message":"..."}}` means this device may not use the address the request came in by. The app keeps what it knew and shows the server's message (at most 300 characters) as a line over the chat input until the server answers normally again. Error format: [errors.md](errors.md).

### Example

```sh
curl -i https://home.example.com/health \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" \
  -H "Accept-Language: en"
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
Vary: Authorization, Accept, Accept-Language
X-PocketHook-Capabilities: origin-v1,status-v1,multi-attachments-v1,uploads-v1

{
  "ok": true,
  "status": "attention",
  "up_since": "2026-11-18T08:00:04Z",
  "last_outage": { "from": "2026-11-18T07:51:00Z", "to": "2026-11-18T08:00:04Z", "cause": "power" },
  "attention": [ { "kind": "disk", "text": "The disk is almost full." } ],
  "uploads": { "maxFiles": 10, "maxImagesPerTurn": 4, "maxBytes": 20971520, "retentionDays": 30 }
}
```

Without the token or `Accept`, the same server answers `text/plain; charset=utf-8` with the body `true` and the same capabilities header.

With the SDK (0.5.0), `healthResponse()` answers both cases, sends JSON only when given a status (so `uploads` and `server`, passed in `extra`, travel with `status-v1`) and adds `status-v1` to the header. See [sdk/requests-content-and-capabilities.md](../sdk/requests-content-and-capabilities.md). A complete server without the SDK is in [quickstart/minimal-server.md](../quickstart/minimal-server.md).

## The capabilities header

`X-PocketHook-Capabilities: <name>,<name>,...`

- Names are separated by commas. The app trims spaces and line breaks around each name and drops empty entries, so `origin-v1, status-v1,` reads as two names.
- A missing or empty header means no capabilities.
- A name is printable ASCII without spaces or commas. The SDK's `capabilitiesHeader()` rejects anything else and removes duplicates.
- Names are compared exactly. Unknown names are ignored.
- The app reads the header only on `/health` answers.

Advertise a name only while every route behind it is served: the app calls those routes as soon as it sees the name. When you stop serving a feature, remove its name first.

## How the app asks

The app keeps the capabilities per server connection, on the device, across launches. The status, upload limits and server picture come from the same answer.

| Rule | Value |
|------|-------|
| Timeout of one request | 5 seconds |
| A successful answer is kept for | 15 minutes, then asked again when a feature needs it |
| After a failure, the next try | not before 60 seconds |
| Back in the foreground | each usable connection is asked again if its last answer is older than 60 seconds, one connection after another, the one on screen first |
| A new live event stream opens | asked again if the last answer is older than 60 seconds |
| The server announces a new name or picture (`identity-events-v1`) | asked again at once |
| The address or token of a connection changes | everything known for it is forgotten and asked again |

Only one request per connection is in flight at a time. A capability you add can take up to 15 minutes to appear. Live events: [live-events-and-activity.md](live-events-and-activity.md).

| Answer | What the app does |
|--------|-------------------|
| `2xx` | Reads the header and replaces what it knew. If `status-v1` is not listed, any status it showed for this server is removed. |
| `404` or `405` | The server has no `/health`: it advertises nothing. Known capabilities are cleared. |
| Another `4xx` except `408` and `429`, on a connection without end-to-end encryption | The same: no capabilities. (On the Mac Server's end-to-end encrypted connection they are kept; see [first-party-features.md](first-party-features.md#end-to-end-encrypted-connection).) |
| `403` with `LOCAL_ONLY_ROUTE` | Keeps what it knew and shows the server's message. Retries after 60 seconds. |
| `408`, `429`, `5xx`, a timeout or no connection | Keeps what it knew. Retries after 60 seconds. |

## JSON fields

One object. The app ignores unknown fields, and ignores the whole body if it is larger than 65,536 bytes.

| Field | Type | Read when | Description |
|-------|------|-----------|-------------|
| `ok` | boolean | `status-v1` | Always `true`. |
| `status` | string | `status-v1` | Required for the app to read a status. See [Server status (status-v1)](#server-status-status-v1). |
| `up_since` | string (ISO 8601) | `status-v1` | When the server started. |
| `last_outage` | object or `null` | `status-v1` | The last time the server was off. |
| `attention` | array | `status-v1` | Notices for the person. |
| `uploads` | object | `multi-attachments-v1` | Limits of attachments for this device and this address. |
| `server` | object | `avatars-v1` | Which server this connection is, its name and its picture. |

### uploads

Every field is optional. A field that is missing, not a whole number of at least 1, or otherwise invalid is ignored and the app keeps its default. The file limits matter only with `uploads-v1` (or `intent-jobs-v1`); without either, the app attaches one file per message.

| Field | Type | Description |
|-------|------|-------------|
| `maxFiles` | integer | Files one message may carry. The app never sends more than 50. |
| `maxImagesPerTurn` | integer | Images the server's model looks at in one turn. Never more than `maxFiles`. |
| `maxBytes` | integer | Bytes of one file by the address this request came in by. The app's own ceiling is 2 GiB. |
| `retentionDays` | integer | How long the server keeps uploads. |
| `types` | array of strings | MIME types `POST /uploads` accepts, as `type/subtype`. The app lowercases them, drops duplicates and invalid entries, and keeps at most 100. |
| `maxVideoBytes` | integer | With `video-v1`: bytes of one video by this address. |
| `videoFramesPerTurn` | integer | With `video-v1`: frames of a video the model looks at in one turn. |

Upload routes and what these limits change: [attachments.md](attachments.md).

### server

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The server's own id in the mention directory (`mentions-v1` id format). An invalid id is ignored. |
| `name` | string | The name the app shows for this connection. |
| `avatar` | object or `null` | `{ "url", "version", "sizes" }`: where to fetch the picture (a path on the server itself), its version, and the square sizes offered. An invalid avatar reads as none. |

Picture route and rules: [links-mentions-and-avatars.md](links-mentions-and-avatars.md). A first-party field the Mac Server adds is in [first-party-features.md](first-party-features.md).

## Server status (status-v1)

Lets a server tell the person, outside the chat, that something is wrong or that it was off for a while.

### Body

| Field | Type | Rules |
|-------|------|-------|
| `ok` | boolean | `true`. |
| `status` | string | `"ok"`, `"attention"` or `"safe_mode"`, matched without regard to case. An unknown value is treated as `"attention"`. If missing or not a string, the app reads no status at all. |
| `up_since` | string | ISO 8601, for example `2026-11-18T08:00:04Z`. Write UTC to the second. The app also reads fractional seconds and epoch numbers (seconds, or milliseconds when the value is above 100,000,000,000). Optional. |
| `last_outage` | object or `null` | `null` or absent means no outage to report. |
| `last_outage.from` | string | When the server went off. Required, or the outage is ignored. Same date rules as `up_since`. |
| `last_outage.to` | string | When it came back. Optional: without it the app uses `up_since`, else the time it received the answer. An outage that ends before it starts is ignored. |
| `last_outage.cause` | string | `crash`, `power`, `restart`, `quit`, `update` or `unknown`. Missing or unknown reads as `unknown`. |
| `attention` | array | Items `{ "kind", "text" }`. |
| `attention[].text` | string | Required. Trimmed; empty texts are dropped. |
| `attention[].kind` | string | Optional, your own short key (for example `disk`). Used with the text to tell notices apart. |

Limits:

| Limit | Value |
|-------|-------|
| Attention items the app shows | 5 (the first five non-empty ones) |
| Characters of an item's text | 300 |
| Characters of an item's kind | 64 |
| Size of the whole body | 65,536 bytes; a larger body is ignored whole |

The SDK's `serverStatus()` builds a body within these limits, defaults `status` to `"attention"` with items and `"ok"` without, defaults `cause` to `unknown`, and throws for an outage that ends before it starts or a body over 65,536 bytes.

Write attention texts in the request's `Accept-Language` (else a language the person uses, else English), in plain words: what is wrong and whether the person must act. The app shows them exactly as written. Keep internal details (ports, error codes, other people's devices) out of texts for someone who is not the server's administrator.

### What the app shows

A dismissible line above the chat input for each of these:

| Line | When | Text |
|------|------|------|
| Safe mode | `status` is `"safe_mode"` | The app's own text: the server closed unexpectedly several times and paused its tasks. |
| Outage | `last_outage` ended less than 24 hours ago | The app's own text: the server was off from one time to another, with the cause in words (no cause for `unknown`). |
| Attention | one line per attention item | The server's `text`. |

A dismissed outage is not shown again (remembered by its start time). A dismissed notice stays hidden while the server keeps reporting it, and can show again if it disappears and comes back. The list of servers shows one summary: "Needs attention", "Safe mode: tasks paused", or for `ok` "Running since" the `up_since` time ("Running" without it). When a server stops advertising `status-v1`, its status and lines are removed. When to report an outage is up to the server.

## Capability table

Every name is optional. Names marked with an asterisk are in the SDK's `ExtraCapability` table; `identity-events-v1` has no SDK constant; the others are in its `Capability` table (SDK 0.5.0).

| Capability | What it turns on | Defined in |
|------------|------------------|------------|
| `status-v1` | The JSON answer of `/health` and the status lines in the app. | This page |
| `origin-v1` | The server reads the `origin` field (typed, tapped, link, shortcut). The app sends `origin` to every server, advertised or not. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `intent-jobs-v1` | Requests from Siri and the Shortcuts app are kept and answered later. Also lets the person attach several files to one message. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `shortcut-claims-v1` | `POST /shortcuts/claim` for shortcuts with an action id. The app does not check this name; it always sends `x-pockethook-shortcut-claims: 1`. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `result-acks-v1` | Deliveries carry ids and wait for a receipt. The app does not check this name; it always sends `x-pockethook-result-acks: 1`. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `chat-requests-v1` | Chat messages travel with a request id and are never lost or repeated. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `questions-v1` | Questions with ids, answered with buttons. | [questions.md](questions.md) |
| `questions-text-v1` | A question can be answered with free text. | [questions.md](questions.md) |
| `questions-lookup-v1` | One question can be fetched by its id. | [questions.md](questions.md) |
| `events-v1` | A live channel that tells the app when something is waiting. | [live-events-and-activity.md](live-events-and-activity.md) |
| `identity-events-v1` | A live notice that the server's name or picture changed. | [live-events-and-activity.md](live-events-and-activity.md) |
| `chat-activity-v1`* | The server says what it is doing for the chat (`POST /chat/activity`, `POST /chat/progress`). Needs `chat-requests-v1`. | [live-events-and-activity.md](live-events-and-activity.md) |
| `after-yes-activity-v1`* | Work started by a "yes" is shown as activity until its reply is delivered. | [live-events-and-activity.md](live-events-and-activity.md) |
| `uploads-v1` | `POST /uploads` and file markers: the person can attach files, several per message. | [attachments.md](attachments.md) |
| `multi-attachments-v1` | Upload ids, thumbnails, and `uploads` limits in `/health`. | [attachments.md](attachments.md) |
| `video-v1` | Videos as attachments. | [attachments.md](attachments.md) |
| `chat-links-v1` | What a reply carried can be fetched again from another device. | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| `mentions-v1` | A directory of people to mention; the app writes mention markers. | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| `avatars-v1` | The server has a picture of its own, announced in `server` of `/health`. | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| `people-avatars-v1` | The people of the mention directory have pictures. | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| `relocate-v1` | A paired device can be moved to another address of the same server. The SDK has no helper for it yet. | [pairing-and-setup.md](pairing-and-setup.md) |
| `chat-voice-v1` | Voice mode in the chat; the app sends `x-pockethook-voice: 1` while the person has it on. | [attachments.md](attachments.md#voice-mode-chat-voice-v1) |
| `chat-duplex-v1`* | Calls from the app (`GET` and `POST /chat/duplex`). | [calls.md](calls.md) |
| `feed-v1`* | The feed of threads. | [feed-reading.md](feed-reading.md) |
| `feed-visibility-v1`* | Private or open threads; the app sends `visibility`. | [feed-writing-and-visibility.md](feed-writing-and-visibility.md) |
| `feed-visibility-v2`* | Threads open to everyone on the server; the app sends `everyone` and `public=1`. | [feed-writing-and-visibility.md](feed-writing-and-visibility.md) |
| `direct-v1`* | Direct messages between people of the server. | [direct-messages.md](direct-messages.md) |
| `direct-clear-v1`* | A person can clear a direct conversation for themselves. | [direct-messages.md](direct-messages.md) |

### First-party names

The app also knows names that only the Mac Server serves: `assistant-settings-v1`, `chat-closing-v1`, `connection-offers-v1`, `conversation-groups-v1`, `no-assistant-v1`, `push-v1`, `panel-v1`, `web-v1` and `container-v1`. Their wire formats are not part of the public contract; what they do is in [first-party-features.md](first-party-features.md). Do not advertise them from your own server.

Serve `/health` over HTTPS ([quickstart/https-for-your-server.md](../quickstart/https-for-your-server.md)); [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md) lists what to test.

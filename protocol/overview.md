---
title: Protocol overview
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Protocol overview

PocketHook is the iPhone app for the server you run. The app and your server talk over HTTPS with JSON. The app POSTs each message to your server URL and shows the reply, and asks `GET <server URL>/health` which optional features your server offers. Every other feature has a capability name and appears in the app only when your server lists it.

## Roles

| Part | What it does |
|------|--------------|
| The iPhone app | Sends what the person writes, taps, dictates or shares, and draws what the server answers: text, buttons, links, images, files, native components. It decides nothing about content. |
| Your server | Any HTTPS endpoint you run and control. It authenticates the app, answers messages and says which optional features it supports. What it does with a message (a model, a script, a home automation hub) is up to you. |
| The SDK (optional) | `pockethook-sdk`, a TypeScript package with no runtime dependencies that parses the app's requests and builds the answers it accepts. Version 0.5.0, published on npm, covers the chat request and reply items, capabilities, the health check and the later routes. See [sdk/README.md](../sdk/README.md). |

The Mac Server is such a server, running on a Mac, with some [first-party features](first-party-features.md) on top. Terms: [reference/glossary.md](../reference/glossary.md).

## The base contract

A server that implements only these two endpoints works with the app. Everything else is optional.

The server URL is the address the person enters or scans when adding the server, and it must be HTTPS with a certificate the iPhone trusts. Every request the app makes to it carries `Authorization: Bearer <token>`. Transport, tokens and headers are in [transport-and-auth.md](transport-and-auth.md); adding a server by QR code or by hand is in [pairing-and-setup.md](pairing-and-setup.md).

### POST the server URL (send a message)

- **Method and path:** `POST <server URL>`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** none (base contract)
- **Request:** a JSON array with one object. Full rules, headers and limits: [chat-request.md](chat-request.md).

| Field | Type | Description |
|-------|------|-------------|
| `sessionId` | string (UUID) | The conversation. |
| `action` | string | Always `"sendMessage"`. |
| `chatInput` | string | The message text: 1 to 10,000 characters from the chat screen, Siri and the Shortcuts app; any length from the Share Extension. Attachments appear in it as file markers. |
| `origin` | string, optional | Present only when the words were not typed or dictated: `button`, `option`, `link`, `shortcut` or `share`. |

- **Response:** `200` with a JSON array of reply items, shown in order. Every field and the envelope variants the app tolerates: [reply-items.md](reply-items.md).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `msg` | string | Yes | Text shown in the chat. May be empty. Also carries buttons and markers. |
| `shortcut` | string | No | Name of an iOS Shortcut to run. |
| `data` | object or array | No | Data passed to that Shortcut. |
| `url` | string | No | An HTTPS link or app deep link attached to the reply. |

- **Errors:** `400` with `{"error":{"code":"BAD_REQUEST","message":"..."}}` for a body that is not a chat request; `401` only for a bad or missing token, because the app then tells the person the token was refused (it keeps the saved address and token). A `200` whose JSON object has an `error` object at its root is also treated as an error. Status handling: [errors.md](errors.md).
- **Example:**

```bash
curl https://home.example.com/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"sessionId":"550e8400-e29b-41d4-a716-446655440000","action":"sendMessage","chatInput":"Hello"}]'
```

```json
[{ "msg": "Hello. What can I do for you?" }]
```

Two messages are not typed by the person. `ping` is the app's connection test; answer it with a normal reply such as `[{"msg":"Ok"}]`. The pickup of pending results (see [Reliability model](#reliability-model)) also arrives as an ordinary chat message. Both are described in [chat-request.md](chat-request.md).

### GET /health (discovery)

- **Method and path:** `GET <server URL>/health` (the server URL without a trailing slash, then `/health`)
- **Auth:** the app sends its token; a plain health check without a token must still succeed. Never answer `401` here.
- **Capability:** none to answer `true`; `status-v1` to answer with a JSON status.
- **Request:** no body. The app sends `Authorization: Bearer <token>`, `Accept: application/json`, `Accept-Language`, `x-pockethook-result-acks: 1` and `x-pockethook-shortcut-claims: 1`, with a 5 second timeout.
- **Response:** `200`, `text/plain`, body `true`, with the header `X-PocketHook-Capabilities`. A server that advertises `status-v1` answers an authorized request that accepts JSON with a status object instead. Fields: [capabilities-and-health.md](capabilities-and-health.md).

| Header | Value |
|--------|-------|
| `X-PocketHook-Capabilities` | Capability names separated by commas, for example `origin-v1,status-v1`. Empty or absent means none. |

- **Errors:** the app reads `404`, `405` and any other `4xx` except `408` and `429` as "no capabilities". A `403` with the code `LOCAL_ONLY_ROUTE`, a `408`, a `429`, a `5xx` and network failures keep what the app already knew.
- **Example:**

```bash
curl -i https://home.example.com/health -H "Authorization: Bearer $TOKEN"
```

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
X-PocketHook-Capabilities: origin-v1

true
```

## Capabilities

A capability is a short name such as `uploads-v1` that your server lists in `X-PocketHook-Capabilities` on its `/health` answers. It is the only switch for optional features: the app calls the routes behind it only when it sees the name, and otherwise hides the feature or falls back.

- Advertise a name only when your server serves everything behind it. The app will use those routes.
- The app reads capabilities from `/health` answers. It keeps them per server and refreshes them about every 15 minutes, or 60 seconds after a failed check, so a change on the server can take that long to show.
- A name ends in a version (`-v1`, `-v2`). A new behaviour gets a new name, so an older app or server ignores what it does not know.
- No capability is required. A server that lists none gets the chat with text, buttons, links, images and Shortcuts.

Examples: `uploads-v1` (attach files), `questions-v1` (questions answered with buttons), `chat-requests-v1` (durable chat messages), `events-v1` (live notices), `feed-v1` (the server in the Feed). Every name: [capabilities-and-health.md](capabilities-and-health.md). Naming rules: [reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md).

## Reliability model

A message is not lost and work is not done twice, even on a phone that sleeps, changes networks or gets killed.

- **Deliveries with receipts.** Anything that becomes ready after the HTTP answer (a scheduled task, a durable chat reply, a Siri result) is a delivery kept on the server. The app checks a polling URL without a token, picks up waiting deliveries with a chat message, stores each item once by its message id, and confirms with a receipt. A delivery without a receipt is offered again, with the same message ids, until it is confirmed. The app always asks for receipts with `x-pockethook-result-acks: 1`; the capability name is `result-acks-v1`.
- **Durable request ids.** With `chat-requests-v1` (and `intent-jobs-v1` for Siri and the Shortcuts app), each message carries a request id in `x-pockethook-request-id`. The server keeps the request before running it and answers with the reply, or with `202 Accepted` and the reply later as a delivery. The app sends the same id again until it has the reply; the same id with the same content is the same work, never run twice. The person can stop it.
- **No automatic resend on timeout.** Without a request id, the app does not resend a message that timed out, because the server may already have received it.

Routes, fields and states: [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).

## Live notices are hints only

With `events-v1`, the app holds a Server-Sent Events stream at `GET <server URL>/events` while it is in the foreground. A notice only says that something changed in a topic (for example `deliveries`). It never carries content. On a notice the app asks the usual routes, and it keeps polling either way, so a missed notice delays an update but loses nothing. A server must never rely on a notice reaching the app. Details: [live-events-and-activity.md](live-events-and-activity.md).

## No streaming

Replies are never streamed. The protocol has no partial text: the server sends the whole reply when it is ready. While the app waits it shows a typing indicator (three dots). A server that advertises both `chat-activity-v1` and `chat-requests-v1` can say what it is doing instead, for messages sent with a request id (phases such as `received`, `preparing`, `tools`, `background`, `waiting`), and add short lines of progress. These are indicators, not parts of the reply. The app waits for a reply up to the person's timeout setting (60 seconds by default); longer work belongs in a durable request or a delivery. Details: [live-events-and-activity.md](live-events-and-activity.md).

## What only the iPhone app and the Mac Server do together

Native push, incoming calls and the end-to-end encrypted transport work only between the iPhone app and the Mac Server; other servers cannot use them. With any server, the app checks for waiting results in background refresh and raises local notifications, and while it is open it uses live notices and polling. No timing is promised for background checks: with the app closed, a notice can take minutes or longer.

Calls placed from the app to a server (`chat-duplex-v1`) are part of the public protocol: [calls.md](calls.md). What the first-party features do for the person, without wire formats: [first-party-features.md](first-party-features.md).

## Map of protocol pages

| Page | What it covers |
|------|----------------|
| [transport-and-auth.md](transport-and-auth.md) | HTTPS, the server URL, the bearer token, common headers and body limits. |
| [capabilities-and-health.md](capabilities-and-health.md) | `GET /health`, every capability name and the `status-v1` JSON. |
| [chat-request.md](chat-request.md) | The chat POST: fields, headers, limits, `ping` and the pickup message. |
| [reply-items.md](reply-items.md) | Reply items, the envelope the app accepts, buttons and reply extras. |
| [errors.md](errors.md) | The error format, codes and what the app does for each status. |
| [pairing-and-setup.md](pairing-and-setup.md) | Adding a server by QR code or by hand, tokens and polling keys. |
| [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) | Deliveries with receipts, the poll, request ids, stop and status. |
| [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) | Requests from Siri, the Shortcuts app and the Share Extension; `origin`; Shortcuts with permission. |
| [questions.md](questions.md) | Questions with ids, answer buttons, free-text answers and lookup. |
| [live-events-and-activity.md](live-events-and-activity.md) | The event stream, chat activity and progress lines. |
| [links-mentions-and-avatars.md](links-mentions-and-avatars.md) | Reply links, the mentions directory and pictures of the server and people. |
| [content.md](content.md) | Content kinds: plain text, Markdown, HTML, images, escaping. |
| [attachments.md](attachments.md) | Uploads, file markers, serving files, video, attachments on items and voice mode in the chat. |
| [components.md](components.md) | Native components: carousel and form, and the markers that come back. |
| [components-dashboard.md](components-dashboard.md) | The in-chat dashboard component and its data blocks. |
| [dashboard-tab-page.md](dashboard-tab-page.md) | The Dashboard tab: the server's own web page in the app. |
| [feed-reading.md](feed-reading.md) | Reading the Feed: threads, posts, changes, search. |
| [feed-writing-and-visibility.md](feed-writing-and-visibility.md) | Writing to the Feed, the server's turns and who sees a thread. |
| [direct-messages.md](direct-messages.md) | Direct messages between people of a server. |
| [calls.md](calls.md) | Voice calls placed from the app. |
| [security-for-servers.md](security-for-servers.md) | What a server must check and must never trust. |
| [first-party-features.md](first-party-features.md) | What only the iPhone app and the Mac Server do together. |

To build a server step by step, start with [quickstart/minimal-server.md](../quickstart/minimal-server.md) and check it against [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md).

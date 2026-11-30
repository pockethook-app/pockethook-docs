---
title: Glossary
audience: all readers, AI agents
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Glossary

Short definitions of the words these docs use. Each entry links to the page that owns the term's rules, limits and wire format. Wire names appear in `code`.

## Terms

### Answer button

A button whose action answers a [question](#question) by its id, written as a `Button:` line with the action `answerQuestion: <question id>:<answer>`. Owner: [Questions](../protocol/questions.md).

### Attachment

A file sent with a message or a reply: a picture, a document, audio or video. Text carries it as a [file marker](#file-marker); the bytes go through the server's uploads. Owner: [Attachments](../protocol/attachments.md).

### Capability

A name such as `feed-v1` or `events-v1` that a server lists in the `X-PocketHook-Capabilities` response header to say it implements a feature. The iPhone app calls a feature's routes only when it is advertised; a few names (`result-acks-v1`, `shortcut-claims-v1`, `origin-v1`) are never checked, because the app always behaves as if they were there. Owner: [Capabilities and health](../protocol/capabilities-and-health.md).

### Change token

The opaque `token` field of a `GET /feed` or `GET /feed/changes` answer. The iPhone app sends it back as `GET /feed/changes?since=<token>` to ask only for what changed since. Owner: [Feed: reading](../protocol/feed-reading.md).

### Component

A native element the iPhone app draws from structured data instead of text: a carousel, a form or a dashboard. It travels as a field beside `msg` in a [reply item](#reply-item). Owner: [Components](../protocol/components.md).

### Connection

One server entry in the iPhone app: a [server URL](#server-url) and a [token](#token), with an optional [polling URL](#polling-url), [health URL](#health-url) and [fetch message](#fetch-message). Owner: [Servers and settings](../ios/servers-and-settings.md).

### Delivery

A set of reply items handed over together and kept by the server until the iPhone app sends a [receipt](#receipt-ack) for it. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### deliveryId

The field naming the [delivery](#delivery) a reply item belongs to; every item of one delivery carries the same value. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Durable request

A chat message sent with a [request id](#request-id) that the server keeps and runs exactly once, however often the iPhone app sends it again (`chat-requests-v1`, and `intent-jobs-v1` for Siri and the Shortcuts app). Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Fetch message

The chat text the iPhone app sends by itself to pick up results that wait on the server. It is `fetchPendingTasks` unless the person changes it in the connection's settings. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### File marker

The text `[FILE:<uuid>.<ext>|<name>]` that stands for an uploaded file inside a message or a reply. Owner: [Attachments](../protocol/attachments.md).

### Health URL

An optional URL the person sets on a [connection](#connection) for a plain health check: the iPhone app asks it without a token and expects the body `true`. It is not the same as the capability check at `GET <server URL>/health`, which carries the token. Owner: [Capabilities and health](../protocol/capabilities-and-health.md).

### Late delivery

A reply item marked `late: true`, with `scheduled_at` in epoch seconds, because it was due earlier while the server was off or asleep. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Live notice

A short event on the server's event stream (`events-v1`) that tells the iPhone app something changed, by topic only. It carries no content: the app then reads through its usual routes. Owner: [Live events and activity](../protocol/live-events-and-activity.md).

### Mention marker

The text `[@<id>|<name>]` that the iPhone app writes in a message for a person the sender mentioned with `@`. The id is a member id from the server's mentions directory. Owner: [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md).

### messageId

The id of one reply item inside a [delivery](#delivery): 64 lowercase hexadecimal characters, different for each item. The iPhone app stores each message once by this id. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Origin (send origin)

The `origin` field of a chat request. It is present only when the person did not type or dictate the words, for example after a tap on a button or a link, or from a Shortcut or the Share Extension. Owner: [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

### Pairing code

A short-lived, single-use code, usually shown as a QR code, that the iPhone app redeems with the server to receive a ready connection, token included. Owner: [Pairing and setup](../protocol/pairing-and-setup.md).

### Poll key

The secret in the path of a [polling URL](#polling-url) that tells the server whose queue is being asked about, since the poll carries no token. Owner: [Pairing and setup](../protocol/pairing-and-setup.md).

### Polling URL

A URL the iPhone app asks, without a token, to learn whether results wait on the server, including in the background. The answer carries no content: `true` or `false`, or a short list of job labels when the app asks for JSON. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Post

One entry in a [thread](#thread), written by a person, by the server, or by the system as a note. Owner: [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md).

### Progress line

One line of plain text in which the server tells the person what its work is doing right now (`chat-activity-v1`). The iPhone app shows it as a message of the server in the chat. Owner: [Live events and activity](../protocol/live-events-and-activity.md).

### Question

Something the server asks the person that has its own id and can be answered once, for example a yes or no before an action. Owner: [Questions](../protocol/questions.md).

### Receipt (ack)

The iPhone app's confirmation that it stored a [delivery](#delivery), sent as a list of `deliveryId` values to `POST <server URL>/deliveries/ack`. After it, the server stops offering that delivery. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Reply extras

Optional fields a [reply item](#reply-item) can carry beside its text: `questions`, `threads`, `recalled`, `attachments`, `continues` and `voiceMessage`. Owner: [Reply items](../protocol/reply-items.md).

### Reply item

One object of the JSON array a server answers with: `msg` and, when needed, `shortcut`, `data`, `url` and newer fields. Owner: [Reply items](../protocol/reply-items.md).

### Request id

The value of the `x-pockethook-request-id` header, made by the iPhone app for one message and sent again unchanged when it retries. It lets the server recognise a repeat. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

### Return marker

The last line of a message the iPhone app sends when the person asks about a carousel card, sends a form or taps an ask action of a dashboard. It points to content the server sent earlier and authorizes nothing. Owner: [Components](../protocol/components.md).

### Root (server URL vs bare origin)

The root is the [server URL](#server-url), path included; most routes are `<root>/<route>`, for example `<root>/events`. The bare origin is only its scheme, host and port; uploads live there. Owner: [Transport and auth](../protocol/transport-and-auth.md).

### Server

Any HTTPS backend you run that speaks the PocketHook protocol: the Mac Server, a server built with the SDK, or one built by hand. Owner: [Protocol overview](../protocol/overview.md).

### Server URL

The HTTPS URL of a [connection](#connection), to which the iPhone app posts chat requests. It is also the [root](#root-server-url-vs-bare-origin) of the server's other routes. Owner: [Transport and auth](../protocol/transport-and-auth.md).

### sessionId

The UUID of a conversation, sent in every chat request. Owner: [Chat request](../protocol/chat-request.md).

### Shortcut claim

The iPhone app's request for permission before it runs an iOS Shortcut that a reply asks for (`shortcut-claims-v1`). The server grants each one once. Owner: [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

### Thread

One subject in the Feed, with its [posts](#post), one or more people and the server that answers in it, if any. A server's ordinary chat is not a thread of the Feed. Owner: [Feed: reading](../protocol/feed-reading.md).

### Token

The secret the iPhone app sends as `Authorization: Bearer <token>` on a connection's requests. It names the person the server is serving. Owner: [Transport and auth](../protocol/transport-and-auth.md).

### Turn

The server's work on a [post](#post) that asks it to answer. Its status is `pending` or `running` while it lasts, then `completed`, `failed` or `stopped`; its replies become posts of the server in the same thread. Owner: [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md).

### Viewer

The person the Feed is served to, found from the token. Every token of the same person opens the same Feed, and Feed answers name that person as `viewer`. Owner: [Feed: reading](../protocol/feed-reading.md).

## Product names

- **iPhone app**: PocketHook, the iPhone app for the server you run. You bring the backend; the app is how you reach it. See [iPhone app](../ios/README.md).
- **Mac Server**: a macOS app, in beta 0.1.x, that runs a PocketHook server on your own Mac. See [Mac Server](../mac-server/README.md).
- **SDK**: `pockethook-sdk`, a TypeScript package with no runtime dependencies for building your own server. Version 0.5.0 is published on npm and covers the chat request and the newer routes. See [SDK](../sdk/README.md).

## Wire names that differ from everyday words

- **`assistants`**: in Feed and visibility bodies, this key lists who answers for the server side of a thread, by member id. It never lists people. Owner: [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md).
- **`role: "assistant"`**: on a reply item, the default side of the chat, the server's. `role: "user"` stores the item as a message of the person instead. Owner: [Reply items](../protocol/reply-items.md).
- **`fetchPendingTasks`**: the default [fetch message](#fetch-message). It picks up any waiting result, not only tasks. Owner: [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

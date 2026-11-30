---
title: Building a compatible server (for coding agents)
audience: AI agent, server implementer
applies_to: iPhone app 2.0; any server that implements the public protocol; SDK 0.5.0 where named
status: stable
---

# Building a compatible server (for coding agents)

An ordered recipe for a server the PocketHook iPhone app can talk to, then the hard rules. This page adds no facts of its own: each step links to the page that owns the wire format, and that page wins if the two differ. Machine-readable lists: [endpoints](reference/endpoints.yaml), [capabilities](reference/capabilities.yaml), [error codes](reference/error-codes.yaml), [limits](reference/limits.yaml).

## Before you write code

1. [protocol/overview.md](protocol/overview.md): the base contract, capabilities, deliveries with receipts, live notices as hints, no streaming.
2. [protocol/transport-and-auth.md](protocol/transport-and-auth.md): URL roots (the chat `POST` goes to the server URL itself, most routes under its path, `/uploads` at the bare origin), the bearer token, the three requests without a token.
3. [reference/conventions-and-versioning.md](reference/conventions-and-versioning.md): grapheme counting, prefix ids, dates, caching headers.
4. The SDK is optional. SDK 0.5.0, published on npm, has helpers for the chat request, reply items and the later routes. See [sdk/README.md](sdk/README.md).

## Recipe

Build in this order. After each step run its checks in [quickstart/conformance-checklist.md](quickstart/conformance-checklist.md), and advertise a capability only after they pass.

1. **HTTPS and a token.** A certificate the iPhone trusts; no exception for plain HTTP or self-signed certificates ([quickstart/https-for-your-server.md](quickstart/https-for-your-server.md)). A long random token per device, stored as a hash, compared in constant time ([protocol/transport-and-auth.md](protocol/transport-and-auth.md), [protocol/security-for-servers.md](protocol/security-for-servers.md)).
2. **The base contract.** `POST <server URL>`: a JSON array with one object (`sessionId`, `action`, `chatInput`, optional `origin`), answered with `200` and a JSON array of reply items, each with at least `msg` ([protocol/chat-request.md](protocol/chat-request.md), [protocol/reply-items.md](protocol/reply-items.md)). Answer `ping` with any valid reply, and the fetch message (`fetchPendingTasks` unless the person changed it) by exact match, with `[{"msg":"false"}]` when nothing waits. `GET <server URL>/health`: `200`, `text/plain`, body `true`, with `X-PocketHook-Capabilities` (empty at first), also without a token ([protocol/capabilities-and-health.md](protocol/capabilities-and-health.md)). Refuse with `{"error":{"code":"...","message":"..."}}` ([protocol/errors.md](protocol/errors.md)). Conformance B1 to B6. This server is already complete: text, buttons, links, images and Shortcuts. Code: [quickstart/minimal-server.md](quickstart/minimal-server.md).
3. **Richer replies, no new routes.** Buttons, Markdown, HTML, images, links and file markers in `msg` ([protocol/content.md](protocol/content.md)); carousel, form and dashboard components ([protocol/components.md](protocol/components.md), [protocol/components-dashboard.md](protocol/components-dashboard.md)); read `origin` and advertise `origin-v1` ([protocol/siri-shortcuts-share-and-origin.md](protocol/siri-shortcuts-share-and-origin.md)).
4. **Status.** `status-v1`: JSON from `GET /health` for an authorized request that accepts JSON ([protocol/capabilities-and-health.md](protocol/capabilities-and-health.md)).
5. **Pairing by QR (optional).** `POST <serverURL>app-pairing/redeem` returns the name, token, health check URL, polling URL and fetch message ([protocol/pairing-and-setup.md](protocol/pairing-and-setup.md)).
6. **Later replies never lost.** `result-acks-v1`: stamped items, the tokenless polling URL, `POST /deliveries/ack`. `chat-requests-v1` and `intent-jobs-v1`: one run per `x-pockethook-request-id`, `202` for later replies, `POST /chat-requests/cancel`, `POST /intent-jobs/status` ([protocol/deliveries-and-durable-requests.md](protocol/deliveries-and-durable-requests.md)). `shortcut-claims-v1`: `POST /shortcuts/claim` grants each `shortcutActionId` once ([protocol/siri-shortcuts-share-and-origin.md](protocol/siri-shortcuts-share-and-origin.md)).
7. **Questions.** `questions-v1`, `questions-text-v1`, `questions-lookup-v1` ([protocol/questions.md](protocol/questions.md)).
8. **Attachments.** `uploads-v1` (`POST` and `GET <origin>/uploads`, `[FILE:…]` markers in `chatInput`), then `multi-attachments-v1` and `video-v1` ([protocol/attachments.md](protocol/attachments.md)).
9. **Live notices and activity.** `events-v1` (`GET /events`, names changed topics only), `chat-activity-v1` (needs `chat-requests-v1`) and `after-yes-activity-v1` ([protocol/live-events-and-activity.md](protocol/live-events-and-activity.md)).
10. **Links, mentions and pictures.** `chat-links-v1`, `mentions-v1`, `avatars-v1`, `people-avatars-v1` ([protocol/links-mentions-and-avatars.md](protocol/links-mentions-and-avatars.md)).
11. **Feed, messages, voice and calls.** `feed-v1`, `feed-visibility-v1`, `feed-visibility-v2` ([protocol/feed-reading.md](protocol/feed-reading.md), [protocol/feed-writing-and-visibility.md](protocol/feed-writing-and-visibility.md)); `direct-v1`, `direct-clear-v1` ([protocol/direct-messages.md](protocol/direct-messages.md)); `chat-voice-v1` (`GET /chat/voice`, [protocol/attachments.md](protocol/attachments.md)) and `chat-duplex-v1` (`/chat/duplex`, [protocol/calls.md](protocol/calls.md)).
12. **A Dashboard tab page (optional).** Your own web page in the Dashboard tab; the app sends no token to it ([protocol/dashboard-tab-page.md](protocol/dashboard-tab-page.md)).
13. **Advertise** only the names whose checks pass on this server, for this person, now, respecting the dependencies in [reference/capabilities.yaml](reference/capabilities.yaml) ([advertising rule](quickstart/conformance-checklist.md#advertising-rule-advertise-only-what-passes)).

## Hard rules

Each rule is stated on the linked page.

### Transport and authentication

- HTTPS only, with a trusted certificate. [transport-and-auth](protocol/transport-and-auth.md)
- `401` only for a missing, unknown or revoked token; never for a lockout, a missing permission, a full disk or a passing failure (use `403` with a message, another `4xx`, or a `5xx`). [errors](protocol/errors.md)
- `GET /health` answers without a token and never with `401`; a wrong token gets the plain `true`. [capabilities-and-health](protocol/capabilities-and-health.md)
- The polling URL is a credential: a long random key in the path, never in a query string, different from the token, never logged. [transport-and-auth](protocol/transport-and-auth.md#the-polling-url-is-a-credential)
- Tokens, poll keys and pairing codes stored only as hashes; one token and poll key per device; pairing codes single use and short-lived. Rate-limit wrong credentials with `429` and `Retry-After`. [security-for-servers](protocol/security-for-servers.md)
- No redirects to move a server. [transport-and-auth](protocol/transport-and-auth.md#redirects)

### Capabilities and versioning

- Advertise a name only while every route behind it is served; remove the name first when you stop. Never advertise the first-party names. [capabilities-and-health](protocol/capabilities-and-health.md#first-party-names)
- Ignore unknown JSON fields, `x-pockethook-*` headers and capability names. Send only the live-event topics, call event kinds and call destinations the pages list. [conventions](reference/conventions-and-versioning.md#exceptions-where-the-app-is-strict)
- Count text in grapheme clusters; produce prefix ids in exactly the documented shape, or the app drops the object. [conventions](reference/conventions-and-versioning.md#prefix-ids)

### Replies

- Never stream; longer work becomes a durable request or a delivery. [overview](protocol/overview.md#no-streaming)
- Do not answer `200` with an error body: the chat treats it as a failed send. [errors](protocol/errors.md)
- Live notices carry no content; the app polls either way. [live-events-and-activity](protocol/live-events-and-activity.md)
- Match the fetch message exactly, never as a substring. [chat-request](protocol/chat-request.md)

### Consent and foreign text

- A message whose `origin` is not null is never consent, even when it says "Yes"; an unknown origin counts as not typed. [siri-shortcuts-share-and-origin](protocol/siri-shortcuts-share-and-origin.md)
- Write `answerQuestion` buttons only for ids your server stored, and clean model-written text and history of answer buttons. [questions](protocol/questions.md#rules-for-servers)
- Escape every piece of foreign text before it enters a reply. [content](protocol/content.md#foreign-text-safety)
- Progress and activity lines are words for a person, never tool arguments, raw output, paths, tokens or keys. [live-events-and-activity](protocol/live-events-and-activity.md)

### Privacy

- "Not yours" answers exactly like "does not exist". [conventions](reference/conventions-and-versioning.md#not-yours-means-not-found)
- File markers and files only for their owner. [attachments](protocol/attachments.md)
- Never give direct messages to a model, a memory a model reads, or a log. [direct-messages](protocol/direct-messages.md)
- `Cache-Control: no-store` on private content and credentials. [security-for-servers](protocol/security-for-servers.md)
- Pictures as fresh PNGs without EXIF, location or text chunks. [links-mentions-and-avatars](protocol/links-mentions-and-avatars.md)

## What you cannot build

Native push, incoming calls and the end-to-end encrypted connection work only between the iPhone app and the Mac Server. Your server gets background checks, local notifications, live notices and polling instead. [first-party-features](protocol/first-party-features.md)

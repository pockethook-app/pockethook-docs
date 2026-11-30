---
title: "Sending a message: the chat POST"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Sending a message: the chat POST

Every message the person sends, and two the iPhone app sends by itself, reaches your server as one `POST` with a JSON array holding one object. Attachments, mentions and answers to components travel as plain-text markers inside `chatInput`. The server answers with the whole reply at once; replies are never streamed. Reply side: [reply-items.md](reply-items.md). Status codes: [errors.md](errors.md).

## The endpoint

- **Method and path:** `POST <server URL>`. The server URL exactly as configured, path included (for example `https://home.example.com/pockethook`); no route is appended. See [transport-and-auth.md](transport-and-auth.md) for URL roots.
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** none. This is the base contract every server implements.
- **Request:** `Content-Type: application/json`; body is a JSON array with exactly one object.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string (UUID) | Yes | The conversation. Chosen by the app. |
| `action` | string | Yes (app always sends it) | Always `"sendMessage"`. Treat an absent value as `"sendMessage"`; never reject a request because of it. |
| `chatInput` | string | Yes | The message text, with any markers. 1 to 10,000 grapheme clusters from the chat screen, Siri and the Shortcuts app; any length from the Share Extension. |
| `origin` | string | No | Present only when the person did not type or dictate the words: `button`, `option`, `link`, `shortcut` or `share`. |

- **Response:** `200` with a JSON array of reply items, shown in order. With `chat-requests-v1`, a `202` that accepts the message for later is also possible.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `msg` | string | Yes | Text shown in the chat. May be empty. |
| `shortcut` | string | No | Name of an iOS Shortcut to run. |
| `data` | object or array | No | Data passed to that Shortcut. |
| `url` | string | No | A link attached to the reply. |

All reply fields and envelope variants: [reply-items.md](reply-items.md). The `202` answer and its later delivery: [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).

- **Errors:**

| Status | Body | When |
|--------|------|------|
| `400` | `{"error":{"code":"BAD_REQUEST","message":"..."}}` | The body is not a chat request: not JSON, no object, `sessionId` not a UUID, `chatInput` missing, empty or too long. |
| `401` | `{"error":{"code":"UNAUTHORIZED","message":"..."}}` | Missing or wrong token. Use `401` for nothing else: the app reads it as "authentication failed" and does not retry. |
| `409` | `{"error":{"code":"REQUEST_ID_CONFLICT","message":"..."}}` | Only with `chat-requests-v1`: a request id already used for different content. |

A `200` whose JSON object has an `error` object at its root is also shown as an error. Other statuses, timeouts and redirects: [errors.md](errors.md).

- **Example:**

```bash
curl https://home.example.com/pockethook \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-pockethook-result-acks: 1" \
  -H "x-pockethook-shortcut-claims: 1" \
  -d '[{"sessionId":"550e8400-e29b-41d4-a716-446655440000","action":"sendMessage","chatInput":"Turn on the porch light"}]'
```

```json
[{ "msg": "Done. The porch light is on." }]
```

## Body fields

### sessionId

One conversation. The app keeps it across launches and generates a new one when the person clears the chat, so a new `sessionId` means a new conversation. Two connections (two people paired with your server) can send the same UUID: key conversation state by the authenticated connection and the `sessionId` together, never by the `sessionId` alone.

### action

Kept for compatibility with older servers. Do not branch on it.

### chatInput

The message as one string, never empty, possibly with line breaks and markers. Count its length in grapheme clusters (an emoji is one), not bytes or UTF-16 units. The app refuses to send more than 10,000 from the chat screen, Siri or the Shortcuts app. The Share Extension (`x-pockethook-share: 1`) sends shared text unchanged, with no limit: if you accept shared content, allow more for those requests, or long shared text gets a `400`. The Mac Server also answers `400` to a `chatInput` that is only whitespace.

### origin

Absent (or `null`) means the person typed or dictated the words. Otherwise it says where they came from:

| Value | The words came from |
|-------|---------------------|
| `button` | a button the person tapped: of a reply, a dashboard, a form or a carousel |
| `option` | an option of a choice the server asked |
| `link` | a `pockethook://send` link (also from another app), sent unchanged |
| `shortcut` | a shortcut that filled in the words itself. Words Siri dictated or a shortcut asked the person for count as typed and carry no `origin`. |
| `share` | the Share Extension |

The app sends `origin` to every server, whether or not it advertises `origin-v1`. Treat an unknown value as "not typed". Never take words with an `origin` as the person's confirmation: a button that says "Yes" is not the person typing "Yes". What `origin-v1` adds: [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md).

## Markers inside chatInput

Markers are plain text. A server that does not understand them still gets readable text.

| Marker | Format | Written when | Owner page |
|--------|--------|--------------|------------|
| File | `[FILE:<uuid>.<ext>\|<name>]` | The person attached a file. The file was uploaded first; the marker names the stored file and its display name. | [attachments.md](attachments.md) |
| Mention | `[@<id>\|<name>]` | The person mentioned someone with `@`. Only for a server that advertises `mentions-v1`. | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| Return marker | the last line of the message | The person asked about a carousel card, sent a form or tapped an ask action of a dashboard. It points to content your server sent earlier. | [components.md](components.md) |

Treat every marker as a hint for finding your own content, never as an authorization: the names, titles and labels inside them are text the sender could have written.

## Headers

Which `x-pockethook-*` headers arrive depends on the sender and on what your server advertises. Names are case-insensitive. A flag is on only for the value `1`; if a header arrives twice, the first value counts.

| Header | Value | Sent by | Owner page |
|--------|-------|---------|------------|
| `x-pockethook-result-acks` | `1` | Every chat request from the chat screen, Siri and the Shortcuts app (and `GET /health`). Not the Share Extension. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `x-pockethook-shortcut-claims` | `1` | Same as `result-acks`. Says the app claims each Shortcut action once before running it. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-request-id` | an opaque id (a UUID, at times behind a short prefix) | Chat messages to a `chat-requests-v1` server; Siri and the Shortcuts app to an `intent-jobs-v1` server; the Share Extension. The same id is sent again on every retry of the same message. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `x-pockethook-wait` | `0` or `1` | With a request id: `0` on the first request (answer at once, `202` if not ready), `1` when the app asks again and waits for the reply. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `x-pockethook-intent` | `1` | Siri and the Shortcuts app, only to an `intent-jobs-v1` server. Any other server gets an ordinary chat request from them. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-silent` | `1` or `0` | Same senders as `intent`. `1` means the sender wants no spoken or visible reply. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-share` | `1` | The Share Extension, with `Accept: application/json`. It sends neither `result-acks` nor `shortcut-claims`. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-voice` | `1` | While the person has voice mode on, only to a `chat-voice-v1` server. | [attachments.md](attachments.md) |

## Messages the app sends by itself

Both are ordinary chat requests that only `chatInput` tells apart. A person can type the same text, so keep the replies free of side effects.

### ping: the connection test

When the person tests the connection and the health check is off (or has no URL), the app sends `chatInput` `"ping"` with a fresh `sessionId`. Any reply that parses passes, so answer something cheap, such as `[{"msg":"Ok"}]`. With a health check URL, the app asks that URL instead: [capabilities-and-health.md](capabilities-and-health.md). The Mac Server matches `ping` after trimming whitespace, ignoring case.

### The fetch message: picking up pending results

To pick up results that became ready later, the app sends the fetch message with the current `sessionId`: `"fetchPendingTasks"` unless the person changed it in the app's server settings. Answer with the waiting deliveries, or `[{"msg":"false"}]` when nothing waits; the app shows nothing for that. Deliveries, receipts and the polling URL: [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).

Match the fetch message exactly, never as a substring, or a typed message containing it reads as a pickup. The Mac Server currently matches by "contains" on the lowercased text, so any message containing `fetchpendingtasks` is a pickup there.

## Limits and timeouts

| Limit | Value |
|-------|-------|
| `chatInput` length | 1 to 10,000 grapheme clusters (chat screen, Siri, Shortcuts app); no limit from the Share Extension. |
| `sessionId` | A UUID. |
| Request id | Treat more than 128 characters, or anything other than visible ASCII, as absent (the SDK's rule; the app's ids are far shorter). |
| HTTP body size | Your server's own choice. Set one: the grapheme limit does not bound the byte size, and the Share Extension has no limit at all. |
| App timeout for the chat POST | The person's request timeout setting, 1 to 600 seconds, default 60. |
| App timeout, other senders | Siri and the Shortcuts app to an `intent-jobs-v1` server: 10 seconds for the first request (`x-pockethook-wait: 0`), 24 seconds for the waiting one. The Share Extension: 15 seconds. |
| Wait with `x-pockethook-wait: 1` | Chat messages (`chat-requests-v1`): hold the request at most 25 seconds, then answer with the reply or another `202`; the app allows 40 seconds. Siri and the Shortcuts app (`intent-jobs-v1`): at most 20 seconds, within the app's 24. Longer work arrives later as a delivery. |

Without a request id, the app never resends a message that timed out. If work can outlast the person's timeout, advertise `chat-requests-v1` so the reply comes back as a delivery: [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md). Your HTTP server's idle timeout must be longer than the 25 second wait. While it waits, the app shows a typing indicator; `chat-activity-v1` lets your server say what it is doing: [live-events-and-activity.md](live-events-and-activity.md).

## SDK

The SDK's `parseRequest(body)`, kept exactly as in 0.1.3, returns `{ sessionId, chatInput }` and counts the 10,000 limit in UTF-16 units, so it refuses some messages the app sends (for example 6,000 emoji).

SDK 0.5.0 adds `readChatRequest(body, options?)` (grapheme counting, `origin`, `InvalidRequestError` with status `400` and code `BAD_REQUEST`), `readPocketHookHeaders(source)`, `isTyped`, `isPing`, `isFetchPending(request, fetchMessage?)` (exact match) and `nothingPending()`. `readChatRequest` also enforces a UTF-16 length guard of its own, 16 units per allowed grapheme (160,000 by default); this is the SDK's protection, not an app rule. See [sdk/chat-basics.md](../sdk/chat-basics.md).

Checklist of what a minimal server must handle: [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md). Terms: [reference/glossary.md](../reference/glossary.md).

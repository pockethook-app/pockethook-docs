---
title: Errors and status codes
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0 for the error helpers
status: stable
---

# Errors and status codes

When your server refuses a request, answer with a `4xx` or `5xx` status and the JSON body `{"error":{"code":"...","message":"..."}}`. The iPhone app decides what to do from the status, acts on a small set of codes by name, and shows your `message` only on the routes whose pages say so; in the chat it mostly shows texts of its own. A `401` means the token is wrong, and nothing else.

## Recommended envelope

```json
{ "error": { "code": "BAD_REQUEST", "message": "chatInput must be a non-empty string" } }
```

| Field | Type | Rule |
|-------|------|------|
| `error` | object | Required, at the root of a JSON object |
| `error.code` | string | Required, not empty. An upper-case identifier such as `BAD_REQUEST`. Any string is valid; the app acts on the codes listed in [codes the app acts on by name](#codes-the-app-acts-on-by-name) and goes by the status for the others |
| `error.message` | string | Required, not empty. A sentence for the person, in their language (see [language of messages](#language-of-messages)) |

Send `Content-Type: application/json`. Add `Cache-Control: no-store` to refusals that depend on who is asking.

The app reads `message` only when **both** `code` and `message` are strings. If either is missing or is not text, it uses a generic "Client error" or "Server error" text in place of your message.

### Extra fields go beside `error`

Put data a refusal carries (people, a limit, a reason) at the root, next to `error`, never inside it:

```json
{ "error": { "code": "TOO_MANY_PEOPLE", "message": "A thread can have at most 8 people." }, "limit": 8 }
```

The app reads these fields only on the routes that define them (`people`, `limit`, `reason` and `assistants` on the feed routes, `reason` on the direct-message routes; see [feed writing and visibility](feed-writing-and-visibility.md) and [direct messages](direct-messages.md)) and ignores unknown fields everywhere else.

### SDK helpers

SDK 0.5.0 builds these bodies with `errorResponse()`.

| Helper | What it returns |
|--------|-----------------|
| `errorBody(code, message)` | The envelope as an object. Throws if `code` or `message` is empty |
| `errorResponse(status, code, message, init?)` | A `Response` with the envelope as JSON and `Content-Type: application/json`. `status` must be 400 to 599 |
| `errorResponseWith(status, code, message, fields, init?)` | The same, with `fields` added beside `error`, and `Cache-Control: no-store` unless you set another. Throws if `fields` contains a key named `error` |

They are listed in the [SDK export index](../sdk/README.md#export-index).

## Other shapes the app accepts

The app accepts these shapes on the routes listed. Do not use them on new routes.

| Shape | Where | What the app reads |
|-------|-------|--------------------|
| `{"error":"<text>"}` (flat string) | Pairing redeem refusals (`POST /app-pairing/redeem`) | Only the status: `410` means the code expired or was already used; any other status that is not `200` means "could not connect". See [pairing and setup](pairing-and-setup.md) |
| `{"code":"<CODE>","error":"<text>"}` (top-level code) | Pairing redeem `409` | The `code`, only when the body is a JSON object whose values are all strings and is at most 16,384 bytes: `PAIRING_APPROVAL_REQUIRED` or `PAIRING_LOCAL_RECOVERY` |
| `{"code":"<CODE>","error":"<text>"}` (top-level code) | `POST /uploads` refusals | The `code` (`UNSUPPORTED_TYPE`, `EMPTY_FILE`, `TOO_LARGE`, `QUOTA`, `DISK_FULL`, `BAD_UPLOAD_ID`, `UPLOAD_ID_CONFLICT`; for video also `409 UPLOAD_OFFSET_MISMATCH` and `400 BAD_RANGE`). Without a known code it goes by the status. Any other `409` is read as `UPLOAD_ID_CONFLICT`, whatever the code. The app shows its own words for each code, not your text. See [attachments](attachments.md) |
| Plain text, or no body | Any route | Only the status. The person sees the generic text for that status |

Because the app goes by the status first, a plain-text refusal (for example `401 Unauthorized` as `text/plain`) still works.

## How the app treats each status

| Status | What the app does |
|--------|-------------------|
| `2xx` whose JSON root is an object with an `error` object | On the chat route: treated as an error, not as a reply. The message fails as after a `5xx` |
| `202` | On the chat route with a request id: accepted, the reply comes later. See [deliveries and durable requests](deliveries-and-durable-requests.md) |
| `301`, `302`, `303` | On the chat route: followed as a `GET` over HTTPS, without the token and without the message, and never for a server with an end-to-end pin. See [transport and authentication](transport-and-auth.md) |
| `307`, `308`, other `3xx` | Refused. The person sees an error that names the host the redirect pointed to |
| `400` and other `4xx` not listed here | The message fails. In the chat the person sees the app's own failure text (not your `message`) with a button to send it again. The app does not resend it by itself |
| `401` | The token is wrong. The message fails and the person sees "Authentication error. Please check your token in Settings.", with a button that opens the settings. App 2.0 does **not** erase the saved server URL or token (app 1.x does: [when the token is refused](transport-and-auth.md#when-the-token-is-refused)). Pairing the same address again after a `401` replaces the token instead of adding a second server. A `401` on `GET /events` stops the live events stream |
| `403` | The message fails and is not resent. In the chat the person sees the same authentication text as for a `401`, without the settings button and without changing the saved token; on the direct-message routes the app shows your `message` |
| `403` with code `LOCAL_ONLY_ROUTE` | The server refuses this route for this person (for example, the person may use it only on the home network). The app shows your `message` alone, trimmed and cut to 300 characters, or a text of its own if it is empty, and never retries |
| `404` | As other `4xx`. On the feed and direct-message routes a `404` also means the feature is off; see their pages |
| `409` | As other `4xx`, except where a code below gives it a meaning (`REQUEST_ID_CONFLICT`, `ALREADY_FINISHED`, the pairing and upload codes) |
| `413`, `415`, `507` on `POST /uploads` | Read as `TOO_LARGE`, `UNSUPPORTED_TYPE` and `DISK_FULL` when the body has no known code |
| `429` | As other `4xx`: the message fails and is not resent automatically. On `GET /events`, see [`Retry-After`](#retry-after) |
| `5xx` | As other `4xx` in the chat: the message fails and the person can send it again. Not resent by itself |
| Timeout or cut connection | Never resent automatically, except a chat message sent with a request id to a server that stores requests; see [deliveries and durable requests](deliveries-and-durable-requests.md) |
| No connection at all (no network, name not resolved, connection refused) | The chat message waits and is sent once by itself when the connection is back |

Rules for your server:

- Answer `401` only when the token is missing or wrong, never for an expired session of your own, a missing permission, a full disk or a passing failure. Use `403` with a clear `message` for "this token is valid but may not do this".
- Use `5xx` only for failures on your side, `4xx` for anything the request caused.
- Do not answer `200` with an error body on purpose: the chat treats it as a failed send.

### `Retry-After`

The app reads `Retry-After` only on `GET /events`, as a number of seconds (an HTTP date is not read). When the stream is refused with a status other than `401`, `403`, `404` or a redirect, the app waits at least that long before it tries again: 30 seconds without the header or with a value that is not a number, and never less than 1 or more than 300 seconds. A `401`, `403`, `404` or redirect stops the stream; the app keeps polling. See [live events and activity](live-events-and-activity.md).

On other routes you may send `Retry-After` with a `429` or `503`; the app ignores it.

## Codes the app acts on by name

The SDK type `ErrorCode` lists codes in common use: `BAD_REQUEST`, `UNAUTHORIZED`, `NOT_FOUND`, `LOCAL_ONLY_ROUTE`, `ACCESS_EXPIRED`, `REQUEST_ID_CONFLICT`, `ALREADY_FINISHED`, `ALREADY_ANSWERED`, `EXPIRED`, `WITHDRAWN`, `BUSY`. Any other string is valid. The app changes its behaviour for these codes:

| Code | Status | Route | What the app does |
|------|--------|-------|-------------------|
| `LOCAL_ONLY_ROUTE` | 403 | Chat, `GET /health`, durable chat requests, pairing relocation, feed and direct messages | Shows your message (in the chat, cut to 300 characters), never retries |
| `REQUEST_ID_CONFLICT` | 409 | Chat with a request id; feed and direct-message writes | The request id belongs to another message. See [deliveries and durable requests](deliveries-and-durable-requests.md) |
| `ALREADY_FINISHED` | 409 | Cancelling a chat request | The turn already ended; its reply arrives as usual |
| `ACCESS_EXPIRED` | 403 | Direct messages | The person's access ended. On these routes the app shows your message, or a permission text of its own. In the chat a `403` shows the text described in the status table above, and it is never treated as a wrong token |
| `MEMORY_DISABLED` | any | Closing a chat; direct messages | The server keeps no memory of closed chats, or of messages between people |
| `PAIRING_APPROVAL_REQUIRED`, `PAIRING_LOCAL_RECOVERY` | 409 | Pairing redeem, top-level `code` | Another device must approve this one, or the server needs local recovery. See [pairing and setup](pairing-and-setup.md) |
| Upload codes (`TOO_LARGE`, `QUOTA`, ...) | 4xx, 507 | `POST /uploads`, top-level `code` | Shown in the app's own words; `DISK_FULL` and unknown failures may be tried again, the others not. See [attachments](attachments.md) |
| Feed and direct-message codes (`FEED_DISABLED`, `NOT_ALLOWED`, `NO_ACCESS`, `TOO_MANY_PEOPLE`, `CHANGES_EXPIRED`, `THREAD_DELETED`, `BUSY`, ...) | various | Feed and direct-message routes | See [feed reading](feed-reading.md), [feed writing and visibility](feed-writing-and-visibility.md) and [direct messages](direct-messages.md) |

For any other code the app goes by the status. Every code these pages name, with its status, routes and owning page, is in [reference/error-codes.yaml](../reference/error-codes.yaml).

## Language of messages

The app shows `message` exactly as you send it; it does not translate it. Write it in the language of the person who made the request.

The app sends `Accept-Language` (the app's language first, then the device's first preferred language when it differs) on `GET /health`, on the feed, direct-message, question and avatar routes, and on pairing relocation. Use it there. The chat `POST` does not carry it, so on the chat route use the language your server already uses with that person.

Keep messages short and say what the person can do next. Do not include tokens, stack traces or internal paths.

## Example

A chat request with an empty message. With SDK 0.5.0 this is `errorResponse(400, "BAD_REQUEST", "Your message is empty.")`.

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{"error":{"code":"BAD_REQUEST","message":"Your message is empty."}}
```

## Related pages

- [Transport and authentication](transport-and-auth.md)
- [Chat request](chat-request.md)
- [Conventions and versioning](../reference/conventions-and-versioning.md)

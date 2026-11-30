---
title: Transport, URLs and authentication
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Transport, URLs and authentication

The iPhone app talks to your server over HTTPS only, with a server URL and a bearer token. This page covers URL roots, the token, common headers, redirects, size limits and timeouts.

## URL roots

The person enters (or a pairing QR supplies) one **server URL**, for example `https://example.com/pockethook`. Every address comes from it as follows.

| Kind | How the app builds the URL | Example for server URL `https://example.com/pockethook?x=1` | Routes |
|------|----------------------------|--------------------------------------------------------------|--------|
| Server URL itself | Used exactly as stored, query included | `https://example.com/pockethook?x=1` | The chat `POST` ([chat request](chat-request.md)) |
| Under the server URL path | Server URL path, a trailing `/` removed, then `/` and the route. Query and fragment are dropped | `https://example.com/pockethook/health` | `GET /health`, `GET /events`, `POST /deliveries/ack`, `POST /shortcuts/claim`, `POST /intent-jobs/status`, the question, feed, direct-message and call routes, `POST /app-pairing/redeem` |
| Bare origin | Scheme, host and port only; path, query and fragment dropped | `https://example.com/uploads` | `POST /uploads` and the files it returns, `GET /uploads/<file>` ([attachments](attachments.md)) |
| Its own absolute URL | Stored as a separate setting, used exactly as stored | `https://example.com/jobs/k3Jd...` | The polling URL and the plain health check URL |

- If your server lives under a path, also serve `/uploads` at the origin. A server paired by QR always sits at the origin ([pairing and setup](pairing-and-setup.md)).
- Route names in these docs (`/health`, `/events`) are relative to the server URL path, except `/uploads`.
- Do not rely on a query string in the server URL: only the chat `POST` keeps it.

## HTTPS and URL validation in the app

The app refuses plain `http://` for every address it sends credentials or messages to:

| Address | Rule |
|---------|------|
| Server URL | A valid URL, scheme `https`, with a host. Surrounding spaces are trimmed |
| Plain health check URL | As the server URL (only when the health check is on) |
| Polling URL | As the server URL (only when background tasks are on) |
| Pairing invitation URL | `https`, a host, no user or password, no query, no fragment, path empty or `/` |
| Health check and polling URLs received by pairing | `https`, no user or password, same host and port as the server URL, no query, no fragment |

The certificate must be one the iPhone trusts; there is no exception for self-signed certificates ([HTTPS for your server](../quickstart/https-for-your-server.md)). Only the optional Personal UI web tab may be plain `http://`; it is not part of this protocol ([Dashboard and Links](../ios/dashboard-and-links.md)).

## Authorization: bearer token

Every request to the server URL, to a route under it and to `/uploads` carries:

```
Authorization: Bearer <token>
```

The token is opaque to the app. Derive who is calling only from the token, never from a body field ([security for servers](security-for-servers.md)).

### Token rules in the app

| Rule | Value |
|------|-------|
| Length | 8 to 2,048 characters, the same when adding, editing or pairing a server |
| Allowed characters | Letters, digits, punctuation and symbols only |
| Not allowed | Spaces, tabs, line breaks, any whitespace or control character |
| Storage | The iPhone Keychain; never synced to iCloud |

The rules apply to typed and paired tokens alike. When you issue tokens:

- Use a long random URL-safe value, for example 32 random bytes in base64url without padding (43 characters), as the Mac Server does.
- Store only a hash and compare in constant time.
- Rate-limit wrong credentials per source with `429` and `Retry-After`.

### When the token is refused

In app 2.0 a `401` does not erase the saved URL or token: the message fails, the person is told, and the next request tries again. Pairing the same address again replaces the token. App 1.x, the version installed until 2.0 ships, forgets the stored token and server address on a `401`, so the person has to pair again. On both, answer `401` only for a token that opens nothing, never for a passing failure ([errors](errors.md)).

## Routes without a token

| Request | Why there is no token | Owning page |
|---------|-----------------------|-------------|
| `GET <plain health check URL>` | Optional older check, plain text | [Below](#get-plain-health-check-url) |
| `GET <polling URL>` | The key in the path is the credential | [Deliveries and durable requests](deliveries-and-durable-requests.md) |
| `POST /app-pairing/redeem` | The one-time pairing code in the body is the credential | [Pairing and setup](pairing-and-setup.md) |

`GET /health` is **not** in this list: the app sends it with the token ([capabilities and health](capabilities-and-health.md)). In one first-party case, handing a connection to an already paired device, the pairing redeem carries that device's token ([first-party features](first-party-features.md)).

### The polling URL is a credential

The app calls the polling URL with `GET` and no `Authorization` header to check whether anything is waiting. Anyone who knows it gets the answer, so:

- Put a long random key in the path, for example `https://example.com/jobs/<key>`; never in a query string (a paired polling URL with one is refused).
- Make the key different from the bearer token.
- Do not log the full path; let the person replace the key.
- Return only whether something is waiting. Answer format: [deliveries and durable requests](deliveries-and-durable-requests.md).

### GET plain health check URL

| | |
|---|---|
| **Method and path** | `GET <plain health check URL>` (an absolute URL in the server settings) |
| **Auth** | None. The app sends no `Authorization` header |
| **Capability** | None. Used only when the health check is on in the server settings |
| **When** | Connection test. Without this URL, the test posts the chat message `ping` instead |

**Request**

| Part | Value |
|------|-------|
| Headers | No PocketHook headers, no token |
| Body | None |

**Response**

| Part | Value |
|------|-------|
| Status | Any `2xx` |
| Body | Plain text `true` when up (compared lowercased and trimmed) |

**Errors**

| Answer | What the app shows |
|--------|--------------------|
| `2xx` with `false` | Test fails: the check returned `false` |
| `2xx` with other text, or empty | Test fails, naming the value |
| Non-`2xx` status | Test fails, naming the status |
| No answer in time | Test fails as a timeout |

**Example**

```sh
curl -i https://example.com/healthz
# HTTP/1.1 200 OK
# Content-Type: text/plain
#
# true
```

## Common request headers

Header names are case-insensitive. The owning page defines each header's meaning.

| Header | Value | Sent on | Owning page |
|--------|-------|---------|-------------|
| `Authorization` | `Bearer <token>` | Every request except the three in [routes without a token](#routes-without-a-token) | This page |
| `Content-Type` | `application/json` on JSON bodies; the file's type on `POST /uploads` | Requests with a body | [Chat request](chat-request.md), [attachments](attachments.md) |
| `Accept` | `application/json` | `GET /health`, the polling URL, the Share Extension and other JSON routes | [Capabilities and health](capabilities-and-health.md) |
| `Accept` | `text/event-stream` | `GET /events` | [Live events and activity](live-events-and-activity.md) |
| `Accept-Language` | The app's language | `GET /health` | [Capabilities and health](capabilities-and-health.md) |
| `x-pockethook-result-acks` | `1` | Every chat request, every `GET /health` and `POST /intent-jobs/status` | [Deliveries and durable requests](deliveries-and-durable-requests.md) |
| `x-pockethook-shortcut-claims` | `1` | The same requests as `x-pockethook-result-acks` | [Siri, Shortcuts, Share and origin](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-request-id` | A request id | Siri and Shortcuts requests, chat messages to `chat-requests-v1` servers, the Share Extension | [Deliveries and durable requests](deliveries-and-durable-requests.md) |
| `x-pockethook-wait` | `0` or `1` | Siri and Shortcuts requests to `intent-jobs-v1` servers, chat messages to `chat-requests-v1` servers | [Deliveries and durable requests](deliveries-and-durable-requests.md) |
| `x-pockethook-intent` | `1` | Siri and Shortcuts requests, only to `intent-jobs-v1` servers | [Siri, Shortcuts, Share and origin](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-silent` | `0` or `1` | The same requests as `x-pockethook-intent` | [Siri, Shortcuts, Share and origin](siri-shortcuts-share-and-origin.md) |
| `x-pockethook-share` | `1` | The Share Extension (without `result-acks` or `shortcut-claims`) | [Siri, Shortcuts, Share and origin](siri-shortcuts-share-and-origin.md) |
| `X-PocketHook-Voice` | `1` | Chat requests while voice mode is on, only to `chat-voice-v1` servers | [Attachments](attachments.md#voice-mode-chat-voice-v1) |
| `X-PocketHook-Chat-Activity` | `1` | `GET /events`, only to `chat-activity-v1` servers | [Live events and activity](live-events-and-activity.md) |
| `X-PocketHook-Identity-Events` | `1` | `GET /events`, only to `identity-events-v1` servers | [Live events and activity](live-events-and-activity.md#identity-topic-identity-events-v1) |
| `x-pockethook-upload-id`, `x-file-name` | Upload id; percent-encoded file name | `POST /uploads` | [Attachments](attachments.md) |

A flag is on only for the value `1`; when a header arrives twice, the first value counts (the SDK's `readPocketHookHeaders()` does this). Ignore unknown `x-pockethook-*` headers ([first-party features](first-party-features.md)).

## Redirects

The app never sends the token or a private body to a redirect target.

| Request | `301`, `302`, `303` | `307`, `308` |
|---------|---------------------|--------------|
| The chat `POST`, `GET /health` and the JSON routes under the server URL | Followed as a plain `GET` with no token, body or PocketHook headers (only `Accept` kept), only to an `https` address with a host and no user or password. Not followed for a server with a pinned end-to-end identity (first-party) | Refused |
| `POST /uploads`, video uploads and playback, `GET /events`, `POST /app-pairing/redeem` | Refused | Refused |
| `GET /uploads/<file>` with the token | Refused | Refused |
| Images and files at any other address (no token sent) | Followed normally | Followed normally |

A refused redirect fails with an error naming the target host. A page reached by a followed redirect must be readable without the token. Do not use redirects to move a server; the app has its own flow for a new address ([pairing and setup](pairing-and-setup.md)).

### When the app sends the token to a file URL

The app adds `Authorization: Bearer <token>` to a file request only when all of these hold:

- the scheme is `https` for both the file and the server URL;
- the host matches the server URL's host (letter case ignored) and the port matches (443 when none is given);
- the URL has no user or password;
- the path is exactly `/uploads/<uuid>.<ext>`, with the uuid in lowercase hex in the 8-4-4-4-12 form and the extension in lowercase letters and digits.

Any other file URL is fetched without the token ([attachments](attachments.md), [content](content.md)).

## Body limits and timeouts

### Sizes the app enforces

| Item | Limit | Owning page |
|------|-------|-------------|
| `chatInput` from the chat screen, Siri and Shortcuts | 10,000 characters (the Share Extension has no limit of its own) | [Chat request](chat-request.md) |
| Reply text kept whole | 10,000 characters; longer text is cut. Carousels, forms, dashboards and HTML are not cut by this rule | [Reply items](reply-items.md) |
| `GET /health` JSON body | 65,536 bytes; a larger one is ignored | [Capabilities and health](capabilities-and-health.md) |
| `POST /app-pairing/redeem` answer | 16,384 bytes | [Pairing and setup](pairing-and-setup.md) |
| `sessionId` | Must be a UUID | [Chat request](chat-request.md) |

Cap request bodies on the server and answer `413` above the cap. The Mac Server caps ordinary routes at 256 KiB; upload sizes are in [attachments](attachments.md).

### Timeouts the app uses

Two values can be changed in the server settings, under Network:

| Setting | Default | Range | Applies to |
|---------|---------|-------|------------|
| Request Timeout | 60 s | 1 to 600 s | The chat `POST`, the polling URL, the plain health check URL during a connection test |
| Resource Timeout | 60 s | 30 to 600 s | No request uses it |

Fixed timeouts:

| Request | Timeout |
|---------|---------|
| `GET /health` | 5 s |
| `POST /intent-jobs/status` | 5 s |
| `POST /deliveries/ack`, `POST /shortcuts/claim` | 10 s |
| Siri or Shortcuts request, first send (`x-pockethook-wait: 0`) | 10 s |
| Siri or Shortcuts request, waiting (`x-pockethook-wait: 1`) | 24 s; then the request stays queued and the app checks its status later |
| Chat message that waits on a `chat-requests-v1` server | 40 s |
| Answer to a question | 90 s |
| `POST /app-pairing/redeem` | 20 s |
| `POST /uploads` (not video) | 60 s |
| `GET /uploads/<file>` with the token | 30 s |

Work longer than the timeout should be accepted and delivered later ([deliveries and durable requests](deliveries-and-durable-requests.md)).

### Caching

The app sends no cookies and keeps no HTTP cache for these requests. Still send `Cache-Control: no-store` on answers with private content.

## Related pages

- [Protocol overview](overview.md)
- [Conventions and versioning](../reference/conventions-and-versioning.md)
- [Glossary](../reference/glossary.md)

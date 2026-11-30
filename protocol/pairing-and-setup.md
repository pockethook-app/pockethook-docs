---
title: Pairing, manual setup and moving to a new address
audience: server implementer, Mac Server owner, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0 for the pairing helpers
status: stable
---

# Pairing, manual setup and moving to a new address

The iPhone app connects to a server by **pairing** (scan a QR, redeem its one-time code) or by **manual setup** (type the URL and a token). **Moving to a new address** (`relocate-v1`) sends a paired device to a new HTTPS root, keeping its token, chats and settings.

## Pairing flow

1. The server creates a one-time code and shows the pairing QR (how, and for whom, is its choice).
2. The person scans it (camera, Photos or Files; [servers and settings](../ios/servers-and-settings.md)). An invalid QR shows "not a valid PocketHook server QR" and sends nothing.
3. The app redeems the code (below); the server answers `200` or a refusal.
4. The app [checks the configuration](#checks-the-app-makes-on-the-configuration). On failure it discards it; the code is spent, so a new QR is needed.
5. The app saves the token in the Keychain and the addresses in settings. A failed save can be retried without a new code.

Afterwards the app chats with `serverURL`, asks `<serverURL>health` with the token ([capabilities and health](capabilities-and-health.md)), polls `pollingURL` without one, and sends `fetchMessage` when work is waiting ([deliveries and durable requests](deliveries-and-durable-requests.md)).

## Pairing QR payload

The QR text is one JSON object, at most 4,096 bytes of UTF-8. Unknown keys are ignored. It never carries a token.

```json
{"code":"Zk3v0h2Qm8yP1bXc7nRt5wLa9sDe4fGh6jKu2oIp0qE","serverURL":"https://example.com/","type":"pockethook-pairing","version":1}
```

| Field | Type | Rule the app applies |
|-------|------|----------------------|
| `type` | string | Exactly `pockethook-pairing` |
| `version` | number | Exactly `1` |
| `code` | string | Exactly 43 characters of `A-Z a-z 0-9 - _` (32 random bytes in base64url, no padding) |
| `serverURL` | string | `https`, a host, no user or password, path empty or `/`, no query, no fragment |
| `e2eFingerprint` | string, optional | 64 lowercase hexadecimal characters. First-party ([first-party features](first-party-features.md)); leave it out |

Write `serverURL` as `https://host/` or `https://host:port/`, host lowercase; the redeem answer must repeat it exactly. Show the code only to the person pairing and keep it out of logs.

SDK: `pairingQR()` writes this text (never with `e2eFingerprint`) and `parsePairingQR()` reads it as the app does ([state, stores and pairing](../sdk/state-stores-and-pairing.md)).

## POST /app-pairing/redeem

**Method and path:** `POST <serverURL>app-pairing/redeem`, under the QR's `serverURL` (always the origin root).

**Auth:** none; the code is the credential. No redirects, no caching, 20-second timeout.

**Capability:** none. Any server that shows a pairing QR must serve this route.

**Request:** `Content-Type: application/json`. The SDK refuses a body over 4,096 bytes.

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `code` | string | yes | The `code` from the QR |

**Response:** `200`, `Content-Type: application/json`, `Cache-Control: no-store` (the body holds the token). The app reads at most 16,384 bytes; a larger body fails the pairing.

| Field | Type | Required | Meaning and rule |
|-------|------|----------|------------------|
| `version` | number | yes | `1` |
| `name` | string | yes | Shown name. 1 to 80 characters |
| `serverURL` | string | yes | The QR's `serverURL`, written identically |
| `authToken` | string | yes | This installation's bearer token: 8 to 2,048 characters, no whitespace or control characters. SDK: 8 to 1,000 visible ASCII. [Token rules](transport-and-auth.md#token-rules-in-the-app) |
| `healthCheckURL` | string | yes | Plain health check, no token, expects `true`. Usually `<serverURL>health` |
| `pollingURL` | string | yes | Background poll, no token. No query: put the key in the path, for example `<serverURL>jobs/<pollKey>` |
| `fetchMessage` | string | yes | `chatInput` that picks up waiting work. 1 to 10,000 characters. Not `ping` (SDK refuses it). SDK default `fetchPendingTasks` |
| `personalUIURL` | string | no | Page for the Dashboard tab ([dashboard tab page](dashboard-tab-page.md)). `https`, a host, no user or password; may be on another host |
| `e2eFingerprint` | string | no | Only if the QR carried one, equal to it. First-party; leave it out |

The Mac Server may add first-party fields, such as `noAssistant` ([people-only connections](first-party-features.md#people-only-connections)); leave them out.

**Errors:** see [Refusals](#refusals).

**Example:**

```sh
curl -sS https://example.com/app-pairing/redeem \
  -H 'Content-Type: application/json' \
  -d '{"code":"Zk3v0h2Qm8yP1bXc7nRt5wLa9sDe4fGh6jKu2oIp0qE"}'
```

```json
{
  "version": 1,
  "name": "Home",
  "serverURL": "https://example.com/",
  "authToken": "c2VjcmV0LXRva2VuLWV4YW1wbGU",
  "healthCheckURL": "https://example.com/health",
  "pollingURL": "https://example.com/jobs/Qp7xVb2kLm",
  "fetchMessage": "fetchPendingTasks",
  "personalUIURL": "https://example.com/dashboard"
}
```

## Checks the app makes on the configuration

Beyond the limits in the table above, the app discards the whole answer if:

- `serverURL` differs from the QR's as text: `https://example.com` and `https://example.com/` do not match. Build both from the same root.
- `healthCheckURL` or `pollingURL` is not `https`, has a user or password, a query or fragment, or is on a different host or port than `serverURL`. An explicit `:443` on one and no port on the other counts as different.
- `e2eFingerprint` in the answer differs from the QR's (both absent is equal).

The SDK's `pairedServerSettings()` and `redeemResponse()` apply all these checks before sending.

## Refusals

A refusal is a flat JSON object, not the [errors](errors.md) envelope: `{"error": "<text for the person>"}`, with `Cache-Control: no-store`. The app goes by the status code.

| Status | Body | When | What the person sees |
|--------|------|------|----------------------|
| `400` | `{"error"}` | The body is not a JSON object with a `code` string | "Could not connect to this server" |
| `410` | `{"error"}` | Code unknown, expired, used, or wrongly shaped (so a guesser learns nothing) | The QR has expired or was already used; generate another one on the server |
| `409` | `{"code": "PAIRING_APPROVAL_REQUIRED", "error"}` | Must be approved from an already paired device | Approve the QR on another paired device, then try again with the same QR |
| `409` | `{"code": "PAIRING_LOCAL_RECOVERY", "error"}` | No paired device left to approve | Ask for a recovery QR, made on the server itself |
| `429` | `{"error"}` | Too many attempts (counting is the server's choice) | "Could not connect to this server" |
| any other | any | For example `403` when the person no longer has access | "Could not connect to this server" |

Any `409` that is not a flat JSON object of strings, at most 16,384 bytes, with one of those two `code` values is "could not connect". Approval and recovery are optional; the SDK builds neither.

## Code lifetime

The app enforces no lifetime; it only reacts to `410`. Make every code single use.

- SDK: `createPairingCode()` defaults to 10 minutes and accepts 1 millisecond to 30 days.
- Mac Server: see [setup and pairing](../mac-server/setup-and-pairing.md).

## Manual setup

Added by hand in the app's server settings ([servers and settings](../ios/servers-and-settings.md)).

| Field | Required | Rule |
|-------|----------|------|
| Server URL | yes | `https` with a host. May have a path: the chat `POST` goes to this URL exactly as typed ([transport and auth](transport-and-auth.md)) |
| Authentication Token | yes | Stored in the Keychain. See [token rules](transport-and-auth.md#token-rules-in-the-app) |
| Health Check (toggle) and Health check URL | no | When on: `https` with a host |
| Background Tasks (toggle) | no | When on: Polling URL (`https` with a host), Check Interval (5, 15 or 30 minutes, 1 or 2 hours; default 15 minutes) and Fetch Message (default `fetchPendingTasks`). Needs notification permission; iOS decides the exact timing |
| Dashboard page | no | Set in Dashboard settings ([dashboard and links](../ios/dashboard-and-links.md)) |

"Test Connection":

- **Health check on, with a URL:** `GET` it without a token. Passes on 2xx with a body that, trimmed and lowercased, is `true`; `false`, an empty body or another status is a warning ([format](transport-and-auth.md#get-plain-health-check-url)).
- **Otherwise:** sends chat `ping` with a new random `sessionId` and the token; any successful answer passes ([chat request](chat-request.md)). Answer `ping` fast, with no side effects.

Manual setup gives no end-to-end encryption (needs a pairing QR fingerprint), no derived addresses (each URL is typed), and no server-issued per-device token, so revoking one device depends on the server handing out one token per device.

## Moving to a new address (relocate-v1)

A server advertising `relocate-v1` in `/health` ([capabilities and health](capabilities-and-health.md)) can move one paired device to a new HTTPS root.

1. The server issues a one-use code for one device and one new root, and shows the relocation QR.
2. The person scans it with «Move a server to a new address» (or anywhere a pairing QR is accepted). The app tries `POST /pairing/relocate` on each saved server advertising `relocate-v1`, at its **current** address, with its token.
3. The server owning the code answers `200` with the new root. The app asks the person to confirm which server moves; a later scan of the same QR reuses that answer.
4. The app sends `GET <new root>health` with the token (15-second timeout). Only a 2xx saves the new root; otherwise the server stays where it was.
5. Health check, polling and Dashboard addresses on the old host and port take the new scheme, host and port, keeping paths; other hosts are unchanged.

The token reaches the new address only after the current one answers `200`. No redirects are followed.

### Relocation QR payload

At most 4,096 bytes of UTF-8. No token.

```json
{"code":"Hq4mT8vB1nXz6cWk3sLp9dRf2gJy5aEu7oNi0tYb4wQ","serverURL":"https://new.example.com/","type":"pockethook-relocate","version":1}
```

| Field | Type | Rule the app applies |
|-------|------|----------------------|
| `type` | string | Exactly `pockethook-relocate` |
| `version` | number | Exactly `1` |
| `code` | string | Exactly 43 characters of `A-Z a-z 0-9 - _` |
| `serverURL` | string | The new root: `https`, a host, no user or password, path empty or `/`, no query, no fragment |
| `e2eFingerprint` | string, optional | 64 lowercase hexadecimal characters; first-party, leave it out |

### POST /pairing/relocate

**Method and path:** `POST <current server URL>/pairing/relocate`, under the server URL the device has saved now ([URL roots](transport-and-auth.md#url-roots)).

**Auth:** `Authorization: Bearer <token>` of the device being moved.

**Capability:** `relocate-v1`.

**Request:** `Content-Type: application/json`, `Accept: application/json`, `Accept-Language`; 15-second timeout. The Mac Server refuses a body over 4,096 bytes.

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `code` | string | yes | The `code` from the relocation QR |

**Response:** `200`, `Content-Type: application/json`, `Cache-Control: no-store`, at most 16,384 bytes. A larger or unreadable body counts as "not this server's code".

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `serverURL` | string | yes | The new root. Must match the QR's scheme, host, port and path (case-insensitive scheme and host, missing port = 443, empty path = `/`), or the code counts as not this server's |
| `e2eFingerprint` | string | no | First-party; leave it out |

**Errors:** the usual envelope `{"error": {"code", "message"}}` ([errors](errors.md)).

| Status | `code` | When | What the app does |
|--------|--------|------|-------------------|
| `400` | `BAD_REQUEST` | Not a JSON object with a `code` string | Unreachable |
| `401` | any | Token refused | Unreachable |
| `403` | any (Mac Server: `ACCESS_EXPIRED` when access has ended) | Refuses to move this device | Shows `message` or a generic refusal |
| `404` | `NOT_FOUND` | Unknown or expired code, another device's code, or the new route is gone (one answer for all) | Asks the next saved server |
| `409` | `ALREADY_USED` | Confirmed by this device and the repeat window is over | Already used (any `409`) |
| `410` | any | Expired (the Mac Server sends `404` instead) | Expired |
| `429` | any | Too many attempts | Unreachable |
| any other | any | | Unreachable |

**Example:**

```sh
curl -sS https://example.com/pairing/relocate \
  -H 'Authorization: Bearer c2VjcmV0LXRva2VuLWV4YW1wbGU' \
  -H 'Content-Type: application/json' \
  -d '{"code":"Hq4mT8vB1nXz6cWk3sLp9dRf2gJy5aEu7oNi0tYb4wQ"}'
```

```json
{"serverURL":"https://new.example.com/"}
```

### Rules

- One code, one device; another device's token gets `404`.
- The code lives 10 minutes; a repeat within them gets the same `200` and changes nothing. After a confirmed code's 10 minutes: `409 ALREADY_USED`.
- The move completes on the server when the device's first authenticated request arrives through the new address, within 7 days of confirming; otherwise it stays put until a new code. The app keeps a confirmed move, so a cancel never strands the device.
- The old address keeps working with the same token.
- Keep the same derived paths on the new address (for example `<root>health`, `<root>jobs/<pollKey>`); the app rebases them.
- A newer code for the same device should replace the open one. Mac Server: [moving devices to a new address](../mac-server/setup-and-pairing.md#moving-devices-to-a-new-address).
- The SDK has nothing for `relocate-v1`; build the code store, route and "seen at the new address" step yourself.

## Security notes

Treat codes as credentials: 32 random bytes, single use, short-lived, stored hashed, never logged. Limit failed attempts per source (numbers are yours). Issue a separate token and polling key per device so each can be revoked alone. More in [security for servers](security-for-servers.md).

## Related pages

[SDK pairing helpers](../sdk/state-stores-and-pairing.md) · [Mac Server pairing](../mac-server/setup-and-pairing.md) · [Glossary](../reference/glossary.md)

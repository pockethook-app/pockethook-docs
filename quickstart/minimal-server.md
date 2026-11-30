---
title: "Quick start: a minimal server"
audience: server implementer, AI agent
applies_to: "iPhone app 2.0; SDK 0.5.0"
status: stable
---

# Quick start: a minimal server

The smallest server the app works with: a token check, chat replies (including `ping` and the fetch message) and `GET /health` with no capabilities. Everything else is switched on with [capabilities](../protocol/capabilities-and-health.md).

## What you need

- **HTTPS with a certificate the iPhone trusts.** The app refuses `http://` and self-signed certificates; a local `http://localhost` server is only for curl. See [HTTPS for your server](https-for-your-server.md).
- **A token you choose**, sent as `Authorization: Bearer <token>`. Setup refuses one shorter than 8 characters; use a long random string (`openssl rand -hex 32`).
- **A runtime.** The examples use Node.js 18+ or Bun; any language works.

The server URL may include a path: for `https://example.com/pockethook` the app POSTs there and asks `https://example.com/pockethook/health`.

## The two endpoints

### POST the server URL (a chat message)

**Method and path:** `POST <server URL>`

**Auth:** `Authorization: Bearer <token>`. Answer `401` if it is missing or wrong, and for nothing else (see [The 401 rule](#the-401-rule-and-the-error-envelope)).

**Capability:** none. Required.

**Request headers** on every chat message (the Share Extension sends its own set, without the two `x-pockethook-*` flags):

| Header | Value |
|--------|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer <token>` |
| `x-pockethook-result-acks` | `1` |
| `x-pockethook-shortcut-claims` | `1` |

**Request body:** a JSON array with one object.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sessionId` | string | yes | UUID of the conversation, uppercase hex from the app; compare case-insensitively. |
| `action` | string | yes | Always `"sendMessage"`. Do not reject other values. |
| `chatInput` | string | yes | The message. Never empty. Up to 10,000 characters from the chat screen, Siri and the Shortcuts app; no limit from the Share Extension. |
| `origin` | string | no | Present only when the person did not type or dictate the words: `button`, `option`, `link`, `shortcut` or `share`. |

Other headers, attachments and mentions: [The chat request](../protocol/chat-request.md).

**Response:** `200` with `Content-Type: application/json` and a JSON array of reply items, run in order.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `msg` | string | yes | Text shown in the conversation. May be empty. Can carry buttons and markers ([Content](../protocol/content.md)). |
| `shortcut` | string | no | Name of an iOS Shortcut the app runs. |
| `data` | object or array | no | Input for that Shortcut, which receives `{"data": ...}`; from the second Shortcut of a reply on, also `previousResult`, the app's launch record of the Shortcut before it ([Shortcut chaining](../protocol/reply-items.md#shortcut-chaining-shortcutactionid-data-and-previousresult)). |
| `url` | string | no | An `https` link or an app deep link. One the app does not accept is dropped silently. |

All item fields and tolerated envelopes: [Reply items](../protocol/reply-items.md).

**Errors:** `400` for a body that is not a PocketHook request, `401` for a missing or wrong token, other `4xx` or `5xx` with the [error envelope](#the-401-rule-and-the-error-envelope).

**Example:**

```bash
curl -i https://example.com/ \
  -H "Authorization: Bearer $POCKETHOOK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"sessionId":"550E8400-E29B-41D4-A716-446655440000","action":"sendMessage","chatInput":"Hello"}]'
```

```json
[{ "msg": "Hello. Your message had 5 characters." }]
```

### GET /health

**Method and path:** `GET <server URL>/health` (any query string of the server URL is dropped).

**Auth:** none required. The app sends its token when it reads capabilities; a hand-configured health check sends none. Never answer `401` here.

**Capability:** none. Capabilities are read here; this server advertises none.

**Request headers** when reading capabilities: `Authorization: Bearer <token>`, `Accept: application/json`, `Accept-Language`, `x-pockethook-result-acks: 1`, `x-pockethook-shortcut-claims: 1`. Timeout: 5 seconds.

**Request body:** none.

**Response:** `200` with `Content-Type: text/plain; charset=utf-8`.

| Part | Value | Description |
|------|-------|-------------|
| Header `X-PocketHook-Capabilities` | empty | Comma-separated capability names. Empty means none. |
| Body | `true` | The hand-configured health check passes only when the trimmed, lowercased body is `true`. |

**Errors:** none to send. Without `/health`, a `404`, `405` or other `4xx` except `408` and `429` means no capabilities; a `5xx` or timeout makes the app keep what it knew and ask later. The JSON form with server status: [Capabilities and health](../protocol/capabilities-and-health.md).

**Example:**

```bash
curl -i https://example.com/health
```

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
X-PocketHook-Capabilities:

true
```

## Replies are whole

The app never streams: it shows a typing indicator and the whole reply appears when your response arrives. It waits up to the server's Request Timeout (60 seconds by default, 1 to 600). A timed-out message is not resent automatically. For longer work, see [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

## Handle `ping` and the fetch message

The app sends these as ordinary chat requests:

| `chatInput` | When | What to answer |
|-------------|------|----------------|
| `ping` | The connection test, when no separate health check URL is configured. Fresh `sessionId`. | Any valid reply, for example `[{"msg":"pong"}]`. It looks like a person typing "ping", so keep it free of side effects. |
| `fetchPendingTasks` | Pickup of pending results, only when the person turned on background tasks for this server (off by default). The text can be changed in the server's settings. Current `sessionId`. | `[{"msg":"false"}]` when nothing waits. The app shows nothing for an item whose `msg` is `false` or empty. |

## The 401 rule and the error envelope

A `401` means the token is wrong: the message fails with an authentication error, is not retried, and the saved address and token are kept. So answer `401` only for a missing or wrong token:

| Situation | Status |
|-----------|--------|
| Body is not a PocketHook request | `400` with code `BAD_REQUEST` |
| Token is right, but this person may not do this | `403` |
| Unknown path or method | `404` or `405` |
| Backend down or overloaded for a moment | `5xx` (the message fails; the person can resend it) |

Every error body uses one envelope, both fields non-empty strings:

```json
{ "error": { "code": "BAD_REQUEST", "message": "Expected [{sessionId, action, chatInput}]" } }
```

Write `message` for the person: some routes show it (for example direct messages, and a `403` with code `LOCAL_ONLY_ROUTE`). A JSON object with an `error` object at its root is an error even with status `200`. Full table: [Errors](../protocol/errors.md).

## Without the SDK: plain Node.js

No dependencies. Save as `server.mjs`, run `POCKETHOOK_TOKEN=... node server.mjs`, and put it behind an HTTPS proxy or tunnel.

```js
import { createServer } from "node:http";
import { timingSafeEqual } from "node:crypto";

const TOKEN = process.env.POCKETHOOK_TOKEN;
if (!TOKEN) throw new Error("Set POCKETHOOK_TOKEN");
const FETCH_MESSAGE = "fetchPendingTasks"; // change it if you changed it in the app
const MAX_BODY_BYTES = 1_000_000;
const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

function tokenMatches(header) {
  if (typeof header !== "string" || header.slice(0, 7).toLowerCase() !== "bearer ") return false;
  const given = Buffer.from(header.slice(7).trim()), expected = Buffer.from(TOKEN);
  return given.length === expected.length && timingSafeEqual(given, expected);
}

function send(res, status, body) {
  res.writeHead(status, { "Content-Type": "application/json" });
  res.end(JSON.stringify(body));
}
const fail = (res, status, code, message) => send(res, status, { error: { code, message } });

// The first object of the body, or null when it is not a PocketHook request.
function readChatRequest(raw) {
  let item;
  try { item = JSON.parse(raw); } catch { return null; }
  if (Array.isArray(item)) item = item[0];
  if (!item || typeof item !== "object") return null;
  if (typeof item.sessionId !== "string" || !UUID.test(item.sessionId)) return null;
  if (typeof item.chatInput !== "string" || item.chatInput.length === 0) return null;
  return item;
}

function reply({ chatInput }) {
  if (chatInput === "ping") return [{ msg: "pong" }];
  if (chatInput === FETCH_MESSAGE) return [{ msg: "false" }];
  return [{ msg: `Hello. Your message had ${[...chatInput].length} characters.` }];
}

createServer((req, res) => {
  const { pathname } = new URL(req.url, "http://localhost");
  if (req.method === "GET" && pathname === "/health") { // plain "true", no capabilities, never 401
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8", "X-PocketHook-Capabilities": "" });
    return res.end("true");
  }
  if (pathname !== "/") return fail(res, 404, "NOT_FOUND", "Not found");
  if (req.method !== "POST") return fail(res, 405, "METHOD_NOT_ALLOWED", "Use POST");
  if (!tokenMatches(req.headers.authorization)) return fail(res, 401, "UNAUTHORIZED", "Invalid token");

  const chunks = [];
  let size = 0;
  req.on("data", (chunk) => { size += chunk.length; if (size <= MAX_BODY_BYTES) chunks.push(chunk); });
  req.on("end", () => {
    if (size > MAX_BODY_BYTES) return fail(res, 413, "PAYLOAD_TOO_LARGE", "Body too large");
    const request = readChatRequest(Buffer.concat(chunks).toString("utf8"));
    if (!request) return fail(res, 400, "BAD_REQUEST", "Expected [{sessionId, action, chatInput}]");
    send(res, 200, reply(request));
  });
}).listen(Number(process.env.PORT ?? 3000));
```

It does not echo the person's words, which could carry buttons and markers ([Content](../protocol/content.md)).

### Test it with curl

Run the two endpoint examples above against `http://localhost:3000`, then:

```bash
AUTH="Authorization: Bearer $POCKETHOOK_TOKEN"; CT="Content-Type: application/json"
REQ='[{"sessionId":"6F9619FF-8B86-D011-B42D-00C04FC964FF","action":"sendMessage","chatInput":"ping"}]'
curl -s localhost:3000/ -H "$AUTH" -H "$CT" -d "$REQ"                          # 200 [{"msg":"pong"}]
curl -s localhost:3000/ -H "$AUTH" -H "$CT" -d "${REQ/ping/fetchPendingTasks}" # 200 [{"msg":"false"}]
curl -i localhost:3000/ -H "Authorization: Bearer wrong-token" -H "$CT" -d "$REQ"  # 401 UNAUTHORIZED
curl -i localhost:3000/ -H "$AUTH" -H "$CT" -d '{"hello":"world"}'             # 400 BAD_REQUEST
```

All checks a server should pass: [Conformance checklist](conformance-checklist.md).

## Any service that can receive a POST and return JSON

An automation tool, serverless function or webhook service works if it receives the POST above over HTTPS, checks the token, and answers with JSON within the request timeout. Without capabilities you get text, several items in order, Shortcuts with `data`, `url` links, buttons and markers, and Siri and the Shortcuts app as ordinary chat requests. Envelopes the app tolerates (a single object, `{"output": ...}`, `msg` inside `data`) are in [Reply items](../protocol/reply-items.md#tolerated-envelopes). Without `GET /health`, leave the health check URL empty so the test uses `ping`. Every other feature needs a capability and the behaviour it promises: [Capabilities and health](../protocol/capabilities-and-health.md).

## With an SDK

`pockethook-sdk` is published on npm (`bun add pockethook-sdk` or `npm install pockethook-sdk`; the current version is 0.5.0): no runtime dependencies, ES module only (`import`, not `require`). Its chat surface is ten functions, unchanged since 0.1.3. The same server built with them is in [Chat basics: a full small server](../sdk/chat-basics.md#a-full-small-server); where its `parseRequest` differs from the app (UTF-16 counting, no `action` check, no `origin`) is in [Known deviations](../sdk/operations-and-known-deviations.md). When you write your own:

- Set Bun's `idleTimeout` (seconds) above your slowest reply; the default is shorter.
- On Node.js 20+, copy the web `Response` from `toResponse` to the `ServerResponse`, and cap the body size yourself.
- Compare the token in constant time (`crypto.timingSafeEqual`), not with `!==`.

Beyond those ten functions, SDK 0.5.0 has `healthResponse`, `readChatRequest` (character counting, `origin`, `InvalidRequestError`), `errorResponse`, `isPing`, `isFetchPending`, `nothingPending` and `escapeText`: [SDK](../sdk/README.md).

## Connect it in the iPhone app by hand

Add a server with its HTTPS URL and token. The connection test sends a tokenless `GET` to the health check URL if one is set (passes on `2xx` with body `true`), otherwise `ping` (passes when the reply parses). The app then reads `<server URL>/health`, finds no capabilities, and uses only messages and whole replies. Settings: [Servers and settings](../ios/servers-and-settings.md). QR pairing: [Pairing and setup](../protocol/pairing-and-setup.md).

## Next steps

- [Capabilities and health](../protocol/capabilities-and-health.md): advertise what your server supports.
- [Walkthrough](walkthrough.md): grow this server step by step.
- [Conformance checklist](conformance-checklist.md): checks before people use it.

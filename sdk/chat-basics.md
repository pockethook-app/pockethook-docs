---
title: "Chat basics"
audience: server implementer
applies_to: "SDK 0.5.0 (the chat surface of 0.1.3, unchanged); iPhone app 2.0"
status: stable
---

# Chat basics

The chat surface of `pockethook-sdk` is ten functions and five types. They came with 0.1.3, and 0.5.0 keeps all of them unchanged, edge cases included ([conventions and versioning](../reference/conventions-and-versioning.md)). The wire format is in [the chat request](../protocol/chat-request.md) and [reply items](../protocol/reply-items.md).

## Install and requirements

```bash
npm install pockethook-sdk   # or: bun add pockethook-sdk
```

| Item | Value |
|------|-------|
| Package | `pockethook-sdk` on npm |
| Module format | ES module (`"type": "module"`, an `import` export condition; Bun loads the TypeScript source directly) |
| Runtimes | Bun 1.0 or later, or Node.js 20 or later ([requirements](README.md#install-and-requirements)) |
| Dependencies | None |
| TypeScript | Optional. Declaration files are included |

Every function is synchronous and pure except `toResponse`, which creates a `Response`. Every error is a plain `Error` with a message listed here; these ten functions have no error classes or codes (`errorResponse()` and `InvalidRequestError` are in [requests, content and capabilities](requests-content-and-capabilities.md)).

## Reply builders

`text`, `shortcut` and `responses` return a `PocketHookResponse[]`; `response` returns one item.

### response

```ts
function response(options: ResponseOptions): PocketHookResponse
```

| Option | Check | Output |
|--------|-------|--------|
| `msg` | Must be present. The empty string `""` is allowed | Copied as given |
| `shortcut` | When given, must be a non-empty string | Copied as given |
| `data` | None | Copied by reference, not cloned |
| `url` | When given, checked with `validateResponseUrl` | Copied as given, not normalized |

- Other keys in `options` are dropped; keys set to `undefined` are left out (no `null` in the JSON).
- The `msg` check is for presence, not type: `undefined`, `null`, `0`, `false` and `NaN` throw, but `5` is copied. The app refuses a whole reply whose `msg` is not a string, so pass a string.
- What the app does with an empty `msg` is in [reply items](../protocol/reply-items.md).

| Throws | When |
|--------|------|
| `msg is required` | `msg` is missing or falsy and not `""` |
| `shortcut must be a non-empty string` | `shortcut` is given and is not a string, or is `""` |
| `Invalid URL: <url>`, `URL must be HTTPS, got: http:`, `URL scheme is blocked by the PocketHook app: <scheme>:` | `url` fails [validateResponseUrl](#validateresponseurl) |

```ts
response({ msg: "Done", shortcut: "Log Water", data: { glasses: 2 } });
// => { msg: "Done", shortcut: "Log Water", data: { glasses: 2 } }
```

### responses

```ts
function responses(items: ResponseOptions[]): PocketHookResponse[]
```

Calls `response` on each item, in order. The app runs their Shortcuts one after the other ([reply items](../protocol/reply-items.md)).

| Throws | When |
|--------|------|
| `At least one response is required` | `items` is an empty array |
| Any error of `response` | One of the items fails; nothing is returned |

```ts
responses([{ msg: "Starting." , shortcut: "Backup Photos" }, { msg: "Uploading." }]);
// => [{ msg: "Starting.", shortcut: "Backup Photos" }, { msg: "Uploading." }]
```

### text

```ts
function text(msg: string): PocketHookResponse[]
```

`[response({ msg })]`. Throws `msg is required` as `response`; `text("")` returns `[{ msg: "" }]`.

```ts
text("Hello from the server."); // => [{ msg: "Hello from the server." }]
```

These builders escape nothing (`escapeText()` does, in 0.5.0): text you did not write can contain lines the app reads as buttons or markers. See [content](../protocol/content.md).

### shortcut

```ts
function shortcut(
  msg: string,
  name: string,
  data?: Record<string, unknown> | Record<string, unknown>[]
): PocketHookResponse[]
```

`[response({ msg, shortcut: name, data })]`: shows `msg` and asks the app to run the Shortcut `name` with `data` as input (no `data` key when omitted). Throws as `response`. Running and permission: [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

```ts
shortcut("Playing.", "Play Playlist", { playlist: "Focus" });
// => [{ msg: "Playing.", shortcut: "Play Playlist", data: { playlist: "Focus" } }]
```

## Serializers

### toJSON

```ts
function toJSON(items: PocketHookResponse[]): string
```

`JSON.stringify(items)`, no whitespace, no checks. A `BigInt` or circular `data` throws the runtime's `TypeError`.

```ts
toJSON(text("pong")); // => '[{"msg":"pong"}]'
```

### toResponse

```ts
function toResponse(items: PocketHookResponse[], status?: number): Response
```

A Web `Response` with body `toJSON(items)`, header `Content-Type: application/json` (no charset) and `status` (default `200`). For handlers that return a `Response` (such as `Bun.serve`); on Node.js `http`, write `toJSON(items)` yourself. Throws what `toJSON` throws, and `RangeError` for a status outside 200 to 599. For success only: these functions do not build the error body `{"error":{"code":"...","message":"..."}}` ([errors](../protocol/errors.md)).

```ts
const res = toResponse(text("pong")); // status 200, body '[{"msg":"pong"}]'
```

## parseRequest

```ts
function parseRequest(body: unknown): ParsedRequest
```

Returns `{ sessionId, chatInput }`. A `string` is parsed with `JSON.parse`; a `Uint8Array` (including a Node.js `Buffer`) or `ArrayBuffer` is decoded as UTF-8 with `TextDecoder`, then parsed; anything else is taken as already parsed. Then:

1. An array: its first element is read, the rest ignored. Otherwise the value itself is read, so a bare object is accepted.
2. The element must be a non-null object.
3. `sessionId`: a string in UUID form (8-4-4-4-12 hexadecimal digits, any letter case, any version), returned as sent.
4. `chatInput`: a non-empty string (only spaces is accepted), at most 10,000 UTF-16 code units (`length`).

- `action` and `origin` are neither checked nor returned.
- The app counts 10,000 characters as a person sees them, so text heavy in emoji (2 to 8 or more units each), and long text from the Share Extension (no app limit), can be refused here.
- A string body starting with U+FEFF is refused as invalid JSON; a byte body with a UTF-8 byte order mark is accepted.
- Body size is not limited: limit it in your HTTP server.

| Throws | When |
|--------|------|
| `Invalid JSON in request body` | A string or byte body is not valid JSON (including a string that starts with a byte order mark) |
| `Request must contain at least one object` | The array is empty, or its first element (or the value) is `null`, a number, a string or a boolean |
| `sessionId must be a valid UUID` | `sessionId` is missing, not a string, or not in UUID form |
| `chatInput must be a non-empty string` | `chatInput` is missing, not a string, or `""` |
| `chatInput exceeds 10,000 character limit` | `chatInput.length` is over 10,000 |

Answer these with `400` and the [error envelope](../protocol/errors.md), never `401`. SDK 0.5.0 adds `readChatRequest`, which counts as the app does and returns `action` and `origin` ([requests, content and capabilities](requests-content-and-capabilities.md)).

```ts
parseRequest('[{"sessionId":"550E8400-E29B-41D4-A716-446655440000","action":"sendMessage","chatInput":"Hello"}]');
// => { sessionId: "550E8400-E29B-41D4-A716-446655440000", chatInput: "Hello" }
```

## extractBearerToken

```ts
function extractBearerToken(header: string | null | undefined): string | null
```

Matches `/^Bearer\s+(.+)$/i` and returns the group, trailing and inner spaces kept.

| Header | Result |
|--------|--------|
| `Bearer abc123` | `"abc123"` |
| `bearer abc123` | `"abc123"` |
| `Bearer    abc123` | `"abc123"` |
| `Bearer abc123 ` (trailing space) | `"abc123 "` |
| `Bearer a b` | `"a b"` |
| `Bearer ` (one space) | `null` |
| `Bearer` | `null` |
| `Bearerabc123` | `null` |
| `Basic YWxleDpzZWNyZXQ=` | `null` |
| `Bearer abc123` followed by a line break | `null` |
| `Bearer  ` (two spaces) | `" "` (see below) |

It also returns `null` for `null`, `undefined` and `""`. `Bearer` followed only by two or more whitespace characters returns the last one, such as `" "`; later versions keep this. The app never sends whitespace in a token ([transport and auth](../protocol/transport-and-auth.md)), so reject a whitespace-only result before comparing, as the server below does. Many HTTP stacks trim headers first, which gives `null`.

Throws nothing for a string, `null` or `undefined`; another non-empty type (such as `42`) throws `TypeError`. On a long header of spaces ending in a line break, 0.1.3 took quadratic time (0.5.0 is linear): keep your server's header size limit.

## URL checks

Both return the string unchanged when it passes and throw otherwise, using the runtime's `URL` parser.

### validateHttpsUrl

```ts
function validateHttpsUrl(url: string): string
```

Accepts an absolute `https` URL, any letter case. For server-side addresses (pairing screen, health check, webhook); the app's rules are in [transport and auth](../protocol/transport-and-auth.md).

| Throws | When |
|--------|------|
| `Invalid URL: <url>` | The `URL` parser refuses the string (a relative path, `https://` with no host) |
| `URL must be HTTPS, got: <scheme>:` | Any other scheme, for example `URL must be HTTPS, got: http:` |

```ts
validateHttpsUrl("http://example.com"); // throws "URL must be HTTPS, got: http:"
```

### validateResponseUrl

```ts
function validateResponseUrl(url: string): string
```

The check on an item's `url`. Accepts HTTPS links and custom-scheme deep links (`shortcuts://...`, `things:///...`). Schemes are compared in lower case.

| Throws | When |
|--------|------|
| `Invalid URL: <url>` | The `URL` parser refuses the string |
| `URL must be HTTPS, got: http:` | The scheme is `http` |
| `URL scheme is blocked by the PocketHook app: <scheme>:` | `tel:`, `sms:`, `facetime:`, `facetime-audio:`, `itms-services:`, `app-prefs:`, `javascript:`, `data:`, `file:` |

```ts
validateResponseUrl("tel:5550100"); // throws "URL scheme is blocked by the PocketHook app: tel:"
```

Both pass some links the app drops (the rest of the item is still shown): leading spaces (`" https://example.com"`), `https:example.com` without `//`, and, for `validateResponseUrl`, `pockethook:` links other than photo links and other apps' links that call back into PocketHook. Write `https://host/path`. Rules: [links, mentions and avatars](../protocol/links-mentions-and-avatars.md). SDK 0.5.0 adds `validateResponseUrlStrict` ([uploads, activity, links and mentions](uploads-activity-links-and-mentions.md)).

## Types

Type-only exports with fixed members; later versions never change them.

```ts
interface PocketHookRequest {
  sessionId: string;
  action: "sendMessage";
  chatInput: string;
}

interface PocketHookResponse {
  msg: string;
  shortcut?: string;
  data?: Record<string, unknown> | Record<string, unknown>[];
  url?: string;
}

interface PocketHookWrappedResponse {
  output: PocketHookResponse[];
}

interface ResponseOptions {
  msg: string;
  shortcut?: string;
  data?: Record<string, unknown> | Record<string, unknown>[];
  url?: string;
}

interface ParsedRequest {
  sessionId: string;
  chatInput: string;
}
```

`PocketHookRequest` lacks the optional `origin`; `PocketHookResponse` has only four of the item fields; `PocketHookWrappedResponse` is the envelope `[{ "output": [ ... ] }]`, which the app accepts but the builders never produce. SDK 0.5.0 adds `ChatRequestBody`, `ChatRequest`, `ReplyItem` and `DeliveryItem` instead of widening these.

## A full small server

Uses all ten functions, on Bun. The same server without the SDK, and curl tests: [minimal server](../quickstart/minimal-server.md).

### POST the server URL

**Method and path:** `POST <server URL>` (here `/`)

**Auth:** `Authorization: Bearer <token>`, read with `extractBearerToken`. `401` only for a missing or wrong token.

**Capability:** none.

**Request:** a JSON array with one object. What this server reads, through `parseRequest`:

| Field | Type | Read by this server |
|-------|------|---------------------|
| `sessionId` | string (UUID) | Checked, not used |
| `action` | string | Not read |
| `chatInput` | string | Checked and used |
| `origin` | string, optional | Not read (`parseRequest` does not return it; `readChatRequest` does) |

**Response:** `200`, `Content-Type: application/json`, a JSON array built with `text`, `shortcut`, `response` or `responses`.

| Field | Type | Written by |
|-------|------|------------|
| `msg` | string | Every builder |
| `shortcut` | string, optional | `shortcut`, `response`, `responses` |
| `data` | object or array, optional | `shortcut`, `response`, `responses` |
| `url` | string, optional | `response`, `responses` (checked with `validateResponseUrl`) |

**Errors:** `400 BAD_REQUEST` with the message of `parseRequest`; `401 UNAUTHORIZED`; `413 PAYLOAD_TOO_LARGE` for a body over this server's own limit (256 KiB, its choice); `404` and `405` for other paths and methods. Envelope and statuses: [errors](../protocol/errors.md).

**Example:**

```bash
curl https://example.com/ \
  -H "Authorization: Bearer $POCKETHOOK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"sessionId":"550E8400-E29B-41D4-A716-446655440000","action":"sendMessage","chatInput":"lights"}]'
```

```json
[{ "msg": "Turning on the lights.", "shortcut": "Lights On", "data": { "room": "Home" } }]
```

### GET /health

**Method and path:** `GET <server URL>/health`

**Auth:** the app may send `Authorization: Bearer <token>`; this server does not check it. Never answer `401` here.

**Capability:** none. This server advertises none.

**Request:** no body.

**Response:** `200`, `Content-Type: text/plain; charset=utf-8`.

| Part | Value |
|------|-------|
| Header `X-PocketHook-Capabilities` | empty |
| Body | `true` |

**Errors:** `405 METHOD_NOT_ALLOWED` for a method other than `GET`. The JSON form with capabilities and status is in [capabilities and health](../protocol/capabilities-and-health.md).

**Example:**

```bash
curl -i https://example.com/health
# 200, body "true"
```

### Code

```ts
// server.ts: bun run server.ts
import { createHash, timingSafeEqual } from "node:crypto";
import {
  extractBearerToken,
  parseRequest,
  response,
  responses,
  shortcut,
  text,
  toResponse,
  validateHttpsUrl,
} from "pockethook-sdk";

const TOKEN = process.env.POCKETHOOK_TOKEN ?? "";
if (TOKEN.length < 32) throw new Error("Set POCKETHOOK_TOKEN to a long random value");

// Checked once at start-up: a bad value stops the server instead of failing later.
const HELP_URL = validateHttpsUrl(process.env.HELP_URL ?? "https://example.com/help");

// The fetch message is "fetchPendingTasks" unless the person changed it in the app.
const FETCH_MESSAGE = "fetchPendingTasks";

const MAX_BODY_BYTES = 256 * 1024;

const digest = (value: string) => createHash("sha256").update(value).digest();
const EXPECTED = digest(TOKEN);

function authorized(req: Request): boolean {
  const token = extractBearerToken(req.headers.get("authorization"));
  // "Bearer" followed only by spaces can give " ": never a token.
  if (token === null || token.trim() === "") return false;
  return timingSafeEqual(digest(token), EXPECTED);
}

function error(status: number, code: string, message: string): Response {
  return new Response(JSON.stringify({ error: { code, message } }), {
    status,
    headers: { "Content-Type": "application/json" },
  });
}

function reply(chatInput: string) {
  const words = chatInput.trim().toLowerCase();

  if (chatInput === "ping") return text("pong"); // the app's connection test
  if (chatInput === FETCH_MESSAGE) return text("false"); // nothing waiting

  if (words === "lights") {
    return shortcut("Turning on the lights.", "Lights On", { room: "Home" });
  }
  if (words === "backup") {
    return responses([
      { msg: "Starting the backup.", shortcut: "Backup Photos" },
      { msg: "Uploading.", shortcut: "Upload Folder", data: { folder: "Home" } },
    ]);
  }
  if (words === "help") {
    return [response({ msg: "Commands: lights, backup, help.", url: HELP_URL })];
  }
  return text(`Received ${chatInput.length} characters. Send "help" for commands.`);
}

export async function handle(req: Request): Promise<Response> {
  const { pathname } = new URL(req.url);

  if (pathname === "/health") {
    if (req.method !== "GET") return error(405, "METHOD_NOT_ALLOWED", "Use GET");
    return new Response("true", {
      headers: { "Content-Type": "text/plain; charset=utf-8", "X-PocketHook-Capabilities": "" },
    });
  }
  if (pathname !== "/") return error(404, "NOT_FOUND", "No such route");
  if (req.method !== "POST") return error(405, "METHOD_NOT_ALLOWED", "Use POST");
  if (!authorized(req)) return error(401, "UNAUTHORIZED", "Invalid token");

  const body = new Uint8Array(await req.arrayBuffer());
  if (body.byteLength > MAX_BODY_BYTES) return error(413, "PAYLOAD_TOO_LARGE", "Message too large");

  let chatInput: string;
  try {
    ({ chatInput } = parseRequest(body));
  } catch (err) {
    return error(400, "BAD_REQUEST", (err as Error).message);
  }

  return toResponse(reply(chatInput));
}

Bun.serve({ port: Number(process.env.PORT ?? 3000), fetch: handle });
```

- Reading the body as bytes accepts a UTF-8 byte order mark. Also cap the body size in the HTTP server's settings.
- Comparing SHA-256 digests with `timingSafeEqual` takes constant time and gives equal lengths.
- `ping` and the fetch message are ordinary chat requests ([the chat request](../protocol/chat-request.md)); `false` means nothing waiting ([deliveries and durable requests](../protocol/deliveries-and-durable-requests.md)).
- The app needs HTTPS with a trusted certificate ([HTTPS for your server](../quickstart/https-for-your-server.md)); then run the [conformance checklist](../quickstart/conformance-checklist.md).

## Related pages

- [SDK overview](README.md)
- [Requests, content and capabilities](requests-content-and-capabilities.md), SDK 0.5.0
- [Minimal server](../quickstart/minimal-server.md)

---
title: "Running an SDK server and known deviations (SDK 0.5.0)"
audience: server implementer
applies_to: "SDK 0.5.0; iPhone app 2.0"
status: stable
---

# Running an SDK server and known deviations

> This page describes `pockethook-sdk` 0.5.0. See [Conventions and versioning](../reference/conventions-and-versioning.md).

## Timeouts and proxies

| What stays open | How long | Specified in |
|-----------------|----------|--------------|
| Held chat request (unless `x-pockethook-wait: 0`) | Up to 25 s (`CHAT_REQUEST_WAIT_MS`), then `202`. The app allows 40 s. | [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md) |
| Held Siri or Shortcuts request (only with `x-pockethook-wait: 1`) | Up to 20 s (`INTENT_WAIT_MS`). The app allows 24 s. | [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md) |
| Held feed post (`x-pockethook-wait: 1`) | Up to 25 s (`FEED_TURN_WAIT_MS`), then `202` while the turn runs. | [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md) |
| Live channel, `GET /events` | Heartbeat every 15 s; `heartbeatMs` at most 40,000 (the app cuts a channel silent for 45 s). Ended after 55 minutes or 3,500,000 bytes (app limit: one hour or 4 MiB). | [Live events and activity](../protocol/live-events-and-activity.md) |

Every idle timeout (your HTTP server, proxies, tunnels, load balancers) must exceed the longest hold and the heartbeat. Bun's default is shorter:

```ts
Bun.serve({ port: 3000, idleTimeout: 60, fetch: handler });
```

`eventHub()` and `liveHub()` send `Content-Type: text/event-stream`, `Cache-Control: no-store` and `X-Accel-Buffering: no`; a proxy must not buffer, cache or compress the stream. See [HTTPS for your server](../quickstart/https-for-your-server.md#proxy-settings-that-matter).

The SDK's timers use `unref`; do the same for yours (for example `callRegistry().sweep()`).

## Background work and waitUntil

Work that outlives the response is yours to keep alive:

- **Chat requests** (`chat-requests-v1`, `intent-jobs-v1`): after `claimRequest()`, write the reply later with `respondToRequest()` or `finishRequest()`. Run the work once.
- **Feed turns** (`feed-v1`): `serveFeed()` calls `onAddressed` once per new turn without awaiting it. Return the work's promise, never `void work(...)`. A throw or rejection ends the turn as `failed` and is reported to `onError`. Take the turn with `claimThreadTurn()`, end it with `settleThreadTurn()`; the first end wins.
- **Serverless**: pass the promise to the platform's `waitUntil` (`serveFeed()` takes a `waitUntil` option).

See [Deliveries, questions and shortcuts](deliveries-questions-and-shortcuts.md) and [Feed, direct messages and calls](feed-direct-and-calls.md).

## Recovery after a restart

State that must survive lives in your `Store` and `BlobStore`. `memoryStore()`, `memoryBlobStore()` and `memoryAppendBlobStore()` lose everything on restart, paired devices included: tests only.

At startup:

| Function | Returns | What to do |
|----------|---------|------------|
| `unfinishedRequests(store)` | Every chat, Siri, Shortcuts and Share request still `pending` or `running`, all owners, oldest first | Run `pending` ones. Finish `running` ones with an outcome-unknown reply; never run them twice. |
| `unfinishedThreadTurns(store)` | Every feed turn still waiting or running, oldest first | Run waiting ones; end running ones with an outcome-unknown reply. End a `stopRequested` turn (post or thread deleted); `settleThreadTurn()` posts nothing. |

Not kept across a restart:

- **Calls** (`chat-duplex-v1`) live in one process's memory. A restart ends them; the app does not reconnect. `callRegistry().closeAll()` ends them cleanly.
- **Live channels** (`GET /events`) hold no state; the app keeps polling.

## Multiple processes

| Helper | Scope | With several processes |
|--------|-------|------------------------|
| `eventHub()`, `liveHub()` | This process's live channels. Defaults: at most 4 per owner (`429`) and 16 in all (`503`), both with `Retry-After: 30`. | Notices reach only this process's channels. Call `changed()` or `notify()` in every process, or rely on polling (every 120 s while a channel is healthy). |
| `callRegistry()` | This process's calls. Defaults: at most 8 open, 1 per owner (a second call gets `409`). | A call's later requests must reach the process holding it. Run calls in one process. |

Everything else goes through the `Store`. Processes can share one store if the adapter keeps its conditional writes atomic across processes. `checkStore(store)` tests an adapter. Repeated lost writes on one key throw `StoreConflictError` (retryable). See [State, stores, access and pairing](state-stores-and-pairing.md).

## Same server URL everywhere

The app compares addresses as text. The pairing QR, the `POST /app-pairing/redeem` answer and every address in it must be written identically, or the app sees different servers.

- Build the QR with `pairingQR(serverURL, code)` and the answer with `pairedServerSettings({ serverURL, ... })` from the same value. Both use `pairingRootUrl()`, which writes `https://host/` or `https://host:port/` with a lowercase host.
- A QR-paired server lives at the root of its origin: HTTPS, a host, no user, path `/` only, no query or fragment. `pairingRootUrl()` is stricter than the app: the host must be an ASCII DNS name (internationalised names in `xn--` form) or IPv4 address; the port 1 to 65,535 without leading zeros, kept as written (`:443` included).

See [Pairing](../protocol/pairing-and-setup.md). HTTPS with a trusted certificate is required: [HTTPS for your server](../quickstart/https-for-your-server.md).

## Where the SDK is stricter than the app

Where the SDK and the app can disagree, the SDK is strict: what passes the SDK the app accepts, but some input the app accepts is refused.

### Links

- A link must also parse with the runtime's `URL` parser.
- Non-ASCII hosts are mapped by the runtime; only labels are checked.
- A button `http` or `https` link without a host is refused (`validateButtonUrl()`).
- `validateResponseUrl()` (used by `response()` and `responses()`) keeps the 0.1.3 check; `validateResponseUrlStrict()` also refuses links the app drops or never opens.

See [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md) and [Reply items](../protocol/reply-items.md).

### Request size

- `readChatRequest()` counts `chatInput` in grapheme clusters (10,000 by default, `maxGraphemes`) and also caps it in UTF-16 units (`maxLength`, default 16 times the character limit). The app counts characters only.
- The Share Extension has no length limit; for `x-pockethook-share: 1` pass a larger limit, e.g. `readChatRequest(body, share ? { maxGraphemes: 200_000 } : undefined)`.
- `parseRequest()` (0.1.3) counts its 10,000 limit in UTF-16 units.
- Receipts and the request status route answer `400` for an oversized body.

See [The chat request](../protocol/chat-request.md).

### contentKind edge cases

`contentKind()` finds Markdown markers as whole characters. Unlike the app, it does not find a marker glued to a prepended mark, spacing mark or joiner in a one-line reply. See [Content](../protocol/content.md).

### Equivalent spellings

The SDK treats only these as equal to an ASCII character:

| Character | Read as |
|-----------|---------|
| U+1FEF | a backtick (three open a code fence) |
| U+212A | `K` |
| U+037E | `;` |

Ids in activity snapshots are compared by canonical equivalence, as in the app.

### Reply extras

- A recalled message needs `by` (optional in the app).
- Dates are written in UTC without fractions.

### Components

See [Components](../protocol/components.md) and [Dashboard components](../protocol/components-dashboard.md).

- Links: `https://`, ASCII host, URL characters only, well-formed escapes, at most one `#`.
- Dates: real calendar dates from year 1600, as `YYYY-MM-DDThh:mm:ss[.fraction](Z|±hh:mm)` (no hour 24).
- Table number cells: plain decimals (`-12.5`, `1e3`); no `+1`, `.5` or hexadecimal.
- Time zones: `UTC`, `GMT` or an IANA name the runtime lists, in its exact case.
- Unknown keys are refused unless `{ unknownKeys: "keep" }` is passed. `null` never stands for an absent field.
- Keys for features the SDK does not build (carousel version 2 tap image, protected photos, protected HTML resources in a dashboard) are always refused.
- A `multiple` form field needs `minimum >= 0` and `maximum >= 1`.
- Captions may not open a code fence or contain a component fence.

The app itself is looser: it accepts any port, characters it percent-encodes, hour 24 in dates, `+1`, `.5` and hexadecimal in number cells, any time zone the system knows, and a `multiple` field with a negative `minimum` or a `maximum` of 0. Keep to the SDK's rules: the app's looser checks are not part of the contract.

## App features the SDK does not cover

Where the SDK serves a related route, it keeps the app from offering the missing part.

| Not covered | Notes |
|-------------|-------|
| Moving a paired device to another address (`relocate-v1`) | `Capability.Relocate` exists, no helper. [Pairing](../protocol/pairing-and-setup.md) |
| Late-delivery labels | [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md) |
| Carousel version 2, protected photos and HTML resources in replies | Keys refused by the validators. Carousel version 2 is public contract; the validators accept version 1 only. [Components](../protocol/components.md) |
| Components inside thread posts | [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md) |
| Saving a conversation before the app clears the chat (`chat-closing-v1`) | [Live events and activity](../protocol/live-events-and-activity.md) |
| Live notice of a changed server name or picture (`identity-events-v1`) | A public capability with no SDK helper: `liveHub().notify()` accepts only `deliveries`, `feed` and `direct`, so send the `identity` topic from your own event stream. [Live events and activity](../protocol/live-events-and-activity.md) |
| Feed optional groups (first-party): scheduled tasks in threads, thread memory, coordination between threads | `GET /feed/prefs` always sends `FEED_FEATURES` (`threads`, `ignore`, `people`, `delete`, `deletePosts`, `peopleOnly`, `search`, `titles`), so the app hides the rest. [Feed: reading](../protocol/feed-reading.md) |
| Threads whose readers are fixed when made | The SDK makes them private. [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md) |
| Direct messages as memory | Never give a direct message to a model, a memory or a log. [Direct messages](../protocol/direct-messages.md) |
| Speech recognition and synthesis | For `chat-voice-v1` and calls; the SDK handles the wire and PCM16 audio. [Calls](../protocol/calls.md) |
| Decoding and resizing pictures and videos | [Attachments](../protocol/attachments.md) |
| Judging a natural-language yes or no | [Questions](../protocol/questions.md) |
| Throttling redeem attempts | Only the `429` answer shape exists. [Pairing](../protocol/pairing-and-setup.md) |
| A persistent `Store` adapter in the package | SQLite example in [State, stores, access and pairing](state-stores-and-pairing.md) |
| End-to-end encryption, push notifications, incoming calls and ringing, approving a new device from an existing one, other first-party features | Not public. [First-party features](../protocol/first-party-features.md) |

## Related pages

- [SDK overview](README.md)
- [Conformance checklist](../quickstart/conformance-checklist.md)
- [Capabilities and health](../protocol/capabilities-and-health.md)

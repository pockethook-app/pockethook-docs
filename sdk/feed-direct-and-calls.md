---
title: "Feed, direct messages, calls and voice mode (SDK 0.5.0)"
audience: server implementer, AI agent
applies_to: SDK 0.5.0; iPhone app 2.0
status: stable
---

# Feed, direct messages, calls and voice mode

> Everything on this page is in SDK 0.5.0.

One SDK function answers every route of each feature: the feed (`feed-v1`, `feed-visibility-v1`, `feed-visibility-v2`), direct messages (`direct-v1`, `direct-clear-v1`), calls (`chat-duplex-v1`) and voice mode (`chat-voice-v1`). You implement what only your server knows: who your people are, the server's turns in threads, and the voice. **Speech recognition and synthesis are yours; the SDK does not do them.** Wire rules are on the protocol pages linked in each section.

## Before you start

- **Authentication:** check the bearer token and answer `401` yourself ([protocol/transport-and-auth.md](../protocol/transport-and-auth.md)).
- **People ids:** map each token to the person's `m…` id; any token of one person opens the same feed and messages. `newMemberId()` makes ids ([uploads, activity, links and mentions](uploads-activity-links-and-mentions.md)).
- **A `Store` and a `BlobStore`**, the same as the uploads use. Files named by markers in a post or message move out of the person's uploads; they are never copied ([state stores](state-stores-and-pairing.md)).
- Advertise each capability only while its routes are served and the feature is on ([protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md)).

## The feed of threads

Wire rules: [protocol/feed-reading.md](../protocol/feed-reading.md), [protocol/feed-writing-and-visibility.md](../protocol/feed-writing-and-visibility.md).

### serveFeed

`serveFeed(request, context)` answers every route under `/feed` for one person, and `POST /questions/<id>/ignore`.

- **Method and path:** every `GET`, `HEAD`, `POST` and `PUT` route under `<root>/feed`, and `POST <root>/questions/<id>/ignore`. `matchFeedRoute(method, path)` and `matchThreadIgnoreRoute(method, path)` read a path starting at `/feed` or `/questions` (query ignored) and return `null` for any other.
- **Auth:** yours, before the call.
- **Capability:** `feed-v1`, with `feed-visibility-v1` and `feed-visibility-v2` (`…/visibility` is always served).
- **Request / response:** as on the protocol pages, with `ETag` and `304` where used.
- **Errors:** the SDK answers `BAD_REQUEST`, `NOT_FOUND`, `THREAD_DELETED`, `REQUEST_ID_CONFLICT`, `BUSY` and the others on the protocol pages. A path under `/feed` that is none of its routes (scheduled tasks and memory included) gets `404 NOT_FOUND`; another method on `/questions/<id>/ignore` gets `405`. Yours: `401`, and `404 FEED_DISABLED` while the feed is off (`feedRefusalResponse("FEED_DISABLED")`).

`FeedRouteContext`:

| Field | Required | What it is |
|-------|----------|------------|
| `store`, `blobs` | yes | Your `Store` and the uploads' `BlobStore`. |
| `directory` | yes | Your `FeedDirectory`. |
| `viewer` | yes | The person's `m…` id. |
| `uploadsOwner` | no | The owner the person's uploads are kept under. |
| `path` | no | Path starting at `/feed`, under a base path. Default: the request's path. |
| `policy` | no | The uploads' policy. |
| `onChange(people, scope?)` | no | Whose change log moved; notify their channels with the `feed` topic. `{ everyone: true }`: a public thread changed. |
| `onAddressed(post)` | no | Once per post that asks the server (`threadId`, `post`, `viewer`, `requestId`, `jobId`). Not awaited. |
| `waitUntil(work)` | no | The serverless platform's `waitUntil`. |
| `turnWaitMs` | no | Hold for a post sent with `x-pockethook-wait: 1`. Default 25,000 ms (`FEED_TURN_WAIT_MS`). |
| `turnTimeoutMs` | no | Ends an unended turn `failed`. Default 1 hour (`FEED_TURN_TIMEOUT_MS`); `null` never. |
| `turnIntervalMs` | no | Store read interval while a post waits. Default 250 ms. |
| `onError(error)` | no | What `onAddressed` threw, after its turn ended `failed`. |
| `thumbnail(bytes, file)` | no | JPEG of at most 600 px on its longer side for `?size=thumb`, or `null`. Without it, the image is served. |
| `countsAsUse` | no | Default `true`. `false` from a web page of your own. |
| `now` | no | Epoch milliseconds (tests). |

```ts
import {
  feedRefusalResponse, matchFeedRoute, matchThreadIgnoreRoute, serveFeed, type FeedDirectory,
} from "pockethook-sdk";

const directory: FeedDirectory = {
  person: (id) => people.byMemberId(id),             // { id, name, short?, emoji?, avatar?, present? } or null
  server: () => ({ id: serverMemberId, name: "Home", avatar: null }),
  audience: (viewer) => people.everyoneBut(viewer),  // whom "New thread" offers
  hasAccess: (person) => people.isMember(person),
  isShared: () => people.count() > 1,
  everyone: () => people.all(),
  allows: { public: false },                         // public threads stay off unless you turn them on
};

if (matchFeedRoute(req.method, path) !== null || matchThreadIgnoreRoute(req.method, path) !== null) {
  if (!feedOn) return feedRefusalResponse("FEED_DISABLED");
  return serveFeed(req, {
    store, blobs, directory,
    viewer: personId,
    uploadsOwner: owner,
    onChange: (changed, scope) => notifyFeed(scope?.everyone ? people.all() : changed),
    onAddressed: ({ requestId }) => workOnTurn(requestId), // return the promise
  });
}
```

### FeedDirectory

Each method may return a value or a promise.

| Member | Required | What it answers |
|--------|----------|-----------------|
| `person(id)` | yes | `FeedPersonInfo` (`id`, `name`, `short?`, `emoji?`, `avatar?`, `present?`) or `null`. `present: false` once they left or lost access. |
| `server()` | yes | `FeedServerInfo` (`id`, `name`, `avatar?`), or `null` for people-only threads. `id` is the `m…` id of `/mentions` and `/health`. |
| `audience(viewer)` | yes | Whom `viewer` may bring into a thread, never themselves. |
| `hasAccess(person, serverId)` | yes | Whether a person may ask this server now. A post without access is kept and asks nothing. |
| `everyone()` | no | Every person a public thread reaches (`feed-visibility-v2`). |
| `isShared(serverId)` | no | Whether several people share this server. A one-person server has no threads with others and no public threads. |
| `limits` | no | `{ people }`: per thread, the person included. Default 8. |
| `allows` | no | `{ shared, peopleOnly, public }`; the first two default to allowed, `public` is off unless `true`. |
| `hint(viewer, person)` | no | Short line under a name in "New thread", in the reader's language. |
| `canSeePicture(viewer, subject)` | no | Default: yes. |
| `isAdmin(person)` | no | May delete any thread they are in. Default: no; the creator always may. |
| `mentions(viewer)` | no | The `GET /mentions` directory, to read post markers. Default: this server (with access) plus the audience and thread people. |
| `noteText(note, language)` | no | A note in a non-English `Accept-Language`; `undefined` keeps English. |

When a directory answer changes (name, access, picture), call `announceFeedChange(store, person)`.

### Turns

A post that asks the server opens a turn under its request id: `pending`, `running`, then `completed`, `failed` or `stopped`, like a durable chat request. Replies are server posts, never deliveries. Which posts ask, and the `202`/`200` answers: [protocol/feed-writing-and-visibility.md](../protocol/feed-writing-and-visibility.md).

1. `onAddressed` hears each turn once. Return the work's promise, never `void work(...)`. A rejection ends the turn `failed` with no reply and calls `onError`; lost work waits for `turnTimeoutMs`.
2. `claimThreadTurn(store, requestId)` moves `pending` to `running` and returns a `ThreadTurn`, or `null` (taken, stopped, or missing). Two runners never both start one turn.
3. `ThreadTurn` carries `text` (markers as `@Name`), `mentions` (UTF-16 ranges and ids), `files` (with their `BlobStore` names), `person`, `threadId`, `postId`, `stopRequested`.
4. Between steps, check `threadTurnStopAsked(store, requestId)`.
5. `settleThreadTurn(store, blobs, directory, requestId, replies, { status })` posts each `ServerPostInput` (`msg`, optional `inReplyTo`, optional `question`). `status`: `completed` (default), `failed`, `stopped`. The first end wins; later ones return `null`. If the person's post was deleted, the turn ends `stopped` and posts nothing.

```ts
async function workOnTurn(requestId: string) {
  const turn = await claimThreadTurn(store, requestId);
  if (turn === null) return;
  const words = await runYourModel(turn.text, turn.files);
  const stopped = await threadTurnStopAsked(store, requestId);
  await settleThreadTurn(store, blobs, directory, requestId, [{ msg: stopped ? "Stopped." : words }], {
    status: stopped ? "stopped" : "completed",
  });
}
```

| Helper | What it does |
|--------|--------------|
| `findThreadTurn(store, requestId)` | The turn now, or `null`. |
| `waitForThreadTurn(store, requestId, { timeoutMs, intervalMs?, signal? })` | Follows a turn until it ends, times out or `signal` aborts (pass the request's). |
| `haltThreadTurn(store, blobs, directory, viewer, requestId, { note? })` | For `POST /chat-requests/cancel`. A waiting turn ends `stopped` with `note` (default "Reply stopped."); a running one sets `threadTurnStopAsked()`. Returns `cancelled`, `already_finished` or `not_found`. |
| `threadTurnStatuses(store, viewer, requestIds)` | For `POST /intent-jobs/status`. Stopped shows as `completed`, ended as `delivered`; other ids are left out. |
| `unfinishedThreadTurns(store)` | Turns still waiting or running, oldest first. Call once at start-up before accepting requests: run the waiting ones, end the running ones with a reply saying the outcome is unknown. A turn whose post or thread was deleted says `stopRequested`. |
| `addServerPost(store, blobs, directory, threadId, input)` | A server post outside a turn; `null` when the thread's server is not this one. |

Stop and status share routes with the chat; try the chat first:

```ts
// POST /chat-requests/cancel
let outcome = await stopRequest(store, owner, requestId, { note: [{ msg: "Reply stopped." }] });
if (outcome.outcome === "not_found") outcome = await haltThreadTurn(store, blobs, directory, personId, requestId);
return cancelResponse(requestId, outcome);

// POST /intent-jobs/status: add the thread turns to the chat's own entries
const entries = [...(await requestStatuses(store, owner, ids)), ...(await threadTurnStatuses(store, personId, ids))];
```

The chat helpers take `owner`; the thread helpers take the `m…` id. Chat helpers and thread questions (`postThreadQuestion()`, `findThreadQuestion()`, `answerThreadQuestion()`): [deliveries, questions and shortcuts](deliveries-questions-and-shortcuts.md).

### Visibility

A thread is public only when made with `visibility: "open"` and `everyone: true`, the directory has `allows.public: true` and `everyone()`, and the server is shared. `serveFeed()` applies the rules; these pure helpers apply them elsewhere:

| Helper | What it answers |
|--------|-----------------|
| `publicThreadsAllowed(directory)` | `allows.public === true` and an `everyone()` function. |
| `markedIds(text)` | Ids named by mention markers, file markers aside. |
| `missingMentions({ text, people, servers, saysEveryone })` | Which `people` and servers (`assistants`) the words do not mention by marker, plus `ownDefault` (no `everyone`, one server, nobody else, not mentioned: nothing is missing). |
| `addressedPost(thread, post, serverId)` | The server is this one, the writer has access, and the thread has one person or the post mentions the server. |
| `openingRefusal(facts, creator)` | `NEW_SHARED_CONVERSATION_REQUIRED`, `OPEN_NOT_ALLOWED` with `reason: "people"` and `people`, or `null`. The setting, a personal server and running turns are checked apart. |
| `setThreadVisibility(store, directory, viewer, threadId, change)` | What `POST …/visibility` does. |

`closePublicThreads(store, { onChange })` makes every public thread private for good now, with the note `visibility_changed` and `reason: "setting"` (readers get it in `removed`), and returns how many. Without it, turning `allows.public` off serves them as private at once and closes each at its next write.

### Search, changes and housekeeping

`serveFeed()` answers `GET /feed?q=` and `GET /feed/changes?since=` itself.

- **Search:** every query word must start a word in one place (title, one post as served, one file name). Case, accents and full-width forms are ignored; `follow-up` is a phrase ending in a prefix. `Button:` lines, file markers, HTML tags, notes and cleared posts are not searched. Snippets: at most 160 characters with the `…` (`MAX_SEARCH_SNIPPET`).
- **Changes:** one log per person and one for public threads. A change may come twice, never missed. An expired or future token answers `410 CHANGES_EXPIRED`.
- **`pruneFeed(store, { people, retentionMs?, requestRetentionMs?, turnTimeoutMs?, onChange? })`:** run now and then. Forgets changes older than 7 days, request ids older than 7 days (not for waiting or running turns), threads deleted over 30 days ago and questions of gone threads; ends turns past `turnTimeoutMs`; returns counts.
- **`feedPollCounts(store, viewer)`:** the poll's `feed` summary (`token`, `unread`, `pending`, `attention`), or `null` after 30 days without use (`FEED_USE_WINDOW_MS`).

Lower-level exports, for routes of your own: `threadListPage`, `threadChanges`, `readThreadPosts`, `beginThread` (also makes the thread for a call to `"new"`), `addPost`, the mark functions, `changeThreadPeople`, `departThread`, `retitleThread`, the delete functions, `readFeedPrefs`, `writeFeedPrefs`, `threadAudience`, `serveThreadFile` and the `parse*` functions.

`GET /feed/prefs` always sends `FEED_FEATURES`: `threads`, `ignore`, `people`, `delete`, `deletePosts`, `peopleOnly`, `search`, `titles`. Not served, so the app does not offer them: `tasks`, `memory`, `memoryList`, `related`, and several servers in one thread. The SDK makes no automatic titles.

## Direct messages

Two people of a server, one conversation per pair. No server takes part; never give a direct message to a model, a memory or a log. Wire rules: [protocol/direct-messages.md](../protocol/direct-messages.md).

### serveDirectMessages

`serveDirectMessages(request, context)` answers every route under `/direct` for one person.

- **Method and path:** every `GET`, `HEAD`, `POST` and `PUT` route under `<root>/direct`. `matchDirectRoute(method, path)` reads a path starting at `/direct` and returns `null` otherwise.
- **Auth:** yours, before the call.
- **Capability:** `direct-v1`, and `direct-clear-v1` (clear is always served).
- **Request / response:** as on the protocol page, with `ETag` and `304` where used.
- **Errors:** the SDK answers `BAD_REQUEST`, `NOT_FOUND` (also any unknown path under `/direct`), `CANNOT_MESSAGE` with `reason`, `NOT_ALLOWED`, `REQUEST_ID_CONFLICT`, `CHANGES_EXPIRED`, `BUSY`. Yours: `401`, and `404 DIRECT_DISABLED` (`directRefusalResponse("DIRECT_DISABLED")`).

`DirectRouteContext`: `store`, `blobs`, `directory` (`MessagingDirectory`), `viewer` and `uploadsOwner` are required; `path`, `policy`, `thumbnail(bytes, file)`, `countsAsUse` (default `true`) and `now` work as for the feed; `onChange(people)` names whose log moved (notify with the `direct` topic).

```ts
import { directRefusalResponse, matchDirectRoute, messagingSummary, serveDirectMessages, type MessagingDirectory } from "pockethook-sdk";

const directory: MessagingDirectory = {
  audience: "sharing",                              // or "everyone"
  person: (id) => people.byMemberId(id),
  sharesServer: (a, b) => people.shareAServer(a, b),
  people: (viewer) => people.everyoneBut(viewer),   // candidates for "New message"
};

if (matchDirectRoute(req.method, path) !== null) {
  if (!messagesOn) return directRefusalResponse("DIRECT_DISABLED");
  return serveDirectMessages(req, {
    store, blobs, directory,
    viewer: personId,
    uploadsOwner: owner,
    onChange: (changed) => changed.forEach((p) => ownersOf(p).forEach((o) => hub.notify(o, ["direct"]))),
  });
}
```

| `MessagingDirectory` member | Required | What it answers |
|--------|----------|-----------------|
| `person(id)` | yes | `MessagingPerson` (`id`, `name`, `short?`, `emoji?`, `avatar?`, `present?`) or `null`. `present: false`: read only. |
| `audience` | yes | `"sharing"` or `"everyone"`. |
| `sharesServer(a, b)` | yes | Asked only with `"sharing"`. |
| `people(viewer)` | yes | Whom a person could write to; the SDK drops whoever they may not now. |
| `hint(viewer, person)` | no | Line under a name in "New message". |
| `canSeePicture(viewer, subject)` | no | Default: yes. |

`canMessage()` checks each send and card in the protocol's order. Housekeeping: `announceMessagingChange(store, person)` when the directory changes; `pruneMessaging(store, person)` now and then; `messagingSummary(store, viewer)` for the poll's `direct` summary, or `null` after 30 days without use (`MESSAGING_USE_WINDOW_MS`). Preferences say `memory: false`.

## Calls from the app

Wire rules, events and limits: [protocol/calls.md](../protocol/calls.md). Audio is PCM16, mono, 24 kHz, little-endian, base64. The SDK keeps events in order until acknowledged; the voice service is yours.

### serveCalls

- **Method and path:** `GET <root>/chat/duplex` (offer), `POST <root>/chat/duplex` (`start`, `exchange`, `stop`).
- **Auth:** yours, before the call.
- **Capability:** `chat-duplex-v1`, only while served.
- **Request:** `parseCallRequest` reads each action with only its own keys; audio is strict base64, an even byte count, at most 48,000 bytes.
- **Response:** `callOfferResponse()`; for `start`, `callOpenedResponse()` (call id, `sampleRate: 24000`, `maximumMinutes`, destination); `callPageResponse()`; `callStoppedResponse()` (plain `200`).
- **Errors:** `400` for a query string, a body over `MAX_CALL_REQUEST_BYTES`, a non-call body or a disallowed destination; `403` for `start` while not `available`; `409` for a second call of the person, a full registry, or a packet while the last is handled; `410` for another person's call or one ended over 12 s ago; `405`; `404`. `401` is yours. Any non-`200` ends the call.

`CallRouteContext`:

| Field | Required | What it is |
|-------|----------|------------|
| `registry` | yes | One `callRegistry()` per process. |
| `owner` | yes | The same value for every request of one person. |
| `offer` | yes | A `CallOffer` or a function of `owner`; read for `GET` and each `start`. |
| `onStart(session, start)` | yes | Set `session.onPacket`, start your voice service, call `session.ready()`. Return `{ threadId?, provider? }`. |
| `onStop(session, stop)` | no | The app hung up; `session` is `null` if not found. |
| `maximumMinutes` | no | 1 to 60. Default 30. |
| `path` | no | Must be `/chat/duplex` (`CALL_PATH`). |
| `now` | no | Epoch milliseconds. |

`CallOffer`: `available` (required), `reason`, `provider`, `audioState`, `greeting`, `language`, `clientDiagnostics`, `automaticInterruptions` (default `true`), `manualInterrupt`, `voiceOnly`, `destinations` (needs `feed-v1`), `defaultDestination` (`"chat"` default, `"new"`, `"voice"` or `null`; a value not allowed throws `TypeError`), `threads` (at most 100, each `id` and a `title` of 1 to 200 characters; only with `destinations`). `incomingCalls` is always `false`.

`onStart`:

- The app gives up on a request after about 10 s. Do not await the connection; call `ready()` from its callback within 15 s (`CALL_READY_MS`).
- `start.destination` is `"chat"`, `"voice"`, `"new"` or a thread id. For `"new"`, `beginThread` and return `{ threadId }`; check a thread id belongs to the person.
- `start.language` and `start.languageCode` come when the offer had `language: true`.
- Throw `CallError(403)` or `CallError(400)` to refuse. Any throw drops the call; a closed session on return answers `410`.

```ts
import { callRegistry, serveCalls } from "pockethook-sdk";

const calls = callRegistry();             // one per process: 8 open calls, 1 per person
setInterval(() => calls.sweep(), 2_000);   // ends idle calls, forgets ended ones

if (url.pathname === "/chat/duplex") {
  return serveCalls(request, {
    registry: calls,
    owner: personId,
    offer: { available: true, provider: "My voice", audioState: true },
    onStart: (session, start) => {
      const voice = connectMyVoiceService(start.languageCode);   // yours; not awaited
      session.onPacket = (input) => { if (input.audio !== null) voice.send(input.audio); };
      voice.on("ready", () => session.ready());
      voice.on("userTurn", (id, words) => { session.turn(id); session.transcript("user", id, words); });
      voice.on("audio", (id, pcm) => session.audio(id, pcm));
      voice.on("audioDone", (id) => session.audioEnd(id));
      voice.on("speech", (id, words, turn) => session.transcript("assistant", id, words, turn));
      voice.on("bargeIn", (id) => session.interrupt(id));
      voice.on("error", () => session.fail("provider_unavailable"));
      session.onClose = () => voice.close();
    },
  });
}
```

### Registry

`callRegistry({ maxCalls?, maxPerOwner? })`: defaults 8 open calls and 1 per owner. Calls live in memory; a restart ends them.

| Method | What it does |
|--------|--------------|
| `start(owner, sessionId, options?)` | Opens a call; `CallError(409)` beyond the limits. |
| `get(call, owner)` | The owner's live call, or `null` (`410`). |
| `stop(call, owner, { sessionId?, reason? })` | Ends and forgets it, for example when access ends mid-call. |
| `sweep(now?)` | Ends expired calls, forgets gone ones; run every few seconds. |
| `count(owner?)` | Open calls. |
| `closeAll(reason?)` | Ends every call. |

`newCallSession(options)` makes a session without a registry.

### CallSession

Read-only: `call` (UUID), `owner`, `sessionId`, `startedAt`, `maximumMinutes`, `closed`, `endReason`, `isReady`.

- `onPacket(input, session)`: each fresh packet once; the answer waits for it, so never await slow work. A throw ends the call `failed`. `CallInput`: `sequence`, `audio` (bytes or `null` when none, muted or before `ready()`), `muted`, `playing` and `speaking` (with `audioState`), `audioReady` (with `greeting`), `manualInterrupt` (with `manualInterrupt` in the offer), `interrupted` (`{ item, playedMs }`, after an interruption).
- `onClose(reason, session)`: once, at the end.

Methods other than `close()` return `false` when not queued:

| Method | What it sends |
|--------|---------------|
| `ready()` | Once, within 15 s of the `start` answer. |
| `turn(item)` | `item` 1 to 256 bytes; the app keeps 512 turns apart, later ones are skipped. |
| `audio(item, pcm)` | Bytes or `Int16Array`, at most 192,000 bytes. |
| `audioEnd(item)` | Audio complete; also ends `working()`. |
| `interrupt(item?)` | Stop playing; unreleased audio of that item (or all) is dropped. |
| `working()` | No audio for now; always end with `audioEnd(item)`. `reply()`, transcripts and (with automatic interruptions off) `interrupt()` do not end it. |
| `transcript(kind, item, text, turn?)` | `user`, `assistant` or `assistantInterrupted`, 1 to 10,000 characters, one per kind and item; `turn` orders the server's words after the person's. Imported only in the chat destination. |
| `reply(items, item?)` | A chat answer to import, at most 800,000 bytes of JSON; items without a `messageId` get one. |
| `fail(code)` | Ends the call; `provider_auth`, `provider_quota`, `provider_configuration` have their own message. |
| `close(reason?)` | Ends the call; waiting events still go. |

Pacing limits:

| Limit | Value |
|-------|-------|
| Page | 128 events, 2,000,000 bytes; the app acknowledges with `after` and the rest is sent again |
| Audio lead (`audioLeadMs`) | default 5,000 ms (`DEFAULT_CALL_AUDIO_LEAD_MS`), 1 to 19,999 |
| Unplayed audio on the app | 20 s (`MAX_CALL_AUDIO_AHEAD_MS`) |
| Queue (`maxQueuedBytes`) | default 2,000,000 bytes (`DEFAULT_CALL_QUEUE_BYTES`, about 30 s of audio), 512 events (`MAX_QUEUED_CALL_EVENTS`); beyond, `"overflow"` |
| Unsaved imports per page | 32, 1,600,000 bytes (`MAX_CALL_PENDING_IMPORTS`, `MAX_CALL_PENDING_IMPORT_BYTES`) |
| Idle | 12 s (`CALL_IDLE_MS`) |

Feed long audio while `session.audioAheadMs()` stays under a few seconds. `serveCalls()` passes only `maximumMinutes` and `manualInterrupt`; to change `audioLeadMs` or `maxQueuedBytes`, open calls with `registry.start()` or `newCallSession()`.

Only the person hanging up ends a call cleanly; any server end (`close()`, the time limit, idle, overflow) shows as a failed call. After a goodbye, let the person hang up; prefer `fail(code)` when you must end. An ended call answers pages for 12 s with `closed: true`, then `410`. `endReason`: `stopped`, `ended`, `idle`, `limit`, `failed`, `overflow`. Timer helpers: `pastItsTime(now?)`, `endIfExpired(now?)`, `isForgotten(now?)`, `waitingEvents()`, `audioAheadMs(now?)`.

### PCM16 helpers

| Helper or constant | What it is |
|--------------------|------------|
| `CALL_SAMPLE_RATE` | 24,000. |
| `CALL_BYTES_PER_MS` | 48. |
| `MAX_CALL_PACKET_AUDIO_BYTES` | 48,000 (one second). |
| `MAX_CALL_EVENT_AUDIO_BYTES` | 192,000 (four seconds). |
| `decodePcm16(base64)`, `encodePcm16(samples)` | Base64 to samples and back; decode throws on non-strict base64 or odd bytes. |
| `pcm16Samples(bytes)`, `pcm16Bytes(samples)` | Little-endian bytes to `Int16Array` and back. |
| `floatToPcm16(samples)`, `pcm16ToFloat(samples)` | To and from -1..1; clipped, `NaN` to 0. |
| `resampleLinear(samples, fromRate, toRate)` | Linear, no anti-aliasing; enough to bring 16 kHz or 48 kHz to 24 kHz. |
| `pcmDurationMs(byteLength)` | Whole milliseconds. |
| `splitPcm(bytes, maxBytes?)` | Pieces of at most 192,000 bytes, sharing the input's memory. |

Also exported for servers without `serveCalls()`: `parseCallRequest`, `callOfferResponse`, `callOpenedResponse`, `callPageResponse`, `callStoppedResponse`, `callRefusal`, `CallError`, `isCallEventKind`, `CALL_PATH`, `MAX_CALL_*`, `CALL_IDLE_MS`, `CALL_READY_MS`.

Incoming calls are not part of the public contract: never advertise them or send `incomingCalls: true` ([first-party features](../protocol/first-party-features.md)).

## Voice mode in the chat

The app turns voice mode on only after `200` with `available: true`; then every chat request carries `x-pockethook-voice: 1` and the app plays the last new audio file of each fresh reply. Wire rules: [protocol/attachments.md](../protocol/attachments.md#voice-mode-chat-voice-v1).

### voiceModeResponse

- **Method and path:** `GET <server URL>/chat/voice`.
- **Auth:** yours, before the call.
- **Capability:** `chat-voice-v1`, only while you can make speech.
- **Request:** no body.
- **Response:** `200`, never cached, at most 4,096 bytes (`MAX_VOICE_MODE_BODY_BYTES`):

| Field | Type | Meaning |
|-------|------|---------|
| `available` | boolean | Required. |
| `reason` | string | Required, 1 to 256 characters. Default `"ready"` or `"unavailable"`; the app knows `"disabled"` and `"forbidden"`. |

- **Errors:** a `TypeError` for a non-boolean `available` or an empty or too long `reason`. `401` is yours.
- **Example:**

```ts
if (url.pathname === "/chat/voice" && request.method === "GET") {
  return voiceModeResponse({ available: canSpeak, reason: canSpeak ? "ready" : "disabled" });
}
```

### The spoken reply

When `readPocketHookHeaders(req).voice` is set ([requests and content](requests-content-and-capabilities.md)), synthesize the reply, save it with `saveUpload()`, and answer with `spokenReplyItems(words, file, { name? })`: the words as one item (if any), then the audio marker with `voiceMessage: true`. `file` is `<uuid>.<ext>` with `m4a`, `mp3`, `wav`, `aiff` or `caf` (not `mp4`); anything else throws `TypeError`. If synthesis fails, send the words alone.

```ts
const { upload } = await saveUpload(store, blobs, owner, { bytes: m4a, mime: "audio/mp4", name: "Reply.m4a" });
return toResponse(spokenReplyItems(replyText, upload.file, { name: upload.name }));
```

## Related pages

- [ios/feed-people-and-calls.md](../ios/feed-people-and-calls.md): what the person sees.
- [reference/glossary.md](../reference/glossary.md): terms.

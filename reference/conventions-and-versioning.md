---
title: Conventions and versioning
audience: server implementer, AI agent
applies_to: iPhone app 2.0, Mac Server beta 0.1.x, SDK 0.5.0
status: stable
---

# Conventions and versioning

Rules that hold across the whole protocol between PocketHook and your server.

## Versioning by capability

There is no protocol version number. Each optional feature has a capability name of the form `<feature>-v<N>`, for example `status-v1` or `chat-duplex-v1`.

- **A published name is frozen.** Its meaning, routes and field shapes never change. The SDK keeps its name tables (`Capability` and `ExtraCapability`) as frozen objects.
- **New behaviour gets a new name**, next to the old one. Example: `feed-visibility-v1` (private or open threads) and `feed-visibility-v2` (threads open to everyone on the server) are advertised separately.
- **A server lists its capabilities in one header** on its answer to `GET <server URL>/health`:

  ```
  X-PocketHook-Capabilities: status-v1,origin-v1,questions-v1
  ```

  Comma-separated; entries are trimmed and empty ones dropped (`status-v1, origin-v1,` is two names). A name is visible ASCII without commas. The app reads this header only on `GET /health` answers. How and when the app checks is on [Capabilities and health](../protocol/capabilities-and-health.md), with the full list of names.
- **Advertise a name only while every route behind it is served**; you may stop advertising it at any time.
- **No capability is required.** A server that answers chat requests and `GET /health` with `true` works with an empty list. See [Minimal server](../quickstart/minimal-server.md).
- **`X-API-Version` carries no meaning.** The Mac Server sends `X-API-Version: 1` on `/health`; the app does not read it.

The app never checks `result-acks-v1` or `shortcut-claims-v1`: it always sends `x-pockethook-result-acks: 1` and `x-pockethook-shortcut-claims: 1`. It also sends the `origin` field to every server, whether `origin-v1` is advertised or not. Advertising these names is still correct.

## Additive-only rule and tolerance

Every change is additive: new optional fields, new optional values, new routes behind new names. Nothing published is removed or renamed. Both sides are tolerant readers:

- **Unknown JSON fields and capability names are ignored**, never an error.
- **Unknown values of an open set read as a default** named on each page, for example an unknown feed card `status` reads as no status and an unknown card `kind` as `thread`.
- **Lists decode lossily**: a malformed feed card or post is dropped without hiding the others.

A server written against SDK 0.1.3 keeps working on newer SDKs; where the app is stricter than an old SDK function, the stricter reading gets a new name. See [SDK operations and known deviations](../sdk/operations-and-known-deviations.md).

## Exceptions where the app is strict

| Where | What the server sends | What the app does |
|-------|-----------------------|-------------------|
| Live events (`GET <server URL>/events`, `events-v1`) | A `changed` event with an unknown topic in `topics`, or a `ready` event whose `version` is not `1` | Treats the notice as invalid and closes the stream. Event names other than `ready` and `changed` are ignored. |
| Calls (`chat-duplex-v1`) | An event with an unknown `kind` in a call's event page | Ends the call with an error. |
| Call availability (`GET <server URL>/chat/duplex`) | A `defaultDestination` that is present, not `null`, and not `chat`, `new` or `voice` | Rejects the whole answer; no call is offered. |

Send only the values listed on [Live events and activity](../protocol/live-events-and-activity.md) and [Calls](../protocol/calls.md). Adding one needs a new capability name.

## Product versions

| Product | Version these docs describe |
|---------|-----------------------------|
| iPhone app | 2.0 |
| Mac Server | beta 0.1.x |
| SDK | SDK 0.5.0, published on npm (`latest`) and tagged v0.5.0 on GitHub |
| SDK, earlier release kept compatible | SDK 0.1.3 |

No SDK version between 0.1.3 and 0.5.0 was published; where the SDK README names 0.4.0, that code shipped in 0.5.0.

Page front matter gives `applies_to` (the versions above) and `status` (`stable` on every page). SDK helpers are named with the version that has them ("SDK 0.5.0"); the wire behaviour is the same with or without the SDK.

## Counting units

- **Grapheme clusters**: what a person sees as one character; the app counts text people write this way. An emoji flag is one grapheme, two code points and four UTF-16 code units.
- **UTF-16 code units**: JavaScript's `String.length`; one published SDK guard.
- **Code points**: Unicode scalar values, in mention markers.
- **Bytes**: UTF-8 on the wire, for bodies, frames and files.

| Limit | Value | Unit |
|-------|-------|------|
| `chatInput` from the chat screen, Siri and the Shortcuts app | 1 to 10,000 | graphemes |
| `chatInput` from the Share Extension | no limit of its own | not applicable |
| Reply `msg` the app keeps whole (a longer one is cut and ends with a notice) | 10,000 | graphemes |
| Feed post text, direct message text | 10,000 | graphemes |
| Feed thread title, on one line | 1 to 80 | graphemes |
| SDK 0.1.3 `parseRequest()` guard on `chatInput` | 10,000 | UTF-16 code units |
| SDK 0.5.0 `readChatRequest()` guard on `chatInput` | 10,000 | graphemes |
| Name inside a mention marker `[@<id>\|<name>]` | 1 to 80 | code points |
| JSON status body of `GET /health` (larger is ignored by the app) | 65,536 | bytes |
| One line of a live-events stream, and all the lines of one event together | 16,384 | bytes |
| Request bodies of individual routes | stated on each route's page | bytes |
| Request ids, cursors, change tokens, entity tags | stated in [Ids](#ids) | ASCII characters (one byte each) |

The SDK 0.1.3 guard can refuse a message the app allows: 10,000 flag emoji are 40,000 UTF-16 code units. To match the app, count graphemes; SDK 0.5.0 exports `graphemeLength()` and `MAX_CHAT_INPUT_GRAPHEMES`.

## Ids

### Prefix ids

One lowercase prefix letter followed by 26 characters from `a-z2-7` (lowercase base 32): 27 characters, 130 random or derived bits.

```
tb7k2q4xmz5wd3hrc6np2jvalye
```

| Prefix | What it names |
|--------|---------------|
| `t` | a thread of the feed |
| `e` | a post of a thread, or a message of a direct conversation |
| `f` | a file of a thread or of a direct conversation |
| `d` | a direct conversation |
| `m` | a person or a server, as the mentions directory, the feed and direct messages name them |
| `q` | a question |

The app checks this shape before putting an id in a URL path and drops objects whose id does not match, so they do not appear.

An `m` id names the same person or server everywhere, must stay the same across restarts and renames, and must not reveal your internal id. SDK 0.5.0 derives it from your internal id and a server secret with `newMemberId()`, and makes the others with `newThreadId()`, `newPostId()`, `newFileId()`, `newConversationId()` and `newQuestionId()`. See [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md) and [Questions](../protocol/questions.md).

### Other identifiers

| Identifier | Shape |
|------------|-------|
| `sessionId` of the chat | a UUID made by the app |
| Request id (`x-pockethook-request-id`) | 1 to 128 printable ASCII characters (`0x21` to `0x7E`); the app sends a UUID |
| Cursors and change tokens | opaque to the app; 1 to 200 printable ASCII characters, no `"` and no `\` |
| Entity tag value | 1 to 200 printable ASCII characters, no `"` and no `\`, sent quoted |
| Feed task id (`task.id` on a feed card) | an integer |

Treat every id as opaque beyond its shape.

## Dates and times

- **JSON dates are ISO 8601 in UTC**, to the second with a `Z`: `2026-03-14T09:30:00Z`. This covers `up_since` and `last_outage` in `status-v1` and the dates of feed cards, posts and direct messages. The app accepts fractional seconds, but send whole seconds, with four-digit years (0001 to 9999); the SDK status helper writes nothing outside that range.
- **Epoch numbers**: `scheduled_at` of a late delivery item is the one numeric date. It is read only with `late: true`, must be a JSON number, and is in epoch seconds; a value above 100,000,000,000 is read as milliseconds, and zero or below is ignored. See [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md). The app reads `status-v1` dates given as epoch numbers by the same rule, but send ISO 8601 strings there.

## Caching headers

- **`ETag` and `If-None-Match`.** Repeatedly fetched routes (feed pages and changes, audience lists, the mentions directory, pictures, uploaded files) may send an `ETag`; the app returns it in `If-None-Match` and the server answers `304 Not Modified` with no body when nothing changed. Compare weakly, as RFC 9110 asks: a list of tags counts, `W/"x"` matches `"x"`, and `*` matches anything. SDK 0.5.0 provides `etagMatches()` and `quoteEtag()`.
- **`Cache-Control: no-store`** on every answer with personal or secret data: the JSON status of `GET /health`, feed and direct-message answers, pairing answers carrying a token, question and request lookups, and error bodies. Files uploaded with `POST /uploads` and served back use `Cache-Control: private, no-store`.
- **Content fixed under its id** may use `private, max-age=31536000, immutable`: a file of a feed post or direct message (`f` id), and a picture requested with its current version. A picture requested with any other version gets `private, no-cache`.
- **`Vary`** when an answer depends on the token, `Accept` or language. The Mac Server sends `Vary: Authorization, Accept, Accept-Language` on `GET /health` and `Vary: Authorization, Cookie` on pictures.

## Language

The app sends `Accept-Language` on `GET /health`, the feed, direct messages, question lookups, pictures and moving a paired device to another address: the app's display language, then the device's first preferred language at lower weight when different, for example `es, en-GB;q=0.8`.

Write server-made text in that language (`attention` items of `status-v1`, feed thread notes, the short lines under names in direct messages), falling back to your own choice, usually English. The app does not translate. A server that varies text by language may send `Content-Language` and should include `Accept-Language` in `Vary`.

## Not yours means not found

A request for something that belongs to another person gets exactly the same answer as for something that does not exist: status `404`, the same error code (`NOT_FOUND` or the route's own not-found code) and the same message, with nothing in body, headers or timing to tell them apart.

The SDK applies this to all its state: one owner never sees another's, and a file marker naming someone else's upload is treated as a missing file. The error envelope and codes are on [Errors](../protocol/errors.md).

Terms used across pages are defined in the [Glossary](glossary.md).

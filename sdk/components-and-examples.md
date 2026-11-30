---
title: "Components helpers and examples (SDK 0.5.0)"
audience: server implementer, AI agent
applies_to: "SDK 0.5.0; iPhone app 2.0"
status: stable
---

# Components helpers and examples (SDK 0.5.0)

> Everything here is in SDK 0.5.0. The examples are in the SDK repository, not in the npm package.

Helpers for the three native components a reply item can carry (carousel, form, dashboard), for the markers the app sends back, and the three runnable examples in the SDK repository. The wire format is in [Native components](../protocol/components.md) and [Dashboard component](../protocol/components-dashboard.md).

## Summary

| Export | What it does |
|--------|--------------|
| `validateCarousel`, `validateForm`, `validateDashboard` | Check a component (a dashboard also against its totals); return a clean `Carousel`, `Form` or `Dashboard`, or throw `ComponentError`. |
| `carouselText`, `formText`, `dashboardText` | The text the app derives from a validated component. |
| `carouselReply`, `formReply`, `dashboardReply` | Validate, then return one reply item with `msg` and the component field. |
| `MAX_CAROUSEL_ITEMS` | `100`, the most cards in a carousel. |
| `MAX_FORM_FIELDS` | `24`, the most fields in a form. |
| `DASHBOARD_BLOCK_KINDS` | The 13 block kinds, in order: `metric`, `progress`, `notice`, `list`, `agenda`, `tasks`, `bar`, `pie`, `comparison`, `table`, `line`, `calendar`, `map`. |
| `ComponentError` | Class thrown by every validator and builder for a broken rule. |
| `parseComponentReference(chatInput)` | Reads the marker on the last line of a message, or returns null. |
| `stripComponentReference(chatInput)` | The message without its marker line. |
| `readFormResponse(chatInput, form)` | Reads the answers of a sent form back, by field id. |

Types, all exported from the package root: `Captions`, `ComponentResponse`, `ValidateOptions`, `ComponentReference`, `Carousel`, `CarouselItem`, `Form`, `FormField`, `FormOption`, `FormPage`, `Dashboard`, `DashboardSection`, `DashboardBlock`, `DashboardBlockBase`, `Tone`, `DashboardAction`, `DashboardItem`, `DashboardMilestone`, `DashboardChartPoint`, `DashboardComparison`, `DashboardComparisonOption`, `DashboardComparisonRow`, `DashboardTable`, `DashboardTableColumn`, `DashboardTableRow`, `DashboardTrend`, `DashboardTrendSeries`, `DashboardTrendPoint`, `DashboardCalendar`, `DashboardCalendarEvent`, `DashboardMap`, `DashboardMapPlace`, `DashboardMapRoute`.

- Endpoints: none. A component rides in the reply items of the chat `POST /` ([Reply items](../protocol/reply-items.md)); a marker comes back in the `chatInput` of a later chat `POST /`.
- Capability: none. Clients that cannot draw a component show `msg`.
- One component per reply item.

## Validators, builders and text functions

```ts
validateCarousel(value: unknown, options?: ValidateOptions): Carousel
carouselText(carousel: Carousel): string
carouselReply(carousel: Carousel, captions?: Captions, options?: ValidateOptions): ComponentResponse[]
```

The form and dashboard functions have the same shapes with `Form` and `Dashboard`.

**Validators** take any value (for example JSON a model wrote), apply every rule the app applies, and return a clean copy with only the fields they checked. They throw `ComponentError` at the first broken rule. Besides the field rules on the protocol pages:

- `version` must be `1`.
- Texts must be well-formed Unicode, counted in characters (grapheme clusters).
- Size, measured as the app stores it (known fields only, sorted keys, unescaped slashes): at most 256,000 bytes for a carousel, 8,500 for a form, 12,000 for a dashboard.
- `validateDashboard` also checks each field against its block kind (a `value` on a `pie` block throws) and the totals over the whole dashboard.

**`ValidateOptions`** is `{ unknownKeys?: "error" | "keep" }`. `"error"` (default) throws on any unknown key (`carousel.items[0].colour: is not a known field`). `"keep"` copies unknown keys as they are and leaves them out of the size check. Any other value throws a `TypeError`. In both modes `onTap` on a card (carousel version 2), `photo` on a comparison option (protected photos) and the reserved dashboard key for HTML resources throw `is not supported by this version of the SDK`.

**Text functions** return the text form: what text-only clients show and what `msg` must equal for the app to add no caption ([rules](../protocol/components.md#msg-must-equal-the-derived-text)). Pass a validated component. `dashboardText` writes a whole number with `.0` (`0` becomes `0.0`), otherwise the shortest decimal that reads back the same, and the exponent form with a sign and two digits below 0.0001 or above 2^53 in magnitude (`1e-05`).

**Builders** validate, check the captions and return an array of exactly one reply item:

```json
[{ "msg": "<before>\n\n<text form>\n\n<after>", "carousel": { "...": "...", "before": "<before>", "after": "<after>" } }]
```

`Captions` is `{ before?: string; after?: string }` (above and below the component). `msg` joins the non-empty parts with a blank line; both captions are always in the field object, as empty strings when not given. Pass the array to `toResponse()` or add the item to a larger reply. Builder checks:

| Check | Carousel | Form | Dashboard |
|-------|----------|------|-----------|
| `before` plus `after`, in characters | 20,000 | 10,000 | 10,000 |
| Field object with captions, as the app serializes it (each `/` counts two bytes) | 612,000 bytes | 32,000 bytes | 80,000 bytes |
| Captions plus the stored fenced block | 612,000 bytes | 80,000 bytes | 80,000 bytes |

A caption may not contain a component fence (```` ```pockethook- ````) or a line that opens a code fence (starting with ```` ``` ```` or `~~~` after trimming). A `captions` argument that is not an object throws a `TypeError`.

### Carousel, form and dashboard

| Validator | Accepts |
|-----------|---------|
| `validateCarousel` | Version 1 only: `id`, optional `title` and `imageStyle` (`landscape`, `portrait`, `square`), 1 to `MAX_CAROUSEL_ITEMS` cards with `id`, `title`, HTTPS `image`, optional `subtitle`, `description`, `details`, `badge`, `url`. `version: 2` throws `carousel.version: must be 1`. |
| `validateForm` | 1 to 8 pages, 1 to 6 fields per page, at most `MAX_FORM_FIELDS` in all; kinds `single`, `multiple`, `text`. `single` and `multiple` need 1 to 12 options; on `multiple`, `minimum` not negative and `maximum` from 1 to the number of options. A page's `when` is not allowed on the first page and must name an option of a choice field on an earlier page. |
| `validateDashboard` | Flat (`components`, 1 to 24 blocks) or sections (`title` and 1 to 6 `sections` of 1 to 8 blocks; `components` then absent or empty), every kind in `DASHBOARD_BLOCK_KINDS`, `ask` and `link` actions, and the data blocks. |

Per-field limits: [carousel](../protocol/components.md#carousel), [form](../protocol/components.md#form), [dashboard](../protocol/components-dashboard.md). An in-chat dashboard is not the [Dashboard tab page](../protocol/dashboard-tab-page.md).

```ts
import { carouselReply, toResponse } from "pockethook-sdk";

return toResponse(
  carouselReply(
    {
      version: 1,
      id: "rooms",
      title: "Free rooms",
      items: [
        { id: "a", title: "Room A", image: "https://example.com/a.jpg", badge: "8 seats" },
        { id: "b", title: "Room B", image: "https://example.com/b.jpg", url: "https://example.com/rooms/b" },
      ],
    },
    { before: "Two rooms are free:" }
  )
);
```

The item's `msg`:

```text
Two rooms are free:

Free rooms
Room A · 8 seats
Room B

Button: Room A | sendMessage: Room A
Button: Room B | openURL: https://example.com/rooms/b
```

Keep each form you send (by its `id`): `readFormResponse` needs it.

### ComponentError

```ts
class ComponentError extends Error {
  // name: "ComponentError"
  readonly path: string;   // for example "carousel.items[3].title"
  // message: "<path>: <rule>", for example "carousel.items[3].title: at most 140 characters"
}
```

`path` starts at `carousel`, `form` or `dashboard`, with JavaScript-style indexes. Rules about the whole component use the bare root (`dashboard: at most 24 blocks in the whole dashboard`). The message is meant to be handed back to whoever produced the component, such as a model fixing its JSON; catch it and retry or fall back to `text()`.

## Markers that come back

When the person asks about cards (or comparison options), sends a form or taps an `ask` action, the app sends a chat message whose last line is a marker ([formats](../protocol/components.md#markers-the-app-sends-back)). Markers authorize nothing: anyone can type one, and quoted titles and request texts are copies of your content, not a confirmation. Look every id up in what your server sent in this conversation; when it is unknown, answer as plain text.

| Function | Returns |
|----------|---------|
| `parseComponentReference(chatInput): ComponentReference \| null` | The marker, only when it is the whole last line (a trailing space or line break gives null), with valid ids; a carousel marker needs 1 key (`[carousel-reference:…]`) or 2 to 10 distinct keys (`[carousel-references:…]`). |
| `stripComponentReference(chatInput): string` | The message without its marker line, as the bubble shows it, or unchanged. Use before giving text to a model or storing it. |
| `readFormResponse(chatInput, form)` | `{ formId: string; answers: Record<string, { text: string } \| { options: string[] }> } \| null`, against the validated form you sent. |

| `kind` | Fields |
|--------|--------|
| `"carousel"` | `selections`: `{ carouselId, itemId, blockId }[]`; `blockId` is set (and `carouselId` is the dashboard id) for a comparison option, else null. `titles`: one per selection, or null when the quote lines do not match. `words`: the person's words. |
| `"form"` | `formId`; `text`: the message without the marker line. |
| `"dashboard-action"` | `dashboardId`, `blockId`, `actionId`; `request`: the action's request text. Treat it like a typed request: confirmations still apply. |

`readFormResponse` returns null when the message is over 8,000 characters, the last line is not `[form-response:<id>]` with the form's `id`, the message lacks the form's structure, or it reads more than one way (for example option titles containing `; `). A choice field gives option ids in option order; a text field may span lines; `—` reads as empty. Only fields of pages the person saw are present. A required field left empty, or a choice count out of range, does not read.

```ts
const sent = savedForms.get(reference.formId);
const reply = sent ? readFormResponse(chatInput, sent) : null;
// a choice field "kind" -> { options: ["train"] }; a text field "when" -> { text: "Next Friday" }
```

## Strictness compared with the app

A component that passes the SDK is drawn by the app, with `msg` equal to the derived text; some components the app would draw are refused. The rules (links, dates, `number` cells, time zones, unknown and reserved keys, `multiple` fields, captions) are listed in [Where the SDK is stricter than the app](operations-and-known-deviations.md#components). In addition:

- Links (`image`, `url`, link actions, data block links): optional port up to 65535, at most 2,048 bytes, no user info.
- `number` table cells: magnitude at most 1e12.
- `null` only where the schema gives it a meaning (an empty table cell, a gap in a trend).

The SDK does not build carousel version 2, protected photos or HTML resources. A thread post can carry a component: `addServerPost()` takes the `carousel`, `form` or `dashboard` field of a builder's item ([Feed, direct messages and calls](feed-direct-and-calls.md)).

## Examples

Three examples live in the `examples/` folder of the SDK repository (not in the npm package), each run by a test in `tests/`, at tag [v0.5.0](https://github.com/pockethook-app/pockethook-sdk/tree/v0.5.0/examples). All need Bun and an HTTPS address ([HTTPS for your server](../quickstart/https-for-your-server.md)). The smallest hand-written server is in [Minimal server](../quickstart/minimal-server.md).

### Reference server

[`examples/reference-server.ts`](https://github.com/pockethook-app/pockethook-sdk/blob/v0.5.0/examples/reference-server.ts) is a whole server built from SDK functions. It exports `createHandler(options)` (a `fetch` handler), `CAPABILITIES` and `pairingInvitation(store, owner, serverURL)` (a pairing QR text). State is in memory; a restart forgets paired phones.

```bash
SERVER_URL=https://home.example.com/ PORT=3000 bun examples/reference-server.ts
```

`PORT` defaults to `3000`, `SERVER_URL` to `https://localhost:3000/`. It prints a pairing QR text for one owner (show it as a QR code and scan it in the app) and sets Bun's `idleTimeout` to 60 seconds (a held request waits up to 25 seconds; the event stream idles 15 seconds between heartbeats).

| Option | Effect |
|--------|--------|
| `store` | The `Store` for all state ([State, stores and pairing](state-stores-and-pairing.md)). |
| `blobs` | The `BlobStore` for uploads. An `AppendBlobStore` (such as `memoryAppendBlobStore()`) adds video: resumable uploads, ranged files, video details. |
| `hub` | Event hub; with `liveHub()`, activity channels also hear changes. |
| `name` | The server name the app shows. |
| `serverURL` | The root, `https://host[:port]/`. |
| `slowMs` | Duration of the `slow` command (default 2 seconds). |
| `picture` | Square PNGs by size (64, 128, 256, 512); without one, `avatar` is null. |
| `memberSecret` | Secret behind the server's member id; random by default, so the id changes each start. |
| `people` | People by the owner their phones pair as: one or more adds the feed, two or more direct messages. |
| `publicThreads` | Threads may be public; two or more people only; off by default. |
| `calls` | Calls with the echo voice; off by default. |

The command-line run passes only `store` (memory), `blobs` (appending), `hub`, `name` and `serverURL`.

**Capabilities.** Always: `result-acks-v1`, `chat-requests-v1`, `intent-jobs-v1`, `shortcut-claims-v1`, `questions-v1`, `questions-text-v1`, `questions-lookup-v1`, `uploads-v1`, `multi-attachments-v1`, `events-v1`, `chat-links-v1`, `mentions-v1`, `avatars-v1`, `chat-activity-v1`, `after-yes-activity-v1`. With an appending blob store: `video-v1`. One or more people: `feed-v1`, `feed-visibility-v1`, `feed-visibility-v2`. Two or more: `direct-v1`, `direct-clear-v1`. `calls: true`: `chat-duplex-v1`. Never `chat-voice-v1`. Meanings: [Capabilities and health](../protocol/capabilities-and-health.md).

**Routes** (each specified on its protocol page):

| Route | Auth | Protocol page |
|-------|------|---------------|
| `POST /app-pairing/redeem` | None (pairing code) | [Pairing and setup](../protocol/pairing-and-setup.md) |
| `GET /jobs/<pollKey>` | None (poll key) | [Deliveries](../protocol/deliveries-and-durable-requests.md) |
| `GET /health` | Optional; `authorized` reflects the token | [Capabilities and health](../protocol/capabilities-and-health.md) |
| `POST /` | Bearer token | [Chat request](../protocol/chat-request.md) |
| `POST /deliveries/ack`, `POST /chat-requests/cancel`, `POST /intent-jobs/status` | Bearer token | [Deliveries](../protocol/deliveries-and-durable-requests.md) |
| `POST /shortcuts/claim` | Bearer token | [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md) |
| `GET /questions`, `GET /questions/<id>`, `POST /questions/<id>/answer` | Bearer token | [Questions](../protocol/questions.md) |
| `POST /uploads`, `GET /uploads/<file>`; `HEAD /uploads` (video only) | Bearer token | [Attachments](../protocol/attachments.md) |
| `GET /events`, `POST /chat/activity`, `POST /chat/progress` | Bearer token | [Live events and activity](../protocol/live-events-and-activity.md) |
| `POST /chat/links`, `GET /mentions`, `GET /avatars/<id>` | Bearer token | [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md) |
| `/feed/…`, `POST /questions/<id>/ignore` | Bearer token; with people | [Feed reading](../protocol/feed-reading.md), [Feed writing](../protocol/feed-writing-and-visibility.md) |
| `/direct/…` | Bearer token; two or more people | [Direct messages](../protocol/direct-messages.md) |
| `/chat/duplex` | Bearer token; `calls: true` | [Calls](../protocol/calls.md) |

Errors ([Errors](../protocol/errors.md)): missing or unknown token `401` `UNAUTHORIZED`; unknown path `404` `NOT_FOUND`; malformed or oversized body `400` `BAD_REQUEST`; request id reused with another body `409` `REQUEST_ID_CONFLICT`; feed routes without people `404` `FEED_DISABLED`; direct routes without two people `404` `DIRECT_DISABLED`.

**Chat commands** (whole message, trimmed, lower case):

| Message | Reply |
|---------|-------|
| `question` | A yes/no question with buttons; the answer is acknowledged. |
| `errand` | A yes/no question whose "yes" keeps working, with activity. |
| `dashboard` | A one-section dashboard (metric, tasks, an `ask` action) from `dashboardReply`. |
| `shortcut` | A reply that triggers a Siri Shortcut the app must claim first. |
| `slow` | With a request id: `slowMs` of work, three progress lines (`Step 1 of 3`…), stoppable. |
| File markers | A count of files; with an appending blob store, videos come back as attachments. |
| Ends in a `dashboard-action` marker | `You asked: <request>`. |
| Anything else | `Echo: <message>`, mention markers turned into names. |

In a thread it echoes posts that address it, and `question` asks in the thread.

### Echo call server

[`examples/echo-call-server.ts`](https://github.com/pockethook-app/pockethook-sdk/blob/v0.5.0/examples/echo-call-server.ts) is the smallest server the app can call. It plays back what the caller said after a pause, with no speech service or model ([Calls](../protocol/calls.md), [SDK helpers](feed-direct-and-calls.md)).

```bash
AUTH_TOKEN=a-long-random-secret PORT=3000 bun examples/echo-call-server.ts
```

`AUTH_TOKEN` is required, at least 16 characters; `PORT` defaults to `3000`. Add the server with that token, open the chat, press the call button, speak and pause.

| Route | Behaviour |
|-------|-----------|
| `GET /health` | Advertises `chat-duplex-v1` only; `authorized` is true when the token matches. |
| `POST /` | `Echo: <message>. Press the call button to hear yourself.` |
| `/chat/duplex` | `serveCalls()`: provider name `Echo`, at most 10 minutes per call, one open call at a time. |

Other paths `404` `NOT_FOUND`; wrong token `401` `UNAUTHORIZED`. A turn ends after about 700 ms of quiet and keeps at most 10 seconds of audio. Also exports `ECHO_OFFER`, `connectEcho(session)` and `echoCallServer({ token })`, which the reference server's `calls` option reuses.

### SQLite store

[`examples/sqlite-store.ts`](https://github.com/pockethook-app/pockethook-sdk/blob/v0.5.0/examples/sqlite-store.ts) exports `sqliteStore(path?)` (in memory without a path), a `Store` on `bun:sqlite`, and `sqliteBlobStore(database)`, a `BlobStore` in a second table. See [State, stores and pairing](state-stores-and-pairing.md#sqlite-adapter).

## Related pages

- [Native components](../protocol/components.md) and [Dashboard component](../protocol/components-dashboard.md)
- [Reply items](../protocol/reply-items.md)
- [SDK overview](README.md) and [Chat basics](chat-basics.md) (`text()`, `toResponse()`)
- [Glossary](../reference/glossary.md)

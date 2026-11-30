---
title: "Direct messages between people"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Direct messages between people

One-to-one conversations between two people of the same server, one per pair. No server or model takes part; a mention is only words. Separate from the chat and the feed: the app never calls `/feed` for them. Advertise `direct-v1` (plus `direct-clear-v1` for clear) and answer every route under `/direct`. SDK: `serveDirectMessages()` with your `MessagingDirectory` ([sdk/feed-direct-and-calls.md](../sdk/feed-direct-and-calls.md)). Pro requirements: [ios/pro-and-tabs.md](../ios/pro-and-tabs.md).

## Concepts and ids

| Thing | Id shape | Notes |
|-------|----------|-------|
| Person | `m` + 26 chars of `a-z2-7` | Same ids as mentions. Map every token of a person to one `m…` id: messages belong to the person, not the connection. |
| Conversation | `d` + 26 | |
| Message | `e` + 26 | Never edited; only its author may delete it, and it keeps its place with `deleted: true`. |
| File | `f` + 26 | Fetched only through `GET /direct/files/<id>`. |

- Make ids impossible to guess. The app checks each id's shape before putting it in a URL path.
- **`seq`:** messages are numbered from 1, oldest first. Every mark (read, clear) is a `seq`. `lastSeq` is the newest; 0 means no messages.
- **Empty conversation:** exists only for its opener; in no list or change until its first message.
- **Not present:** left, or access ended. Conversations stay readable, nobody can write; the card shows `with.here: false` and the names last seen.
- **Audience** (server setting): `sharing` (default; only people who share a server) or `everyone`.
- **Receive messages** (per person): off means neither receive nor send; existing messages stay readable.
- If one profile's token gets `401`, `5xx`, or a `403` other than `CANNOT_MESSAGE` or `NOT_ALLOWED` (such as `ACCESS_EXPIRED`), the app tries another profile of the same person on that server.

Times are ISO 8601 UTC (the SDK writes whole seconds, e.g. `2026-11-21T09:30:00Z`). Error envelope: [errors.md](errors.md). Bearer token: [transport-and-auth.md](transport-and-auth.md).

## Who may write to whom

Check on every send, card (`can.send`, `unavailable`) and `GET /direct/people`, in this order; the first failure gives the reason:

| Step | Check | Reason when it fails |
|------|-------|----------------------|
| 1 | Both people are present with access, and they are two different people. | `unavailable` |
| 2 | The writer has Receive messages on. | `you` |
| 3 | The writer has not blocked the other person. | `blocked` |
| 4 | The other person has Receive messages on and has not blocked the writer. | `unavailable` |
| 5 | With audience `sharing`, the two share a server. | `unavailable` |

All pass: `can.send: true`, `unavailable: null`.

- `unavailable` is byte-for-byte identical for a block, Receive off and no shared server.
- An existing conversation is always readable.
- The app reads an unknown reason as `unavailable`; on a card without `can`, it allows writing only when `unavailable` is absent or `null`.
- When an input changes outside the routes (someone leaves, servers no longer shared, audience changed), resend every affected card in both people's changes. SDK: `announceMessagingChange(store, person)`.

## Privacy rules for servers

- **Never give direct messages (words, files, previews) to a model, memory, log or analytics.**
- **Never answer** in a conversation, treat a message as a request, or act on a mention.
- **Not there and not yours are the same:** both get `404 NOT_FOUND`.
- **Marks are private:** the other person never learns of a read mark, archive, mute or clear. No read receipts.
- **Files go to the two people only**, not even to an administrator.
- **No messages as memory:** send `server.memory: false` and no `memory` on cards (as the SDK does).

## Advertising and turning messages off

- Advertise `direct-v1` in `/health` only while messages are on, and `direct-clear-v1` alongside it when you serve `POST …/clear` (the SDK always does). See [capabilities-and-health.md](capabilities-and-health.md).
- While off, answer every `/direct…` route with `404 DIRECT_DISABLED`. The app reads a `404` with no code or `DIRECT_DISABLED` as "off" and rereads `/health`, so every other `404` under `/direct` (unknown paths and methods too) must carry `NOT_FOUND`.
- A messages-and-feed-only connection is the first-party `no-assistant-v1` capability ([pairing-and-setup.md](pairing-and-setup.md)).

## Errors

Every refusal uses the envelope `{"error":{"code","message"}}` with `Cache-Control: no-store`. `reason` sits beside `error`, never inside it. `message` may be in English.

| Code | Status | When | What the app does |
|------|--------|------|-------------------|
| `BAD_REQUEST` | 400 | Query out of range, wrong body, empty message, a token or cursor this route never gave (feed tokens too), naming oneself. | Shows a failure. |
| `UNAUTHORIZED` | 401 | Only when the token opens nothing on this server. | Tries another profile; keeps the saved token. |
| `ACCESS_EXPIRED` | 403 | The person's access to this server has ended. | Tries another profile, else shows access ended. |
| `CANNOT_MESSAGE` | 403 | Opening or sending when the person may not write. Carries `reason`. | Shows why. |
| `NOT_ALLOWED` | 403 | Deleting the other person's message. | Says only one's own. |
| `DIRECT_DISABLED` | 404 | Messages are off on this server. | Reads `/health` again, hides Messages. |
| `NOT_FOUND` | 404 | No such conversation, message, file or route for this person. | Treats it as missing. |
| `REQUEST_ID_CONFLICT` | 409 | See [idempotent send](#post-directconversationsidmessages). | Does not resend. |
| `CHANGES_EXPIRED` | 410 | Change token from the future or older than the 7 days kept. | Rereads the first page. |
| `BUSY` | 503 | The same request id is still being saved. SDK adds `Retry-After: 2`. | Resends later, same id. |

```json
{ "error": { "code": "CANNOT_MESSAGE", "message": "You cannot write to this person now." }, "reason": "unavailable" }
```

Every route below can also answer `401`, `403 ACCESS_EXPIRED` and `404 DIRECT_DISABLED` unless it says otherwise; each lists only its other errors.

## Card schema

One conversation as one person sees it. The app ignores unknown fields and drops only a card without a valid `id` or `activityAt`.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | `d…` id. Required. |
| `kind` | string | Always `"direct"`. |
| `with` | object | The other person (below). |
| `last` | object or null | Newest message as the list shows it. `null` when none, or all cleared by this person. |
| `createdAt` | string | When opened. |
| `activityAt` | string | When its newest message arrived; lists are ordered by it, newest first. Required. |
| `unread` | integer | The other person's messages after `readUpTo`, deleted ones excluded. |
| `readUpTo` | integer | This person's read mark (`seq`). |
| `clearedUpTo` | integer | `direct-clear-v1`: cleared from this person's view (`seq`); 0 when nothing. |
| `lastSeq` | integer | Newest `seq`; 0 when none. |
| `archived` | boolean | Archived by this person. |
| `muted` | boolean | Muted by this person. |
| `revision` | integer | Goes up when a served message changes in place (deleted); the app then rereads the messages. |
| `can` | object | `{"send": boolean}`. |
| `unavailable` | string or null | `you`, `blocked` or `unavailable`; `null` when they may write. |
| `hidden` | string or null | Send `null` (the SDK always does). A non-null card brings nothing else and cannot be shown over this connection. |

`with`:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | `m…` id. |
| `name` | string | Whole name. |
| `short` | string | First name; the app shows it and falls back to `name`. |
| `emoji` | string | Optional. |
| `avatar` | object | Optional, only when the reader may see it (`people-avatars-v1`). Never `null`. Shape: [links-mentions-and-avatars.md](links-mentions-and-avatars.md). |
| `here` | boolean | `false` once they left the server. |

`last`:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | `e…` id. |
| `seq` | integer | Its `seq`. |
| `at` | string | When sent. |
| `by` | object | `{"type":"person","id","name","self", "emoji"?, "avatar"?}`. `name` is the first name; `self` is `true` for the reader's own. |
| `preview` | string | Plain text without markers, at most 280 characters. Empty when deleted. |
| `image` | object or null | First image: `{"id":"f…","width","height","alt":null}`; `width`/`height` may be `null`. |
| `deleted` | boolean | Deleted by its author. |
| `files` | integer | Number of files (`multi-attachments-v1`). |
| `images` | integer | How many are images. |
| `videos` | integer | How many are videos (`video-v1`). |

## GET /direct

- **Method and path:** `GET /direct`
- **Auth:** `Authorization: Bearer <token>`. Any token of the person.
- **Capability:** `direct-v1`

One page of the person's conversations with messages, newest first. Keyset pagination: a conversation that moves up arrives through `/direct/changes`, not on later pages. Reading counts as using messages.

| Query | Type | Meaning |
|-------|------|---------|
| `filter` | string | `all` (default: not archived), `unread` (not archived, something unread) or `archived`. |
| `limit` | integer | 1 to 50, default 25. The app asks for 25. |
| `cursor` | string | `next` of the page before; omit for the first page. |

Only the first page has an `ETag`; send it as `If-None-Match` to get `304` when nothing changed.

`200`:

| Field | Type | Meaning |
|-------|------|---------|
| `viewer` | object | `{"id","name","short", "emoji"?, "avatar"?}`. |
| `conversations` | array | Cards. |
| `next` | string or null | Next cursor; `null` on the last page. |
| `token` | string | Change token for `/direct/changes`. |
| `counts` | object | `{"unread","archived"}`. `unread`: conversations with something unread, neither archived nor muted (the badge). `archived`: archived conversations. |
| `receive` | boolean | The reader's Receive messages switch. |

Cursors and tokens are opaque: 1 to 200 visible ASCII characters, without `"` or `\`.

**Errors:** `400 BAD_REQUEST` (another filter, limit out of range, unknown cursor).

```json
{
  "viewer": { "id": "m7k2m4n6p3r5s7t2v4w6x3y5zaa", "name": "Alex Doe", "short": "Alex" },
  "conversations": [
    {
      "id": "d7k2m4n6p3r5s7t2v4w6x3y5zab", "kind": "direct",
      "with": { "id": "m7k2m4n6p3r5s7t2v4w6x3y5zab", "name": "Sam Roe", "short": "Sam", "here": true },
      "last": {
        "id": "e7k2m4n6p3r5s7t2v4w6x3y5zab", "seq": 12, "at": "2026-11-21T09:30:00Z",
        "by": { "type": "person", "id": "m7k2m4n6p3r5s7t2v4w6x3y5zab", "name": "Sam", "self": false },
        "preview": "See you at six", "image": null, "deleted": false, "files": 0, "images": 0, "videos": 0
      },
      "createdAt": "2026-11-01T18:00:00Z", "activityAt": "2026-11-21T09:30:00Z",
      "unread": 1, "readUpTo": 11, "clearedUpTo": 0, "lastSeq": 12,
      "archived": false, "muted": false, "revision": 0,
      "can": { "send": true }, "unavailable": null, "hidden": null
    }
  ],
  "next": null, "token": "d000000000000042",
  "counts": { "unread": 1, "archived": 0 }, "receive": true
}
```

## GET /direct/changes

- **Method and path:** `GET /direct/changes?since=<token>`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

What changed since a token. Messages and deletions reach both people; marks reach only their maker's devices; a Receive change or block reaches both people of each affected conversation. Keep 7 days of changes; tokens work as in [feed-reading.md](feed-reading.md).

| Query or header | Meaning |
|-----------------|---------|
| `since` | Required. The `token` of the last answer. |
| `If-None-Match` | `"<token>"`: the same token in quotes. |

`304` with `ETag: "<token>"` when nothing changed and `If-None-Match` matches. Otherwise `200` with `ETag: "<new token>"`:

| Field | Type | Meaning |
|-------|------|---------|
| `token` | string | The new token. Required. |
| `conversations` | array | Cards of up to 100 changed conversations; never one without messages. |
| `removed` | array | Ids of conversations that no longer exist for this person. |
| `more` | boolean | Ask again with the new token. The app asks up to 10 times in a row. |
| `counts` | object | `{"unread","archived"}`, as in `GET /direct`. |

**Errors:** `400 BAD_REQUEST` (missing, empty or malformed `since`, or another route's token), `410 CHANGES_EXPIRED`.

```json
{ "token": "d000000000000043", "conversations": [], "removed": [], "more": false, "counts": { "unread": 0, "archived": 0 } }
```

## GET /direct/conversations/\<id\>

- **Method and path:** `GET /direct/conversations/<id>`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

Messages oldest first, with the card. Cleared messages never appear.

| Query | Type | Meaning |
|-------|------|---------|
| `limit` | integer | 1 to 100, default 50. The app asks for 50. |
| `before` | integer | From 1: up to `limit` messages before this `seq`. |
| `after` | integer | From 0: up to `limit` messages after this `seq`. The answer has an `ETag` and answers `304` to `If-None-Match`. |
| `around` | integer | From 1: this `seq`, up to `(limit - 1) / 2` before it and the rest after; the answer includes `hasAfter`. |

At most one of `before`, `after`, `around`; with none, the newest `limit` messages.

`200`:

| Field | Type | Meaning |
|-------|------|---------|
| `conversation` | object | The card (every card field). |
| `messages` | array | Messages, oldest first. |
| `hasBefore` | boolean | Older (not cleared) messages exist. |
| `hasAfter` | boolean | Only with `around`: newer messages follow. |

A message:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | `e…` id. |
| `seq` | integer | Its `seq`. |
| `at` | string | When sent. |
| `by` | object | As in `last.by`. Always a person. |
| `text` | string | Words without markers; mentions as `@Name`, files listed apart. Empty when deleted; may be empty with files only. |
| `attachments` | array | Files (below). Empty when deleted. |
| `requestId` | string or null | Only on the reader's own messages: the request id they were sent with. |
| `deleted` | boolean | Deleted by its author. |

An attachment: `id` (`f…`), `kind` (`image`, `video`, `audio`, `pdf` or `file`), `mime`, `name`, `bytes`, `width`, `height`, `durationMs` (each may be `null`), `alt: null`, `source: null`, and `thumb` (`/direct/files/<id>?size=thumb` for an image or a video with a poster, else `null`). Shared with the feed: [attachments.md](attachments.md).

**Errors:** `400 BAD_REQUEST` (number out of range, `around=0`, more than one of `before`/`after`/`around`), `404 NOT_FOUND`.

```bash
curl -s "https://example.com/direct/conversations/d7k2m4n6p3r5s7t2v4w6x3y5zab?after=11&limit=50" \
  -H "Authorization: Bearer $TOKEN"
```

## GET /direct/people

- **Method and path:** `GET /direct/people`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

The people the reader may write to now, never the reader, with no hint of why others are missing; empty while Receive is off. Has an `ETag` (`304` to `If-None-Match`). No query, no body.

`200`:

| Field | Type | Meaning |
|-------|------|---------|
| `people` | array | Each: `id`, `name`, `short`, `emoji`?, `avatar`?, `hint` (short line under the name in the reader's language, such as shared servers; may be empty), `conversation` (existing `d…` id or `null`), `usesMessages` (a device of theirs read messages within the last 30 days). |
| `receive` | boolean | The reader's Receive messages switch. |
| `audience` | string | `sharing` or `everyone`. |

**Errors:** only the common ones.

```json
{
  "people": [
    { "id": "m7k2m4n6p3r5s7t2v4w6x3y5zab", "name": "Sam Roe", "short": "Sam", "hint": "On Home",
      "conversation": "d7k2m4n6p3r5s7t2v4w6x3y5zab", "usesMessages": true }
  ],
  "receive": true, "audience": "sharing"
}
```

## GET /direct/files/\<id\>

- **Method and path:** `GET /direct/files/<id>` and `HEAD /direct/files/<id>`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

A message file, only for the two people of its conversation.

| Query or header | Meaning |
|-----------------|---------|
| `size` | Optional; only `thumb`. Image: a thumbnail (the SDK serves a JPEG of at most 600 px on its longer side from your thumbnail function, else the whole image). Video: its poster JPEG, or `404` when none (the app shows an icon). Other files: the file itself. |
| `Range`, `If-Range` | Byte ranges, as for uploads ([attachments.md](attachments.md)). |
| `If-None-Match` | `"<id>"`, or `"<id>-thumb"` for a thumbnail. |

Response: the bytes with `Content-Type`, `ETag: "<id>"` (`"<id>-thumb"` for a thumbnail), `Cache-Control: private, max-age=31536000, immutable` and `X-Content-Type-Options: nosniff`. A matching `If-None-Match` gets `304`; ranges get `206`. Video duration and size use the upload headers (`video-v1`). `HEAD` sends the same headers without a body.

**Errors (exactly these):** `400 BAD_REQUEST` (another `size`), `401`, `404 NOT_FOUND`, `404 DIRECT_DISABLED`.

```bash
curl -s -o thumb.jpg "https://example.com/direct/files/f7k2m4n6p3r5s7t2v4w6x3y5zab?size=thumb" \
  -H "Authorization: Bearer $TOKEN"
```

## POST /direct/conversations

- **Method and path:** `POST /direct/conversations`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

Returns the pair's existing conversation (even if writing is no longer allowed), or creates an empty one if the reader may write now. Never two per pair, even under simultaneous opens.

Body, `Content-Type: application/json`, exactly:

| Field | Type | Meaning |
|-------|------|---------|
| `with` | string | `m…` id of the other person. |

Response: `200` `{"conversation": <card>}`.

**Errors:** `400 BAD_REQUEST` (another body, or the reader's own id), `403 CANNOT_MESSAGE` with `reason` (no conversation yet and they may not write), `404 NOT_FOUND` (nobody of this server).

```bash
curl -s -X POST https://example.com/direct/conversations \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"with":"m7k2m4n6p3r5s7t2v4w6x3y5zab"}'
```

## POST /direct/conversations/\<id\>/messages

- **Method and path:** `POST /direct/conversations/<id>/messages`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`

| Header or field | Meaning |
|-----------------|---------|
| `x-pockethook-request-id` | Required. 1 to 128 characters. The app uses the message's local id. |
| `text` | Required. 1 to 10,000 grapheme clusters, not only spaces. May carry file and mention markers. Other body fields are ignored. |

The body is at most 160,000 bytes (the other writing routes: 4,096 bytes).

- **Mentions** become plain `@Name` and do nothing else ([links-mentions-and-avatars.md](links-mentions-and-avatars.md)).
- **Files:** the first 10 files the markers name, each counted once, move from the sender's uploads to the message, with any video details and poster. Markers of files that are not the sender's are dropped ([attachments.md](attachments.md)). No words and no files left: `400`.

Idempotent send:

- Same request id, same words, same conversation = the same message, kept once; a repeat (even concurrent) gets the same `200`.
- Same id with other words, another conversation, or a message deleted since: `409 REQUEST_ID_CONFLICT`.
- Request ids are per person.
- While another call saves the same id, the SDK waits up to 5 seconds, then answers `503 BUSY` with `Retry-After: 2`. A send that stopped halfway is finished by the next send with the same id.
- Keep request ids at least as long as the app may resend: it waits up to 20 seconds for an answer, keeps an unsent message 30 minutes and retries after 5, 30 and 120 seconds with the same id. The SDK forgets them 7 days after the message was kept.

Once kept: the conversation moves to the top, the sender's read mark moves to it, it leaves the other person's archive unless muted, and both see it in their changes.

`200`:

| Field | Type | Meaning |
|-------|------|---------|
| `requestId` | string | The request id. |
| `message` | object | The message as kept (message schema above). |
| `conversation` | object | The card as the sender sees it now. |

**Errors:** `400 BAD_REQUEST` (no request id, empty or too long text, nothing left to send, body too large), `403 CANNOT_MESSAGE` with `reason`, `404 NOT_FOUND`, `409 REQUEST_ID_CONFLICT`, `503 BUSY`.

```bash
curl -s -X POST https://example.com/direct/conversations/d7k2m4n6p3r5s7t2v4w6x3y5zab/messages \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-pockethook-request-id: 6f1c2a4e-8b0d-4c3a-9e57-1a2b3c4d5e6f" \
  -d '{"text":"See you at six"}'
```

## Marks and delete

Marks reach only the reader's devices (delete reaches both people). Each also answers `404 NOT_FOUND` (not the reader's conversation) and `400 BAD_REQUEST` (wrong body).

### POST /direct/conversations/\<id\>/read

- **Method and path:** `POST /direct/conversations/<id>/read`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** `{"upTo": n}`, a whole number of 0 or more. Never moves back or past `lastSeq`.
- **Response:** `200` `{"id", "readUpTo", "unread"}`.
- **Example:** `{"upTo": 12}` → `{"id":"d7k2m4n6p3r5s7t2v4w6x3y5zab","readUpTo":12,"unread":0}`

### POST /direct/conversations/\<id\>/archive and /unarchive

- **Method and path:** `POST /direct/conversations/<id>/archive`, `POST /direct/conversations/<id>/unarchive`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** no fields; the app sends `{}`. Idempotent.
- **Response:** `200` `{"id", "archived"}`.
- **Example:** `POST …/archive` → `{"id":"d7k2m4n6p3r5s7t2v4w6x3y5zab","archived":true}`

### POST /direct/conversations/\<id\>/mute

- **Method and path:** `POST /direct/conversations/<id>/mute`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** `{"muted": true|false}`. Idempotent.
- **Response:** `200` `{"id", "muted"}`. A muted conversation is not in `counts.unread` and does not leave the archive on a new message.
- **Example:** `{"muted": true}` → `{"id":"d7k2m4n6p3r5s7t2v4w6x3y5zab","muted":true}`

### POST /direct/conversations/\<id\>/messages/\<id\>/delete

- **Method and path:** `POST /direct/conversations/<conversation>/messages/<message>/delete`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** no body.
- **Response:** `200` `{"id": "<message id>", "deleted": true}`; a repeat gets the same. The message keeps its place with empty `text` and no attachments, its files' bytes are removed, `revision` goes up, and both people see the change.
- **Errors:** `403 NOT_ALLOWED` (the other person's message), `404 NOT_FOUND` (not in this conversation).
- **Example:** `POST /direct/conversations/d7k2m4n6p3r5s7t2v4w6x3y5zab/messages/e7k2m4n6p3r5s7t2v4w6x3y5zab/delete` → `{"id":"e7k2m4n6p3r5s7t2v4w6x3y5zab","deleted":true}`

## Clear (direct-clear-v1)

- **Method and path:** `POST /direct/conversations/<id>/clear`
- **Auth:** bearer token of the person.
- **Capability:** `direct-clear-v1` (alongside `direct-v1`)

Hides messages up to a `seq` from the reader's view only; nothing is deleted. Never moves back or past `lastSeq`; the read mark moves up to it.

- **Request:** exactly `{"upTo": n}`, a whole number of 0 or more (a boolean or fraction gets `400`). To clear everything, send the card's `lastSeq`.
- **Response:** `200` `{"conversation": <card>}` with `clearedUpTo` set, and `last: null` when nothing is left. A fully cleared conversation does not show in the app's archived list.
- **Errors:** `400 BAD_REQUEST`, `404 NOT_FOUND`.

```bash
curl -s -X POST https://example.com/direct/conversations/d7k2m4n6p3r5s7t2v4w6x3y5zab/clear \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"upTo":12}'
```

## Preferences and blocks

### GET /direct/prefs

- **Method and path:** `GET /direct/prefs`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** no query, no body.
- **Response:** `200`:

| Field | Type | Meaning |
|-------|------|---------|
| `receive` | boolean | Receive messages. |
| `blocked` | array | People the reader blocked who are still known to the server: `{"id","name","short", "emoji"?, "avatar"?}`. |
| `server` | object | `{"audience", "memory"}`: `audience` is `sharing` or `everyone`; `memory` is `false` (the SDK always sends `false`). |

- **Errors:** only the common ones.
- **Example:** `{"receive":true,"blocked":[],"server":{"audience":"sharing","memory":false}}`

### PUT /direct/prefs

- **Method and path:** `PUT /direct/prefs`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** `{"receive": true|false}`. Ignore unknown fields. `blocked` and `server` are read-only.
- **Response:** `200`, the same body as `GET /direct/prefs`. The change reaches both people's cards in each of the reader's conversations (`unavailable: "you"` for the reader, `unavailable` for the other person).
- **Errors:** `400 BAD_REQUEST` (not an object, or a non-boolean `receive`).
- **Example:** `{"receive": false}` → `{"receive":false,"blocked":[],"server":{"audience":"sharing","memory":false}}`

### POST /direct/blocks

- **Method and path:** `POST /direct/blocks`
- **Auth:** bearer token of the person.
- **Capability:** `direct-v1`
- **Request:** exactly `{"person": "m…", "blocked": true|false}`.
- **Response:** `200` `{"person", "blocked"}`. Idempotent. While on, neither can write; the blocker sees `blocked`, the other `unavailable`; both cards change.
- **Errors:** `400 BAD_REQUEST` (another body, or the reader's own id), `404 NOT_FOUND` (nobody of this server).
- **Example:** `{"person":"m7k2m4n6p3r5s7t2v4w6x3y5zab","blocked":true}` → the same object.

## Poll summary for direct messages

When the app reads the polling address ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)) with `Accept: application/json`, the answer may carry a `direct` object beside `pending`, `jobs` and `feed`, never inside `feed`.

| Field | Type | Meaning |
|-------|------|---------|
| `token` | string | The person's current direct-messages change token (opaque, 1 to 200 characters). |
| `unread` | integer | Conversations with something unread, neither archived nor muted. |

```json
{ "pending": false, "jobs": [], "direct": { "token": "d000000000000043", "unread": 1 } }
```

- Include `direct` only for a person with Receive on who used messages within the last 30 days (a device read `GET /direct` or `GET /direct/changes`; your own web page does not count: `countsAsUse: false`). SDK: `messagingSummary()` returns `null` otherwise.
- Never any content.
- A token different from the app's makes it read `/direct/changes`; `unread` drives the badge until then.
- `pending` still counts jobs only; without `Accept: application/json` the answer stays plain `true` or `false`.

## Polling

- While Messages is on screen the app reads `/direct/changes` every 15 seconds, slowing to 30 after four `304`s in a row. Make the `304` path cheap.
- Live events can tell the app sooner with the `direct` topic, sent to every open channel of each person whose changes moved ([live-events-and-activity.md](live-events-and-activity.md)).
- Prune each person's changes and request ids now and then; the SDK keeps 7 days of each (`pruneMessaging()`).

## Related pages

- [sdk/feed-direct-and-calls.md](../sdk/feed-direct-and-calls.md): `serveDirectMessages()`, `MessagingDirectory` and the store.
- [ios/feed-people-and-calls.md](../ios/feed-people-and-calls.md): what the person sees in the app.
- [mac-server/protocol-support.md](../mac-server/protocol-support.md): what the Mac Server serves.
- [reference/glossary.md](../reference/glossary.md)

---
title: "Feed of threads: concepts and reading"
audience: server implementer, AI agent
applies_to: iPhone app 2.0 (Pro); Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Feed of threads: concepts and reading

The Feed shows one person's threads on your server. This page covers the `feed-v1` objects and the read routes. Writing, people and visibility are on [Feed: writing and visibility](feed-writing-and-visibility.md). The Feed tab needs Pro ([Pro and tabs](../ios/pro-and-tabs.md)); the SDK has the feed from 0.5.0.

## Concepts

| Term | Meaning |
|------|---------|
| Thread | One subject with posts; one or more people and at most one server (yours). Id prefix `t`. |
| Post | One entry, by a person, the server or the system. Id prefix `e`. `seq` grows by one within the thread. |
| Note | A post with `by.type: "system"` and a `note` object recording a change (join, title, deletion). |
| Viewer | The person found from the bearer token, named `viewer` in answers. All their tokens open the same Feed; the app merges profiles with the same `viewer.id` and may retry with another token of the person. |
| Card | A thread as the viewer sees it now. |
| Main thread | The server's ordinary chat. Never served through Feed routes. |
| Turn | Server work for a post that asks it something. See [Feed: writing and visibility](feed-writing-and-visibility.md). |

Shared terms: [glossary](../reference/glossary.md).

## Capabilities and features

| Name | Where | Meaning |
|------|-------|---------|
| `feed-v1` | `X-PocketHook-Capabilities` | You serve the Feed routes. Advertise only while the Feed is on. |
| `feed-visibility-v1` | `X-PocketHook-Capabilities` | Threads can be open to readers. The app adds `readers=1`. Kept for older apps. |
| `feed-visibility-v2` | `X-PocketHook-Capabilities` | Threads can be public. The app adds `public=1`. Implement this on a new server. |
| `search` | `features` of `GET /feed/prefs` | You answer `GET /feed?q=`. The app sends `q` only then; a server that ignores `q` would return the whole Feed as results. |

Discovery: [Capabilities and health](capabilities-and-health.md). `features` and `GET /feed/prefs`: [Feed: writing and visibility](feed-writing-and-visibility.md).

### `readers=1` and `public=1`

| Flag | Sent when the server advertises | Routes | Asks for |
|------|-------------------------------|--------|----------|
| `readers=1` | `feed-visibility-v1` | `GET /feed`, `GET /feed?q=`, `GET /feed/changes` | Also the open threads the viewer only reads (`role: "reader"`). |
| `public=1` | `feed-visibility-v2` | Those three and `GET /feed/threads/<id>` | Also public threads (`visibility: "open"`, `everyone: true`). |

Without a flag, leave those threads out; without `public=1`, a public thread answers as if it did not exist. Thread detail reads only `public`. When a server starts advertising either capability, the app discards its change token and rereads the first page.

## Ids and the checks the app makes

Feed ids are prefix ids: one letter and 26 characters of `a-z2-7`, 27 in total (`t` thread, `e` post, `f` file, `m` person or server, `q` question). See [Conventions and versioning](../reference/conventions-and-versioning.md#prefix-ids); `m` ids are the ones mention markers use ([Links, mentions and avatars](links-mentions-and-avatars.md)). Cursors and tokens: [other identifiers](../reference/conventions-and-versioning.md#other-identifiers).

The app ignores unknown fields and drops only the failing object:

| Object | Dropped when |
|--------|--------------|
| Card | `id` not a valid `t` id, or `activityAt` missing or not a date |
| Post | `id` or `seq` missing, or `at` missing or not a date |
| Attachment | `id` not a valid `f` id |
| `first.image`, `last.image` | `id` not a valid `f` id (only the image is dropped) |
| `readers[]` entry | `id` not a valid `m` id |
| `removed[]` entry | not a valid `t` id |
| `next`, `token` of a page | not 1 to 200 visible ASCII characters without `"` or `\` (value ignored) |
| Change answer | `token` missing or invalid (whole answer rejected) |

The app never puts a malformed id in a URL path.

## Common rules

- **Auth.** `Authorization: Bearer <token>` from any active connection of the person; the token maps to the viewer's `m` id. A token that opens nothing gets `401`. See [Transport and auth](transport-and-auth.md).
- **Feed off.** Answer every Feed route `404 FEED_DISABLED` and do not advertise `feed-v1`. The app reads a codeless `404` the same way, so every Feed "not found" must carry its code.
- **Dates.** ISO 8601 UTC, to the second; fractional seconds accepted. See [dates](../reference/conventions-and-versioning.md#dates-and-times).
- **No caching.** `Cache-Control: no-store` on every JSON answer, refusals included. Files differ ([below](#get-and-head-feedfilesid)).
- **Conditional requests.** Where a route gives an `ETag`, the app sends `If-None-Match` and expects `304` with no body. See [caching headers](../reference/conventions-and-versioning.md#caching-headers).
- **Language.** Write notes and server text in the `Accept-Language` the app sends. See [language](../reference/conventions-and-versioning.md#language).
- **Not yours means not found.** A thread, post or file the viewer may not see answers exactly like a missing one.
- **App headers.** `Accept: application/json` (files: `Accept: image/*, */*`); timeout 15 seconds (files 30).

## Cards

Returned by `GET /feed`, `GET /feed/changes`, `GET /feed/threads/<id>` and several write routes. A missing field takes the default below.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The `t` id. Required. |
| `kind` | string | `thread`. The app knows `task` and `main`; other values read as `thread`; `main` is dropped. |
| `title` | string or null | One line, at most 80 characters (the app cleans and cuts). Without one the app shows `first.preview`. |
| `titleSource` | string or null | `person`, `task`, `rule` or `auto`. Read only with a title. |
| `server` | object or null | `{id, name, emoji, avatar}`, no `type`; `emoji` always `""`. `null` for people only. |
| `assistants` | array of references | Servers the viewer may ask here: yours or none. |
| `conversation` | boolean | Always `false` unless you keep chat groups as threads. |
| `people` | array | People now in it, viewer first: `{id, name, short, self?, emoji?, avatar?}`. |
| `startedBy` | reference | Who started it. |
| `first` | preview or null | First post the viewer sees. |
| `last` | preview or null | Newest post, with `by`, `answersYou`, `mentionsYou`. |
| `replies` | integer | Posts after `first`, notes not counted. |
| `createdAt` | date | When made. |
| `activityAt` | date | Last activity, to the second; list order. Required. |
| `status` | string or null | `working`, `needs_reply` (question for the viewer), `waiting` (question for someone else), `done` or `null`. Unknown reads as `null`. |
| `waitingFor` | person or null | With `waiting`: whose question. |
| `unread` | integer | Others' posts after `readUpTo`, server posts and notes included. |
| `readUpTo` | integer | The viewer's read mark (a `seq`). |
| `lastSeq` | integer | `seq` of the newest post. |
| `clearedUpTo` | integer | Posts up to this `seq` are cleared from the viewer's view; capped at `lastSeq`. |
| `archived`, `muted` | boolean | Set by the viewer. |
| `remembers` | boolean | Default `true`; `false` when the server's memory of the thread is off. |
| `task` | object or null | `null` unless you serve the optional scheduled-tasks group. |
| `hidden` | string or null | Non-null (for example `"route"`) when this route cannot show the thread; the card shows nothing else and takes no posts. |
| `can` | object | See [Card permissions](#card-permissions-can). |
| `forYou` | object | `{reply, mention, added, addedBy}`: `seq` of the newest server post answering the viewer, of the newest post of someone else mentioning them, of where someone else brought them in (`1` from the start; `null` for the starter), and who did. |
| `revision` | integer | Rises when a served post changes in place (deleted); the app refetches that thread's posts. |
| `visibility` | string | `private` or `open` (`feed-visibility-v1`). |
| `role` | string | `participant`, or `reader` for an open thread the viewer only reads. Others ignored. |
| `readers` | array of references | Who else sees an open thread; in a public thread, only those the viewer may know by name. |
| `readersMore` | integer | Public thread: unnamed readers. Read only with `everyone: true`. |
| `everyone` | boolean | `true` for public (`feed-visibility-v2`). Read only with `visibility: "open"`. |
| `peopleContext` | boolean | `false` unless each person's servers may look at an open thread between people. |
| `addressing` | string or null | `mention`: with more than one person, only a mentioned server replies. |
| `spaceMemory` | boolean | `false` unless your servers may use what members share in the thread. |
| `match` | object | Search cards only. See [GET /feed?q=](#get-feedq). |

### Previews (`first`, `last`)

| Field | Type | Meaning |
|-------|------|---------|
| `id`, `seq`, `at` | string, integer, date | The post's id, `seq` and time. |
| `by` | reference | Author (always on `last`). |
| `preview` | string | Plain words, at most 280 characters: no markers, no `Button:` lines, mentions as `@Name`. |
| `image` | object or null | First image: `{id, width, height, alt}`. |
| `files`, `images`, `videos` | integer | File count, and how many are images and videos. |
| `answersYou` | boolean | `last` only: a server post answering the viewer. |
| `mentionsYou` | boolean | `last` only: someone else's post mentioning the viewer. |

### References

| Field | Type | Meaning |
|-------|------|---------|
| `type` | string | `person`, `server` or `system`. |
| `id` | string | The `m` id; absent for `system`. |
| `name` | string | Name to show; a person's short name in a reference. |
| `short` | string | First name where both are carried (`people`, `viewer`); preferred by the app. |
| `self` | boolean | `true` for the viewer. |
| `emoji` | string | The person's own emoji, shown as given; a server's is `""`. |
| `avatar` | object or null | See [Links, mentions and avatars](links-mentions-and-avatars.md). Left out when the viewer may not see it; none for the system. |

`waitingFor`, `question.for` and `working.for` write a person without `type` (`name` is the short name, `self` may be added); card `server` has no `type` either.

### Card permissions (`can`)

The app shows each action from these and never works them out itself.

| Field | Allows |
|-------|--------|
| `post` | Posting. |
| `addPeople` | Adding people. |
| `removePeople` | Taking someone out (normally the creator, while someone else is in). |
| `leave` | Leaving. |
| `removeFromMemory` | Memory actions; `false` unless you serve the optional memory group. |
| `delete` | Deleting for everyone. |
| `rename` | Changing the title; used only when `features` lists `titles`. |
| `clear` | Clearing posts from one's own view. |
| `assistants` | Changing the thread's servers; `false` with at most your server. |
| `join` | A reader may answer and become a participant (`feed-visibility-v1`). |
| `changeVisibility` | "Make Private" or opening the thread (normally the creator). |
| `ask` | The viewer's mention of the server makes it act (`feed-visibility-v2`). |
| `addOutsiders` | People without access to the server may be added (`feed-visibility-v2`). |

A missing field reads as `false`; without `feed-visibility-v2`, `ask` and `addOutsiders` are not sent (the app then reads `spaceMemory` for `addOutsiders`). A card with no `can` may be posted to, so send every field.

### Counts

On list and change answers. Archived threads and threads the viewer only reads never count in `unread`, `pending` or `attention`. The app adds the counts of each server.

| Field | Meaning |
|-------|---------|
| `unread` | Threads not archived with something unread. |
| `pending` | Threads not archived with a question waiting for the viewer. |
| `archived` | Archived threads. |
| `attention` | Unread or pending, each once; a muted thread only while a question waits. Shown on the Apple Watch. May be missing on older servers. |

## Errors

Envelope `{"error":{"code","message"}}` with `Cache-Control: no-store`; carried data (`people`, `limit`, `reason`, `assistants`) goes beside `error`. See [Errors](errors.md); writing codes are explained on [Feed: writing and visibility](feed-writing-and-visibility.md).

| Code | Status | Meaning |
|------|--------|---------|
| `BAD_REQUEST` | 400 | Query or body not valid. |
| `MENTIONS_MISMATCH` | 400 | Not everyone the thread is for is mentioned. Carries `people`, `assistants`. |
| `UNAUTHORIZED` | 401 | Token opens nothing; the app may try another token. |
| `ACCESS_EXPIRED` | 403 | The person's access ended. |
| `NOT_ALLOWED` | 403 | Not allowed here or for this person; no other token is tried. |
| `LOCAL_ONLY_ROUTE` | 403 | Route refused for this person on this connection. |
| `FEED_DISABLED` | 404 | Feed off; the app stops showing it. A codeless `404` means the same. |
| `NOT_FOUND` | 404 | No such thread, file or question for this viewer; the app drops the thread. |
| `POST_NOT_FOUND` | 404 | Post not in this thread; the thread exists. |
| `MAIN_THREAD` | 409 | The id is a main thread: use the chat. |
| `REQUEST_ID_CONFLICT` | 409 | Request id used for something else. |
| `READ_ONLY` | 409 | Thread can only be read now. |
| `NO_ACCESS` | 409 | Someone cannot be in a thread with this server. Carries `people`. |
| `TOO_MANY_PEOPLE` | 409 | Too many people. Carries `limit`. |
| `LAST_PERSON` | 409 | The last person cannot leave. |
| `HAS_SERVER` | 409 | The thread already has a server. |
| `LOCAL_ONLY_CONFLICT` | 409 | Someone limits which models may read it and the server has none within that limit. |
| `WRONG_THREAD` | 409 | Scheduled-tasks group: the thread cannot take this task. |
| `NOT_ON_THIS_SERVER` | 409 | A named server is not on this server. |
| `OPEN_NOT_ALLOWED` | 409 | Cannot be opened. Carries `reason` (`people`, `personal` or `setting`). |
| `NEW_SHARED_CONVERSATION_REQUIRED` | 409 | Start a new thread for this. |
| `READERS_CHANGED` | 409 | Someone the app did not name would now read it. Carries `people`. |
| `BUSY` | 429 or 409 | `429` with `Retry-After`: retry later. `409`: a running turn keeps the thread from being made public. |
| `THREAD_DELETED` | 410 | Deleted for everyone; the app drops it. |
| `CHANGES_EXPIRED` | 410 | Change token too old or unknown; the app rereads the first page. Any other `410` reads this way. |

SDK 0.5.0: `feedRefusalResponse(code, fields?)` builds these with the right status, except `MAIN_THREAD`, `HAS_SERVER`, `LOCAL_ONLY_CONFLICT`, `WRONG_THREAD` and `LOCAL_ONLY_ROUTE`.

## GET /feed

One page of the viewer's threads, newest activity first.

- **Method and path:** `GET /feed`
- **Auth:** bearer token of the person
- **Capability:** `feed-v1`

**Request**

| Query field | Type | Rule |
|-------------|------|------|
| `filter` | string | `all` (default), `pending`, `shared`, `unread` or `archived`. Other values `400`. |
| `server` | string | Optional. A server's `m` id, or `none` (people only; sent only when `features` lists `peopleOnly`). |
| `limit` | integer | 1 to 50; default 25. The app sends 25. |
| `cursor` | string | `next` of the previous page; absent for the first. Opaque, at most 200 characters. One you never gave is `400`. |
| `readers`, `public` | `1` | See [`readers=1` and `public=1`](#readers1-and-public1). |
| `q` | string | Search. See [GET /feed?q=](#get-feedq). |
| `include` | `main` | Optional, unused by the app; may be ignored. |

Header: `If-None-Match` with the first page's `ETag`, only without `cursor`.

| Filter | Threads (not archived unless noted) |
|--------|---------|
| `all` | Every thread. |
| `pending` | `status: "needs_reply"`. |
| `shared` | More than one person. (Filtering locally, the app also counts reader-only threads.) |
| `unread` | `unread` above 0. |
| `archived` | Archived threads. |

Order: `activityAt` descending in whole seconds, then `id` descending. Keyset paging: a thread that moves up is not repeated on later pages; it arrives through `GET /feed/changes`.

**Response** `200`, `Content-Type: application/json`, `Cache-Control: no-store`. The first page (no `cursor`, no `q`) carries an `ETag` that changes whenever any card the viewer sees changes and differs by `filter`, `server` and both flags; matching `If-None-Match` gets `304`. (The SDK writes `"<token>:<filter>:<server>"` plus the flags; treat it as opaque.)

| Field | Type | Meaning |
|-------|------|---------|
| `viewer` | object | `{id, name, short, self, emoji?, avatar?}`. |
| `connection` | object | `{server}`: `m` id of the server behind this token, or `null`. |
| `threads` | array of cards | This page. |
| `next` | string or null | Next cursor; `null` on the last page. |
| `token` | string | Change token for `GET /feed/changes`. |
| `counts` | object | Whole-Feed [counts](#counts). |

**Errors:** `400 BAD_REQUEST`, `401`, `403 ACCESS_EXPIRED`, `404 FEED_DISABLED`.

**Example** (card shortened; every field is under [Cards](#cards))

```bash
curl "https://example.com/feed?filter=all&limit=25&public=1" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

```json
{
  "viewer": { "id": "mq3x7k2b4n5d6f7g2h3j4k5l6m7", "name": "Alex Doe", "short": "Alex", "self": true },
  "connection": { "server": "mz2y3x4w5v6u7t2s3r4q5p6o7n2" },
  "threads": [
    { "id": "tb7k2q4xmz5wd3hrc6np2jvalye", "kind": "thread", "title": "Weekend plans",
      "activityAt": "2026-11-20T09:00:04Z", "status": "done", "unread": 1, "readUpTo": 1, "lastSeq": 2,
      "last": { "id": "eb3c4d5e6f7g2h3i4j5k6l7m2n3", "seq": 2, "at": "2026-11-20T09:00:04Z",
                "by": { "type": "server", "id": "mz2y3x4w5v6u7t2s3r4q5p6o7n2", "name": "Home", "avatar": null },
                "preview": "Sunny, 21 degrees.", "answersYou": true },
      "can": { "post": true, "delete": true } }
  ],
  "next": null,
  "token": "f000000000000417.000000000000012",
  "counts": { "unread": 1, "pending": 0, "archived": 3, "attention": 1 }
}
```

## GET /feed?q=

Search. Same route as `GET /feed`, with `q`.

- **Method and path:** `GET /feed?q=<words>`
- **Auth:** bearer token of the person
- **Capability:** `feed-v1`, with `search` in `features` of `GET /feed/prefs`

**Request**

| Query field | Type | Rule |
|-------------|------|------|
| `q` | string | 1 to 100 characters after trimming; empty or longer is `400`. The app collapses white space and cuts to 100. |
| `filter`, `server`, `limit`, `cursor`, `readers`, `public` | | As in [GET /feed](#get-feed). `filter=all` also searches archived threads. |

No `If-None-Match` is sent.

**Response** `200`, same envelope as `GET /feed`, no `ETag`. Only matching threads, usual order and paging. Each card carries `match`:

| Field | Type | Meaning |
|-------|------|---------|
| `match.in` | string | `post`, `file` or `title`. Unknown reads as `post`. |
| `match.seq` | integer or null | Newest matching post, or the post carrying the file; `null` for `title`. |
| `match.snippet` | string or null | `post`: words around the first hit, at most 160 characters including any `…`. `file`: the file name. `title`: `null`. |

The app shows at most 200 characters of a snippet. Matching is your choice; the SDK's rules are on [Feed, direct messages and calls in the SDK](../sdk/feed-direct-and-calls.md). In the SDK a post hit beats a file hit, a file hit beats the title, the snippet starts about 50 characters before the hit at a word start, and a query with no letter or digit finds nothing.

**Errors:** `400 BAD_REQUEST` (empty or too long `q`), and those of `GET /feed`.

**Example** (card shortened)

```bash
curl "https://example.com/feed?q=weather%20saturday&filter=all&limit=25" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

```json
{
  "viewer": { "id": "mq3x7k2b4n5d6f7g2h3j4k5l6m7", "name": "Alex Doe", "short": "Alex", "self": true },
  "connection": { "server": "mz2y3x4w5v6u7t2s3r4q5p6o7n2" },
  "threads": [
    { "id": "tb7k2q4xmz5wd3hrc6np2jvalye", "kind": "thread", "activityAt": "2026-11-20T09:00:04Z",
      "match": { "in": "post", "seq": 1, "snippet": "@Home what is the weather on Saturday?" } }
  ],
  "next": null,
  "token": "f000000000000417.000000000000012",
  "counts": { "unread": 1, "pending": 0, "archived": 3, "attention": 1 }
}
```

## GET /feed/changes

What changed since a change token. The app's most frequent Feed call; almost every answer should be `304`.

- **Method and path:** `GET /feed/changes?since=<token>`
- **Auth:** bearer token of the person
- **Capability:** `feed-v1`

**Request**

| Field | Where | Rule |
|-------|-------|------|
| `since` | query | Required. Latest `token` from `GET /feed` or `GET /feed/changes`. Missing, empty, malformed or another route's token (such as `/direct/changes`) is `400`. |
| `readers`, `public` | query | `1`; see [`readers=1` and `public=1`](#readers1-and-public1). |
| `If-None-Match` | header | The same token in quotes: `"<token>"`. |

**Response** `304`, no body, `ETag: "<token>"` when nothing changed. Otherwise `200` with `ETag` set to the new token in quotes:

| Field | Type | Meaning |
|-------|------|---------|
| `token` | string | Token for next time. Required. |
| `threads` | array of cards | Current card of each changed thread, at most 100, each once. |
| `removed` | array of strings | Thread ids gone for the viewer (deleted, left, taken out). |
| `counts` | object | Whole-Feed counts. |
| `more` | boolean | More changed; the app asks again at once, up to ten rounds. |

**Errors:** `400 BAD_REQUEST`, `410 CHANGES_EXPIRED`, `401`, `403 ACCESS_EXPIRED`, `404 FEED_DISABLED`.

### Change tokens

- Opaque: 1 to 200 visible ASCII characters without `"` or `\`. The app never parses it.
- It means "everything up to here" in one person's change log. A post or note is a change for everyone in the thread; a read mark, archive or mute for that person only; a change in a public thread for everyone who reads public threads.
- Prune old changes; the SDK keeps 7 days by default (`pruneFeed()`).
- Answer `410 CHANGES_EXPIRED` for a token whose following changes were pruned, or one from the future (a store restored from an older copy). The app then rereads the first page.
- When something a card shows changes outside a thread (a name, access, who may see a picture), record a change for those affected. The SDK does this with `announceFeedChange()`.

The same rules apply to `GET /direct/changes` ([Direct messages](direct-messages.md)).

**Example**

```bash
curl "https://example.com/feed/changes?since=f000000000000417.000000000000012&public=1" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'If-None-Match: "f000000000000417.000000000000012"'
```

```json
{
  "token": "f000000000000419.000000000000012",
  "threads": [],
  "removed": ["tc4d5e6f7g2h3i4j5k6l7m2n3o4"],
  "counts": { "unread": 1, "pending": 0, "archived": 2, "attention": 1 },
  "more": false
}
```

## GET /feed/threads/\<id\>

A thread's card and posts.

- **Method and path:** `GET /feed/threads/<id>`
- **Auth:** bearer token of the person
- **Capability:** `feed-v1`

**Request**

| Query field | Type | Rule |
|-------------|------|------|
| `limit` | integer | 1 to 100; default 50. The app sends 50 unless it uses `after`. |
| `before` | integer | Optional, from 1: up to `limit` posts before this `seq`. |
| `after` | integer | Optional, from 0: up to `limit` posts after this `seq`. |
| `public` | `1` | See [`readers=1` and `public=1`](#readers1-and-public1). |

Both `before` and `after` is `400`; neither gives the newest `limit` posts. With `after`, the app sends `If-None-Match` with that thread's last `ETag`.

**Response** `200`. With `after`, it carries an `ETag`; a match gets `304`.

| Field | Type | Meaning |
|-------|------|---------|
| `thread` | card | The thread now. |
| `posts` | array of posts | Oldest first (the app sorts by `seq`). Cleared posts never come. |
| `hasBefore` | boolean | Older posts the viewer can still see exist. |
| `working` | object or null | Turn under way: `{for, since}` (`for` with `self`; `since` a date). Shown as "is typing"; never partial text. |

**Errors:** `400 BAD_REQUEST`, `404 NOT_FOUND` (also a public thread without `public=1`), `409 MAIN_THREAD`, `410 THREAD_DELETED`, `401`, `403 ACCESS_EXPIRED`, `404 FEED_DISABLED`.

**Example** (card shortened)

```bash
curl "https://example.com/feed/threads/tb7k2q4xmz5wd3hrc6np2jvalye?limit=50" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

```json
{
  "thread": { "id": "tb7k2q4xmz5wd3hrc6np2jvalye", "kind": "thread", "activityAt": "2026-11-20T09:00:04Z" },
  "posts": [
    {
      "id": "ea2b3c4d5e6f7g2h3i4j5k6l7m2", "seq": 1, "at": "2026-11-20T09:00:00Z",
      "by": { "type": "person", "id": "mq3x7k2b4n5d6f7g2h3j4k5l6m7", "name": "Alex", "self": true },
      "text": "@Home what is the weather on Saturday?",
      "mentions": [{ "start": 0, "length": 5, "id": "mz2y3x4w5v6u7t2s3r4q5p6o7n2" }],
      "attachments": [], "addressed": true, "turn": { "status": "completed" },
      "requestId": "6F1C2A9E-1B7D-4C55-9E0A-3D2F1B8C7A10", "inReplyTo": null,
      "question": null, "note": null, "task": null, "can": { "delete": true }
    }
  ],
  "hasBefore": false,
  "working": null
}
```

## GET and HEAD /feed/files/\<id\>

The bytes of a post's file.

- **Method and path:** `GET /feed/files/<id>` and `HEAD /feed/files/<id>`
- **Auth:** bearer token of the person (the app always sends it)
- **Capability:** `feed-v1`; ranges with `video-v1`

**Request**

| Field | Where | Rule |
|-------|-------|------|
| `id` | path | The file's `f` id. |
| `size` | query | Optional. `thumb`: an image's thumbnail or a video's poster. Other values `400`. |
| `If-None-Match` | header | Optional, the file's `ETag`. |
| `Range`, `If-Range` | header | Optional byte ranges, for video. |

**Response** `200` with the bytes and the file's `Content-Type`, or `304` for a matching `If-None-Match`.

| Header | Value |
|--------|-------|
| `ETag` | Strong, stable per file and size. The SDK uses `"<id>"` and `"<id>-thumb"`. |
| `Cache-Control` | The SDK sends `private, max-age=31536000, immutable` (unlike `POST /uploads` files, `private, no-store`). |
| `Accept-Ranges` | `bytes` |
| `X-Content-Type-Options` | `nosniff` |

A thumbnail is a JPEG of at most 600 px on its longer side; a server that cannot make one may serve the original. A video without a poster has no thumbnail (`404`). With `video-v1`, answer `Range` with `206 Partial Content` and `Content-Range`, `416` for a range that does not fit, and `HEAD` with the same headers and no body. See [Attachments](attachments.md).

**Errors:** `400 BAD_REQUEST` (other `size`), `404 NOT_FOUND` (no such file or thread not visible; `HEAD` with no body), `416`, `401`.

**Example**

```bash
curl -o thumb.jpg "https://example.com/feed/files/fa2b3c4d5e6f7g2h3i4j5k6l7m2?size=thumb" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: image/*, */*"
```

## Posts

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The `e` id. Required. |
| `seq` | integer | Place in the thread. Required. |
| `at` | date | When written. Required. |
| `by` | reference | Person, server, or `{"type": "system"}` for a note. Missing reads as system. |
| `text` | string | Words with no markers: mentions as `@Name`, files in `attachments`. A server post keeps its chat text; its `Button:` lines go only to the person its question is for. See [Content](content.md). |
| `mentions` | array | `{start, length, id}` in UTF-16 units. |
| `attachments` | array | The files, at most 10. See below. |
| `addressed` | boolean | The post asked the server and opened a turn. |
| `turn` | object or null | `{status}`: `pending`, `running`, `completed`, `failed`, `stopped` or `waiting`. The first two and `waiting` count as open. |
| `requestId` | string or null | Viewer's own posts only: their request id. |
| `inReplyTo` | string or null | Server post: id of the post it answers. |
| `question` | object or null | `{id, kind, for, state, expiresAt, ignored, role, options?}`; buttons only for `for`. See [Questions](questions.md). |
| `note` | object or null | On notes. See [Note kinds](#note-kinds). |
| `task` | object or null | `null` unless you serve the optional scheduled-tasks group. |
| `can` | object | `{delete}`: the viewer may delete it (own words while the thread exists). |
| `carousel`, `form`, `dashboard` | object | Optional components on server posts. See [Components](components.md). |

| Attachment field | Type | Meaning |
|-------|------|---------|
| `id` | string | The `f` id; fetch with `GET /feed/files/<id>`. |
| `kind` | string | `image`, `audio`, `pdf`, `file`, or `video` with `video-v1`. |
| `mime` | string | Media type. |
| `name` | string | File name. |
| `bytes` | integer | Size. |
| `width`, `height` | integer or null | Images and videos. |
| `alt` | string or null | VoiceOver text. |
| `source` | string or null | Where the server downloaded it from, if it did. |
| `durationMs` | integer or null | `video-v1`: video length. |
| `thumb` | string or null | `video-v1`: `/feed/files/<id>?size=thumb` for an image or a video with a poster; `null` without one. |

### Note kinds

The app writes its own words for the kinds below; for any other kind it shows `text`, so always put a readable sentence there in the request's language.

| `kind` | When | Extra fields |
|--------|------|--------------|
| `server_joined` | A mention brought the server into a thread of people. | `server` |
| `server_cannot_join` | The server could not join. | `server`, `reason` (`no_access` with `person`, or `local_only`) |
| `person_added` | Someone added a person. | `person`, `by` |
| `person_joined` | A reader answered and joined. | `person` |
| `person_left` | Someone left. | `person` |
| `person_removed` | The creator took someone out. | `person`, `by` |
| `became_shared` | A private thread got its second person. | `person`, `by` |
| `title_changed` | Title changed or removed. | `by`, `title` (`null` when removed) |
| `post_deleted` | A post was deleted; the note replaces it. | `by` |
| `visibility_changed` | Who sees the thread changed. | `by`, `visibility`, `everyone` (`"1"` when made public) |
| `memory_removed`, `memory_restored` | Taken out of or put back in the server's memory (optional memory group). | `by` |

`server` in a note is `{id, name}`; `person` and `by` are references with `self`.

## Poll summary for the Feed

The poll answer (`GET <polling URL>` with `Accept: application/json`) may carry a content-free `feed` object beside `pending` and `jobs`; see [Deliveries and durable requests](deliveries-and-durable-requests.md#poll-json-extras).

| Field | Type | Meaning |
|-------|------|---------|
| `token` | string | The viewer's current change token. |
| `unread` | integer | As `counts.unread`. |
| `pending` | integer | As `counts.pending`; the app's badge. |
| `attention` | integer | Optional. As `counts.attention`; the Apple Watch. |

- Add `feed` only while the Feed is on and for a person who uses it. The SDK counts a person as using it for 30 days after a device of theirs read `GET /feed` or set a mode with the Feed in `PUT /feed/prefs`.
- When `token` differs from the app's saved token, the app calls `GET /feed/changes` with its own token, never this one, and never saves it.
- An app in Chat mode ignores `feed`.

SDK 0.5.0: `feedPollCounts(store, person)` returns the summary, or `null` for a non-user; `pollResponseWith()` adds it.

## App polling cadence

| Situation | What the app does |
|-----------|-------------------|
| Feed on screen, app in front | `GET /feed/changes` every 15 seconds; every 30 after four rounds with no change; touching the Feed returns to 15. |
| `events-v1` stream connected | The `feed` topic triggers a read at once; the timed poll runs at most every 120 seconds. See [Live events and activity](live-events-and-activity.md). |
| Feed tab tapped or pulled | `GET /feed/changes`; a pull also rereads the first page with `If-None-Match`. |
| App in background | No Feed polling; the poll's `feed` summary says when to read changes. |
| `more: true` | Asks again at once, up to ten rounds. |
| `410 CHANGES_EXPIRED` | Rereads the first page. |

Answer `304` cheaply: compare the token before building anything.

## Related pages

- [Feed: writing and visibility](feed-writing-and-visibility.md): writing routes, `GET /feed/prefs`, `GET /feed/audience`, private and public threads.
- [Direct messages](direct-messages.md); [Questions](questions.md), including `POST /questions/<id>/ignore`.
- [Feed, people and calls in the app](../ios/feed-people-and-calls.md); [Feed, direct messages and calls in the SDK](../sdk/feed-direct-and-calls.md): `serveFeed()` and the helpers.

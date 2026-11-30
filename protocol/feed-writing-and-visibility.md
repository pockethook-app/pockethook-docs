---
title: "Feed of threads: writing, turns, managing and visibility"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Feed of threads: writing, turns, managing and visibility

## Summary

Every `feed-v1` route that changes something: creating threads, posting, server turns, a person's marks, people, titles, deletion, preferences, the "New thread" audience, and visibility (`feed-visibility-v1`, `feed-visibility-v2`). Writing reuses the durable-request model of `chat-requests-v1`. A server's reply is always a post in the thread, never a chat delivery. Reading is in [feed-reading.md](feed-reading.md); shared rules in [reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md) and [errors.md](errors.md). SDK helpers are in [sdk/feed-direct-and-calls.md](../sdk/feed-direct-and-calls.md) (SDK 0.5.0).

Every route on this page:

- needs `Authorization: Bearer <token>` from any active connection of the person ([transport-and-auth.md](transport-and-auth.md)); every token of one person opens the same feed;
- is served only while `/health` advertises `feed-v1` ([capabilities-and-health.md](capabilities-and-health.md)); otherwise `404 FEED_DISABLED`;
- answers JSON with `Cache-Control: no-store`;
- refuses with `{"error":{"code","message"}}`, extra data (`people`, `limit`, `reason`, `assistants`) beside `error`, never inside it.

A `404` without a code reads as "the feed is off". Always send `NOT_FOUND`, `POST_NOT_FOUND` or `FEED_DISABLED` with a `404`.

## POST /feed/threads

Creates a thread with its first post. With a server and no other people, the thread is private and the first post asks the server.

- **Method and path:** `POST <server URL>/feed/threads`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `feed-v1`. `visibility`, `expectReaders` need `feed-visibility-v1`; `everyone` needs `feed-visibility-v2`.

### Request

| Header | Required | Meaning |
|--------|----------|---------|
| `x-pockethook-request-id` | yes | 1 to 128 visible ASCII characters (`0x21` to `0x7E`). The app sends a UUID. |
| `x-pockethook-wait` | no | `1`: hold the answer up to 25 s. Absent or `0`: answer at once. Any value other than `0` counts as waiting. |
| `Content-Type` | yes | `application/json` |
| `Accept-Language` | no | Language of server-written notes and messages. |

| Field | Type | Meaning |
|-------|------|---------|
| `server` | string or null | This server's `m…` id. `null` for a thread of people only. |
| `people` | array of `m…` ids | The other people, never the writer. Empty: a private thread. |
| `text` | string | Not empty, at most 10,000 characters. Mention markers `[@m…\|Name]` and file markers `[FILE:…]` (files uploaded first with `POST /uploads`, see [attachments.md](attachments.md), [links-mentions-and-avatars.md](links-mentions-and-avatars.md)). |
| `ask` | boolean | Whether the first post asks the server. Default: `true` with a server. |
| `title` | string, optional | One line, 1 to 80 characters after cleaning. |
| `visibility` | string, optional | `private` or `open`. Sent only with `feed-visibility-v1`. See [Visibility](#visibility-feed-visibility-v1-feed-visibility-v2). |
| `everyone` | boolean, optional | `feed-visibility-v2`. Sent with every `visibility` by a v2 app. `true` only with `open`. |
| `expectReaders` | array of `m…` ids, optional | Legacy v1 only: the readers shown for an open thread. |
| `assistants` | array of `m…` ids, optional | At most 4, no repeats, the first equal to `server`. See [Optional route groups](#optional-route-groups). |
| `conversation` | boolean, optional | A group conversation shown in the Chat tab. See [Optional route groups](#optional-route-groups). |
| `origin` | string, optional | How the words were sent when not typed. See [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md). |

Ignore fields you do not know.

### Response

`202 Accepted` while the turn waits or runs:

| Field | Type | Meaning |
|-------|------|---------|
| `accepted` | boolean | Always `true`. |
| `requestId` | string | The request id. |
| `thread` | object | The new thread's card ([feed-reading.md](feed-reading.md)). |
| `post` | object | The person's post as kept. |
| `turn` | object | `{jobId, status}`: `jobId` an integer, `status` `pending` or `running`. |

`200 OK` once the turn ended, or when the post asks nothing:

| Field | Type | Meaning |
|-------|------|---------|
| `requestId` | string | The request id. |
| `thread` | object | The card. Always sent on creation. |
| `post` | object | The person's post. |
| `turn` | object or null | `{status}`: `completed`, `failed` or `stopped`. `null` when the post asked nothing. |
| `replies` | array | The server's posts that answer it, oldest first. |

### Errors

Checked in this order:

| Status | Code | When |
|--------|------|------|
| `400` | `BAD_REQUEST` | No or bad request id, empty or too long `text`, a field of the wrong type. |
| `409` | `REQUEST_ID_CONFLICT` | The id was used with a different request ([Request ids](#request-ids-and-repeats)). |
| `400` | `BAD_REQUEST` | The writer is listed in `people`. |
| `403` | `NOT_ALLOWED` | `conversation: true` on a server without conversation groups. |
| `400` | `MENTIONS_MISMATCH` | With `visibility`: a person or server is not mentioned by marker. Carries `people` and `assistants`. |
| `409` | `NOT_ON_THIS_SERVER` | `server` or an entry of `assistants` is not this server. Carries `assistants`. |
| `400` | `BAD_REQUEST` | Neither a server nor people, without `visibility`. |
| `403` | `NOT_ALLOWED` | This kind of thread is not allowed (`allows.shared` or `allows.peopleOnly` false), or the writer has no access to the server. |
| `409` | `NO_ACCESS` | With `visibility`: a server of one person in a thread with others. Carries `people` and `assistants`. |
| `409` | `OPEN_NOT_ALLOWED` | With `visibility: "open"`: a server of one person. Carries `reason: "personal"` and `assistants`. |
| `409` | `NO_ACCESS` | Someone is not in the writer's audience, is gone, or has no access to the server. Carries `people`. |
| `409` | `TOO_MANY_PEOPLE` | More people than the limit, the writer included. Carries `limit`. |
| `400` | `BAD_REQUEST` | Nothing left to post (no words and no files after markers are resolved). |
| `429` | `BUSY` | The same request id is being handled by another call. Send `Retry-After`. |
| `410` | `THREAD_DELETED` | A repeat of a request whose thread was deleted since. |

### Example

```bash
curl -X POST https://example.com/feed/threads \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-pockethook-request-id: 6f1c2a9e-3b7d-4e1a-9c0f-2d5b8e7a4c31" \
  -H "x-pockethook-wait: 1" \
  -d '{"server":"m3s5e7r2v4e6r3a5b7c2d4e6f3g","people":[],"text":"What is on my calendar tomorrow?","ask":true}'
```

```json
{
  "requestId": "6f1c2a9e-3b7d-4e1a-9c0f-2d5b8e7a4c31",
  "thread": { "id": "t7k2m4n6p3r5s7t2v4w6x3y5za2", "activityAt": "2026-11-21T09:30:04Z", "visibility": "private" },
  "post": { "id": "e4p6o2s3t5a7b2c4d6e3f5g7h2j", "seq": 1, "addressed": true, "turn": { "status": "completed" } },
  "turn": { "status": "completed" },
  "replies": [
    { "id": "e5r7e2p3l4y6a2b3c4d5e6f7g2h", "seq": 2, "inReplyTo": "e4p6o2s3t5a7b2c4d6e3f5g7h2j", "text": "Two meetings: 10:00 and 15:30." }
  ]
}
```

Card and post are shortened; full fields in [feed-reading.md](feed-reading.md).

## POST /feed/threads/&lt;id&gt;/posts

Adds a post to a thread. Same headers and answers as `POST /feed/threads`.

- **Method and path:** `POST <server URL>/feed/threads/<threadId>/posts`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `feed-v1`. `invite` needs `feed-visibility-v1`.

### Request

| Field | Type | Meaning |
|-------|------|---------|
| `text` | string | Not empty, at most 10,000 characters, with mention and file markers. |
| `invite` | array of `m…` ids, optional | Mentioned people to add before the post ("Add and Send"). 1 to 20 different ids, each mentioned by marker in `text`. A mention without `invite` adds nobody. |
| `origin` | string, optional | As for `POST /feed/threads`. |

### Response

As for `POST /feed/threads`. `thread` comes only when the thread changed with this post: a server joined, a reader became a participant, or people were invited.

### Errors

| Status | Code | When |
|--------|------|------|
| `400` | `BAD_REQUEST` | Bad request id, empty or too long `text`, the writer in `invite`, nothing left to post. |
| `400` | `MENTIONS_MISMATCH` | An `invite` id is not mentioned by marker. Carries `people`. |
| `403` | `NOT_ALLOWED` | No access to the thread's server (except where only a mentioned server acts); a reader tried to `invite`; inviting not allowed for this kind of thread. |
| `404` | `NOT_FOUND` | Not a thread of this person, and not one they read. |
| `409` | `REQUEST_ID_CONFLICT` | The id was used with a different request. |
| `409` | `READ_ONLY` | The thread's server is no longer this server. |
| `409` | `NO_ACCESS` | An invited person is not reachable or has no access. Carries `people`. |
| `409` | `TOO_MANY_PEOPLE` | The thread is full (a reader joining, or `invite`). Carries `limit`. |
| `410` | `THREAD_DELETED` | The thread was deleted while the person was in it. |
| `429` | `BUSY` | Five turns already open in this thread, or the same request id is being handled. Send `Retry-After`. |

### Example

```bash
curl -X POST https://example.com/feed/threads/t7k2m4n6p3r5s7t2v4w6x3y5za2/posts \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-pockethook-request-id: 0b6e4d2c-91a7-4f3e-8d5b-7c2a1e9f6b40" \
  -H "x-pockethook-wait: 0" \
  -d '{"text":"[@m3s5e7r2v4e6r3a5b7c2d4e6f3g|Home] move the second one to Friday"}'
# => 202 {"accepted":true,"requestId":"0b6e4d2c-…","post":{…,"seq":3},"turn":{"jobId":42,"status":"pending"}}
```

## Server turns

A post that asks the server opens a **turn**, kept under the post's request id. It waits, runs and ends like a `chat-requests-v1` request ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)). Its replies are server posts with `inReplyTo` the person's post.

### When a post asks the server

| Thread | Which posts ask the server |
|--------|----------------------------|
| One person and the server | Every post by a writer with access to the server. |
| More than one person and the server | Only a post that mentions the server, by marker or by a typed `@Name` that resolves to it. |
| Made with `visibility`, or public (`addressing: "mention"`) | As above; a post by someone without access to the server is kept and asks nothing (elsewhere `403 NOT_ALLOWED`). |
| People only (`server: null`) | None. A mention of this server makes it join when everyone in the thread has access (note `server_joined`, card in the answer, the post asks it); otherwise note `server_cannot_join`. |

On creation, `ask: false` keeps the first post from asking.

### Waiting and repeats

- `x-pockethook-wait: 1`: hold up to **25 s**, then `200` with `replies`, or `202` if still open. `x-pockethook-wait: 0`: `202` at once with `pending` or `running`.
- **A repeat is a reattach:** same id and body answers as the first time (`202` while open, `200` with everything posted for it once ended). Never keep the post twice.
- When the connection drops, stop waiting; the work goes on and the reply reaches the thread.
- In a `202`, send `turn.status` `pending` or `running`. The app also tolerates `waiting` and then stops holding requests for that turn.

### Limits

- At most **5 open turns** (waiting or running) per thread; one more is `429 BUSY`.
- A turn nobody ends is ended `failed`, with no reply, **1 hour** after it was asked or started (SDK default 3,600,000 ms; see the SDK page for the option).
- A second call with the same request id waits up to 5 s for the first, then gets `429 BUSY` with `Retry-After` (the SDK sends `2`).

### Ending a turn

- End each turn exactly once: `completed`, `failed` or `stopped`. The first finish wins.
- A failed turn should still post a reply that says what went wrong.
- If the person's post was deleted meanwhile, end `stopped` and post nothing.
- After a restart, run the turns that still wait; end the running ones with a reply saying their outcome is not known.

### Stop and status

The chat routes of [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) also cover turns, with any token of the person:

- `POST /chat-requests/cancel {"requestId"}`: a waiting turn ends `stopped` at once with a short server post; a running one ends `stopped` at its next step, posting what was done. Answers `cancelled`, `already_finished`, `not_found`.
- `POST /intent-jobs/status {"requestIds": [...]}`: turns read `pending`, `running`, `completed` (also when stopped) or `failed`, with `delivered: true` once ended. Ids without a turn of this person are left out.

### Request ids and repeats

A request id belongs to one person and one request. A repeat is the same request only with the same content:

- **New thread:** the person, `server`, `people` (as a set), `text`, `ask`, `title`, `visibility`, `everyone`, `assistants`, `conversation`. `expectReaders` and `origin` do not count.
- **Post:** the person, the thread, `text`, `invite`. `origin` does not count.

Anything else with a known id, also from a different person, is `409 REQUEST_ID_CONFLICT`. A repeated create whose thread was deleted is `410 THREAD_DELETED`; a repeated post whose thread was deleted is `409 REQUEST_ID_CONFLICT`. The SDK keeps request records for 7 days.

## Questions in threads

A server post can carry a `question` for one person: only they get its buttons, their card says `needs_reply`, others' say `waiting` with `waitingFor`. The routes (`POST /questions/<id>/answer`, `POST /questions/<id>/ignore`, `GET /questions?pending=1&threads=1`) are in [questions.md](questions.md#questions-in-feed-threads).

## Client outbox behaviour

What to expect from the iPhone app:

- Re-sends reuse the request id and exact body. The first send uses `x-pockethook-wait: 0`.
- A cut send, no connection, `429` or `5xx` is retried after 5 s, 30 s and 120 s, then on launch and on return to the front, for up to **30 minutes**; then the person sees "Retry". Other refusals show "Retry" or "Discard".
- After `READERS_CHANGED` on a new thread, "Post Privately" re-sends the same request id as a private thread (the refused request was never kept).
- While in front, the app reattaches with `x-pockethook-wait: 1` for up to **15 minutes**, at least 2 s apart. This never stops the turn.
- Only the writing device sends a post; the outbox is never synced.

## Marks: read, archive, mute, clear

Each person's own state of a thread, seen only by their devices. A reader of a public thread may use `read`, `archive`, `unarchive` and `mute`; `clear` is for the thread's people only.

| Method and path | Body | `200` answer |
|-----------------|------|--------------|
| `POST /feed/threads/<id>/read` | `{"upTo": <seq>}` | `{"id", "readUpTo", "unread"}`. Never moves back, never past the last post. |
| `POST /feed/threads/<id>/archive` | `{}` | `{"id", "archived": true}`. Idempotent. |
| `POST /feed/threads/<id>/unarchive` | `{}` | `{"id", "archived": false}`. Idempotent. |
| `POST /feed/threads/<id>/mute` | `{"muted": true\|false}` | `{"id", "muted"}`. Needs no attention unless a question waits for the person. |
| `POST /feed/threads/<id>/clear` | exactly `{"upTo": <seq>}` | The card. Hides posts up to `seq` for this person only (`clearedUpTo`) and moves `readUpTo` to it. Nothing is deleted. |

- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`.
- **Errors:** `400 BAD_REQUEST` (`upTo` not a whole number of 0 or more, and on `clear` at most 2,147,483,647; `muted` not a boolean; any key other than `upTo` on `clear`), `404 NOT_FOUND`.

A mention brings the thread back from the person's archive. Posting marks the writer's own post read.

```bash
curl -X POST https://example.com/feed/threads/t7k2m4n6p3r5s7t2v4w6x3y5za2/read \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"upTo":3}'
# => {"id":"t7k2m4n6p3r5s7t2v4w6x3y5za2","readUpTo":3,"unread":0}
```

## People, leaving, titles and deletion

All need `Authorization: Bearer <token>` and `feed-v1`. The card's `can` object (`addPeople`, `removePeople`, `leave`, `rename`, `delete`, and others) decides which actions the app shows; answer consistently with it.

### POST /feed/threads/&lt;id&gt;/people

- **Method and path:** `POST <server URL>/feed/threads/<id>/people`
- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`, group `people`.
- **Request:** exactly one of `add` or `remove`, an array of 1 to 20 different `m…` ids, never the writer.
- **Add:** anyone in the thread. Each person must be in the writer's audience and, with a server, have access to it; people already in do not count. Each sees the whole thread (note `person_added`); a private thread with a server that gets its second person also gets `became_shared`.
- **Remove:** only the creator. Ids not in the thread are ignored. Each removed leaves `person_removed` and gets the thread in `removed`.
- **Response:** `200` with the card.
- **Errors:** `400 BAD_REQUEST` (both keys, neither, bad ids, the writer listed), `403 NOT_ALLOWED` (remove by a non-creator, or kind not allowed), `404 NOT_FOUND`, `409 NO_ACCESS` with `people`, `409 TOO_MANY_PEOPLE` with `limit`, `409 READ_ONLY`, `410 THREAD_DELETED`.
- **Example:** `{"add":["m6s2a4m7p3q5r2s4t6u3v5w7x2y"]}` answers `200` with the card.

### POST /feed/threads/&lt;id&gt;/leave

- **Method and path:** `POST <server URL>/feed/threads/<id>/leave`
- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`, group `people`.
- **Request:** empty JSON object.
- **Response:** `200 {"id", "left": true}`. Note `person_left`; the thread reaches the person's devices in `removed`. If the creator leaves, the earliest joiner after them becomes creator. Leaving a public thread makes the person a reader, with it archived.
- **Errors:** `404 NOT_FOUND`; `409 LAST_PERSON` for the last person, who archives or deletes instead.
- **Example:** `{}` answers `{"id":"t7k2m4n6p3r5s7t2v4w6x3y5za2","left":true}`.

### POST /feed/threads/&lt;id&gt;/title

- **Method and path:** `POST <server URL>/feed/threads/<id>/title`
- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`, group `titles`.
- **Request:** `{"title": "<text>"}` or `{"title": null}`, cleaned to one line (line breaks and runs of spaces become one space) of 1 to 80 characters. `null` or an empty string removes it.
- **Who:** anyone in the thread (`can.rename`).
- **Response:** `200` with the card. Note `title_changed`, unless nothing changed.
- **Errors:** `400 BAD_REQUEST` (no `title` key, wrong type, more than 80 characters), `404 NOT_FOUND`, `410 THREAD_DELETED`.
- **Example:** `{"title":"Weekend plans"}` answers the card with `title` `Weekend plans`.

### POST /feed/threads/&lt;id&gt;/delete

- **Method and path:** `POST <server URL>/feed/threads/<id>/delete`
- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`, group `delete`.
- **Request:** `{"confirm": "<the thread's id>"}`. Any other value is `400`.
- **Who:** the creator, or an administrator who is in the thread (`can.delete`).
- **Response:** `200 {"id", "deleted": true}`. For everyone; cannot be undone. Posts, files and marks go; everyone in it gets it in `removed`, then `410 THREAD_DELETED` (the SDK keeps this 30 days; anyone else `404`). Open turns are asked to stop.
- **Errors:** `400 BAD_REQUEST`, `403 NOT_ALLOWED`, `404 NOT_FOUND`, `410 THREAD_DELETED` (deleted already).
- **Example:** `{"confirm":"t7k2m4n6p3r5s7t2v4w6x3y5za2"}` answers `{"id":"t7k2m4n6p3r5s7t2v4w6x3y5za2","deleted":true}`.

### POST /feed/threads/&lt;id&gt;/posts/&lt;postId&gt;/delete

- **Method and path:** `POST <server URL>/feed/threads/<id>/posts/<postId>/delete`
- **Auth:** `Authorization: Bearer <token>`. **Capability:** `feed-v1`, group `deletePosts`.
- **Request:** no body. Only the person's own post.
- **Response:** `200 {"id": "<postId>", "deleted": true}`. In its place the note `post_deleted` (naming the server if the post asked it), with no words, mentions or files. The thread's `revision` rises and it comes in everyone's changes. Its open turn is asked to stop. A repeat answers the same.
- **Errors:** `403 NOT_ALLOWED` (not their post), `404 NOT_FOUND` (not their thread), `404 POST_NOT_FOUND` (no such post), `410 THREAD_DELETED`.
- **Example:** a repeat answers the same `{"id":"<postId>","deleted":true}`.

## GET and PUT /feed/prefs

The person's feed preferences on this server, and what this server's feed can do.

- **Method and path:** `GET <server URL>/feed/prefs`, `PUT <server URL>/feed/prefs`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `feed-v1`

`PUT` takes any subset of the writable fields and answers with everything:

| Field | Type | Meaning |
|-------|------|---------|
| `mode` | string | `chat`, `both` or `feed`. The app sends it on change and once a day in a mode with the feed; the last device wins. SDK default `chat`. |
| `notify` | string | `all` (also any post of another person), `mentions` (replies, questions, mentions, new threads with the person) or `none`. SDK default `mentions`. |
| `coordination` | object | Optional group `related` ([Optional route groups](#optional-route-groups)). |
| `features` | array of strings | Read only. The route groups this feed supports. Always send it. |
| `server` | object | Read only, optional group `related` only. |

**Errors:** `400 BAD_REQUEST` for an unknown value (unknown fields are ignored); `404 FEED_DISABLED`.

| Group | What it covers |
|-------|----------------|
| `threads` | Creating threads and posting. |
| `ignore` | `POST /questions/<id>/ignore`. |
| `people` | `POST …/people` and `POST …/leave`. |
| `delete` | `POST …/delete` ("Delete for everyone"). |
| `deletePosts` | `POST …/posts/<postId>/delete`. |
| `peopleOnly` | Threads of people only, and their list filter. |
| `search` | Search in the list ([feed-reading.md](feed-reading.md)). |
| `titles` | Card titles, `can.rename`, `POST …/title`, note `title_changed`. |
| `tasks`, `related`, `memory`, `memoryList` | Optional groups (scheduled tasks; related threads; thread as memory; what was learned). |

**Hide-if-missing rule.** When `features` is sent, the app hides every part whose group is missing. When it is never sent, the app offers the older groups and takes a `404` calmly; `memoryList`, `peopleOnly`, `search` and `titles` are used only when listed. Deleting one's own post is offered from the post's `can.delete`, or, without `can`, when `deletePosts` is listed. Visibility is read from the capabilities, not from `features`. The SDK sends `threads`, `ignore`, `people`, `delete`, `deletePosts`, `peopleOnly`, `search` and `titles`.

```bash
curl -X PUT https://example.com/feed/prefs \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"notify":"all"}'
# => {"mode":"both","notify":"all","features":["threads","ignore","people","delete","deletePosts","peopleOnly","search","titles"]}
```

## GET /feed/audience

With whom the person may start a thread: the "New thread" screen and its `@` suggestions.

- **Method and path:** `GET <server URL>/feed/audience`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `feed-v1`. `allows.public`, `everyone`, `everyoneMore`, `sharedWith` and `outsiders` belong to `feed-visibility-v2`.
- **Request:** no body. Send an `ETag`; answer `304` to a matching `If-None-Match`.
- **Errors:** `404 FEED_DISABLED`.

| Field | Type | Meaning |
|-------|------|---------|
| `servers` | array | This server, when the person has access. Each: `id`, `name`, `emoji` (always empty), `avatar`, `people` (who of `people` may be in a thread with it), `shared` (more than one person uses it), `members` and `sharedWith` (members whose access goes on, without the person), `outsiders` (non-members who may still be in a thread with it). |
| `people` | array | Whom the person may bring in, in your order, never the person or anyone gone. Each: `id`, `name`, `short`, `emoji`, `avatar`, `hint` (a short line in the person's language), `usesFeed` (used the feed in the last 30 days). |
| `limits` | object | `{"people": n}`: people per thread, counting the person. |
| `allows` | object | `shared`, `peopleOnly`, `open` (legacy v1), `public` (v2), `peopleContext` (legacy v1). |
| `conversationGroups` | boolean | Whether `conversation: true` is offered. Conversation groups are first-party ([first-party-features.md](first-party-features.md#conversation-groups)): send `false`. |
| `maximumAssistants` | integer | Servers per thread, 1 to 4. **Send it:** the app assumes 4 when missing. |
| `everyone` | array of `m…` ids | With public threads allowed: who would read a public thread now, among the person's audience. |
| `everyoneMore` | integer | How many more would read it, not named. |

The app drops entries with an invalid id or empty name, and treats `members`, `sharedWith`, `outsiders` or `everyone` as missing unless every element is a valid `m…` id.

```json
{
  "servers": [{ "id": "m3s5e7r2v4e6r3a5b7c2d4e6f3g", "name": "Home", "emoji": "", "avatar": null,
    "people": ["m6s2a4m7p3q5r2s4t6u3v5w7x2y"], "shared": true,
    "members": ["m6s2a4m7p3q5r2s4t6u3v5w7x2y"], "sharedWith": ["m6s2a4m7p3q5r2s4t6u3v5w7x2y"], "outsiders": [] }],
  "people": [{ "id": "m6s2a4m7p3q5r2s4t6u3v5w7x2y", "name": "Sam", "short": "Sam", "emoji": "", "hint": "Home", "usesFeed": true }],
  "limits": { "people": 8 },
  "allows": { "shared": true, "peopleOnly": true, "open": false, "public": true, "peopleContext": false },
  "conversationGroups": false, "maximumAssistants": 1,
  "everyone": ["m6s2a4m7p3q5r2s4t6u3v5w7x2y"], "everyoneMore": 0
}
```

## Visibility (feed-visibility-v1, feed-visibility-v2)

**Implement `feed-visibility-v2`, and advertise `feed-visibility-v1` beside it**, with no end date. When it creates a thread, the app sends `visibility` to a server with either name, and `everyone` only with `feed-visibility-v2`; it uses `POST /feed/threads/<id>/visibility`, `invite` and `readers=1` only with `feed-visibility-v1`. Without either, every thread is private.

- **Private** (the default): the creator, the people it names, and its server. Making a thread private is always allowed.
- **Public:** `visibility: "open"` with `everyone: true`. Every person on this server reads it, including later arrivals. Only when `allows.public`, and only with a server more than one person shares, or no server. A server of one person is never in a public thread.

A **reader** (`role: "reader"` on the card) sees a public thread without being in it. Readers may read, archive, mute, open files and post; a reader's post first brings them in (note `person_joined`), or is `409 TOO_MANY_PEOPLE` when full. Readers may not `invite`. Read-only threads never count in `counts`. Lists include them only with `readers=1`, and public threads only with `public=1` ([feed-reading.md](feed-reading.md)).

**Mentions decide.** Threads made with `visibility`, and every public thread, carry `addressing: "mention"`: with more than one person, only a mentioned server replies. Every person in `people` and every server must be mentioned by marker in the first post. With `everyone` in the request, a typed name without a marker is only words.

Card fields (`visibility`, `everyone`, `role`, `readers`, `readersMore`, `addressing`, `spaceMemory`) and `can.join`, `can.changeVisibility` (only the creator), `can.ask`, `can.addOutsiders` are in [feed-reading.md](feed-reading.md).

### Create with visibility

The checks run in the order of the [errors table](#errors). One legacy v1 exception to `MENTIONS_MISMATCH`: a request without `everyone` that names one server, nobody else, and does not mention it is the plain private thread with that server, and it answers.

- Neither a server nor people is valid with `visibility`: `private` makes a note only the author sees; `open` with `everyone: true` a public thread where nobody acts until a server is mentioned.
- `open` with `everyone: true` while public threads are off, and `open` without `everyone`, are created **private**; the card says so.
- A v2 app always sends `everyone` with `visibility` (`false` means `private`) and never sends a server it did not mention.

### POST /feed/threads/&lt;id&gt;/visibility

- **Method and path:** `POST <server URL>/feed/threads/<threadId>/visibility`
- **Auth:** `Authorization: Bearer <token>`. Only the thread's creator.
- **Capability:** `feed-visibility-v1`; `everyone` needs `feed-visibility-v2`.

| Field | Type | Meaning |
|-------|------|---------|
| `visibility` | string | `private` or `open`. |
| `everyone` | boolean, optional | `true` with `open`: make it public. |
| `expectReaders` | array of `m…` ids, optional | Legacy v1 only. |

Any other key is `400`.

**Response:** `200` with the card; a change leaves the note `visibility_changed`, the same value changes nothing. Making a public thread private removes it from readers' devices (`removed`); anyone who posted is in the thread and stays.

| Status | Code | When |
|--------|------|------|
| `400` | `BAD_REQUEST` | Bad body. |
| `403` | `NOT_ALLOWED` | Not the creator. |
| `404` | `NOT_FOUND` | Not a thread of this person. |
| `409` | `READ_ONLY` | Opening: the thread's server is no longer this server. |
| `409` | `BUSY` | Opening while a turn waits or runs. A `409`, not a `429`: the app does not resend it. |
| `409` | `NEW_SHARED_CONVERSATION_REQUIRED` | Opening: the server already answered there while private. The app offers a new public thread. |
| `409` | `OPEN_NOT_ALLOWED` | `reason: "people"` with `people` (someone else is or was in it, or wrote there), `reason: "personal"` (a server of one person), or `reason: "setting"` (public threads off, or `open` without `everyone`). |
| `410` | `THREAD_DELETED` | The thread was deleted. |

```bash
curl -X POST https://example.com/feed/threads/t7k2m4n6p3r5s7t2v4w6x3y5za2/visibility \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"visibility":"open","everyone":true}'
```

### Turning public threads off

Serve them as private at once, and make each private for good on its next write, or all at once. Notify everyone who reads public threads of the change ([live-events-and-activity.md](live-events-and-activity.md)).

### Legacy v1 behaviour

In `feed-visibility-v1` alone, `open` fixed the readers when the thread was made (`audience.servers[].members` then); the app sends `expectReaders`, and a server that would add an unseen reader answers `409 READERS_CHANGED` with `people`. v1 also had open threads between people whose servers could look without replying (`peopleContext`). A v2 server keeps no fixed readers: it creates `open` without `everyone` as private, refuses to open an existing thread that way with `OPEN_NOT_ALLOWED` (`reason: "setting"`), sends `allows.open: false` and `allows.peopleContext: false`, and ignores `expectReaders`.

## Optional route groups

The app can call these routes. The SDK does not serve them (under `/feed` it answers `404 NOT_FOUND`) and leaves their groups out of `features`. A server that does not implement a group must leave it out too, and always send the code with the `404`. The shapes are what the app sends and reads.

| Group | Routes | What the app sends and reads |
|-------|--------|------------------------------|
| `tasks` | `GET /feed/tasks`; `POST /feed/tasks/<id>/destination` | The person's scheduled tasks, soonest first. `destination`: `chat`, `thread`, `new_thread` or a thread id. Task ids are positive integers. `409 WRONG_THREAD` when the thread cannot take it. |
| `memory` | `GET /feed/threads/<id>/memory`; `POST /feed/threads/<id>/memory` | `POST {"remember": true\|false}` turns the thread's use as memory on or off for everyone in it. Offered from `can.removeFromMemory` and `remembers`. |
| `memoryList` | `GET /feed/threads/<id>/memory?list=1` | What was learned in the thread, read only. Threads with a server only. |
| `related` | `POST /feed/related`; `coordination` and `server` in `/feed/prefs` | `POST {"server": "m…", "text"}` while writing a new thread answers `{"related": [{"thread": <card>, "score", "sure"}], "enabled"}` (at most 3), or `enabled: false`. Read only. Prefs: `coordination: {related: bool, whenFound: ask\|auto\|notify, handOff: ask\|auto\|never}`; read-only `server: {coordination: bool, limits: {partsPerMessage, handOffsPerDay}}`. |
| Several servers per thread | `assistants`, `conversation` on `POST /feed/threads`; `POST /feed/threads/<id>/assistants {"assistants": [...]}` | Not a `features` group. Offered from `maximumAssistants` above 1, `conversationGroups` and `can.assistants`. `POST …/assistants` answers the card. |

## Related pages

- [feed-reading.md](feed-reading.md): lists, changes, posts, cards, files.
- [questions.md](questions.md), [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md), [links-mentions-and-avatars.md](links-mentions-and-avatars.md), [direct-messages.md](direct-messages.md).
- [sdk/feed-direct-and-calls.md](../sdk/feed-direct-and-calls.md): `serveFeed()`, turn helpers, `FeedDirectory`.
- [ios/feed-people-and-calls.md](../ios/feed-people-and-calls.md): the Feed in the app.

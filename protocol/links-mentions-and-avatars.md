---
title: "Reply links, mentions and pictures"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Reply links, mentions and pictures

| Capability | What it adds |
|------------|--------------|
| `chat-links-v1` | Reply extras (threads, recalled direct messages, questions, files) as JSON fields, fetched again by other devices with `POST /chat/links`. |
| `mentions-v1` | A directory at `GET /mentions` of whom the person may mention with `@`; the app writes `[@<id>|<name>]` markers. |
| `avatars-v1`, `people-avatars-v1` | Pictures of the server and of people, served as square PNGs at `GET /avatars/<id>`. |

None of this grants access: a mention only says whom the person means, and a picture is shown only to someone allowed to see it. SDK helpers: [sdk/uploads-activity-links-and-mentions.md](../sdk/uploads-activity-links-and-mentions.md).

## Reply extras (chat-links-v1)

The iPhone app never opens a `pockethook:` link from a server, so anything a reply links to inside the app travels as a field of the reply item, never as a URL in its words. The app's own sync between the person's devices keeps only the words; a device that got a reply that way asks for the extras by `messageId`. A device that received the reply directly never asks.

### Extras schema

Any reply item ([reply-items.md](reply-items.md)) may carry these fields beside `msg`. All are optional; leave a field out rather than sending it empty.

| Field | Type | Meaning | Defined in |
|-------|------|---------|------------|
| `threads` | array of thread link | Feed threads the reply names. | This page |
| `recalled` | recalled set | Direct messages the reply read, never their words. | This page |
| `questions` | array of reply question | The questions the reply's buttons answer, with their state. | [questions.md](questions.md) |
| `attachments` | array (at most 50) | The reply's files. | [attachments.md](attachments.md) |
| `continues` | string, 1 to 128 bytes of UTF-8 | The question whose "yes" this reply finishes. | [live-events-and-activity.md](live-events-and-activity.md) |
| `voiceMessage` | `true` or left out | Keep each item of this answer as its own bubble. | [reply-items.md](reply-items.md) |

Thread link (name only threads the person is in):

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `thread` | string | yes | `t` and 26 characters of `a-z2-7`. Each thread once; the first entry wins. |
| `kind` | string | no | `handed_off`, `moved_from`, `related`, `duplicate`. Other non-empty values are kept as they are. |
| `server` | string | no | The thread's server, an `m…` id ([Mention ids](#mention-ids)). |
| `title` | string | no | Its title or first words. Trimmed; left out when empty. |

Recalled set:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `outcome` | string | yes | `found`, `corrected` (a later message corrected an earlier one) or `uncertain`. |
| `doubt` | string or `null` | yes | `conflict`, `day` or `null`. |
| `messages` | array of recalled entry | yes | At least one; each message once by conversation and id. |

Recalled entry (list only messages the person may still open; ids in [direct-messages.md](direct-messages.md)):

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `conversation` | string | yes | Direct conversation id (`d…`). |
| `message` | string | yes | Message id (`e…`). |
| `seq` | integer above 0 | yes | Position in its conversation. |
| `at` | string | yes | ISO 8601 in UTC. The SDK writes it without fractions. |
| `by` | reference | SDK: yes; app: no | `{"type": "person", "id", "name", "self", "emoji"?, "avatar"?}`, `{"type": "server", "id", "name", "avatar"}` or `{"type": "system"}` ([feed-reading.md](feed-reading.md)). Always send it: the SDK refuses an entry without it ([sdk/operations-and-known-deviations.md](../sdk/operations-and-known-deviations.md)). |
| `role` | string | yes | `answer`, `replaced`, `conflict` or `context`. Missing or unknown reads as `context`. |
| `with` | object | no | The other person as the reader sees them: `id` (`m…`), `name`, `short`, `emoji`?, `here` (still on the server), `avatar`? |

### POST /chat/links

- **Method and path:** `POST <server URL>/chat/links`, under the server URL's path like `/chat`.
- **Auth:** `Authorization: Bearer <token>`; answer only for that token's person ([transport-and-auth.md](transport-and-auth.md)).
- **Capability:** `chat-links-v1`.

The app asks once per message, only for replies that arrived through its own sync, with a 15 second timeout. The route changes nothing on the server.

#### Request

Headers `Content-Type: application/json`, `Accept: application/json`. Body at most 16,384 bytes:

| Field | Type | Meaning |
|-------|------|---------|
| `messages` | array of string | 1 to 100 reply `messageId`s, each 64 lowercase hexadecimal characters (the SDK uses the SHA-256 of `"<deliveryId>:<index>"`; see [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)). |

#### Response

`200`, `Content-Type: application/json`, `Cache-Control: no-store`.

| Field | Type | Meaning |
|-------|------|---------|
| `links` | array of link record | One per asked message that still carries something, in the order asked, each once. |

Link record:

| Field | Type | Meaning |
|-------|------|---------|
| `message` | string | The `messageId` asked. |
| `threads` | array | As in the extras, filtered to threads the person is still in. |
| `recalled` | object | As in the extras, filtered to messages the person may still open. |
| `questions` | array | Each question read again now: `kind`, `state`, `role`, and `expiresAt` only while it waits with a deadline. Questions the server no longer has are left out. `kind`, `role` and `expiresAt` may be absent or `null`. |
| `attachments` | array | Only files that are still the person's. |

Leave out unknown ids, other people's replies, and replies with none of these fields (a record with only `message`).

#### Errors

| Status | When | What the app does |
|--------|------|-------------------|
| `400` | Not an object with 1 to 100 valid ids, or over 16,384 bytes. | Never asks for those ids again. |
| `401` | The token opens nothing. | Treats it as an authentication failure. |
| `404`, `405` | The route is not served. | Stops asking until the app is opened again. |

Error bodies: [errors.md](errors.md).

#### Example

```bash
curl -X POST https://example.com/chat/links \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"messages": ["6a336ae5ee49413f85577ed580e6bbb856dd501bca0806539d7d6c42b7b2d7be"]}'
```

```json
{
  "links": [
    {
      "message": "6a336ae5ee49413f85577ed580e6bbb856dd501bca0806539d7d6c42b7b2d7be",
      "threads": [
        { "thread": "tabcdefghijklmnopqrstuvwxyz", "kind": "handed_off", "title": "Weekend plans" }
      ]
    }
  ]
}
```

## Mentions directory (mentions-v1)

### GET /mentions

- **Method and path:** `GET <server URL>/mentions`, optionally `?q=<query>`, under the server URL's path (`https://example.com/pockethook` → `/pockethook/mentions`).
- **Auth:** `Authorization: Bearer <token>`. Build the directory for that token's person, now.
- **Capability:** `mentions-v1`. Without it the app never asks and writes no markers.

#### Request

| Part | Value | Meaning |
|------|-------|---------|
| `Accept` | `application/json` | |
| `If-None-Match` | `ETag` of the app's copy | Sent whenever the app has a copy. |
| `q` (query) | text | Optional search; only its first 64 characters, trimmed, count; empty is no search. The iPhone app 2.0 does not send it. |

#### Response

`200`, `Content-Type: application/json`, `Cache-Control: no-store`. Without `q`, send `ETag: "<version>"` and answer `304` with the same `ETag` and no body when `If-None-Match` names it (a weak tag, one tag of a list, or `*` count too). With `q`, send no `ETag` and never `304`.

| Field | Type | Meaning |
|-------|------|---------|
| `version` | string | Changes with anything in the directory, including picture versions. The SDK uses 16 hexadecimal characters; the app accepts any non-empty value of at most 64 characters and rejects a body without one. |
| `enabled` | boolean | `false`: mentions are off; send both lists empty. Missing reads as `true`. |
| `limits.perMessage` | integer 1 to 20 | Mentions that count in one message; the app does not let the person insert more. Default 10. |
| `limits.searchResults` | integer 1 to 20 | Most people, and most servers, a `q` search returns. Default 8. |
| `assistants` | array of server entry | Servers the person may mention, the current one first. (Only the wire key: in the app each entry is one of their servers.) |
| `people` | array of person entry | People the person may mention. Never the reader. |

Server entry:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | Its `m…` id. |
| `name` | string | Required, not empty. |
| `emoji` | string | Always `""`; ignored. |
| `hint` | string | What tells it apart, in the reader's language. Only shown. |
| `current` | boolean | The server the app is talking to. At most one. Never suggested; still recognised as a mention. |
| `avatar` | picture reference or `null` | `avatars-v1`. |

Person entry:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | Their `m…` id, the same on every route. |
| `name` | string | Whole name. Required, not empty. |
| `short` | string | What follows `@` when inserted; the whole name when there is no other. |
| `emoji` | string | Shown as is; `""` for none. |
| `hint` | string | What tells them apart from a namesake ("Shares Home with you"), in the reader's language; shown only beside namesakes. |
| `remembered` | `true`, optional | Someone the server remembers who is not one of its accounts. Never has a picture. |
| `avatar` | picture reference, optional | Only with `people-avatars-v1` and when the reader may see it; otherwise left out, never `null`. |

The app turns line breaks in names and hints into spaces, trims, and keeps at most 200 characters. Each id appears once across both lists; the app drops entries with an invalid or repeated id or an empty name without hiding the others. An invalid `avatar` reads as no picture.

A `q` search returns entries one of whose words (of the whole or short name) starts with the query, ignoring case, accents and full-width forms, at most `limits.searchResults` servers and as many people, in directory order. `version` stays that of the whole directory.

#### Errors

| Status | When | What the app does |
|--------|------|-------------------|
| `401` | The token opens nothing; answer it yourself. | Deletes its copy. |
| other `4xx` | Access ended, route refused or missing. | Deletes its copy. |
| `405` | A method other than `GET` or `HEAD`; send `Allow: GET, HEAD`. | Deletes its copy. |
| `5xx`, no connection, unreadable body | | Keeps and uses its copy. |

#### Example

```bash
curl https://example.com/mentions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'If-None-Match: "3f9a0c4b7e21d865"'
```

```json
{
  "version": "3f9a0c4b7e21d865",
  "enabled": true,
  "limits": { "perMessage": 10, "searchResults": 8 },
  "assistants": [
    { "id": "mabcdefghijklmnopqrstuvwxyz", "name": "Home", "emoji": "", "hint": "", "current": true,
      "avatar": { "url": "/avatars/mabcdefghijklmnopqrstuvwxyz?v=9f2c4e1a7b3d5f60", "version": "9f2c4e1a7b3d5f60", "sizes": [64, 128, 256, 512] } }
  ],
  "people": [
    { "id": "mbcdefghijklmnopqrstuvwxyz2", "name": "Sam Lee", "short": "Sam", "emoji": "", "hint": "Shares Home with you" }
  ]
}
```

### Mention ids

`m` followed by 26 characters of `a-z2-7`: opaque, per server, stable across restarts and renames. The app never builds one or sends one to another server. The same id names the server in `server.id` of the authorized `/health` JSON ([capabilities-and-health.md](capabilities-and-health.md)), in the feed and in direct messages.

### Refresh rules

The app keeps one copy per server profile and token and asks again with `If-None-Match`:

- when a chat opens and whenever the person starts a new `@`, at most once every 30 seconds;
- after a reply reaches that chat, the next ask skips the 30-second wait.

To make a change show up, change `version`. The copy (and mentions in the unsent draft) is deleted when the token changes, on a `4xx`, when the server stops advertising `mentions-v1`, and when the profile is removed.

## Mention marker grammar

```
[@<id>|<name>]
```

As a regular expression (counting code points):

```
\[@(m[a-z2-7]{26})\|([^\[\]|<:\r\n]{1,80})\]
```

- `<id>` is an `m…` id from the directory.
- `<name>` is what the person saw: a person's `short` or a server's `name`. The app turns `[`, `]`, `|`, `<`, `:`, line breaks and control characters into spaces (the SDK also format characters), collapses spaces, trims, and keeps at most 80 code points of whole characters. An empty name or invalid id leaves the mention as plain text; so does a name of only spaces.

| Place | Markers | Page |
|-------|---------|------|
| Chat | In `chatInput`, only for a server that advertises `mentions-v1` with the directory enabled. | [chat-request.md](chat-request.md) |
| Feed | In new threads and posts; they decide who is invited and which server acts. | [feed-writing-and-visibility.md](feed-writing-and-visibility.md) |
| Direct messages | None; `@` is plain text. | [direct-messages.md](direct-messages.md) |

A server never sends markers in replies: the app shows server text as written, so turn markers into `@Name` before quoting a person's words back.

### Reading markers on the server

Read markers only against the directory you built for that person now:

1. A marker counts only for an id in that directory. Write it as `@<name>`: the marker's name while it is still one of the entry's names, else the current short name (or the server's name). If two entries in one message would read the same, use whole names. A marker that does not count becomes `@<written name>` as plain text.
2. Optionally, an exact hand-typed `@Name` counts when the `@` starts the text or follows a space, a line break or one of `( ¿ ¡ « " ' “ ‘`, it is not inside `[...]`, the name is a whole or short name of exactly one entry (ignoring case and accents; the longest match wins), and it is followed by the end, a space or punctuation. `name@example.com` is not a mention.
3. At most `limits.perMessage` mentions count, markers first.
4. With `enabled: false`, nothing counts and every marker is text.

A mention never lets the person reach anyone they could not reach without it. Give your model whom each mention means as data beside the message. In the feed with `feed-visibility-v2`, only markers mention; see [feed-writing-and-visibility.md](feed-writing-and-visibility.md).

## Pictures (avatars-v1, people-avatars-v1)

`avatars-v1`: the server has its own picture. `people-avatars-v1`: the people it lists have pictures. Without the capability, the app never asks for that kind; when a server stops advertising `avatars-v1`, the app shows its fallback.

### The picture reference object

```json
{ "url": "/avatars/mabcdefghijklmnopqrstuvwxyz?v=9f2c4e1a7b3d5f60", "version": "9f2c4e1a7b3d5f60", "sizes": [64, 128, 256, 512] }
```

| Field | Type | Meaning |
|-------|------|---------|
| `url` | string | `/avatars/<id>?v=<version>`, without the server URL's path (the app adds it). |
| `version` | string | 8 to 64 hexadecimal characters, new with every image (for example the first 16 hex characters of its SHA-256). |
| `sizes` | array of integer | Square sizes offered, in pixels; usually `[64, 128, 256, 512]`. |

| Place | Field | Capability | Page |
|-------|-------|------------|------|
| Authorized `/health` JSON | `server.avatar` | `avatars-v1` | [capabilities-and-health.md](capabilities-and-health.md) |
| `GET /mentions` | `assistants[].avatar`, `people[].avatar` | `avatars-v1`, `people-avatars-v1` | This page |
| Feed references | `avatar` of a server or person reference | as above | [feed-reading.md](feed-reading.md) |
| Direct messages | `avatar` of a person | `people-avatars-v1` | [direct-messages.md](direct-messages.md) |
| Reply extras | `recalled` `by` and `with` | as above | This page |

A server's `avatar` is always present (the object or `null`). A person's is left out, never `null`, when they have none or the reader may not see it.

### App rules for pictures

A reference reads as no picture when `version` is not 8 to 64 hexadecimal characters, or `url` is not a path on the server itself: it must start with `/` (not `//`), be at most 512 characters of visible ASCII without spaces, `\` or `#`, carry no scheme or host, and have no `.` or `..` segments. The token is never sent anywhere else.

Sizes outside 16 to 2048 are dropped; with none left, the app assumes `[64, 128, 256, 512]`. It picks the smallest offered size that covers what it draws (else the largest), sets `&size=<n>` (replacing any `size`), and prefixes the server URL's path: `/pockethook/avatars/<id>?v=…&size=…`. Uploads are the exception at the bare origin ([attachments.md](attachments.md)).

| Situation | App behaviour |
|-----------|---------------|
| Version and size already held | Never asks again. Otherwise sends `If-None-Match: "<version>-<size>"` of any copy it holds. |
| Image over 2,000,000 bytes or unreadable | Failure. |
| Failure (no connection, `401`, `403`, `5xx`, too large, unreadable) | No new ask for that image for 60 seconds. |
| `400`, `404`, `410` | Fallback; no new ask while it runs. |
| `ETag` names a valid version | Files the image under that version. |

### GET /avatars/\<id\>

- **Method and path:** `GET <server URL>/avatars/<id>?v=<version>&size=<n>`. `HEAD` gives the same answer without a body.
- **Auth:** `Authorization: Bearer <token>` of the reader. Check that they may see this picture.
- **Capability:** `avatars-v1` for the server's picture, `people-avatars-v1` for a person's.

#### Request

| Part | Value | Meaning |
|------|-------|---------|
| `<id>` (path) | `m…` id | Whose picture. Another kind of id is an unknown route. |
| `v` (query) | version | The version asked for. |
| `size` (query) | integer | One of the offered sizes. No `size` means 512. |
| `Accept` | `image/png` | |
| `Accept-Language` | language list | The image does not depend on it. |
| `If-None-Match` | `"<version>-<size>"` | The copy the app holds. |

The app's timeout is 15 seconds.

#### Response

`200`, `Content-Type: image/png`, a square PNG of the asked size, at most 2,000,000 bytes.

| Header | Value |
|--------|-------|
| `ETag` | `"<version>-<size>"`, with the current version |
| `Cache-Control` | `private, max-age=31536000, immutable` when `v` is current; `private, no-cache` otherwise |
| `Vary` | `Authorization, Cookie` |
| `X-Content-Type-Options` | `nosniff` (the SDK sends it) |

`304` with the same headers and no body when `If-None-Match` names the current tag (a weak tag, one tag of a list, or `*` count too). An older version's tag does not match, so the app gets the new image.

#### Errors

| Status | When |
|--------|------|
| `400 BAD_REQUEST` | `size` is not an offered size or not a whole number. |
| `404 NOT_FOUND` | No picture, one the reader may not see, or an unknown id. Send the same bytes and headers in all three cases. The app shows its fallback (an emoji, an initial or an icon). |
| `405 METHOD_NOT_ALLOWED` | A method other than `GET` or `HEAD`; send `Allow: GET, HEAD`. |

Error answers use the common JSON format ([errors.md](errors.md)) with `Cache-Control: no-store` and `Vary: Authorization, Cookie`.

#### Example

```bash
curl -o home-128.png \
  "https://example.com/avatars/mabcdefghijklmnopqrstuvwxyz?v=9f2c4e1a7b3d5f60&size=128" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'If-None-Match: "0a1b2c3d4e5f6071-128"'
```

### Image hygiene

The app trusts the PNGs it gets, and the SDK checks only the PNG header. Before serving a picture:

- Decode it with a real image library, apply its orientation, crop it square and scale it to each offered size.
- Write each size as a fresh PNG of at most 2,000,000 bytes.
- Strip EXIF, location and text chunks.
- Give every new image a new `version` and update every place the reference appears, including the directory's `version`.

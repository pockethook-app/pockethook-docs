---
title: "Attachments: uploads, downloads, video and audio"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0 for every helper named here
status: stable
---

# Attachments: uploads, downloads, video and audio

The app uploads a file's bytes to `POST <origin>/uploads`, gets back a stored file name, and writes a `[FILE:<uuid>.<ext>|<name>]` marker into the message. A reply sends files the same way: the app downloads each marker's file from `GET <origin>/uploads/<file>` with the connection's token. Serve a file only to the person who uploaded it.

| Capability | Adds |
|------------|------|
| `uploads-v1` | The upload and the markers. |
| `multi-attachments-v1` | Limits in `/health`, idempotent upload ids, error codes, thumbnails, `HEAD`. |
| `video-v1` | Videos, resumable uploads, byte ranges, video details. |
| `chat-voice-v1` | [Voice mode](#voice-mode-chat-voice-v1). |

## Where uploads live

Uploads sit at the **origin** of the server URL (scheme, host and port), whatever its path. For a server URL `https://example.com:8443/home/agent`:

| What | URL |
|------|-----|
| Chat route | `https://example.com:8443/home/agent` |
| Upload | `https://example.com:8443/uploads` |
| Stored file | `https://example.com:8443/uploads/0f8fad5b-d9cb-469f-a165-70867728950e.pdf` |
| Voice mode check | `https://example.com:8443/home/agent/chat/voice` (under the server URL, not the origin) |

If several servers share one origin behind a reverse proxy, `/uploads` must reach the right one. The app never follows a redirect on an upload or a file download, so the token never leaves the origin.

## File markers

```
[FILE:<uuid>.<ext>|<name>]
```

| Part | Rule |
|------|------|
| `<uuid>.<ext>` | The stored file name your server returned: a UUID, a dot, then 1 to 8 letters or digits. Write it in **lower case** (see [the token rule](#the-token-rule)). |
| `<name>` | The display name. The app replaces `\|` and `]` with `_`, a line break with a space, and cuts it to 80 characters. |

The app writes one marker per attachment in `chatInput` (see [chat-request.md](chat-request.md)) and shows each marker in a reply as an attachment above the text. It reads a bare `[FILE:<uuid>]` from old messages but cannot download it; use the full form.

| Extension | Kind |
|-----------|------|
| `jpg`, `jpeg`, `png`, `gif`, `webp`, `heic` | Image |
| `mp3`, `m4a`, `wav`, `aiff`, `caf` | Audio |
| `mp4` | Audio, unless the server advertises `video-v1` (then video) |
| `mov`, `m4v` | Video |
| `pdf` | PDF |
| `txt`, `md`, `csv`, `json` | Text |
| Anything else | File |

For an `.mp4`, the [`attachments` field](#the-attachments-field) or `HEAD /uploads/<file>` settles whether it is a video or a sound.

## POST /uploads

- **Method and path:** `POST <origin>/uploads`
- **Auth:** `Authorization: Bearer <token>`, the same token as the chat route. See [transport-and-auth.md](transport-and-auth.md).
- **Capability:** `uploads-v1`. `multi-attachments-v1` adds the upload id, the `200` replay and the error codes.

### Request

The body is the raw bytes of the file, not a form. Timeout: 60 seconds per upload (180 seconds per request for a video).

| Header | Required | Value |
|--------|----------|-------|
| `Content-Type` | yes | The file's media type, for example `application/pdf`. Compare it without parameters, trimmed, in lower case. |
| `x-file-name` | yes (the app always sends it) | The display name, **percent-encoded** with the URL query character set, so `+`, `&`, `=` and `/` can arrive unencoded. Percent-decode it, do not turn `+` into a space, and keep the raw value if it is not valid percent-encoding. |
| `x-pockethook-upload-id` | no | 1 to 128 characters of `A-Z a-z 0-9 . _ : -`. The app sends a lowercase UUID, the same on every try of one file. A server without `multi-attachments-v1` can ignore it. |
| `Content-Length` | yes | The body's length. |
| `Content-Range` | no | Only for a piece of a video upload. See [Resumable uploads](#resumable-uploads). |

### Response

`201 Created` when this request stored the file. `200 OK` when the same upload id came again with the same bytes: return the same body as the first time (the app treats `200` as "already stored" only with `multi-attachments-v1`). Send `Content-Type: application/json` and `Cache-Control: no-store`. All four fields are required; if the app cannot read them, the upload fails.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The file's id, the UUID part of `file`. |
| `file` | string | The stored file name, `<uuid>.<ext>`, in lower case. |
| `path` | string | `/uploads/<file>`. |
| `name` | string | The display name. |

### Errors

Upload refusals use a flat shape, **not** the envelope in [errors.md](errors.md):

```json
{ "error": "The file is too large", "code": "TOO_LARGE" }
```

| Code | Status | When |
|------|--------|------|
| `UNSUPPORTED_TYPE` | 415 | The type is not one the server takes. |
| `EMPTY_FILE` | 400 | The body has no bytes. |
| `TOO_LARGE` | 413 | The file is over the size limit. |
| `QUOTA` | 413 | The person's storage space on the server is full. |
| `DISK_FULL` | 507 | The server has no room. |
| `BAD_UPLOAD_ID` | 400 | The upload id does not match the pattern. |
| `UPLOAD_ID_CONFLICT` | 409 | The upload id was already used for other bytes. |

- Check in this order: type, empty body, size, upload id.
- The app reads `code` at the root of the body; without one it maps `413` to `TOO_LARGE`, `415` to `UNSUPPORTED_TYPE`, `507` to `DISK_FULL`, `409` to `UPLOAD_ID_CONFLICT`. It shows its own words, not your `error` text.
- It retries by itself only after `DISK_FULL` or an unexplained failure. Every other code, and any `409`, is final for that file. `401` means a wrong token.
- The video codes `UPLOAD_OFFSET_MISMATCH` and `BAD_RANGE` are under [Resumable uploads](#resumable-uploads).

### Example

```sh
curl -X POST "https://example.com/uploads" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/pdf" \
  -H "x-file-name: Report%20March.pdf" \
  -H "x-pockethook-upload-id: 3b241101-e2bb-4255-8caf-4136c566a962" \
  --data-binary @report.pdf
```

```json
{
  "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
  "file": "0f8fad5b-d9cb-469f-a165-70867728950e.pdf",
  "path": "/uploads/0f8fad5b-d9cb-469f-a165-70867728950e.pdf",
  "name": "Report March.pdf"
}
```

The app then sends `chatInput` such as `Summarize this\n[FILE:0f8fad5b-d9cb-469f-a165-70867728950e.pdf|Report March.pdf]`.

## Limits and types

A server that advertises `multi-attachments-v1` can publish its limits in the `uploads` object of the authorized `GET /health` JSON; the fields are in [capabilities-and-health.md](capabilities-and-health.md#uploads). The app reads it only with that capability, and a missing or invalid field keeps the app's own value. Limits are per address: each route to the server can give its own `maxBytes` and `maxVideoBytes`. The SDK's `uploadLimits()` builds the object (defaults: `maxFiles` 10, `maxImagesPerTurn` 4, `maxBytes` 26,214,400, `retentionDays` 30) and `videoLimits()` adds `maxVideoBytes` (524,288,000) and, only if you give it, `videoFramesPerTurn`; see [sdk/uploads-activity-links-and-mentions.md](../sdk/uploads-activity-links-and-mentions.md#upload-limits-in-health). `textLimit` (10,000 characters, markers included) is written by the SDK but not read by the app, which keeps its own 10,000.

| The server advertises | Files per chat message | Images per chat message | Bytes per file |
|-----------------------|------------------------|-------------------------|----------------|
| Neither `uploads-v1` nor `intent-jobs-v1` | 1 | 1 | 25 MiB |
| `uploads-v1` or `intent-jobs-v1` | 10 | 4 | 25 MiB |
| An `uploads` object (with `multi-attachments-v1`) | `maxFiles` | `maxImagesPerTurn` (never more than the files) | `maxBytes` |

- Whatever the server says: at most 50 files per message, 2 GiB per file, 100 types.
- In feed threads and direct messages every file may be an image; see [feed-writing-and-visibility.md](feed-writing-and-visibility.md) and [direct-messages.md](direct-messages.md).
- With a `types` list, the app accepts a picked file only if its exact type (letter case aside) is listed; without one, any type it can pick.
- A `.wav` picked in the Files app arrives as `audio/vnd.wave`; a `.caf` as `application/octet-stream`. A server that wants such `.caf` files must list `application/octet-stream` itself (the SDK defaults leave it out, as it lets any unknown file in) and choose the extension to store it under.
- Photos are re-encoded as JPEG before upload: at most 2048 pixels on the longer side, quality 0.8 (HEIC becomes JPEG).

### Mac Server values

The Mac Server advertises `uploads-v1`, `multi-attachments-v1` and `video-v1`: 25 MiB per file and, by default, 500 MiB per video (on a public address the owner can set a lower limit for both), 10 files per message, 4 images per turn, uploads kept 30 days, and a storage quota per person. Take its types from `/health`; at the time of writing:

| Group | Types | Handling |
|-------|-------|----------|
| Images | `image/png`, `image/jpeg`, `image/gif`, `image/webp`, `image/heic` | Read by the server |
| Text and PDF | `application/pdf`, `text/plain`, `text/markdown`, `text/csv`, `application/json` | Read by the server |
| Audio | `audio/mp4`, `audio/x-m4a`, `audio/m4a`, `audio/mpeg`, `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/aiff`, `audio/x-aiff`, `audio/x-caf` | Read by the server |
| Video | `video/mp4`, `video/quicktime`, `video/x-m4v`, `video/webm` | See [Video](#video-video-v1) |
| Documents | `.docx`, `.doc`, `.rtf` (both `application/rtf` and `text/rtf`), `.odt`, `.xlsx` | Read by the server |
| Kept as they are | `.xls`, `.ods`, `.pptx`, `.ppt`, `.odp`, `.zip` (`application/zip`, `application/x-zip-compressed`), `application/octet-stream` | Stored and delivered, never opened |

A `.caf` picked in the Files app arrives as `application/octet-stream`; when its `x-file-name` ends in `.caf`, the Mac Server stores and serves it as `audio/x-caf`, so it plays as audio. Other `application/octet-stream` files are kept as they are. See also [mac-server/protocol-support.md](../mac-server/protocol-support.md).

## GET and HEAD /uploads/&lt;file&gt;

- **Method and path:** `GET <origin>/uploads/<file>` and `HEAD <origin>/uploads/<file>`, optionally with `?size=thumb`.
- **Auth:** `Authorization: Bearer <token>`. Serve the file only to the person who uploaded it.
- **Capability:** `uploads-v1` for `GET` of the whole file. `multi-attachments-v1` for `?size=thumb`, `ETag` revalidation and `HEAD` (never asked of a server without it). `video-v1` for byte ranges and video details.

### Request

| Part | Value |
|------|-------|
| `<file>` | A stored file name, `<uuid>.<ext>`. |
| `size` (query) | Absent for the whole file, or `thumb` for a thumbnail. Any other value: `400`. |
| `If-None-Match` | The `ETag` the app kept. |
| `Range`, `If-Range` | With `video-v1`. See [Byte ranges](#byte-ranges). |

### Response

`200` with the file, or `304` with no body when `If-None-Match` matches. `HEAD` gives the same headers as `GET`, `Content-Length` included, and no body.

| Header | Value |
|--------|-------|
| `Content-Type` | The file's type, in one canonical spelling (a file sent as `audio/x-m4a` can come back as `audio/mp4`). |
| `Content-Length` | The body's length (the thumbnail's for `?size=thumb`). The app shows it as a document's size. |
| `ETag` | A strong tag that never changes for one file, for example `"<uuid>"`, and `"<uuid>-thumb"` for a thumbnail. |
| `Cache-Control` | `private, no-store` |
| `X-Content-Type-Options` | `nosniff` |
| `Accept-Ranges` | `bytes`, with `video-v1`. |
| `X-PocketHook-Duration-Ms`, `X-PocketHook-Width`, `X-PocketHook-Height` | With `video-v1`. See [Video details and posters](#video-details-and-posters). |

| File | `?size=thumb` returns |
|------|-----------------------|
| Image | A JPEG of at most 600 pixels on its longer side, orientation applied, without metadata; or, if you cannot make one, the whole image under the thumbnail's tag. |
| Video (`video-v1`) | A poster JPEG from a frame, or `404` when there is none (the app shows an icon). |
| Any other file | The whole file. |

The app revalidates a kept thumbnail with `If-None-Match` every 12 hours: `304` keeps it; `404` or `410` removes it.

### Errors

| Status | When |
|--------|------|
| `404` | The file does not exist, has expired, or belongs to someone else. Give all three the **same** `404` (for example the text `Not Found`), whatever else the request carries: never a `304` or `400` for a file the reader does not own. |
| `400` | `size` has a value other than `thumb`. |
| `401` | The token is wrong. |
| `416` | With `video-v1`: a range that cannot be satisfied. |

### The token rule

The app attaches the token to a file URL only when it is `https` on the same host and port as the server, carries no user name or password, and its path is exactly `/uploads/<uuid>.<ext>` with a lower-case hexadecimal UUID and lower-case extension. Any other URL is fetched without the token and fails on a server that checks ownership, so always return stored names in lower case.

### Example

```sh
curl -I "https://example.com/uploads/0f8fad5b-d9cb-469f-a165-70867728950e.jpg?size=thumb" \
  -H "Authorization: Bearer $TOKEN"
```

```
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 48213
ETag: "0f8fad5b-d9cb-469f-a165-70867728950e-thumb"
Cache-Control: private, no-store
X-Content-Type-Options: nosniff
```

## The attachments field

A reply item can describe the files its markers name, next to `msg`, so the app does not guess by extension. The other item fields are in [reply-items.md](reply-items.md).

```json
{
  "msg": "Here it is [FILE:7c9e6679-7425-40de-944b-e07fc1f90ae7.mp4|Garden.mp4]",
  "attachments": [
    {
      "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "file": "7c9e6679-7425-40de-944b-e07fc1f90ae7.mp4",
      "path": "/uploads/7c9e6679-7425-40de-944b-e07fc1f90ae7.mp4",
      "kind": "video",
      "mime": "video/mp4",
      "name": "Garden.mp4",
      "bytes": 18734221,
      "width": 1080,
      "height": 1920,
      "durationMs": 14520,
      "thumb": "/uploads/7c9e6679-7425-40de-944b-e07fc1f90ae7.mp4?size=thumb"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | The UUID of the file. |
| `file` | string | Required. A stored file name, `<uuid>.<ext>`. An entry without a valid `file` is skipped. |
| `path` | string | `/uploads/<file>`. |
| `kind` | string | `image`, `video`, `audio`, `pdf` or `file`. |
| `mime` | string | The file's type. |
| `name` | string | The display name. |
| `bytes` | integer or null | The file's size; the app shows it. |
| `width`, `height` | integer or null | A video's shown size, rotation applied. |
| `durationMs` | integer or null | A video's length in milliseconds. |
| `thumb` | string or null | `/uploads/<file>?size=thumb` for an image, or for a video with a poster; `null` otherwise. |

- The app reads the first 50 entries.
- List only files that still belong to the person the reply is for.
- An entry is a video when `kind` is `video` or `mime` is a playable video type; audio when `kind` is `audio` or `mime` starts with `audio/`.
- Send `attachments` wherever the item travels: the chat response, deliveries ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)) and `POST /chat/links` ([links-mentions-and-avatars.md](links-mentions-and-avatars.md)).

SDK: `uploadAttachments(store, owner, text)` builds the list; `withReplyExtras(item, { attachments })` puts it on an item.

## Video (video-v1)

| Type | Extension | Played by the app |
|------|-----------|-------------------|
| `video/mp4` | `mp4` | yes |
| `video/quicktime` | `mov` | yes |
| `video/x-m4v` | `m4v` | yes |
| `video/webm` | `webm` | no: a server may store it, but the app cannot play it |

- `audio/mp4` stays a sound (`.m4a`).
- List the video types in `uploads.types`: the app sends only the types listed there.
- A video may be as large as `maxVideoBytes`; with `video-v1` and no `maxVideoBytes`, 500 MiB (524,288,000 bytes) is assumed. Everything else keeps `maxBytes`.
- Without `video-v1`, an `.mp4` marker is shown as audio, and a picked video goes as one ordinary upload, no resume, limited by `maxBytes`.

The app uploads a video in the background. The first try is an ordinary `POST /uploads` with the whole file, its type, upload id and `Content-Length`.

### Resumable uploads

When a try is cut, the app asks what the server kept, then sends only the rest. It gives up after 4 tries, and at once after a refusal (too large, quota full).

#### HEAD /uploads (upload progress)

- **Method and path:** `HEAD <origin>/uploads`
- **Auth:** `Authorization: Bearer <token>`. Another person's upload with the same id is a different upload.
- **Capability:** `video-v1`

**Request:** header `x-pockethook-upload-id` with the id of the cut upload.

**Response:** `200`, no body.

| Header | Value |
|--------|-------|
| `Upload-Offset` | Bytes held so far; `0` when nothing is held. |
| `Upload-Length` | The total, when known. |
| `Upload-Complete` | `?1` when the file is stored, else `?0`. |
| `Location` | `/uploads/<file>`, only with `Upload-Complete: ?1`. The app then uses that file without sending anything. |

**Errors**

| Status | When |
|--------|------|
| `400` | The upload id is missing or does not match the pattern. The app counts it as a failed try. |
| `404`, `405` | The server keeps nothing half-way. The app sends the whole file again from byte 0. |
| `401` | The token is wrong. |

**Example**

```sh
curl -I "https://example.com/uploads" \
  -H "Authorization: Bearer $TOKEN" \
  -H "x-pockethook-upload-id: 3b241101-e2bb-4255-8caf-4136c566a962"
```

```
HTTP/1.1 200 OK
Upload-Offset: 41943040
Upload-Length: 157286400
Upload-Complete: ?0
```

#### POST /uploads with Content-Range (a piece)

- **Method and path:** `POST <origin>/uploads`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `video-v1`

**Request:** the headers of [POST /uploads](#post-uploads), plus `Content-Range: bytes <first>-<last>/<total>` with `first ≤ last < total`; the body is exactly bytes `first` to `last`. The app sends the whole rest in one piece: `bytes <offset>-<total-1>/<total>`.

- The first piece fixes the type, name and total of the upload.
- Each later piece must start where the bytes held end.
- A whole upload (no `Content-Range`) with an upload id should also keep what arrived when the connection is cut, so `HEAD /uploads` can report it.
- Take requests for one upload id one at a time. Keep half-way uploads for a while and count them against the person's space. The SDK keeps them one day after their last piece, and lets one idle for 10 minutes give its room to a new upload of the same person.

**Response**

| Status | Body | Meaning |
|--------|------|---------|
| `202` | `{"uploadId", "offset", "length", "complete": false}` with headers `Upload-Offset` and `Upload-Length` | Piece kept; more is to come from `offset`. The app reads `offset` from the body, else from `Upload-Offset`; send both. |
| `201` | The [upload body](#response) | The last byte is in; the file is stored. |
| `200` | The upload body | These bytes were already stored under this id (a retry). |

**Errors** (flat `{error, code}` shape)

| Code | Status | When | What the app does |
|------|--------|------|-------------------|
| `UPLOAD_OFFSET_MISMATCH` | 409 | The piece does not start where the bytes held end. Include `"offset"` in the body and `Upload-Offset` in the headers (`0` when nothing is held). | Continues from that offset. |
| `UPLOAD_ID_CONFLICT` | 409 | Another total or type than the first piece's, or a stored file under this id with other bytes. | Gives up on that file. |
| `BAD_RANGE` | 400 | `Content-Range` is malformed, there is no upload id, or the body's size does not match the range. | Asks `HEAD /uploads` again. |
| `TOO_LARGE` | 413 | The first piece's total is over `maxVideoBytes` (or `maxBytes` for a non-video). | Gives up. |
| `QUOTA` | 413 | The person's space is full, counting half-way uploads. | Gives up. |
| Other upload codes | as in [POST /uploads](#errors) | | |

**Example**

```sh
curl -X POST "https://example.com/uploads" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: video/mp4" \
  -H "x-file-name: Garden.mp4" \
  -H "x-pockethook-upload-id: 3b241101-e2bb-4255-8caf-4136c566a962" \
  -H "Content-Range: bytes 41943040-157286399/157286400" \
  --data-binary @rest.part
```

The answer is `201` with the upload body, as in [POST /uploads](#example).

### Byte ranges

With `video-v1`, serve `GET /uploads/<file>` with RFC 9110 ranges so the app can play a video while it downloads:

- `Accept-Ranges: bytes` on every answer; `206 Partial Content` with `Content-Range` for one range.
- Several ranges as `multipart/byteranges`; more than 16 ranges: serve the whole file.
- `416` with `Content-Range: bytes */<size>` for a range that cannot be satisfied.
- `If-Range` applies only with the strong `ETag`; `If-None-Match` is checked before the range.
- Ownership comes first: another person's file is the same `404`, ranges or not.

### Video details and posters

Give a video's details on `GET` and `HEAD /uploads/<file>` and in the [`attachments` field](#the-attachments-field):

| Header | Value |
|--------|-------|
| `X-PocketHook-Duration-Ms` | Length in milliseconds. |
| `X-PocketHook-Width` | Shown width in pixels, rotation applied. |
| `X-PocketHook-Height` | Shown height in pixels, rotation applied. |

A poster is a JPEG you make from a frame, served on `?size=thumb` (at most 2,000,000 bytes with the SDK); without one, answer `404` there.

SDK: `readMp4Details()` (length, shown size, sound track; `null` for WebM), `saveVideoDetails()`, `saveVideoPoster()`, `acceptUploadChunk()`, `chunkResponse()`, `uploadProgress()`, `uploadProgressResponse()`, `serveUploadFile()` and `byteRangeResponse()`. The SDK never decodes pictures: posters, thumbnails, frames and transcripts need your own decoder. See [sdk/uploads-activity-links-and-mentions.md](../sdk/uploads-activity-links-and-mentions.md).

## Audio

An audio reply is a file marker with an audio extension: `mp3`, `m4a`, `wav`, `aiff` or `caf`; the app shows an audio player. Do not use `.mp4` for audio to a server that advertises `video-v1`.

An item with `voiceMessage: true` makes the app keep every item of the reply as its own message. For a spoken reply, send the words as one item, then an item whose `msg` holds only the audio marker, with `voiceMessage: true`. Grouping is in [reply-items.md](reply-items.md).

## Voice mode (chat-voice-v1)

The person turns voice mode on per server in the app. The app checks that the server can speak, then marks each chat request and plays the reply's audio.

### GET /chat/voice

- **Method and path:** `GET <server URL>/chat/voice` (under the server URL's path, not at the origin)
- **Auth:** `Authorization: Bearer <token>`. Answer for the person who asks.
- **Capability:** `chat-voice-v1`. Answer this route only while you advertise it.

**Request:** no body, no parameters.

**Response:** always `200`, `Content-Type: application/json`, `Cache-Control: no-store`. The app reads at most 4,096 bytes.

| Field | Type | Description |
|-------|------|-------------|
| `available` | boolean | Required. `true` turns voice mode on in the app. |
| `reason` | string | Required, 1 to 256 characters. `ready` when available. When not: `disabled` (voice is not turned on for this server) or `forbidden` (this person may not get voice replies) get their own messages in the app; anything else reads as "unavailable". |

**Errors:** any status other than `200`, a body over 4,096 bytes, or a body without both keys keeps voice mode off and the app says it is unavailable. Without `chat-voice-v1` advertised, the app does not ask and says the server does not support voice mode. To refuse, answer `200` with `available: false` and a reason.

**Example**

```sh
curl "https://example.com/agent/chat/voice" -H "Authorization: Bearer $TOKEN"
```

```json
{ "available": true, "reason": "ready" }
```

### While voice mode is on

- Every chat request carries `x-pockethook-voice: 1` (see [chat-request.md](chat-request.md)).
- Answer with the words as one item and the audio marker alone in a second item with `voiceMessage: true`. The audio must be `m4a`, `mp3`, `wav`, `aiff` or `caf`, stored as an ordinary upload of that person.
- The app plays the last new audio file of each fresh reply while it is in the foreground with that server selected and no call is running. An item with `role: "user"` never starts playback; history and sync never replay.
- Speech synthesis is the server's job. If it fails, send the words alone; never lose the text.

```json
[
  { "msg": "The lights in the kitchen are on." },
  { "msg": "[FILE:9b2e4a51-0c7d-4f7e-9a63-2d5f1e8c4b10.m4a|Reply.m4a]", "voiceMessage": true }
]
```

SDK: `voiceModeResponse()` answers `GET /chat/voice`, `readPocketHookHeaders(req).voice` reads the header, and `spokenReplyItems(words, file, { name })` builds the two items. Voice calls are a different feature; see [calls.md](calls.md). What to test is in [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md).

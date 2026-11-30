---
title: "Uploads, live notices, activity, reply links, mentions and pictures (SDK 0.5.0)"
audience: server implementer
applies_to: SDK 0.5.0; iPhone app 2.0
status: stable
---

# Uploads, live notices, activity, reply links, mentions and pictures

SDK helpers for the routes after the chat route. Wire rules live on the linked protocol pages.

> Everything on this page is in SDK 0.5.0. See [../reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md).

## Before you start

- Every helper takes an `owner` from `ownerOf(store, request)`. None checks a token; authenticate first. See [state-stores-and-pairing.md](state-stores-and-pairing.md).
- Upload routes live at the server URL's **origin**; every other route sits under its path (`<root>`). See [../protocol/attachments.md](../protocol/attachments.md).
- Body parsers throw `InvalidRequestError` (`400 BAD_REQUEST`); answer with `errorResponse(err.status, err.code, err.message)`. See [../protocol/errors.md](../protocol/errors.md).
- Capabilities go in `/health`: [requests-content-and-capabilities.md](requests-content-and-capabilities.md).
- `eventHub()` and `liveHub()` are single-process (see [Hubs are single-process](#hubs-are-single-process)).

## Uploads

Capabilities: `uploads-v1` (upload and markers); `multi-attachments-v1` (limits in `/health`, upload ids, `200` replay, error codes, thumbnails, `HEAD`). `uploads-v1` or `intent-jobs-v1` lets the app attach several files to one message. Wire rules: [../protocol/attachments.md](../protocol/attachments.md).

| Function | What it does |
|---|---|
| `matchUploadRoute(method, path)` | `{route: "create"}` for `POST /uploads`; `{route: "file", file, head}` for `GET`/`HEAD /uploads/<uuid>.<ext>`; else `null` (query ignored). |
| `readUploadBody(request, policy?)` | Reads the body. Throws `UploadRefusedError`: `UNSUPPORTED_TYPE` before reading, `TOO_LARGE` by `Content-Length` or past `maxBytes`, `EMPTY_FILE`. Call before `readUploadHeaders()`. |
| `readUploadHeaders(request)` | `{mime, name, uploadId, length}` (type lower-cased without parameters; `x-file-name` percent-decoded, kept as sent if invalid). Throws `BAD_UPLOAD_ID` outside 1 to 128 of `A-Z a-z 0-9 . _ : -`. |
| `saveUpload(store, blobs, owner, {bytes, mime, name?, uploadId?}, {policy?, now?})` | Stores the file; returns `{upload, created}`. |
| `uploadResponse(upload, created)` | `201` or `200` (replay), `{id, file, path, name}`, `Cache-Control: no-store`. |
| `uploadRefusalResponse(error)` | `{"error", "code"}` with the code at the root (not the usual envelope) and the code's status. |
| `uploadLimits(limits?)` | The `uploads` object for `/health`. |
| `serveUpload(request, store, blobs, owner, file, {thumbnail?, policy?, now?})` | `GET`/`HEAD /uploads/<file>` without ranges. |
| `findUpload(store, owner, file, options?)` | The owner's `StoredUpload`, or `null` (missing, expired, someone else's). |
| `resolveFileMarkers(store, owner, text, {maxFiles?, policy?, now?})` | `{files, missing, skipped}` for a message's `[FILE:…]` markers: the owner's files in text order, each once, at most `maxFiles` (10); markers not found; markers past the limit (not looked up). Matches the marker's UUID in any case, with or without extension. Words only: `stripFileMarkers()`. |
| `uploadAttachments(store, owner, text, options?)` | The reply item's `attachments`: one per owned file in text order, each once, at most 50. Entry `{id, file, path, kind, mime, name, bytes, width, height, durationMs, thumb}`; `kind` `image`, `video`, `audio`, `pdf` or `file`; size and duration only for a video with `saveVideoDetails()`, else `null`; `thumb` for an image or a video with a poster, else `null`. Add with `withReplyExtras()`. |
| `deleteUpload(store, blobs, owner, file)` | Deletes one file and its upload id; returns whether there was one. |
| `pruneUploads(store, blobs, owner, options?)` | Deletes expired files, returns the count. Run now and then per owner. |
| `isValidUploadId(id)` | Whether a string fits the upload id pattern. |
| `UploadRefusedError` | `code`, `status`: `UNSUPPORTED_TYPE` 415, `EMPTY_FILE` 400, `TOO_LARGE` 413, `QUOTA` 413, `DISK_FULL` 507, `BAD_UPLOAD_ID` 400, `UPLOAD_ID_CONFLICT` 409. |
| `DEFAULT_UPLOAD_TYPES`, `DEFAULT_MAX_UPLOAD_BYTES`, `DEFAULT_UPLOAD_RETENTION_DAYS` | Default types (each mapped to its stored extension), 26,214,400 bytes (25 MiB), 30 days. |

### Upload policy

Pass the same `UploadPolicy` to every upload function.

| Field | Default | Meaning |
|---|---|---|
| `types` | `DEFAULT_UPLOAD_TYPES` | Type to extension (1 to 8 of `a-z0-9`). Spellings sharing an extension are served as the first listed (`audio/x-m4a` comes back `audio/mp4`). |
| `maxBytes` | 26,214,400 | Largest file. |
| `maxFilesPerOwner` | 2,000 | Files kept per owner. |
| `maxBytesPerOwner` | 1,073,741,824 (1 GiB) | Bytes kept per owner. |
| `retentionMs` | 30 days | `Infinity` keeps for ever. |

`DEFAULT_UPLOAD_TYPES`: `image/png`, `image/jpeg`, `image/gif`, `image/webp`, `image/heic`, `application/pdf`, `text/plain`, `text/markdown`, `text/csv`, `application/json`, `audio/mp4`, `audio/x-m4a`, `audio/m4a`, `audio/mpeg`, `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/vnd.wave`, `audio/aiff`, `audio/x-aiff`, `audio/x-caf`. A `.caf` from the Files app arrives as `application/octet-stream`, which is left out; to accept it, add `"application/octet-stream": "caf"` to the policy and to `uploadLimits({ types })`.

`saveUpload()` checks in order: type (`UNSUPPORTED_TYPE`), not empty (`EMPTY_FILE`), `maxBytes` (`TOO_LARGE`), upload id pattern (`BAD_UPLOAD_ID`; `null`, `undefined` or blank mean none), id already used (same SHA-256 returns the kept file with `created: false`, even when space is full; other bytes `UPLOAD_ID_CONFLICT`), owner room (`QUOTA`), blob store (`DISK_FULL`, with `cause`). Concurrent calls with one id store one file. An id lasts as long as its file. Stored name `<uuid>.<ext>`; display `name` trimmed, cut to 200 characters, defaulting to the stored name. Room is measured before storing, so simultaneous uploads may pass together.

### POST /uploads

- **Method and path:** `POST <origin>/uploads`
- **Auth:** `Authorization: Bearer <token>`, resolved with `ownerOf()`.
- **Capability:** `uploads-v1`; `multi-attachments-v1` for the upload id, the `200` replay and the error codes.

| Request part | Read by | Notes |
|---|---|---|
| Body | `readUploadBody()` | Raw bytes, not a form. |
| `Content-Type` | both readers | A key of the policy's `types`. |
| `x-file-name` | `readUploadHeaders()` | Percent-encoded display name. |
| `x-pockethook-upload-id` | `readUploadHeaders()` | Optional, 1 to 128 of `A-Z a-z 0-9 . _ : -`. |
| `Content-Length` | `readUploadBody()` | Refuses an oversized file before reading. |

| Response field | Type | Value |
|---|---|---|
| `id` | string | Lowercase UUID. |
| `file` | string | `<uuid>.<ext>`. |
| `path` | string | `/uploads/<file>`. |
| `name` | string | Display name. |

`201` stored, `200` same upload id and bytes again. Errors: `415 UNSUPPORTED_TYPE`, `400 EMPTY_FILE`, `413 TOO_LARGE`, `413 QUOTA`, `507 DISK_FULL`, `400 BAD_UPLOAD_ID`, `409 UPLOAD_ID_CONFLICT`.

```ts
const route = matchUploadRoute(request.method, new URL(request.url).pathname);
if (route?.route === "file") return serveUpload(request, store, blobs, owner, route.file);
if (route?.route === "create") {
  try {
    const bytes = await readUploadBody(request);
    const { mime, name, uploadId } = readUploadHeaders(request);
    const saved = await saveUpload(store, blobs, owner, { bytes, mime, name, uploadId });
    return uploadResponse(saved.upload, saved.created);
  } catch (err) {
    if (err instanceof UploadRefusedError) return uploadRefusalResponse(err);
    throw err;
  }
}
```

### GET and HEAD /uploads/&lt;file&gt;

- **Method and path:** `GET` and `HEAD <origin>/uploads/<file>`, optionally `?size=thumb`.
- **Auth:** `Authorization: Bearer <token>`. Only the uploader gets the file.
- **Capability:** `uploads-v1`; `multi-attachments-v1` for `?size=thumb`, `ETag` revalidation and `HEAD`. With `video-v1` use `serveUploadFile()` ([Video](#video)).

| Request part | Value |
|---|---|
| `<file>` | Stored name from `matchUploadRoute()`. |
| `size` (query) | Absent, or `thumb`. |
| `If-None-Match` | Kept tag; lists, weak tags and `*` count. |

| Status | Headers and body |
|---|---|
| `200` | Bytes, `Content-Type` (first spelling for the extension), `Content-Length`, `ETag: "<uuid>"` or `"<uuid>-thumb"`, `Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`. `HEAD`: no body. |
| `304` | `If-None-Match` names the tag. |

An image's `?size=thumb` is what your `thumbnail(bytes, upload)` callback returns (a JPEG, at most 600 px on the longer side, no metadata; it also runs for `HEAD`). The SDK does not resize; with no callback or no bytes the whole image is sent under the thumbnail tag. Other files: the whole file. Errors: `404 Not Found` (text) for someone else's, missing or expired files, before any `304` or `400`; `400 Bad Request` (text) for another `size`.

```ts
return serveUpload(request, store, blobs, owner, route.file, { thumbnail: resizeToJpeg });
```

### Upload limits in /health

`uploadLimits()` output goes in `extra` of `healthResponse()` for a server with `multi-attachments-v1`. Out-of-range values throw `TypeError` or `RangeError`.

| Field | Default | Check |
|---|---|---|
| `maxFiles` | 10 | Whole number, 1 to below 9e15 (the app caps at 50). |
| `maxImagesPerTurn` | 4 | Same. |
| `maxBytes` | 26,214,400 | Same (the app caps at 2 GiB). |
| `retentionDays` | 30 | Same. |
| `textLimit` | 10,000 | Characters of text, markers included. |
| `types` | keys of `DEFAULT_UPLOAD_TYPES` | 1 to 100 lower-case `type/subtype`, at most 127 characters, each once. |

```ts
extra: { uploads: uploadLimits({ maxBytes: 10 * 1024 * 1024 }) }
```

## Video

Capability: `video-v1` (without it the app treats an `.mp4` marker as a sound): video types, resumable uploads, byte ranges and video details. Wire rules: [../protocol/attachments.md](../protocol/attachments.md).

| Name | Value |
|---|---|
| `VIDEO_UPLOAD_TYPES` | `video/mp4` (`mp4`), `video/quicktime` (`mov`), `video/x-m4v` (`m4v`), `video/webm` (`webm`; kept, not played by the app). `audio/mp4` stays a sound. |
| `UPLOAD_TYPES_WITH_VIDEO` | Default and video types; default `types` of every video function. |
| `DEFAULT_MAX_VIDEO_BYTES` | 524,288,000 (500 MiB). |
| `isVideoType(mime)` | Starts with `video/`. |
| `videoLimits({maxVideoBytes?, videoFramesPerTurn?})` | `maxVideoBytes` (500 MiB) and `videoFramesPerTurn` (only when given). Spread beside `uploadLimits({ types: Object.keys(UPLOAD_TYPES_WITH_VIDEO) })`. |
| `RangeBlobStore` | Adds `sizeOf(name)` and `read(name, start, endInclusive)` (`null` when absent). |
| `AppendBlobStore` | Adds `append(name, bytes)`, returning the new size; rejecting means no room. |
| `memoryAppendBlobStore()` | In-memory `AppendBlobStore` for tests (`size`, `bytes`, `clear()`). |

### POST /uploads, whole or in pieces

`acceptUploadChunk(store, blobs, owner, input, policy?, options?)` returns a `ChunkOutcome`; `chunkResponse(outcome)` answers. `input` is the `Request` or `{headers, body}` (`ReadableStream`, written a mebibyte at a time, or `Uint8Array`). Policy: `ResumableUploadPolicy` (`types` default `UPLOAD_TYPES_WITH_VIDEO`, plus `maxVideoBytes`, default 500 MiB). Options: `now`, `lockWaitMs` (3,000).

- **Method and path:** `POST <origin>/uploads`
- **Auth:** `Authorization: Bearer <token>`. Another owner's upload id is another upload.
- **Capability:** `video-v1`

| Header | Value |
|---|---|
| `Content-Type` | A policy type, checked first (`415 UNSUPPORTED_TYPE`). |
| `x-pockethook-upload-id` | Required for a piece. |
| `Content-Range` | `bytes <first>-<last>/<total>`, `first ≤ last < total`; absent for a whole upload. Read by `parseContentRange()`. |
| `Content-Length` | Equals the range's length. |
| `x-file-name` | Percent-encoded. Type, name and total come from the first piece. |

Piece checks after the type: no id `400 BAD_RANGE`; bad id `400 BAD_UPLOAD_ID`; bad range, missing body or wrong length `400 BAD_RANGE`; file already kept under the id: `200` if the bytes match, else `409 UPLOAD_ID_CONFLICT` (also another total or type); wrong start `409 UPLOAD_OFFSET_MISMATCH` with the offset (`0` if nothing held); first piece over the type limit `413 TOO_LARGE`; over the owner's room (files plus other half-way uploads, after uploads idle 10 minutes give up theirs) `413 QUOTA`.

A whole upload with an id, a stream body and `Content-Length` is written as one piece, so a cut keeps what arrived. Otherwise it goes through `saveUpload()`.

| Outcome | Status | Body |
|---|---|---|
| Piece kept | `202` | `{uploadId, offset, length, complete: false}`, `Upload-Offset`, `Upload-Length`. |
| File kept | `201` | `{id, file, path, name}`. |
| Already kept | `200` | `{id, file, path, name}`. |
| Wrong start | `409` | `{error, code: "UPLOAD_OFFSET_MISMATCH", offset}`, `Upload-Offset`. |
| Refused | its own | `{error, code}`. |

A cut body keeps its bytes (`202`, `incomplete: true` in the outcome). Requests per id run one at a time (waiting up to `lockWaitMs`). Half-way uploads last `PARTIAL_UPLOAD_RETENTION_MS` (a day); run `prunePartialUploads(store, blobs, {now?, maxIdleMs?})` beside `pruneUploads()`. Errors: `400 BAD_RANGE`, `400 BAD_UPLOAD_ID`, `400 EMPTY_FILE`, `409 UPLOAD_OFFSET_MISMATCH`, `409 UPLOAD_ID_CONFLICT`, `413 TOO_LARGE`, `413 QUOTA`, `415 UNSUPPORTED_TYPE`, `507 DISK_FULL`.

```ts
const outcome = await acceptUploadChunk(store, blobs, owner, request);
return chunkResponse(outcome);
```

### HEAD /uploads

- **Method and path:** `HEAD <origin>/uploads` (`matchUploadStatusRoute(method, path)`; query ignored).
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `video-v1`

Request header `x-pockethook-upload-id`. Response `uploadProgressResponse(await uploadProgress(store, owner, id))`: `200`, no body, `Cache-Control: no-store`.

| Header | Value |
|---|---|
| `Upload-Offset` | Bytes held (whole size once kept, `0` if none). |
| `Upload-Length` | Total, when known. |
| `Upload-Complete` | `?1` once kept, else `?0`. |
| `Location` | `/uploads/<file>`, once kept. |

Errors: `400` (no body) for a missing or invalid id. A server without half-way uploads answers `405`.

```ts
if (matchUploadStatusRoute(request.method, path)) return uploadProgressResponse(await uploadProgress(store, owner, request.headers.get("x-pockethook-upload-id")));
```

### Ranges, details and posters

`serveUploadFile(request, store, blobs, owner, file, options?)` is `serveUpload()` (types default `UPLOAD_TYPES_WITH_VIDEO`) plus `Range`/`If-Range` on file and thumbnail with `Accept-Ranges: bytes`, video details in `X-PocketHook-Duration-Ms`, `X-PocketHook-Width`, `X-PocketHook-Height`, and a video's `?size=thumb` as its poster (`image/jpeg`, `"<uuid>-thumb"`) or `404`.

| Function | What it does |
|---|---|
| `parseByteRange(header, size)` | `{kind: "whole"}` (no header, other unit, malformed, over `MAX_BYTE_RANGES` = 16 parts), `{kind: "parts", parts}` (clipped; overlapping or backward parts sorted and joined) or `{kind: "unsatisfiable"}`. |
| `byteRangeResponse(request, source, {contentType, etag, cacheControl?, headers?})` | `304` on a matching `If-None-Match`; ranges only for `GET`/`HEAD` and when `If-Range` is absent or the strong tag; `206` (one part), `206 multipart/byteranges`, `416` with `Content-Range: bytes */<size>`, else `200`. Over 2 MiB streamed. |
| `bytesSource(bytes)`, `blobSource(blobs, name)` | A `ByteSource` (`size`, `read(start, endInclusive)`); `null` for no blob. |
| `readMp4Details(source)` | `{durationMs, width, height, hasAudio}` from MP4, M4V or QuickTime (up to 64 MiB of index; rotation applied). `null` for WebM or a damaged index. |
| `videoDetailsHeaders(details)` | The three `X-PocketHook-*` headers, each when known. |
| `saveVideoDetails(store, owner, file, details, options?)` | Keeps details; `false` without a live upload. |
| `saveVideoPoster(store, blobs, owner, file, jpeg, options?)` | Keeps a JPEG poster up to `MAX_POSTER_BYTES` (2,000,000); `TypeError` if not JPEG, `RangeError` if too big. You make the poster. |
| `findVideoDetails(store, owner, file, options?)` | `StoredVideoDetails` (`file`, details, `poster`, `savedAt`) or `null`. |
| `pruneVideoDetails(store, blobs, owner, options?)` | Removes details and posters whose upload is gone; run after `pruneUploads()`/`deleteUpload()`. |

## Live notices

Capability: `events-v1`. The stream says that something changed, never what; notify after `createDelivery()` or `finishRequest()`. Frames and reconnect rules: [../protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md).

| Function | What it does |
|---|---|
| `eventStream(options?)` | One channel `{response, closed, changed(topics?), close(), done}`; `changed()` takes only `"deliveries"`. Options: `signal`, `heartbeatMs` (15,000; above 0, at most 40,000), `retryMs` (3,000; `null` omits `retry:`), `maxBytes` (3,500,000; at most 4,194,304), `maxAgeMs` (55 minutes; at most an hour), `headers`. `RangeError` outside bounds. |
| `eventHub({maxPerOwner?, maxTotal?, heartbeatMs?})` | Deliveries only: `open(owner, {signal?})`, `changed(owner)`, `close(owner?)`, `count(owner?)`. |
| `liveHub({maxPerOwner?, maxTotal?, heartbeatMs?})` | With feed, direct or activity (instead of `eventHub()`): `open(owner, request, {signal?})`, `notify(owner, topics)` (`"deliveries"`, `"feed"`, `"direct"`), `notifyActivity(owner)`, `close(owner?)`, `count(owner?)`. |
| `wantsActivityNotices(request)` | `X-PocketHook-Chat-Activity: 1` (`CHAT_ACTIVITY_HEADER`); read by `liveHub().open()`. |
| `eventsRefusal(status, retryAfterSeconds?)` | `404 NOT_FOUND` (off), `429 BUSY` (owner over limit), `503 BUSY` (server over limit); `Retry-After` 30 by default, 1 to 300. |
| `readEventStream(text)` | Parses a stream as the app does, for tests. |

Hubs default to `maxPerOwner` 4 and `maxTotal` 16 (then 429 or 503 with `Retry-After: 30`). Call `close(owner)` after revoking tokens. `notifyActivity()` reaches only channels that asked, sending `{"topics":["deliveries"]}`. A notice names at most 3 topics. The HTTP server and any proxy must not buffer or time out a quiet stream.

### GET /events

- **Method and path:** `GET <root>/events`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `events-v1`; `chat-activity-v1` for activity notices.

Request headers: `Accept: text/event-stream`; `X-PocketHook-Chat-Activity: 1` for activity notices. Response `200`, `Content-Type: text/event-stream`, `Cache-Control: no-store`, `X-Accel-Buffering: no`, no `Content-Length`.

| Frame | When |
|---|---|
| `retry: 3000`, `event: ready`, data `{"version":1}` | First. |
| `event: changed`, data `{"topics":[...]}` | Each `changed()`, `notify()`, `notifyActivity()`. |
| `: ping` | Every `heartbeatMs`. |

Errors: `eventsRefusal(404 | 429 | 503)`.

```ts
if (request.method === "GET" && path === "/events") return hub.open(owner, request);
hub.notify(owner, ["deliveries"]);
```

### Hubs are single-process

A notice reaches only channels in the process that called the hub. Across several processes or serverless instances, relay notices yourself or rely on the app's polling. See [operations-and-known-deviations.md](operations-and-known-deviations.md).

## Activity and progress

Capabilities: `chat-activity-v1` and `after-yes-activity-v1`. The app reads activity only with both `chat-activity-v1` and `chat-requests-v1`, for messages sent with a request id. Phases and polling: [../protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md); request ids: [deliveries-questions-and-shortcuts.md](deliveries-questions-and-shortcuts.md).

| Function | What it does |
|---|---|
| `setActivity(store, owner, sessionId, item, {now?})` | `item` `{id, phase, background?, updatedAt?, questionIds?, continues?}`; `id` is the request id (1 to 200 bytes) or `afterYesItemId(questionId)`. Then `liveHub().notifyActivity(owner)`. Returns whether anything changed. A running phase never reopens an ended item. |
| `endActivity(store, owner, sessionId, id, phase, {now?})` | `completed` (never shown), `failed` or `cancelled`; works for unknown items; idempotent. |
| `readActivity(store, owner, sessionId, {verbose?, now?, keepTerminalMs?})` | Snapshot: store epoch (a UUID shared by every process), next sequence, items. |
| `pruneActivity(store, {now?, keepTerminalMs?, maxRunningMs?, keepProgressMs?})` | Removes finished items after `keepTerminalMs` (10 s), stale running items (when `maxRunningMs` given), progress after `keepProgressMs` (a day). |
| `appendProgress(store, owner, sessionId, text, {now?})` | Adds a line; `{id, row}`. `TypeError` for empty, over 512 bytes or multi-line. Words for a person only; no tool arguments or secrets. |
| `readProgress(store, owner, {sessionId, epoch, after}, {now?})` | Up to 64 lines after `after`, `more` when others wait; another epoch starts over. |

The snapshot lists after-yes work first, then newest first, at most 16 items (`MAX_ACTIVITY_ITEMS`), finished items for 10 s, `questionIds` only when 32 or fewer (`MAX_ACTIVITY_QUESTIONS`), and fits 16,384 bytes (`MAX_ACTIVITY_BODY_BYTES`; oldest items lose question ids, then their place). Ids compare by canonical equivalence. Progress ids: `native-progress:<uuid>:<row>`; the app keeps the newest 100.

For your own storage: `activityReport()` (throws for a snapshot the app would drop), `activityResponse()`, `progressResponse()`, `ACTIVITY_LEASE_MS` (30,000), `MAX_ACTIVITY_ITEMS`, `MAX_ACTIVITY_QUESTIONS`, `MAX_ACTIVITY_BODY_BYTES`, `MAX_PROGRESS_ENTRIES` (64), `MAX_PROGRESS_TEXT_BYTES` (512), `MAX_PROGRESS_BODY_BYTES` (65,536), `AFTER_YES_PREFIX` (`"after-yes:"`).

### POST /chat/activity

- **Method and path:** `POST <root>/chat/activity`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-activity-v1` with `chat-requests-v1`.

Request (`parseActivityQuery(body)`, at most 4,096 bytes; other fields ignored):

| Field | Type | Value |
|---|---|---|
| `sessionId` | string | UUID; echo exactly, case included. |

Response (`activityResponse(await readActivity(...))`): `200`, `application/json`, `Cache-Control: no-store`.

| Field | Type | Value |
|---|---|---|
| `version` | number | `1`. |
| `epoch` | string | UUID. |
| `sequence` | number | Whole number above 0, growing within an epoch. |
| `sessionId` | string | As asked. |
| `sampledAt` | number | Epoch milliseconds. |
| `items` | array | `{id, phase, background, updatedAt, questionIds?, continues?}`; `phase` `received`, `preparing`, `tools`, `background`, `waiting`, `completed`, `failed`, `cancelled`. |
| `verbose` | boolean | Optional; `true` makes the app read `/chat/progress`. |

Errors: `400 BAD_REQUEST` without a UUID `sessionId`; `activityResponse()` throws `RangeError` over 16,384 bytes. How the app treats `401`, `403`, `404`, `405` and others: protocol page.

```ts
const { sessionId } = parseActivityQuery(await readBodyBytes(request, 4_096));
return activityResponse(await readActivity(store, owner, sessionId, { verbose: true }));
```

### POST /chat/progress

- **Method and path:** `POST <root>/chat/progress`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-activity-v1`; asked only while `verbose: true`.

Request (`parseProgressQuery(body)`, at most 4,096 bytes):

| Field | Type | Value |
|---|---|---|
| `sessionId` | string | UUID. |
| `epoch` | string | Empty first, then the last page's (at most 200 characters). |
| `after` | number | `0` first, then the last `cursor`. |

Response (`progressResponse(page, query)`; pass the query so cursor and rows are checked): `200`, `Cache-Control: no-store`.

| Field | Type | Value |
|---|---|---|
| `epoch` | string | UUID. |
| `sessionId` | string | As asked. |
| `sampledAt` | number | Epoch milliseconds. |
| `entries` | array | At most 64 `{id: "native-progress:<uuid>:<row>", row, at, text}`; rows above 0 and growing, `text` 1 to 512 bytes on one line, `at` not after `sampledAt`. |
| `cursor` | number | Not below the last row. |
| `more` | boolean | `true` only with an entry. |

Errors: `400 BAD_REQUEST` for another body; `progressResponse()` throws for an invalid page or one over 65,536 bytes.

```ts
const query = parseProgressQuery(await readBodyBytes(request, 4_096));
return progressResponse(await readProgress(store, owner, query), query);
```

### Work after a "yes"

1. Answer `POST /questions/<id>/answer` with `continuingAnswerResponse({id, msg, answer})`: `200 {"id", "state": "answered", "answer", "msg", "continues": true}` (`answer`: `yes`, `no`, an option id or `text`; `TypeError` for a bad id). Question routes: [deliveries-questions-and-shortcuts.md](deliveries-questions-and-shortcuts.md).
2. `setActivity(..., { id: afterYesItemId(questionId), phase: "preparing", continues: questionId })` (throws for an empty reference or over 128 bytes).
3. Deliver with `withReplyExtras(item, { continues: questionId })`, then `endActivity(..., "completed")`.

## Reply links

Capability: `chat-links-v1`. Other devices of the person fetch a reply's extras by `messageId`. Schema: [../protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md); items: [../protocol/reply-items.md](../protocol/reply-items.md).

`withReplyExtras(item, extras)` returns a checked copy (`undefined` fields stay out); deliveries keep them:

| Field | Built with | Checks |
|---|---|---|
| `questions` | plain objects | `{id, kind?, role?, state?, expiresAt?}` each once; `role` `undo` or `coordination`; `expiresAt` ISO 8601 UTC without fractions. |
| `threads` | `threadLinks(list)` | `thread` a `t…` id, once; `server` an `m…` id; `kind` non-empty (`handed_off`, `moved_from`, `related`, `duplicate` or other); `title` trimmed, dropped when empty. Only threads the person is in. |
| `recalled` | `recalledSet({outcome, doubt, messages})` | `outcome` `found`, `corrected`, `uncertain`; `doubt` `conflict`, `day` or `null`; at least one message, each once, `{conversation (d…), message (e…), seq > 0, at, by, role, with?}`, `role` `answer`, `replaced`, `conflict`, `context`. Never the words. |
| `attachments` | `uploadAttachments()` | At most 50; `file` a stored name. |
| `continues` | a question id | 1 to 128 bytes. |
| `voiceMessage` | `true` | Each item its own bubble. |

### POST /chat/links

- **Method and path:** `POST <root>/chat/links`
- **Auth:** `Authorization: Bearer <token>`.
- **Capability:** `chat-links-v1`

Request (`parseReplyLinksRequest(body)`, at most 16,384 bytes):

| Field | Type | Value |
|---|---|---|
| `messages` | array | 1 to 100 (`MAX_REPLY_LINK_IDS`) ids of 64 lowercase hex characters; answered each once, in order. |

Response (`replyLinksResponse(await findReplyLinks(store, owner, ids, options?))`): `200 {"links": [...]}`, `Cache-Control: no-store`.

| Field | Type | Value |
|---|---|---|
| `links[].message` | string | The reply's `messageId`. |
| `links[].threads` | array | Optional. |
| `links[].recalled` | object | Optional. |
| `links[].questions` | array | Optional. |
| `links[].attachments` | array | Optional. |

`findReplyLinks()` finds replies by `messageId` (SHA-256 of `"<deliveryId>:<index>"`). Options: `threadFilter`, `recalledFilter`, `attachmentFilter` (default: still the owner's upload), `refreshQuestions` (default on: current kind and state, `expiresAt` only while pending, missing questions dropped). Unknown ids and empty records are left out; the store is not changed; `continues` and `voiceMessage` are not returned. Errors: `400 BAD_REQUEST`; `replyLinksResponse()` throws `TypeError` for an unreadable record.

```ts
const ids = parseReplyLinksRequest(await readBodyBytes(request, 16_384));
return replyLinksResponse(await findReplyLinks(store, owner, ids, { threadFilter: (link) => isMember(owner, link.thread) }));
```

## Mentions

Capability: `mentions-v1`. The app writes `[@<id>|<name>]` markers. Marker grammar and refresh rules: [../protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md).

`mentionListing({enabled?, perMessage?, searchResults?, servers, people, viewerId?})` builds one reader's directory:

- `servers` `{id, name, hint?, current?, avatar?}`, sent as `assistants`, the one `current` first, `avatar` `null` without a picture, `emoji` empty.
- `people` `{id, name, short?, emoji?, hint?, remembered?, avatar?}`; `short` defaults to the name; `remembered` people never carry a picture; `avatar` left out (never `null`) when absent or hidden.
- Names and hints: line breaks to spaces, cut to 200 characters. `perMessage` (10) and `searchResults` (8) clamped to 1 to 20. `enabled: false` empties both lists. `version`: first 16 hex characters of a SHA-256 of the rest.
- Throws `TypeError` for a non-`m…` id, a duplicate id, an empty name, two current servers, the reader among people (with `viewerId`), or a bad picture.

`searchMentionListing(listing, q)` keeps entries with a word starting with the query (case, accents and full-width ignored), at most `searchResults` of each; only the first 64 characters (`MAX_MENTION_QUERY`) count.

`resolveMentionText(text, listing, {handWritten?})` reads a message against the unsearched directory and returns `{text, mentions}`: markers count only for listed ids and become `@<name>`; unlisted markers become plain text; with `handWritten` (default on) a typed `@Name` counts after start, space, line break or `( ¿ ¡ « " ' “ ‘`, outside `[…]`, matching exactly one entry (longest wins; `alex@example.com` is not one); at most `limits.perMessage`, markers first; nothing with `enabled: false`. `ResolvedMention` is `{id, kind: "person" | "server", name, start, length, marker}` in UTF-16 units, `@` included. A mention grants no access.

### GET /mentions

- **Method and path:** `GET <root>/mentions`, optionally `?q=<text>`; `HEAD` too.
- **Auth:** `Authorization: Bearer <token>`. Answer `401` yourself.
- **Capability:** `mentions-v1`

Request: `If-None-Match` (quoted `version`); `q` (empty after trimming means none). Response (`mentionsResponse(request, listing)`): `200`, `application/json`, `Cache-Control: no-store`; without `q`, `ETag: "<version>"` and `304` on a match; with `q`, no `ETag`, never `304`.

| Field | Type | Value |
|---|---|---|
| `version` | string | 16 hex characters. |
| `enabled` | boolean | `false`: mentions off. |
| `limits.perMessage` | number | 1 to 20. |
| `limits.searchResults` | number | 1 to 20. |
| `assistants` | array | Servers: `{id, name, emoji: "", hint, current, avatar}`. |
| `people` | array | `{id, name, short, emoji, hint, remembered?, avatar?}`. |

Errors: `405 METHOD_NOT_ALLOWED` with `Allow: GET, HEAD`.

```ts
return mentionsResponse(request, mentionListing({ servers: [{ id: serverId, name: "Home", current: true }], people: [{ id: samId, name: "Sam Lee", short: "Sam" }], viewerId: alexId }));
```

## Ids, references and ETags

| Function | Returns |
|---|---|
| `newThreadId()`, `newPostId()`, `newFileId()`, `newConversationId()` | `t`, `e`, `f` or `d` plus 26 of `a-z2-7` (130 bits): thread, post or direct message, file, direct conversation. |
| `newMemberId(secret, internalId)` | Promise of `m` plus 26 characters via HMAC-SHA256; stable across restarts. Secret at least 16 bytes (32 random bytes suggested), never shown or changed. |
| `isThreadId`, `isPostId`, `isFileId`, `isConversationId`, `isMemberId` | Shape checks. |
| `personReference(person, viewerId)` | `{"type": "person", id, name: <short>, self, emoji?, avatar?}`. |
| `serverReference(server)` | `{"type": "server", id, name, avatar}` (`null` without a picture). |
| `systemReference()` | `{"type": "system"}`. |
| `peopleEntry(person, viewerId)` | `{id, name, short, self?: true, emoji?, avatar?}`. |
| `etagMatches(ifNoneMatch, etag)` | Weak comparison; lists, `W/` and `*` count. |
| `quoteEtag(value)` | `"<value>"` for 1 to 200 visible ASCII without `"` or `\`; else `TypeError`. |
| `errorResponseWith(status, code, message, fields)` | Error envelope with extra fields beside `error`, `Cache-Control: no-store`; throws for a field `error` or a status outside 400 to 599. |

References throw `TypeError` for a non-`m…` id, empty name or bad picture. Usage: [feed-direct-and-calls.md](feed-direct-and-calls.md). Poll helpers `pollBodyWith()` and `pollResponseWith()`: [deliveries-questions-and-shortcuts.md](deliveries-questions-and-shortcuts.md).

## Pictures

Capabilities: `avatars-v1` (server picture), `people-avatars-v1` (people). A reference is `{url: "/avatars/<id>?v=<version>", version, sizes}`. Rules: [../protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md).

| Function | What it does |
|---|---|
| `savePictures(store, blobs, subjectId, images)` | One square PNG per size (usually 64, 128, 256, 512), exactly that wide, at most 2,000,000 bytes (`MAX_PICTURE_BYTES`); throws before writing. Returns a `PictureRef`; same images write nothing; readers never see a mixed set. |
| `findPicture(store, subjectId)` | `{ref, blobOf(size)}` or `null`. |
| `removePictures(store, blobs, subjectId)` | Returns whether there was one. |
| `servePicture(request, store, blobs, subjectId, {visible?})` | Answers `/avatars/<id>`. |
| `matchPictureRoute(method, path, basePath?)` | `{id, head, allowed}` or `null`. |
| `pictureRef(subjectId, version, sizes?)` | `sizes` default `DEFAULT_PICTURE_SIZES` (64, 128, 256, 512), each 16 to 2048. |
| `pictureVersion(png)` | First 16 hex of SHA-256 (any 8 to 64 hex that change with the image work). |
| `pictureResponse(request, {png, version, size?, requestedVersion?, sizes?})`, `pictureMissingResponse()`, `pictureNotAllowedResponse()`, `parsePictureQuery(url)`, `readPngSize(bytes)`, `isPicturePath(url)` | Pieces of `servePicture()` for your own storage. |
| `serverIdentity({id, name, avatar})` | `{"server": {...}}` for `extra` of `healthResponse()`, only with `status` and `authorized: true`. |

The SDK checks only the PNG header; decoding, orientation, square crop, scaling and stripping metadata are yours. Decide visibility before sharing `ref`; omit a hidden person's `avatar` (never `null`).

### GET /avatars/&lt;id&gt;

- **Method and path:** `GET <root>/avatars/<id>?v=<version>&size=<n>`; `HEAD` too.
- **Auth:** `Authorization: Bearer <token>`. Pass the reader's visibility as `visible`.
- **Capability:** `avatars-v1` for the server, `people-avatars-v1` for people.

| Request part | Value |
|---|---|
| `<id>` | An `m…` id. |
| `v` (query) | Requested version. |
| `size` (query) | An offered size; default 512 (`DEFAULT_PICTURE_SIZE`). |
| `If-None-Match` | Held tag, possibly older. |

| Status | Headers and body |
|---|---|
| `200` | `image/png`, `Content-Length`, `ETag: "<version>-<size>"`, `Vary: Authorization, Cookie`, `X-Content-Type-Options: nosniff`, `Cache-Control: private, max-age=31536000, immutable` for the current `v`, else `private, no-cache`. |
| `304` | Same headers, no body, on a matching tag (weak, list or `*`). |

Errors: `404 NOT_FOUND`, the same for every reason; `400 BAD_REQUEST` for an unoffered size; `405 METHOD_NOT_ALLOWED` with `Allow: GET, HEAD`.

```ts
const route = matchPictureRoute(request.method, url.pathname, BASE_PATH);
if (route) return servePicture(request, store, blobs, route.id, { visible: await maySee(owner, route.id) });
```

## Related pages

- Wire rules: [../protocol/attachments.md](../protocol/attachments.md), [../protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md), [../protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md).
- SDK: [README.md](README.md), [state-stores-and-pairing.md](state-stores-and-pairing.md), [deliveries-questions-and-shortcuts.md](deliveries-questions-and-shortcuts.md), [feed-direct-and-calls.md](feed-direct-and-calls.md), [operations-and-known-deviations.md](operations-and-known-deviations.md).
- Terms: [../reference/glossary.md](../reference/glossary.md).

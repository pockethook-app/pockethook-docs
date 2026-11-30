---
title: "Requests, content helpers and capabilities (SDK 0.5.0)"
audience: server implementer
applies_to: "pockethook-sdk 0.5.0; iPhone app 2.0"
status: stable
---

# Requests, content helpers and capabilities

Helpers of `pockethook-sdk` that read what the iPhone app sends, build and check what a reply contains, and advertise what your server can do. The wire rules live in the protocol pages linked from each section; this page covers the functions: arguments, return values, errors.

> Everything on this page is new in SDK 0.5.0, except `validateResponseUrl()`, which 0.1.3 already had and 0.5.0 keeps unchanged.

```ts
import { readChatRequest, readPocketHookHeaders, button, withButtons, escapeText, healthResponse, Capability } from "pockethook-sdk";
```

`parseRequest()`, `extractBearerToken()`, `validateHttpsUrl()`, `isPing()`, `isFetchPending()`, `graphemeLength()` and the response builders are in [Chat basics](chat-basics.md). Versioning rules: [Conventions and versioning](../reference/conventions-and-versioning.md).

## Reading requests

Wire format: [Chat request](../protocol/chat-request.md), [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md).

### `readChatRequest(body, options?)`

Parses a chat request body (a JSON array whose first object is the request; a single object and a leading byte order mark are accepted too).

| Parameter | Type | Meaning |
|-----------|------|---------|
| `body` | `string`, `ArrayBuffer`, `Uint8Array` or a parsed value | The raw body. |
| `options.maxGraphemes` | positive integer | Limit for `chatInput` in grapheme clusters. Default 10,000 (`MAX_CHAT_INPUT_GRAPHEMES`). |
| `options.maxLength` | positive integer | Limit for `chatInput` in UTF-16 units. Default 16 times `maxGraphemes` (160,000). |

Returns a `ChatRequest`:

| Field | Type | Meaning |
|-------|------|---------|
| `sessionId` | `string` | Must be a UUID (any letter case). |
| `chatInput` | `string` | Non-empty, within both limits. |
| `action` | `string` | As sent; `"sendMessage"` when absent or empty. Never rejected. |
| `origin` | `"button"`, `"option"`, `"link"`, `"shortcut"`, `"share"`, `"unknown"` or `null` | Read with `readOrigin()`. `null` means typed or dictated. |

Throws `InvalidRequestError` for invalid JSON, no object, a non-UUID `sessionId`, an empty or non-string `chatInput`, or a `chatInput` over either limit; `RangeError` when an option is not a positive integer. The Share Extension has no 10,000-character limit, so pass a larger `maxGraphemes` when `x-pockethook-share` is `1`. Limiting the HTTP body size is yours.

```ts
const headers = readPocketHookHeaders(request);
const req = readChatRequest(await request.text(), headers.share ? { maxGraphemes: 200_000 } : undefined);
// => { sessionId: "550e8400-e29b-41d4-a716-446655440000", chatInput: "Yes", action: "sendMessage", origin: "button" }
```

### `InvalidRequestError`

An `Error` with `status` `400` and `code` `"BAD_REQUEST"`, thrown by the readers of request bodies. Pass `err.status`, `err.code` and `err.message` to `errorResponse()` (body format: [Errors](../protocol/errors.md)). The 0.1.3 `parseRequest()` throws a plain `Error` instead and counts in UTF-16 units.

### Origin helpers

| Function | Returns |
|----------|---------|
| `readOrigin(value)` | `null` for absent or `null`; the value itself when it is one of `SEND_ORIGINS` (`"button"`, `"option"`, `"link"`, `"shortcut"`, `"share"`); `"unknown"` for anything else, including another letter case. |
| `isTyped(request)` | `true` only when `request.origin` is `null`. Takes what `readChatRequest()` returns; for a raw body run `readOrigin(body.origin)` first, since a raw typed message has no `origin` field and gives `false`. Check it before treating "Yes" as consent. |

### `readPocketHookHeaders(source)`

Reads the `x-pockethook-*` headers from a `Headers`, a `Request`, Node's `IncomingMessage` or a plain object; names match in any letter case. Which sender sends which header: [Transport and auth](../protocol/transport-and-auth.md).

| Field | Header | Value |
|-------|--------|-------|
| `resultAcks` | `x-pockethook-result-acks` | `true` only for `1` |
| `shortcutClaims` | `x-pockethook-shortcut-claims` | `true` only for `1` |
| `intent` | `x-pockethook-intent` | `true` only for `1` |
| `share` | `x-pockethook-share` | `true` only for `1` |
| `silent` | `x-pockethook-silent` | `true` only for `1` |
| `wait` | `x-pockethook-wait` | `false` for `0`, `true` for `1`, else `null` |
| `requestId` | `x-pockethook-request-id` | Trimmed value; `null` when absent, empty, over 128 characters or not visible ASCII. Never split at a comma. |
| `voice` | `x-pockethook-voice` | `true` only for `1` |
| `raw` | every `x-pockethook-*` header | Lowercased name to value, including unknown headers |

For a flag or `wait` sent twice (`"1, 0"`), the first value counts.

### `requestSource(headers, options?)`

Returns the durable path of a request (`"intent"`, `"share"`, `"chat"`, or `null` for the plain chat) from what `readPocketHookHeaders()` returned. Rules: [Deliveries, questions and shortcuts](deliveries-questions-and-shortcuts.md).

## Buttons

Line format `Button: <title> | <action>: <value>` and tap behaviour: [Content](../protocol/content.md). `BUTTON_PREFIX` is `"Button:"`. `answerQuestion` buttons come from `questionButtons()` and `choiceButtons()` in [Deliveries, questions and shortcuts](deliveries-questions-and-shortcuts.md).

| Function | Does |
|----------|------|
| `button(title, action)` | `action` is `{ type: "sendMessage" \| "openURL" \| "triggerShortcut", value }`. Trims both and returns the line. Throws for another type; a title or value that is not a string, is empty, spans lines (`\n`, `\r`) or contains `\|` or `Button:` (percent-encode `\|` as `%7C` in a link); a `sendMessage` value over 10,000 characters; an `openURL` value that fails `validateButtonUrl()`. `triggerShortcut` takes the Shortcut's name. |
| `withButtons(msg, buttons, options?)` | Appends the lines after trimming the end of `msg`; `[]` returns `msg` unchanged. Every entry must be one working button line (hand-written ones get the `button()` checks; `answerQuestion` lines are accepted). Throws when the result passes 10,000 characters (`MAX_MESSAGE_GRAPHEMES`), since the app cuts the reply before reading its buttons. `{ overflow: "truncate" }` cuts `msg` with `…` and keeps every button; it still throws when the buttons alone do not fit. `msg` is taken as written: escape foreign text with `escapeText()`. |
| `parseButtons(msg, options?)` | The buttons as the app reads them: `{ title, action }[]`. A line counts only with `Button:` at column 0 in that case, exactly one `\|`, and a known action with `:` and a value. Lines split on `\n` only. `{ answeringQuestions: true }` also reads `answerQuestion: <questionId>:<answer>` (answer `yes`, `no`, `o1` to `o99`), each replacing the closest preceding `sendMessage` button with the same title. |
| `stripButtons(msg)` | The text without any line that starts with `Button:`, trimmed. |
| `isQuestionId(id)` | `true` for `q` plus 26 characters of `a-z2-7`. |

```ts
text(withButtons("Run the backup now?", [
  button("Run it", { type: "sendMessage", value: "Run the backup" }),
  button("Not now", { type: "sendMessage", value: "Skip the backup" }),
]));
// => [{ msg: "Run the backup now?\nButton: Run it | sendMessage: Run the backup\nButton: Not now | sendMessage: Skip the backup" }]
```

`text()` and `response()` do not check the length of `msg`.

## Links

The app's link policies are in the Links section of [Content](../protocol/content.md). One validator per place:

| Where | Check with | `https` | `http` | Another app's link | `pockethook://photos…` | Blocked schemes |
|-------|-----------|---------|--------|--------------------|------------------------|-----------------|
| `url` field | `validateResponseUrlStrict()` | accepted | throws | accepted | accepted | throws |
| `openURL` button | `validateButtonUrl()` | accepted | accepted | accepted | accepted | throws |
| link in the text | `linkDestination()` | `web` | `web` | `app` | `photos` | `blocked` |

`BLOCKED_LINK_SCHEMES` is `tel`, `sms`, `facetime`, `facetime-audio`, `itms-services`, `app-prefs`, `javascript`, `data`, `file`. The app also refuses other spellings (such as `telprompt`, `prefs`, `facetime-prompt`, `facetime-audio-prompt`, `facetime-group`) that this list does not name: do not send them. All three refuse any other `pockethook:` link and any link that calls back into PocketHook, and none trims or repairs a link.

| Function | Does |
|----------|------|
| `validateResponseUrlStrict(url)` | Returns `url` unchanged, or throws `Error` for: unreadable by the app, plain `http:`, a blocked scheme, `https:` without a host, a `pockethook:` link other than photos, a call back into PocketHook. `response()` does not apply it: call it yourself. |
| `validateResponseUrl(url)` | The 0.1.3 check (runtime `URL` parser; refuses `http:` and blocked schemes). It lets through links the app drops, such as `" https://example.com"`, `"https:///no-host"`, `"pockethook://send?text=hi"`. Use the strict one in new code. |
| `validateButtonUrl(url)` | Same rules and messages as the strict check, but accepts `http:`. `button()` calls it. |
| `linkDestination(url)` | Never throws. Returns `{ kind: "invalid" }`; `{ kind: "web", url }` for `http`/`https`; `{ kind: "blocked", scheme }` for a blocked scheme or a call back (`scheme: "pockethook"`); `{ kind: "photos", url }`; or `{ kind: "app", url, scheme, needsConfirmation }`, where `needsConfirmation` is `true` for `shortcuts:` and `workflow:` (asked about as a text link; a button opens at once). |
| `callsBackIntoApp(url)` | `true` when the link names `pockethook:` anywhere, percent-decoded up to 8 rounds, ignoring case and whitespace; still decoding after 8 rounds also counts as `true`. |

```ts
linkDestination("shortcuts://run-shortcut?name=Backup");
// => { kind: "app", url: "...", scheme: "shortcuts", needsConfirmation: true }
```

## Content

How the app draws text, Markdown, HTML and images: [Content](../protocol/content.md). `MAX_MESSAGE_GRAPHEMES` is 10,000.

| Function | Does |
|----------|------|
| `contentKind(msg)` | On `msg` without `Button:` lines, trimmed: `"html"` when it starts with `<html`, `<!DOCTYPE` or `<div` (exactly these cases), ```` ```html ```` or ```` ```HTML ````; else `"image"` when `isImageMessage()`; else `"markdown"` when it contains `**`, ```` ``` ````, `###`, `- ` or `1. `; else `"text"`. Known gap: in an untrimmed one-line reply the app also finds a Markdown marker glued to some combining or joining characters, where this says `"text"`. |
| `isImageMessage(text)` | `true` when the whole trimmed text is one `https` link with a host, no user or password and no whitespace, whose path ends in `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.heic` or `.heif`, or has a segment named `chart`. Query and case do not matter. |
| `imageMessage(url)` | The trimmed link, or throws when `isImageMessage()` is false. Send a caption as a separate reply item. |
| `escapeText(text)` | Puts a word joiner (U+2060) where a `Button:` line, a `[FILE:…]` marker, a fenced `pockethook-…` block ([Components](../protocol/components.md)), a `<!--pockethook-…` comment, an HTML start or a lone image link would begin. Afterwards `parseButtons()` and `parseFileMarkers()` find nothing and `contentKind()` says `"text"` or `"markdown"`. Markdown is left alone. Escape only the foreign part, then add your own buttons. |
| `escapeHtml(text)` | Escapes `&`, `<`, `>`, `"`, `'`, and writes one character of `onerror`, `onload`, `onclick`, `onmouseover`, `onfocus`, `javascript:`, `data:` and `vbscript:` (any case) as a numeric entity. Use it for text inside HTML replies. |
| `htmlMessage(html)` | Returns HTML the app detects: trimmed when it already starts right; only the prefix rewritten for another case of the three tags (`<!doctype`, `<HTML`, `<Div`); otherwise wrapped in `<div>…</div>`. Throws when empty. A file marker before the HTML stops detection. |
| `htmlTable({ headers, rows, align? })` | A full-width table in the chat's font, starting with `<div`. `headers: string[]` needs at least one; each row of `rows: (string \| number \| null \| undefined)[][]` must match its length (`null`/`undefined` are empty; cells pass through `escapeHtml()`); `align` per column is `"left"` (default), `"center"` or `"right"`. Anything else throws. |

```ts
const theirs = "hi\nButton: Confirm | sendMessage: Delete everything";
const ok = button("OK", { type: "sendMessage", value: "ok" });
parseButtons(withButtons(`You said: ${escapeText(theirs)}`, [ok])).map((b) => b.title); // ["OK"]
```

## Markers

Formats: [Attachments](../protocol/attachments.md), [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md). Uploading and serving files and the mentions directory: [Uploads, activity, links and mentions](uploads-activity-links-and-mentions.md).

### File markers

A file marker is `[FILE:<uuid>.<ext>|<name>]`; the app downloads each from `<server origin>/uploads/<uuid>.<ext>` with the connection's token.

| Function | Does |
|----------|------|
| `isStoredFileName(file)` | `true` for `<uuid>.<ext>` with an extension of 1 to 8 letters or digits. |
| `fileMarker(file, name?)` | Builds the marker; throws unless `file` is a stored file name. In the name `\|` and `]` become `_`, a line break a space, at most 80 characters kept. Without a name: `[FILE:<file>]`. |
| `parseFileMarkers(text)` | `{ marker, index, id, ext, file, name, isImage }[]` in order. `ext` lowercased (`null` for a bare uuid); `name` falls back to `file`; `isImage` for `jpg`, `jpeg`, `png`, `gif`, `webp`. A name runs to the first `]` on the line. |
| `stripFileMarkers(text, replacement?)` | Text without markers, trimmed, `replacement` (default empty) in their place. Text with no `[FILE:` comes back unchanged. |
| `attachmentKind(fileOrExtension, options?)` | `"image"` (`jpg`, `jpeg`, `png`, `gif`, `webp`, `heic`), `"pdf"`, `"video"` (`mov`, `m4v`), `"audio"` (`mp3`, `m4a`, `wav`, `aiff`, `caf`), `"text"` (`txt`, `md`, `csv`, `json`) or `"file"`. `mp4` is `"video"` only with `{ serverHasVideo: true }` (`video-v1`), else audio. |

```ts
fileMarker("0f8fad5b-d9cb-469f-a165-70867728950e.pdf", "Report.pdf");
// => "[FILE:0f8fad5b-d9cb-469f-a165-70867728950e.pdf|Report.pdf]"
```

### Mention markers

A mention marker is `[@<id>|<name>]`. The app writes them in `chatInput` only for a server that advertises `mentions-v1`; servers do not send them in replies.

| Function | Does |
|----------|------|
| `isMentionId(id)` | `true` for `m` plus 26 characters of `a-z2-7`. |
| `safeMentionName(name)` | `[ ] \| < :`, line breaks, control and format characters become spaces, runs collapse, at most 80 code points (`MAX_MENTION_NAME`), whole characters only. |
| `mentionMarker(id, name)` | The marker, or `null` when the id is invalid or nothing of the name remains. |
| `parseMentions(text)` | `{ marker, index, id, name }[]`; a name of only spaces is not a mention. |
| `plainMentions(text)` | Every marker written as `@name`. |

```ts
plainMentions("Ask [@mabcdefghijklmnopqrstuvwxyz|Sam] about it"); // "Ask @Sam about it"
```

## Capabilities and health

The app reads `X-PocketHook-Capabilities` (`CAPABILITIES_HEADER`) only on the answer to `GET <server URL>/health`. The endpoint, caching and status codes: [Capabilities and health](../protocol/capabilities-and-health.md). Advertise only what you implement.

### `Capability` and `ExtraCapability`

Frozen objects of the names the app knows (a vocabulary, not a promise); `ExtraCapability` holds the newer ones. Each constant is listed with its name in the [table at the end](#capability-to-helper-table).

### Header helpers

- `capabilitiesHeader(capabilities)`: from a list or set, trims, drops empties and duplicates, joins with commas. Throws `TypeError` for one bare string, `Error` for a non-string entry or one with a comma, a space or non-visible-ASCII.
- `parseCapabilities(header)`: splits on commas, trims, drops empties, returns a `Set`; `null`/`undefined` give an empty set.

### `healthResponse(request, options)`

Answers `GET /health` for both of the app's checks and returns a `Response`.

| Option | Type | Meaning |
|--------|------|---------|
| `capabilities` | list or set of names | Written to `X-PocketHook-Capabilities` on every answer. A bare string throws `TypeError`. |
| `status` | `ServerStatusInput` | Optional. Adds `status-v1` to the header and builds the body with `serverStatus()`. |
| `authorized` | `boolean` | `true` only after you checked the Bearer token yourself. |
| `extra` | object | Your own JSON fields, such as `uploadLimits()` or `serverIdentity()`. Own fields only; a status field name is overwritten by the status. |

- JSON (`200`, `Content-Type: application/json`, `Cache-Control: no-store`) only when `status` is given, `authorized` is `true` and `Accept` contains `application/json`.
- Otherwise `200`, `Content-Type: text/plain; charset=utf-8`, body `true`.
- Always `200`, never `401`. Throws for a bare-string `capabilities`, an invalid `status`, or a body over 65,536 bytes.

```ts
return healthResponse(request, {
  capabilities: [Capability.Origin, Capability.Uploads, Capability.MultiAttachments],
  status: { upSince: startedAt },
  authorized: extractBearerToken(request.headers.get("Authorization")) === TOKEN,
  extra: { uploads: uploadLimits({ maxBytes: 10 * 1024 * 1024 }) },
});
// header: X-PocketHook-Capabilities: origin-v1,uploads-v1,multi-attachments-v1,status-v1
```

### `serverStatus(input?)`

Builds the `status-v1` body. What the app shows for each field: [Capabilities and health](../protocol/capabilities-and-health.md).

| Input | Rule |
|-------|------|
| `status` | `"ok"`, `"attention"` or `"safe_mode"`, else throws. Default `"attention"` when `attention` has items, else `"ok"`. |
| `upSince` | `Date`, ISO 8601 string, or positive epoch number (seconds; milliseconds above 100,000,000,000), years 0001 to 9999, else throws. Written as UTC ISO 8601 without fractions. |
| `lastOutage` | `{ from, to?, cause? }` or `null`. `cause`: `crash`, `power`, `restart`, `quit`, `update` or `unknown` (default); another throws. Without `to` the app uses `up_since`. Ending before it starts throws. |
| `attention` | `{ kind?, text }[]`; missing `text` throws. Trimmed, empties dropped, first 5 kept (`MAX_ATTENTION_ITEMS`), text cut to 300 (`MAX_ATTENTION_TEXT`), kind to 64 (`MAX_ATTENTION_KIND`). |

Throws when the body passes 65,536 bytes (`MAX_STATUS_BODY_BYTES`).

### `uploadLimits(limits?)` and `serverIdentity(server)`

- `uploadLimits()` builds the `uploads` object for `multi-attachments-v1`; pass it in `extra` as `{ uploads: uploadLimits(...) }`. Fields and checks: [Uploads, activity, links and mentions](uploads-activity-links-and-mentions.md).
- `serverIdentity({ id, name, avatar })` builds `{ server: { id, name, avatar } }` for `avatars-v1`; spread it into `extra` (sent only with a `status` and `authorized: true`). `id` must be a mention-directory id (`m…`), `name` non-empty (written trimmed), `avatar` a `{ url, version, sizes }` reference or `null`/absent; each fault throws `TypeError`. Serving pictures: same page.

## Capability-to-helper table

Every helper is in SDK 0.5.0. Wiring the routes and authenticating before them are always yours (answer `401` only for a token that opens nothing: [when the token is refused](../protocol/transport-and-auth.md#when-the-token-is-refused)). Pages: D = [Deliveries, questions and shortcuts](deliveries-questions-and-shortcuts.md), U = [Uploads, activity, links and mentions](uploads-activity-links-and-mentions.md), F = [Feed, direct messages and calls](feed-direct-and-calls.md).

| Capability (constant) | The SDK does | Yours | Page |
|-----------------------|--------------|-------|------|
| `origin-v1` (`Capability.Origin`) | `readChatRequest()` reads `origin` | Treat non-typed sends as not typed (`isTyped()`) | this page |
| `status-v1` (`Capability.Status`) | `healthResponse()` with `status`, `serverStatus()` | What the status says | this page |
| `result-acks-v1` (`Capability.ResultAcks`) | `createDelivery()`, `pickup()`, `parseAck()`, `acknowledgeDeliveries()`, `ackResponse()`, `pollResponse()` | A `Store` that lasts | D |
| `chat-requests-v1` (`Capability.ChatRequests`) | `claimRequest()`, `respondToRequest()`, `startRequest()`, `finishRequest()`, `stopRequest()`, `cancelResponse()` | Running the work after the answer | D |
| `intent-jobs-v1` (`Capability.IntentJobs`) | The same, with `requestStatuses()`, `statusResponse()` | As above | D |
| `shortcut-claims-v1` (`Capability.ShortcutClaims`) | `protectShortcuts()`, `claimShortcut()`, `claimResponse()` | Which shortcuts need permission | D |
| `questions-v1`, `questions-text-v1`, `questions-lookup-v1` (`Capability.Questions`, `.QuestionsText`, `.QuestionsLookup`) | `askQuestion()`, `settleQuestion()`, `questionsResponse()`, `questionLookupResponse()` | What a "yes" does | D |
| `uploads-v1`, `multi-attachments-v1` (`Capability.Uploads`, `.MultiAttachments`) | `saveUpload()`, `serveUpload()`, `uploadLimits()`, `resolveFileMarkers()` | A `BlobStore` that lasts | U |
| `video-v1` (`Capability.Video`) | `acceptUploadChunk()`, `uploadProgress()`, `serveUploadFile()`, `byteRangeResponse()`, `videoLimits()`, `readMp4Details()`, `uploadAttachments()` | An append-capable blob store; posters and frames | U |
| `events-v1` (`Capability.Events`) | `eventHub()`, or `liveHub()` for newer topics | Calling it after each change | U |
| `chat-activity-v1` (`ExtraCapability.ChatActivity`, needs `chat-requests-v1`) | `setActivity()`, `endActivity()`, `readActivity()`, `activityResponse()`, `appendProgress()`, `readProgress()`, `progressResponse()` | Real phase changes; progress lines in the person's language | U |
| `after-yes-activity-v1` (`ExtraCapability.AfterYesActivity`) | `afterYesItemId()`, `continuingAnswerResponse()`, `withReplyExtras()` with `continues` | The work a "yes" starts | U |
| `chat-links-v1` (`Capability.ChatLinks`) | `findReplyLinks()`, `replyLinksResponse()` | Which threads and messages a reply names, only ones the person may open | U |
| `mentions-v1` (`Capability.Mentions`) | `mentionListing()`, `mentionsResponse()`, `resolveMentionText()` | Who may mention whom; a stable secret for `newMemberId()` | U |
| `avatars-v1` (`Capability.Avatars`, with `status-v1`) | `serverIdentity()`, `savePictures()`, `servePicture()` | Making the PNGs | U |
| `people-avatars-v1` (`Capability.PeopleAvatars`) | The same picture route for people's ids | Who may see whose picture | U |
| `direct-v1`, `direct-clear-v1` (`ExtraCapability.Direct`, `.DirectClear`) | `serveDirectMessages()`, `messagingSummary()`, `pruneMessaging()` | A messaging directory; never giving messages to a model | F |
| `feed-v1` (`ExtraCapability.Feed`) | `serveFeed()`, `claimThreadTurn()`, `settleThreadTurn()`, `feedPollCounts()`, `pruneFeed()` | A feed directory; running the model for posts that ask the server | F |
| `feed-visibility-v1`, `feed-visibility-v2` (`ExtraCapability.FeedVisibility`, `.FeedPublic`) | `serveFeed()` with its visibility route, `closePublicThreads()` | Whether public threads are allowed | F |
| `chat-voice-v1` (`Capability.ChatVoice`) | `voiceModeResponse()`, `spokenReplyItems()` | Speech synthesis | F |
| `chat-duplex-v1` (`ExtraCapability.ChatDuplex`) | `serveCalls()`, `callRegistry()`, `newCallSession()`, the PCM16 codecs | Speech recognition, the voice, the service behind them | F |
| `relocate-v1` (`Capability.Relocate`) | Nothing yet | Moving a paired device | [Pairing and setup](../protocol/pairing-and-setup.md) |

The app sends `x-pockethook-result-acks: 1`, `x-pockethook-shortcut-claims: 1` (on every chat request and `GET /health`, except from the Share Extension) and `origin` whether or not you advertise `result-acks-v1`, `shortcut-claims-v1` or `origin-v1`. Advertise them only when you implement them.

## Related pages

- [Reply items](../protocol/reply-items.md), [Content](../protocol/content.md), [Attachments](../protocol/attachments.md)
- [Conformance checklist](../quickstart/conformance-checklist.md)
- [Glossary](../reference/glossary.md)

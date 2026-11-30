---
title: "Security for server implementers"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Security for server implementers

## Summary

A PocketHook server holds credentials for each paired device, talks on behalf of one person, and often passes text written by a model, a web page or another person into its replies. The iPhone app trusts what your server sends: it acts on buttons, downloads files named by markers with the person's token, and tells the person to check their token when it sees a `401`. Each rule below links to the page that owns the detail. The SDK helpers named here are in SDK 0.5.0. This page documents no endpoints of its own.

## Credentials at rest: hash tokens, pairing codes and poll keys

Three secrets reach the iPhone app: the bearer token, the poll key inside the polling URL, and the one-time pairing code inside the QR. Store each one only as a hash, and return the secret itself only once, at the moment you create it.

- Make each secret long and random. The SDK uses 32 random bytes written as 43 characters of `A-Z a-z 0-9 - _` for tokens, poll keys and pairing codes, and stores the SHA-256 of each.
- Issue a separate token and poll key per paired device, so each device can be revoked on its own. Tie the poll key to its token: revoking the token ends polling too.
- Make a pairing code single use and short-lived. Spend it the moment it is redeemed, before anything else can fail.
- Keep a way to revoke every token of a person (a lost device) even though you only hold hashes.

SDK: `createPairingCode()`, `redeemPairingCode()`, `issueAccess()`, `resolveToken()`, `ownerOf()`, `resolvePollKey()`, `revokeAccess()`, `revokeAllAccess()`.

Detail: [pairing-and-setup.md](pairing-and-setup.md#security-notes), [transport-and-auth.md](transport-and-auth.md#authorization-bearer-token), [sdk/state-stores-and-pairing.md](../sdk/state-stores-and-pairing.md).

## Compare tokens in constant time

If your server compares a presented token with a stored value byte by byte (for example a single configured token), use a constant-time comparison that does not stop at the first difference and does not reveal the length. Looking the token up by its hash, as the SDK does, also avoids comparing the secret itself.

Detail: [transport-and-auth.md](transport-and-auth.md#authorization-bearer-token).

## Never use 401 for anything but a bad token

A `401` tells the app the token is wrong: the message fails and the person is told to check the token in Settings. The app keeps the saved address and token, but a token paired by QR cannot be typed again, so the person may have to pair again. Answer `401` only when the bearer token is missing, unknown or revoked. Never answer `401` for a passing failure, a permission the person lacks, an expired session of your own, or an upstream service that refused you. Use `403` with a message, a `4xx` the person can read, or a `5xx` the app may retry. The plain health check carries no token and is never a `401`.

Detail: [errors.md](errors.md#how-the-app-treats-each-status), [transport-and-auth.md](transport-and-auth.md#when-the-token-is-refused).

## Identical 404 for "not yours"

When a person asks for something that exists but is not theirs, answer exactly as you answer for something that does not exist: same status, same code, same body, same headers. Otherwise the difference tells a caller what exists. The SDK follows this on:

- served uploads: anyone but the uploader gets the same `404` as for a missing file ([attachments.md](attachments.md#the-token-rule));
- pictures: no picture, a picture the reader may not see and an unknown id share one `404` ([links-mentions-and-avatars.md](links-mentions-and-avatars.md#get-avatarsid));
- files of direct messages: anyone outside the conversation gets the same `404 NOT_FOUND` as for a file that is gone ([direct-messages.md](direct-messages.md));
- pairing: an unknown, expired or used code all get the same `410` ([pairing-and-setup.md](pairing-and-setup.md#refusals));
- the polling URL: an unknown poll key answers exactly like an empty queue, never `404` ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)).

In direct messages, being blocked and the other person not receiving messages also read the same, byte for byte ([direct-messages.md](direct-messages.md)).

## Rate-limit and lock out repeated wrong credentials

Count wrong tokens, wrong pairing codes and other bad credentials per source, and refuse for a while once a source has too many. Answer `429` with a `Retry-After` header and a message the person can read; the pairing route has its own `429` refusal. Choose the numbers and the window for your own deployment: this documentation does not prescribe them. As an example only, the Mac Server answers `429` to a source after 20 failures within 60 seconds. A lockout must never be a `401`, for the reason in the section above.

SDK: `redeemRefusal("throttled")` builds the pairing route's `429`; counting attempts is yours.

Detail: [errors.md](errors.md#retry-after), [pairing-and-setup.md](pairing-and-setup.md#refusals).

## The polling URL and pairing QR are secrets

The polling URL answers anyone who knows it, without a token. The pairing QR carries a code that, until it is spent, can be exchanged for a token. Treat both as credentials:

- Never write the full polling path, the poll key, a pairing code or a token to a log. Log a hash or a short prefix if you need to correlate.
- Never paste them into a public bug report, a screenshot, a support thread or an issue. Ask people who report problems to remove them.
- Keep the poll key out of query strings (the app refuses one there), and make it different from the token.
- Send the pairing answer, which carries the token, with `Cache-Control: no-store`.
- Let the person replace a poll key or revoke a device.

Detail: [transport-and-auth.md](transport-and-auth.md#the-polling-url-is-a-credential), [pairing-and-setup.md](pairing-and-setup.md#security-notes).

## Origin is never consent

With `origin-v1` the app marks words the person did not type or dictate: a tap on a button, a choice, a link, a Shortcut or a share. A message whose `origin` is not null is never the person's confirmation of anything, even when it says "Yes". An origin value your server does not know counts as not typed. Ask again, or answer the question by its id instead.

SDK: `readChatRequest()`, `isTyped()`.

Detail: [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md#safety-rule-words-the-person-did-not-type-are-never-consent).

## Answer buttons only for stored question ids; sanitize model-written buttons

An `answerQuestion` button carries only a question id, and there is no signature: the id is the permission to answer. So:

- Write `answerQuestion` lines only for ids your server stored itself.
- Pass everything a model wrote (and any web page, mail or tool output) through a cleaner that removes every line some client could read as an answer button, before you add your own buttons. While a question waits in that chat, also remove the model's other buttons, except a single link button.
- Clean past replies the same way before handing them back to a model as history, so no model ever reads an id.
- For clients that send no `origin`, never take a message equal to a model-written button's words as a yes.

SDK: `questionButtons()`, `choiceButtons()`, `sanitizeModelButtons(msg, { questionWaits: true })`, `modelButtonWords()`.

Detail: [questions.md](questions.md#rules-for-servers).

## Escape foreign text

For the app a reply is more than text: a line starting with `Button:` is a button, a `[FILE:…]` marker is a file it downloads with the person's token, a fenced `pockethook-…` block is a native component, and a reply that starts like HTML or is one image link is drawn as such. Whoever wrote text you quote (a mail, a web page, another person, a model reading either) can write all of these. Escape every foreign part before it goes into a reply, then add your own buttons. Text that goes into an HTML reply needs HTML escaping instead.

SDK: `escapeText()` puts an invisible U+2060 word joiner where each of those would start; `escapeHtml()` for HTML.

Detail: [content.md](content.md#foreign-text-safety).

## File markers only for the person's own files

Put a file marker in a reply only for a file that belongs to the person whose connection receives the reply: one they uploaded, or one your server stored for them. Never copy a marker out of someone else's text. On download, serve a file only to its owner, with the identical `404` for everyone else. When a message moves files to other people (a direct message, a feed post), drop markers that name someone else's file.

SDK: `resolveFileMarkers()` and `uploadAttachments()` return only the owner's files.

Detail: [content.md](content.md#file-markers-may-only-point-at-the-persons-own-uploads), [attachments.md](attachments.md#the-token-rule).

## Never give direct messages to a model, memory or log

Direct messages are between two people. No server or model takes part in them, and a mention in one is only words. Never send a direct message to a model, never store it in a memory a model reads, and never write its words or files to a log. The SDK offers no way to use messages as memory.

Detail: [direct-messages.md](direct-messages.md#privacy-rules-for-servers).

## Progress lines free of secrets

Lines of progress and activity appear in the chat and stay on the device. Write words for a person, in their language. Never put a tool's arguments, raw tool output, file paths, tokens, keys or anything secret in them.

Detail: [live-events-and-activity.md](live-events-and-activity.md#content-policy-for-progress-lines).

## Cache-Control: no-store on sensitive routes

The app keeps no HTTP cache for its requests, but proxies and other clients may. Send `Cache-Control: no-store` on every answer with private content or credentials: the pairing answer, chat and delivery answers, questions, activity and progress, the live notice stream, feed and direct-message JSON, and error answers. The SDK's helpers set it on these. Served uploads get `private, no-store`. Pictures and direct-message files are the exception: they never change under their address, so the SDK serves them with `Cache-Control: private, max-age=31536000, immutable` (pictures also with `Vary: Authorization, Cookie`, and `private, no-cache` when the requested version is not the current one).

Detail: [transport-and-auth.md](transport-and-auth.md#caching).

## Strip EXIF from pictures

A picture shown to someone must not tell where or when it was taken. Before serving a picture of the server or of a person, decode it with an image library and write fresh PNGs without EXIF, location or text chunks; the SDK checks only the PNG header (`readPngSize()`), not the pixels.

Photos people upload are theirs: removing their location before others see them is recommended, not required. As an example, the Mac Server serves the full photo as it was sent, with its location, and makes thumbnails without it.

Detail: [links-mentions-and-avatars.md](links-mentions-and-avatars.md#image-hygiene), [attachments.md](attachments.md#limits-and-types).

## Checklist

| Rule | Owning page |
|------|-------------|
| Store tokens, poll keys and pairing codes only as hashes; one token and poll key per device | [pairing-and-setup.md](pairing-and-setup.md#security-notes) |
| Compare tokens in constant time (or look them up by hash) | [transport-and-auth.md](transport-and-auth.md#authorization-bearer-token) |
| `401` only for a missing, unknown or revoked token | [errors.md](errors.md#how-the-app-treats-each-status) |
| "Not yours" answers exactly like "does not exist" | [attachments.md](attachments.md#the-token-rule) |
| Rate-limit and lock out repeated wrong credentials with `429` and `Retry-After` | [errors.md](errors.md#retry-after) |
| Never log or publish the polling URL, poll key, pairing code or token | [transport-and-auth.md](transport-and-auth.md#the-polling-url-is-a-credential) |
| A message with a non-null `origin` is never consent | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md#safety-rule-words-the-person-did-not-type-are-never-consent) |
| `answerQuestion` only for stored ids; clean model-written buttons and history | [questions.md](questions.md#rules-for-servers) |
| Escape every piece of foreign text before it enters a reply | [content.md](content.md#foreign-text-safety) |
| File markers only for the person's own files; serve files only to their owner | [content.md](content.md#file-markers-may-only-point-at-the-persons-own-uploads) |
| Direct messages never reach a model, a memory or a log | [direct-messages.md](direct-messages.md#privacy-rules-for-servers) |
| Progress lines are words for a person, never secrets | [live-events-and-activity.md](live-events-and-activity.md#content-policy-for-progress-lines) |
| `Cache-Control: no-store` on answers with private content | [transport-and-auth.md](transport-and-auth.md#caching) |
| Pictures without EXIF, location or text chunks | [links-mentions-and-avatars.md](links-mentions-and-avatars.md#image-hygiene) |

## Related pages

- [transport-and-auth.md](transport-and-auth.md)
- [errors.md](errors.md)
- [pairing-and-setup.md](pairing-and-setup.md)
- [content.md](content.md)
- [questions.md](questions.md)
- [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md)
- [first-party-features.md](first-party-features.md)

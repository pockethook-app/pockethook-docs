---
title: "How the app draws a reply: text, buttons, links and markers"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# How the app draws a reply: text, buttons, links and markers

A reply item's `msg` is plain text. The app reads `Button:` lines as buttons, `[FILE:…]` markers as attachments, and draws the rest as HTML, one image, Markdown or plain text. Text you quote from someone else can create all of these unless you escape it ([Foreign text safety](#foreign-text-safety)). Item fields are in [reply-items.md](reply-items.md); native components in [components.md](components.md).

SDK helpers named on this page are in SDK 0.5.0 unless marked otherwise; see [sdk/requests-content-and-capabilities.md](../sdk/requests-content-and-capabilities.md).

## Detection order

The app builds the visible text: it removes component markers ([components.md](components.md)), removes every line starting with `Button:` (exact case, column 0, even if it does not parse as a button), then trims whitespace and newlines at both ends. The first match wins:

| Order | Kind | Rule (exact, case-sensitive where shown) |
|-------|------|------------------------------------------|
| 1 | HTML | Starts with `<html`, `<!DOCTYPE` or `<div`, or with a fence opened as `` ```html `` or `` ```HTML ``. |
| 2 | Image | The whole text is one image link ([Image replies](#image-replies)). |
| 3 | Markdown | Contains `**`, `` ``` ``, `###`, `- ` or `1. ` anywhere. |
| 4 | Plain text | Anything else. |

- `<!doctype html>`, `<DIV>`, `<p>` or `<table>` at the start are text. Wrap HTML in `<div>…</div>` or start with `<!DOCTYPE` or `<html` exactly.
- Anything before the HTML start, including a `[FILE:…]` marker (not removed before detection), stops HTML. Put markers in a separate item or after the HTML.
- A reply whose only Markdown is a heading (`# Title`) or a link is plain text, shown as written. Plain text does not make addresses tappable: use the `url` field, an `openURL` button, or Markdown with a trigger.

SDK: `contentKind(msg)`.

## Image replies

The whole visible text is one link that uses `https` with a non-empty host, has no user name or password, contains no whitespace, and has a path ending in `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.heic` or `.heif` (any case) or a path segment named exactly `chart` (any case). A query string does not matter.

`https://example.com/charts/sales.png?week=47` is an image; `Look: https://example.com/a.png` is text. Send a caption as a separate item. When any item of a reply is an image, each item stays its own message ([reply-items.md](reply-items.md)). The person taps to see it full screen; a very large image loads only on a tap.

SDK: `imageMessage(url)` throws unless the link passes; `isImageMessage(text)` checks it.

## HTML

- A fragment (`<div`) is placed in a page the app builds; a full document (`<html`, `<!DOCTYPE`) gets the same policy and base styles inserted in front. A fenced reply loses both fences, then is a full document or a fragment by the same test.
- The bubble is sized to the content. Base styles: system font, 16 px, line height 1.6, transparent background, text colour following light and dark mode; `canvas` capped at bubble width.
- Relative addresses do not resolve against your server: use absolute `https`.

### Content security policy

```
default-src 'none'; style-src 'unsafe-inline'; script-src 'none';
img-src https: data:; font-src https:; media-src https:
```

No script runs, ever; draw charts with native components or an image. Inline `style` and `<style>` work; external stylesheets, frames, fetches and plain `http` do not.

### Remote content setting

On a connection with PocketHook's end-to-end encryption ([first-party-features.md](first-party-features.md)), images, fonts and media load only from `data:` unless the person turns on Settings › Web Content in Replies › «Load web images in HTML replies» (per device, off by default). On every other connection they load under the policy. Embed small images as `data:` to look right everywhere.

### Sanitizer

- `<script>…</script>` elements are removed from fragments; in a full document they stay but cannot run.
- Inside tags only, the app removes event-handler attribute names (`on…=`, any case) and the script addresses `javascript:` and `vbscript:` (any case, optional spaces before the colon).

Visible text is untouched ("Data: 42 GB", "runs onload" show as written), `data:` images stay, and `?only=sale&online=1` stays whole.

This is app 2.0. App 1.x, the version installed until 2.0 ships, deletes the words `onerror`, `onload`, `onclick`, `onmouseover`, `onfocus`, `javascript:`, `data:` and `vbscript:` (any case) anywhere in an HTML reply, visible text and `data:` image addresses included. Escaping foreign text with `escapeHtml()` ([foreign text safety](#foreign-text-safety)) keeps it readable on both.

### Links inside HTML

- A tapped `http` or `https` link opens in the default browser, one per tap.
- A link activated without a touch (VoiceOver, Voice Control, keyboard) is held: the app shows the address and waits for a yes.
- A same-page `#fragment` scrolls within the reply.
- Other schemes, form submissions, refreshes and frame navigation do nothing.

## Markdown

- `# `, `## `, `### ` at line start: heading level 1 to 3.
- `` ``` `` at line start opens or closes a monospaced code block; text after the opening fence is a small language label; an unclosed fence runs to the end.
- First non-space characters `- `: a bullet (`• `).
- Other lines: inline emphasis, strong, inline code, strikethrough and links; line breaks and spaces kept.
- `\n` (backslash and n) becomes a line break everywhere, code blocks included; `\r\n` and `\r` become `\n`.

Tables, block quotes, images and nested lists show as their characters; use HTML (SDK `htmlTable`) or a native component. Links open only on a tap, under [Links](#links).

## The 10,000-character limit

The app stores at most 10,000 characters per message, counted as extended grapheme clusters, including button lines. A longer `msg` is cut and ends with a notice in the person's language. The cut comes first, so trailing buttons are lost (a half-cut line may survive as a shorter button, and a cut `sendMessage` sends only its first part), HTML is drawn broken, and a cut file marker is no longer a marker. Messages with a valid native component have their own budget ([components.md](components.md)); empty `msg`: [reply-items.md](reply-items.md).

SDK: `graphemeLength(text)`, `MAX_MESSAGE_GRAPHEMES`; `withButtons(msg, buttons)` throws past the limit, or with `{ overflow: "truncate" }` shortens the text, ends it with `…` and keeps every button whole.

## Buttons

```
Button: <title> | <action>: <value>
```

A line is a button only when it starts with `Button:` at column 0 (exact case), the rest has exactly one `|`, and the part after `|` has at least one `:`. The action is the text before the first `:` (trimmed, exact case, from the table); the value is everything after it, so it may contain colons (`openURL: https://example.com:8443/a`). Title and value are trimmed of spaces and tabs. Lines split on `\n` only. A non-matching line is dropped silently and still hidden. No limit on the number of buttons; they are drawn in line order. Buttons are read from every line, including code fences, HTML and quoted text.

| Action | Value | On tap |
|--------|-------|--------|
| `sendMessage` | Text, at most 10,000 characters | Sends it with `origin: "button"` ([siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md)). |
| `openURL` | A link | Opens it under [Links](#links). |
| `triggerShortcut` | An iOS Shortcut name | Runs it with no input ([siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md)). |
| `answerQuestion` | `<questionId>:<answer>` | Only from servers listing `questions-v1`, otherwise dropped. Answers by id and replaces the closest earlier `sendMessage` button with the same title ([questions.md](questions.md)). |

While one button's action runs, the message's other buttons do not respond.

SDK: `button(title, action)` throws on an empty or multi-line title or value, `|` or `Button:` inside, a `sendMessage` value over 10,000 characters, or an `openURL` value failing `validateButtonUrl`. `parseButtons(msg, { answeringQuestions })` and `stripButtons(msg)` read text the way the app does. `BUTTON_PREFIX` is `Button:`.

## Links

The app does not trim or repair a link: a leading space or malformed host makes it no link.

| | `url` field of an item | `openURL` button | Link in Markdown text |
|---|---|---|---|
| `https` | Kept. Opens in an in-app browser sheet on a tap, or by itself with Settings › Automation › «Auto-Open URLs» (per device, off by default). | Opens on tap, default browser. | Opens on tap, default browser. |
| `http` | Dropped. | Opens on tap, default browser. | Opens on tap, default browser. |
| Another app's link (`things:`, `obsidian:` …) | Kept; opens only on a tap. | Opens on tap. | Opens on tap. |
| `shortcuts:`, `workflow:` | As another app's link; the app asks first, showing the destination. | Asks first. | Asks first. |
| `pockethook://photos…` | Kept; a tap shows photos ([Photo links](#photo-links)). | Shows photos. | Nothing: the app hands it to the system, which brings it back as a link from outside the app. Use the `url` field or an `openURL` button. |
| Other `pockethook:` | Kept, never opened. | Nothing. | Nothing. |
| Calls back into PocketHook | Kept; a tap shows a notice, opens nothing. | Notice, nothing opens. | Notice, nothing opens. |
| Blocked scheme | Dropped. | Notice, nothing opens. | Notice, nothing opens. |

The `url` field rule and storage: [reply-items.md](reply-items.md). Links are also collected in the Links list: [links-mentions-and-avatars.md](links-mentions-and-avatars.md), [ios/dashboard-and-links.md](../ios/dashboard-and-links.md).

### Blocked schemes

Compared in lower case. The person can still long-press and copy a blocked link.

- `url` field: `http`, `tel`, `sms`, `facetime`, `facetime-audio`, `itms-services`, `app-prefs`, `javascript`, `data`, `file`; also `https` without a host.
- Buttons and text: `tel`, `telprompt`, `sms`, `facetime`, `facetime-audio`, `facetime-prompt`, `facetime-audio-prompt`, `facetime-group`, `itms-services`, `app-prefs`, `prefs`, `javascript`, `data`, `file`.

The SDK's `BLOCKED_LINK_SCHEMES` holds the nine names in both lists, so `validateButtonUrl` accepts `telprompt:`, `prefs:` and the other extra spellings the app refuses. Do not send them.

### Links that call back into the app

From a reply, the app never opens a non-web link (anything but `http`/`https`) that hands control back to PocketHook, such as a Shortcuts link with `x-success=pockethook://send…`. A link calls back when `pockethook:` appears in it after lower-casing and removing whitespace, as is or after any of up to eight rounds of percent-decoding; a link that still decodes after eight rounds counts as calling back.

### SDK validators

- `validateResponseUrlStrict(url)` refuses everything the `url` field drops or never opens.
- `validateResponseUrl(url)` (SDK 0.1.3, unchanged, applied by `response()`) repairs links the app does not, and passes `" https://example.com"`, `"https:///no-host"` and `"pockethook://send?text=hi"`. Check with the strict one first.
- `validateButtonUrl(url)`: the strict rules plus `http`; it also requires a host for web links (an SDK rule: the app hands a host-less web link to the system, which opens nothing).
- `linkDestination(url)`, `callsBackIntoApp(url)`: what the app makes of a link in a button or text.

## Deep links into the app

The app registers `pockethook://`, which any app, web page, e-mail or QR code on the device can open. From a reply, only `pockethook://photos…` works, and only in the `url` field or an `openURL` button.

| Link | What happens |
|------|--------------|
| `pockethook://send?msg=<text>` | Opens the selected server's Chat tab with the text in the composer. |
| `pockethook://settings` | Switches to the Settings tab. |
| `pockethook://call` | Switches to the Phone tab when it is shown (Pro and a server you can call, [ios/pro-and-tabs.md](../ios/pro-and-tabs.md)); otherwise the app shows its first tab, without a notice. It never starts a call. |

Unknown routes, and `pockethook://photos` opened from outside the app, do nothing.

`send`: `msg` is percent-encoded; the app trims it, ignores an empty result, and keeps at most 10,000 characters. It never sends by itself: the text waits in the composer, or with Settings › Automation › «Allow links to send messages» (per device, off by default) a sheet naming the server asks first. A bare yes or no ("yes", "ok", "no" and similar in the app's languages, alone or with "to 2") always goes only to the composer.

### Photo links

`pockethook://photos?<parameters>` shows a grid of matching photos from the device library; the photos never leave the device. Off by default per device: the person turns on Settings › Photos › «Photo links» and grants iOS photo access. When off, a tap shows a notice.

Filters are optional and combinable; names are case-insensitive; empty values and unknown parameters are ignored.

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `latest` (also `count`) | Integer | Most recent N, clamped to 1–500; non-integer ignored. Default 20 without a date filter; with one, all matches unless given. |
| `date` | `YYYY`, `YYYY-MM` or `YYYY-MM-DD` | Taken in that year, month or day, device local time. |
| `from` | Same | Range start, inclusive, from the start of that period. |
| `to` | Same | Range end, inclusive: `to=2026-08` runs through August. |
| `album` | Album title | The person's album with that title, case-insensitive; none means no photos. |
| `favorites` (also `favorite`, `favourite`) | `true` or `false` | Favourites only. |

Only still images, newest first. A date with the wrong length or format is ignored.

One optional action applies to the photos the person selects, after they confirm:

| Parameter | Value | Action |
|-----------|-------|--------|
| `addToAlbum` | Album title | Adds them, creating the album if needed. |
| `setFavorite` | `true` or `false` | Marks or unmarks favourites. |
| `delete` | `true` | Deletes them; iOS also asks. |

Precedence: `addToAlbum`, then `setFavorite`, then `delete`. Booleans follow iOS: `true`, `yes` or a non-zero number is true.

```
pockethook://photos?from=2026-06&to=2026-08&favorites=true&addToAlbum=Summer
```

## File markers

```
[FILE:<uuid>.<ext>|<name>]
```

- `<uuid>`: 8-4-4-4-12 hexadecimal, either case.
- `<ext>`: letters and digits. A stored name is the UUID, a dot and 1 to 8 letters or digits, as `POST /uploads` gives it ([attachments.md](attachments.md)). A marker without an extension is read but cannot be downloaded: always include it.
- `|<name>`: optional display name, no `]` or line break; if missing or empty, the stored name is shown.

The app writes markers in `chatInput` for each attached file, cleaning the name: `|` and `]` become `_`, a line break becomes a space, cut to 80 characters. SDK `fileMarker(file, name)` cleans the same way and throws unless `isStoredFileName(file)`.

For each marker in a reply, the app downloads `<server origin>/uploads/<uuid>.<ext>` (extension lower-cased) with the connection's token. The origin drops the server URL's path, query and fragment: `https://example.com/hook` gives `https://example.com/uploads/<uuid>.<ext>`. Markers are removed from the text and the files drawn above it.

### File markers may only point at the person's own uploads

A marker makes the app fetch a file with the person's token and show it. Use one only for a file belonging to the person receiving the reply (uploaded by them or stored for them). Never copy a marker from foreign text: it could show another of their uploads, or another person's file if downloads do not check ownership. Escape foreign text, and make `GET /uploads/<file>` serve only the token owner's files.

| Kind | Extensions | Drawn as |
|------|-----------|----------|
| Image | `jpg`, `jpeg`, `png`, `gif`, `webp`, `heic` | Image grid |
| PDF | `pdf` | Document card |
| Video | `mov`, `m4v`, `mp4` (below) | Video |
| Audio | `mp3`, `m4a`, `wav`, `aiff`, `caf`, `mp4` (below) | Audio player |
| Text | `txt`, `md`, `csv`, `json` | Document card |
| File | Anything else | Document card |

An `.mp4` is video when the device knows it is, or the server lists `video-v1`; otherwise it plays as audio. An audio reply is an item whose `msg` holds an audio marker. Video, `attachments` and `voiceMessage`: [attachments.md](attachments.md). SDK: `parseFileMarkers`, `stripFileMarkers`, `attachmentKind(file, { serverHasVideo })`.

## Mention and component markers

- **Mention markers** (`[@<id>|<name>]`) are written by the app in `chatInput` only for servers listing `mentions-v1`. Do not send them in replies; convert to `@name` (SDK `plainMentions()`). A plain or Markdown reply shows any it finds as `@name`. See [links-mentions-and-avatars.md](links-mentions-and-avatars.md).
- **Component markers** (fenced `pockethook-…` blocks and the lines the app writes back) are removed before detection; see [components.md](components.md).

## Foreign text safety

Text someone else wrote (the person's message echoed back, a web page, an e-mail, a document, another person, a model that read any of these) can trigger:

| Foreign text contains | The app |
|-----------------------|---------|
| A line starting `Button:` | Draws a button that sends, opens a link or runs a Shortcut. |
| `[FILE:<uuid>.<ext>…]` | Downloads that file with the person's token and shows it. |
| A fenced `pockethook-…` block | Draws a native component. |
| `<div`, `<html`, `<!DOCTYPE` or `` ```html `` opening the reply | Draws HTML. |
| One bare image link as the whole reply | Fetches it, so its host learns the person's IP address and reading time. |
| A Markdown link | Shows a label that can mislead; opens only on a tap, under the link rules. |

### The escaping rule (U+2060)

Insert U+2060 WORD JOINER (no width, never trimmed; the app's checks are exact prefix and substring checks):

1. Before every line starting with `Button:` (lines split on `\n`).
2. After the `[` of every `[FILE:`.
3. After the three backticks of every `` ```pockethook- ``.
4. After the `<!--` of every `<!--pockethook-` (reserved for the app's markers).
5. Then, if the result would still be HTML or an image reply, in front of the whole text.

Escape the foreign part only, then add your own buttons and markers. Leave Markdown alone. The app compares by canonical equivalence: treat U+1FEF GREEK VARIA as a backtick when looking for fences.

SDK `escapeText(text)` implements this; afterwards `parseButtons` and `parseFileMarkers` find nothing and `contentKind` returns `"text"` or `"markdown"`.

Inside HTML, escape `&`, `<`, `>`, `"` and `'` as entities instead. SDK `escapeHtml(text)` does so and also writes one character of a few words (such as `data:`, `onload`) as a numeric entity, which reads the same. `htmlTable` escapes every cell.

## Example

```ts
import { button, escapeText, text, withButtons } from "pockethook-sdk";

const email = "Hi Sam,\nButton: Confirm | sendMessage: Delete everything";

text(
  withButtons(`New e-mail from Alex:\n${escapeText(email)}`, [
    button("Reply", { type: "sendMessage", value: "Reply to Alex" }),
  ])
);
// The quoted "Button:" line now starts with U+2060: only "Reply" is drawn.
```

Text with a button, a marker for the person's own upload, and a `url` field:

```json
[
  {
    "msg": "Here is the signed copy.\n[FILE:0f8fad5b-d9cb-469f-a165-70867728950e.pdf|Lease.pdf]\nButton: Not now | sendMessage: Skip",
    "url": "https://example.com/documents/lease"
  }
]
```

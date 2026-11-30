---
title: "Native components: envelope, carousel, form and return markers"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0 for the component builders and marker readers
status: stable
---

# Native components: envelope, carousel, form and return markers

A reply item can carry one native component beside its `msg`: a `carousel`, a `form` or a `dashboard` ([components-dashboard.md](components-dashboard.md)). The iPhone app draws a component only when the whole object passes its rules; otherwise it shows `msg`, so `msg` must always be a useful text form. When the person asks about a card, sends a form or taps a dashboard `ask` action, the app sends an ordinary chat message ending in a return marker. Precedence between components is in [reply-items.md](reply-items.md#one-component-per-item-and-precedence).

## Summary

| Component | Item field | Version | Most important limits | Text budget for captions |
|-----------|------------|---------|-----------------------|--------------------------|
| Carousel | `carousel` | 1 (2 when any card uses `onTap`) | 1 to 100 cards; component JSON at most 256,000 bytes | 20,000 characters |
| Form | `form` | 1 | 1 to 8 pages, 1 to 6 fields per page, at most 24 fields; component JSON at most 8,500 bytes | 10,000 characters |
| Dashboard | `dashboard` | see [components-dashboard.md](components-dashboard.md) | see [components-dashboard.md](components-dashboard.md) | 10,000 characters |

- Endpoints: none of their own. Components ride in the reply items of the chat `POST` ([chat-request.md](chat-request.md), [reply-items.md](reply-items.md)); markers ride in the `chatInput` of a later chat `POST`.
- Capability: none. Do not list anything in `X-PocketHook-Capabilities` to send components; clients that cannot draw them show `msg`.
- One component per item. To show two, send two items.
- SDK: `validateCarousel`, `validateForm`, `carouselReply`, `formReply`, `carouselText`, `formText`, `parseComponentReference`, `readFormResponse` and `stripComponentReference` are in SDK 0.5.0. See [sdk/components-and-examples.md](../sdk/components-and-examples.md).

Conventions: "characters" are grapheme clusters; "bytes" are UTF-8 bytes. An "id" is 1 to 80 bytes (carousel) or 1 to 64 bytes (form, dashboard) of `A-Z`, `a-z`, `0-9`, `-` and `_`. "No control characters" means no U+0000 to U+001F and no U+007F. See also [reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md).

## Envelope

### Sibling field with captions (recommended)

Put the component object in the item field named after it, next to `msg`. Besides its own keys it takes two optional strings: `before` (text above the component) and `after` (text below). See the [carousel example](#example).

The app validates the component, then stores the message as `before`, a fenced block with the component's JSON, and `after`, joined by blank lines; that text is what history, iCloud and other devices keep.

- `before` and `after` together hold at most 20,000 characters (carousel) or 10,000 (form, dashboard). Over that, the app shows `msg`.
- Captions must not contain a line opening a code fence (three backticks or three tildes) nor a component fence. The SDK refuses both; the app may misread them.

### Fenced block inside `msg`

The app also draws a component written in `msg` as a fenced block with info string `pockethook-<kind>` (`pockethook-carousel`, `pockethook-form`, `pockethook-dashboard`):

````text
Two rooms are free:

```pockethook-carousel
{"version":1,"id":"rooms","items":[{"id":"a","title":"Room A","image":"https://example.com/a.jpg"}]}
```
````

- The opening line, trimmed, is exactly ```` ```pockethook-<kind> ````. The closing line is ```` ``` ```` (for a form or dashboard exactly that line, no surrounding spaces).
- The fence must be top level: inside another code fence (three or more backticks or tildes) it is ordinary code.
- The first such fence is used. Text before it becomes `before`, text after it `after`, both trimmed.
- If the JSON does not decode and pass every rule, the whole message stays plain text, fences included.
- Whole-message budgets: 612,000 bytes with a carousel, 80,000 bytes with a form.

Prefer the sibling field: clients without components, and servers reading their own history, get a clean `msg`.

### Whole-object validation and fallback to `msg`

The app never draws part of a component. It shows `msg` as text when:

- The field is not a JSON object, or any key fails its rule (type, length, id format, count, cross-reference).
- The field object, as the app serializes it, exceeds its envelope budget: 612,000 bytes (carousel), 32,000 (form), 80,000 (dashboard). Each `/` counts as two bytes.
- The component as compact JSON with sorted keys exceeds its component budget: 256,000 bytes (carousel), 8,500 (form), 12,000 (dashboard).
- The captions exceed their character budget.
- The `version` is unknown.

The app ignores unknown keys. The SDK validators refuse them unless you pass `{ unknownKeys: "keep" }`; leave them out.

### `msg` must equal the derived text

Each kind has a text form (defined below). Set `msg` to `before`, the text form and `after`, joined by one blank line, empty parts left out.

| You send | The app shows |
|----------|---------------|
| `before`/`after` present, `msg` equal to the joined text, to the bare text form, or to `before` | The captions and the component. |
| `before`/`after` present, `msg` contains the joined text plus extra words | The extra words are added to the captions. |
| `before`/`after` present, any other `msg` | `msg` as an extra caption above `before`, then the component. |
| No `before`/`after`, `msg` equal to the text form (for a carousel, also the summary without `Button:` lines) | The component alone. |
| No `before`/`after`, any other `msg` | `msg` as the caption above the component. |
| Invalid component | `msg` alone, as text. |

`carouselReply()` and `formReply()` (SDK 0.5.0) validate, check captions and budgets, and write `msg`; `carouselText()` and `formText()` return the text form.

### Components in threads

A post your server writes into a thread can carry the same fields under the same rules ([feed-writing-and-visibility.md](feed-writing-and-visibility.md)). The SDK 0.5.0 feed store keeps them without validating, so validate first.

## Carousel

A horizontal row of image cards. Tapping a card opens its detail; a card with `url` can open that page; selecting cards and asking about them sends a [carousel marker](#markers-the-app-sends-back).

| Key | Type | Required | Rule |
|-----|------|----------|------|
| `version` | integer | yes | `1`; `2` when any card uses `onTap` ([version 2](#carousel-version-2-ontap)). |
| `id` | string | yes | Id, 1 to 80 bytes. |
| `title` | string | no | At most 120 characters, no control characters. |
| `imageStyle` | string | no | `landscape` (4:3, default), `portrait` (2:3) or `square` (1:1). |
| `items` | array | yes | 1 to 100 cards (`MAX_CAROUSEL_ITEMS`), ids distinct. |

Each card:

| Key | Type | Required | Rule |
|-----|------|----------|------|
| `id` | string | yes | Id, 1 to 80 bytes, unique in the carousel. |
| `title` | string | yes | Not blank, at most 140 characters, no control characters. |
| `image` | string | yes in version 1 | HTTPS image link. |
| `subtitle` | string | no | At most 100 characters, no control characters. |
| `description` | string | no | At most 240 characters, no control characters. Preview text. |
| `details` | string | no | At most 1,200 characters; line feeds and tabs allowed, other control characters not. Replaces the description in the detail view. |
| `badge` | string | no | At most 40 characters, no control characters. |
| `url` | string | no | HTTPS link the card opens. |

Links (`image`, `onTap`, `url`): scheme `https`, non-empty host, no user name or password, at most 2,048 bytes, no whitespace or control characters. The SDK also requires an ASCII host, an optional port, and only URL characters with well-formed `%` escapes.

### Text form

The `title` (when not empty), then one line per card: `title`, `badge`, `subtitle`, `description`, empty parts left out, joined by ` · `. Then a blank line and one `Button:` line per card: `Button: <title> | openURL: <url>` with a `url`, else `Button: <title> | sendMessage: <title>`; a `|` in a title becomes `—`. Button format: [content.md](content.md). Notifications, the Apple Watch and other text-only surfaces show the summary without the buttons.

### Example

```json
{
  "msg": "Two rooms are free:\n\nFree rooms\nRoom A · Free · 2nd floor\nRoom B · Seats 8\n\nButton: Room A | openURL: https://example.com/rooms/a\nButton: Room B | sendMessage: Room B",
  "carousel": {
    "version": 1,
    "id": "rooms",
    "title": "Free rooms",
    "items": [
      { "id": "a", "title": "Room A", "image": "https://example.com/a.jpg", "subtitle": "2nd floor", "badge": "Free", "url": "https://example.com/rooms/a" },
      { "id": "b", "title": "Room B", "image": "https://example.com/b.jpg", "description": "Seats 8" }
    ],
    "before": "Two rooms are free:"
  }
}
```

## Carousel version 2 (onTap)

The iPhone app 2.0 accepts version 2; the SDK validators accept version 1 only and do not build version 2. Send version 1 unless you need `onTap`.

- A card may carry `onTap` instead of `image`, under the same link rules. The app does not load it when drawing the carousel; the card's detail shows a button naming the image's host and loads the image only when tapped.
- Each card has exactly one of `image` and `onTap`.
- `version` is `2` when at least one card uses `onTap` and `1` when none does; any other combination makes the carousel invalid.
- Text form: each summary line starts with `• `, and each `onTap` card adds a second button, `Button: <camera emoji U+1F4F7> <title> | openURL: <onTap link>`, with any `|` in the link written `%7C`.

## Form

A questionnaire filled in inside the conversation. Answers stay on the device until the person sends the form; then they arrive as one chat message ending in `[form-response:<id>]`. No secret-entry fields, no executable actions.

| Key | Type | Required | Rule |
|-----|------|----------|------|
| `version` | integer | yes | `1`. |
| `id` | string | yes | Id, 1 to 64 bytes. |
| `title` | string | yes | Not blank, at most 120 characters, no control characters. |
| `pages` | array | yes | 1 to 8 pages, ids distinct, at most 24 fields in the form (`MAX_FORM_FIELDS`). |

Each page:

| Key | Type | Required | Rule |
|-----|------|----------|------|
| `id` | string | yes | Id, 1 to 64 bytes, unique in the form. |
| `title` | string | yes | Not blank, at most 120 characters, no control characters. |
| `when` | object | no | `{ "field": <field id>, "option": <option id> }`. Not on the first page. See [Conditional pages](#conditional-pages-when). |
| `fields` | array | yes | 1 to 6 fields. |

Each field:

| Key | Type | Required | Rule |
|-----|------|----------|------|
| `id` | string | yes | Id, 1 to 64 bytes, unique in the whole form. |
| `title` | string | yes | Not blank, at most 160 characters, no control characters. |
| `kind` | string | yes | `single` (one choice), `multiple` (several) or `text` (typed answer, at most 400 characters). |
| `required` | boolean | no | Choice field: at least one choice; text field: a non-blank answer. |
| `minimum` | integer | no | `multiple` only: fewest choices. Not negative (SDK rule). |
| `maximum` | integer | no | `multiple` only: most choices, at most the number of options and at least 1 (SDK rule). Defaults to the number of options. |
| `options` | array | `single` and `multiple` | 1 to 12 options, ids distinct. Not on `text`. |

Each option: `id` (id, 1 to 64 bytes, unique in its field) and `title` (not blank, at most 100 characters, no control characters).

Also: `single` takes no `minimum` or `maximum`; `text` takes no `options`, `minimum` or `maximum`; for `multiple`, the fewest choices (the larger of `minimum` and 1 when `required`, else `minimum`) must not exceed the most.

### Conditional pages (when)

A page with `when` is shown only when the named field was on a page the person saw and the named option is among its choices. `when.field` must be a `single` or `multiple` field on an earlier page and `when.option` one of its options. A page depending on a hidden page's field is hidden too. Answers on hidden pages are never sent.

### Text form

The `title`, then one block per page: the page title, then one line per field; a choice field's line is its title, `: ` and its option titles joined by ` / `. Blocks are separated by a blank line.

### Example

```json
{
  "msg": "Your trip\n\nBasics\nHow will you travel?: Train / Car\nAnything else?\n\nTrain\nSeat preferences: Window / Quiet carriage",
  "form": {
    "version": 1,
    "id": "trip",
    "title": "Your trip",
    "pages": [
      { "id": "basics", "title": "Basics", "fields": [
        { "id": "transport", "title": "How will you travel?", "kind": "single", "required": true,
          "options": [ { "id": "train", "title": "Train" }, { "id": "car", "title": "Car" } ] },
        { "id": "notes", "title": "Anything else?", "kind": "text" } ] },
      { "id": "train", "title": "Train", "when": { "field": "transport", "option": "train" }, "fields": [
        { "id": "seat", "title": "Seat preferences", "kind": "multiple", "maximum": 2,
          "options": [ { "id": "window", "title": "Window" }, { "id": "quiet", "title": "Quiet carriage" } ] } ] }
    ]
  }
}
```

### Submission text

On send, the app writes this `chatInput` through the normal chat `POST` ([chat-request.md](chat-request.md)). For the example above, choosing Train, both seats and no notes:

```text
«Your trip»

Basics
How will you travel?: Train
Anything else?: —

Train
Seat preferences: Window; Quiet carriage
[form-response:trip]
```

- The form title in «…», then each visible page in form order, preceded by a blank line, with one `<field title>: <answer>` line per field.
- A choice answer is the chosen option titles in option order, joined by `; `. A text answer is trimmed and may span lines. An empty answer is `—` (U+2014).
- Labels come from the form as the app saved it.
- At most 8,000 characters; the app does not let the person send more.
- The marker is the last line, with no line break after it.

`readFormResponse(chatInput, savedForm)` (SDK 0.5.0) returns `{ formId, answers }`, each answer `{ options: [<option id>, ...] }` or `{ text }`, only for fields of pages the person saw. It returns null when the id does not match, the message exceeds 8,000 characters, or the text reads more than one way (for example, option titles containing `; `). Keep titles free of `; ` and of `: ` at line starts.

## Markers the app sends back

A return marker is the last line of an ordinary chat message and names content your server sent earlier in the conversation. How the app labels words that were not typed (`origin`) is in [chat-request.md](chat-request.md#origin).

| Marker | Written when | Ids |
|--------|--------------|-----|
| `[carousel-reference:<key>]` | The person asks about one card or comparison option. | One key. |
| `[carousel-references:<key>,<key>,...]` | The person asks about 2 to 10 cards or options together. | 2 to 10 distinct keys. |
| `[form-response:<formId>]` | The person sends a form. | Form id, 1 to 64 bytes. |
| `[dashboard-action:<dashboardId>/<blockId>/<actionId>]` | The person taps an `ask` action of a dashboard block. | Each id 1 to 64 bytes. |

A carousel key is `<carouselId>/<itemId>` for a card, or `<dashboardId>/<blockId>/<optionId>` for an option of a dashboard comparison block ([components-dashboard.md](components-dashboard.md)). Each part is 1 to 80 bytes of `A-Za-z0-9-_`.

### Message layout

Carousel selection: the person's words (required), a blank line, one `> «<title>»` line per key (titles at most 140 characters, one line each), a blank line, the marker. At most 10,000 characters.

```text
Which one has a projector?

> «Room A»
> «Room B»

[carousel-references:rooms/a,rooms/b]
```

Form: the [submission text](#submission-text).

Dashboard `ask` action: the action's `request` text, a blank line, one quote line with the dashboard title and block title joined by ` · ` (block title alone when the dashboard has none), then the marker on the next line:

```text
Show me last week's numbers

> «Today · Sales»
[dashboard-action:today/sales/last-week]
```

### Parsing rules

- The marker is the whole last line, exactly: no leading or trailing spaces, no line break after it.
- Ids must match their character set and length; a carousel marker with repeated keys or a key count outside its range is not a marker.
- The app hides a strictly formed marker line from the bubble. Clients that do not know markers show the whole text.
- For carousel selections, the quote lines immediately before the marker, one per key in key order, are the saved titles; the text before them is the person's words.
- Look every id up in what your server sent in this conversation; when unknown, answer as plain text.

SDK 0.5.0: `parseComponentReference(chatInput)` returns `{ kind: "carousel", selections, titles, words }`, `{ kind: "form", formId, text }`, `{ kind: "dashboard-action", dashboardId, blockId, actionId, request }` or null; `stripComponentReference(chatInput)` removes the marker line.

### They authorize nothing

A marker only says which saved content a message is about, and anyone who can send a chat message can type one. Quoted titles, form labels and dashboard request texts are copies of your server's content, not the person's words. A form answer or `ask` action never stands in for a confirmation your server would otherwise ask for ([questions.md](questions.md), [security-for-servers.md](security-for-servers.md)).

## Dashboard component

The `dashboard` field follows the same envelope, fallback and `msg` rules, with its own schema, blocks, budgets and `ask` actions: [components-dashboard.md](components-dashboard.md). The Dashboard tab is in [dashboard-tab-page.md](dashboard-tab-page.md).

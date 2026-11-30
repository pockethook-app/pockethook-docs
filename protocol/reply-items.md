---
title: Reply items
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Reply items

Every answer to a chat message is a list of reply items: JSON objects with one required field, `msg`. This page lists every item field the iPhone app reads, its capability and its owning page. The request is in [chat-request.md](chat-request.md); error answers are in [errors.md](errors.md).

## Standard form: a JSON array of items

A reply is `200` with `Content-Type: application/json` and a JSON array of item objects, in the order the app should handle them. The whole reply arrives at once; the app shows a typing indicator while it waits (see [overview.md](overview.md)).

```json
[
  { "msg": "Turning on the porch light." },
  { "msg": "Done.", "shortcut": "Porch Light", "data": { "level": 80 } }
]
```

Rules for `msg`:

- It must be a string. An item whose `msg` is missing or not a string (after the fallbacks in [Tolerated envelopes](#tolerated-envelopes)) makes the app refuse the whole reply.
- It carries the text and everything that rides inside text (`Button:` lines, file markers, images, HTML, fenced blocks); see [content.md](content.md).
- The app stores at most 10,000 characters per message; longer text is cut and ends with a truncation notice. A `msg` holding a valid native component or HTML content may be longer, within that content's own budget ([components.md](components.md), [content.md](content.md)).
- An empty `msg` (or only whitespace) is accepted. On an item whose only content is its Shortcut (no `url`), the Shortcut runs and the chat draws no message for it, not even an empty bullet. Elsewhere, send a short text instead of an empty `msg`.

The SDK builders always write this form: `text()`, `shortcut()`, `response()`, `responses()`, `toJSON()` and `toResponse(items, status?)`. See [sdk/chat-basics.md](../sdk/chat-basics.md).

## Field table

The app reads these fields on every item, in the standard form and inside an `output` wrapper alike. Unknown fields are ignored. A field the app cannot parse is dropped on its own and never fails the reply, except `msg`. "Capability" is the name listed in `X-PocketHook-Capabilities` on `GET /health` ([capabilities-and-health.md](capabilities-and-health.md)); "None" means any server.

| Field | Type | Capability | What the app does with it | Owning page |
|-------|------|------------|---------------------------|-------------|
| `msg` | string, required | None | The message text, with buttons and markers inside it. | [content.md](content.md) |
| `shortcut` | string | None | Name of an iOS Shortcut to run on the device. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `data` | any JSON value (the SDK writes an object or an array of objects) | None | Passed to that Shortcut as `{"data": ...}`. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `url` | string | None | A link attached to the message and saved in the app's Links list. See [The url field](#the-url-field). | [links-mentions-and-avatars.md](links-mentions-and-avatars.md) |
| `deliveryId` | string | `result-acks-v1` (the app does not check the name) | Marks the item as part of a delivery that the app confirms with a receipt. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `deliveryCount` | integer | `result-acks-v1` | How many items the delivery has. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `messageId` | string (the SDK writes 64 lowercase hex characters) | `result-acks-v1` | The stored message id; an id the app already has is not stored again. | [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md) |
| `shortcutActionId` | string, 64 lowercase hex characters | `shortcut-claims-v1` (the app does not check the name) | The app runs the item's Shortcut only after `POST /shortcuts/claim` answers `{"granted": true}`. Any other value, including a non-string, means the Shortcut is not run. | [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md) |
| `questions` | array of `{id, kind?, role?, state?, expiresAt?}` | `questions-v1` | The questions this item's buttons answer, with their state and deadline. | [questions.md](questions.md) |
| `threads` | array of `{thread, kind?, server?, title?}` | `feed-v1` | Under the message, an "Open the thread" link for each thread, shown while the feed is available for that server. | [feed-reading.md](feed-reading.md) |
| `recalled` | object `{outcome, doubt, messages: [...]}` | `direct-v1` | Links under the message to the direct messages the reply consulted (at most five shown). Never their words. | [direct-messages.md](direct-messages.md) |
| `attachments` | array of file descriptions | `video-v1`, `multi-attachments-v1` | What each file named by a marker in `msg` is (video or sound, size, dimensions, duration). The app reads the first 50. | [attachments.md](attachments.md) |
| `continues` | string, 1 to 128 bytes | `after-yes-activity-v1` | The question whose "yes" this reply finishes; the app ends the activity shown for that work. | [live-events-and-activity.md](live-events-and-activity.md) |
| `voiceMessage` | boolean | `chat-voice-v1` | `true` keeps every item of the reply as its own message. | [attachments.md](attachments.md) |
| `carousel` | object | None | A native carousel, drawn when the whole object is valid. | [components.md](components.md) |
| `form` | object | None | A native form, drawn when the whole object is valid. | [components.md](components.md) |
| `dashboard` | object | None | A native dashboard card, drawn when the whole object is valid. | [components-dashboard.md](components-dashboard.md) |
| `role` | string | None | `"user"` changes how a delivered item is stored. See [role](#role-values-the-app-reads). | This page |
| `late` | boolean | None | With `scheduled_at`, labels the message as delivered late. | This page |
| `scheduled_at` | number, epoch seconds | None | When the item was due. Read only with `late: true`. | This page |

`questions`, `threads` and `recalled` are kept beside the message on the receiving device, not inside its text. Another device of the same person can fetch them with `POST /chat/links` under `chat-links-v1`; see [links-mentions-and-avatars.md](links-mentions-and-avatars.md).

The Mac Server adds fields for first-party features that are not part of the public contract; see [first-party-features.md](first-party-features.md).

### The url field

The app keeps `url` only when it parses as a URL with a scheme, and:

- the scheme is not one of `http`, `tel`, `sms`, `facetime`, `facetime-audio`, `itms-services`, `app-prefs`, `javascript`, `data` or `file`;
- an `https` URL has a host.

Any other value is dropped silently; the rest of the item is kept. So `url` is an `https` link or another app's deep link (custom scheme). With the person's setting to open links automatically on, an `https` link opens in the in-app browser as the reply arrives; a deep link always waits for a tap. A `pockethook:` link is used only for photo links, and another app's link that would call back into PocketHook is never opened. See [links-mentions-and-avatars.md](links-mentions-and-avatars.md).

## role: values the app reads

| Value | Effect |
|-------|--------|
| `"user"` | On an item with `deliveryId`, the app stores the item as a message of the person, not of the server, and never sends it again. Use it to replay an exchange from elsewhere (another device, voice). In voice mode it never starts audio playback. |
| anything else, or absent | A message of the server. The SDK type names `"assistant"` for this case. |

Without `deliveryId`, `role` has no effect: every item of a direct chat reply is a server message.

## Shortcut chaining: shortcutActionId, data and previousResult

When several items carry `shortcut`, the app runs them one after another, in item order:

1. Each Shortcut receives its item's `data` exactly as sent, inside a JSON input whose keys are listed in [Running Shortcuts from replies](siri-shortcuts-share-and-origin.md#running-shortcuts-from-replies).
2. From the second Shortcut on, that input also carries `previousResult`: the app's launch record for the Shortcut before it (`{"success": true, "shortcut": "<name>", "launched": true}`), not that Shortcut's own output. It is left out when the previous Shortcut failed.
3. A failed Shortcut does not stop the chain.
4. Between two Shortcuts the app waits the person's Shortcut delay setting (2 seconds by default).

Items without `shortcut` do not reset `previousResult`.

```json
[
  { "msg": "Getting today's events.", "shortcut": "Get Events", "data": { "calendar": "Home" } },
  { "msg": "Sending them to Sam.", "shortcut": "Send Summary", "data": { "to": "Sam" } }
]
```

With `shortcutActionId`, the app first claims the action with `POST /shortcuts/claim` and runs the Shortcut only when granted, so one action never runs twice or on two devices. A refused claim runs nothing and adds nothing to the chat; a claim that cannot be confirmed adds a notice instead. The route is in [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md); the SDK helper `protectShortcuts()` sets the ids (SDK 0.5.0).

Shortcuts run only while the app is in front with that server selected. In a reply without `deliveryId`, Shortcuts run before the messages are shown; delivery items are stored first and their Shortcuts run afterwards.

## Late deliveries: late and scheduled_at

Mark an item that arrives after its due time with both fields:

| Field | Type | Rule |
|-------|------|------|
| `late` | boolean | Must be the JSON boolean `true`. Any other value means the item is on time. |
| `scheduled_at` | number | When the item was due, in epoch seconds. A value above 100,000,000,000 is read as milliseconds. Must be a positive finite number; a string, a boolean or a missing value means no label. |

When both are valid, the message is labelled "Late · due at 08:00" (earlier today) or "Late · due on \<day\> at 08:00" (another day), in the person's date format and language, with a 24-hour time; the label is also in the accessibility text. On an item of the pending-results list (`/jobs`) the same fields label the notification; see [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md). When several items are drawn as one message, the first late item's time labels it.

## Tolerated envelopes

The app also accepts these variants, for servers built with automation tools:

| Body | How the app reads it |
|------|----------------------|
| A single object instead of an array | As an array with that one item. |
| An item `{"output": [ ... ]}` whose `output` is an array of objects | Each object in `output` is read as an item, in place. |
| An item with no string `msg` but `data.msg` a string | `data.msg` is the text. |
| A top-level item with no string `msg` and `output` a string | `output` is the text. This fallback does not apply to items inside an `output` array. |

```json
{ "output": [ { "msg": "Hello" }, { "data": { "msg": "Text from data" } } ] }
```

A body that is neither an object nor an array of objects is an invalid response format; an item that still has no string `msg` fails the whole reply with a missing-field error. A `200` body whose root object has an `error` object is treated as an error; see [errors.md](errors.md).

## One component per item and precedence

An item draws at most one native component, the first valid one in this order:

1. `dashboard`
2. `form`
3. `carousel`
4. `msg` as plain text

An invalid component is skipped silently, so a broken `dashboard` with a valid `form` shows the form. With a component, `msg` should be its text form: clients that cannot draw it show `msg`, and if `msg` differs, the app shows it as an extra caption. `carouselReply()`, `formReply()` and `dashboardReply()` write `msg` for you (SDK 0.5.0). To show two components, send two items. Rules and limits: [components.md](components.md), [components-dashboard.md](components-dashboard.md).

## Multiple items: order and what each draws

Items are handled in array order, for Shortcuts and messages alike. A direct chat reply becomes:

| Case | Result in the chat |
|------|--------------------|
| One item | One message with its `msg`. |
| Several items, plain text only | One message. Each item's `msg` becomes a line starting with `• `, in order. The first `url` among the items is the message's link; all `threads` and `recalled` entries are merged onto it. |
| Several items, and any item has `voiceMessage: true`, or any `msg` is an image URL, or any item carries a valid component | One message per item, in order, each with its own `url`, late label, threads and recalled links. |
| Items with `deliveryId` | One message per item, stored under its `messageId`, then confirmed with a receipt; see [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md). |

Pending results picked up later and results of calls are always one message per item. For separate plain-text messages, send delivery items; no field other than `voiceMessage` asks for separate bubbles. For one message with several lines, use line breaks in one `msg`.

A delivery replayed with the person's words first, and a late answer:

```json
[
  {
    "msg": "What is on my calendar tomorrow?",
    "role": "user",
    "deliveryId": "dlv-7",
    "deliveryCount": 2,
    "messageId": "a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1"
  },
  {
    "msg": "Two events: dentist at 09:30, dinner with Alex at 20:00.",
    "deliveryId": "dlv-7",
    "deliveryCount": 2,
    "messageId": "b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2",
    "late": true,
    "scheduled_at": 1763704800
  }
]
```

The `deliveryId` format and the rules tying the three delivery fields together are in [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).

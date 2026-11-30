---
title: "Questions with answer buttons and text answers"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Questions with answer buttons and text answers

A question is something your server asks the person and keeps under an id until it is answered. Its message ends with button pairs: a plain `sendMessage` button, which works in every client, and an `answerQuestion` twin that answers the question by id with `POST /questions/<id>/answer`, so an old "Yes" can never answer a different question. The first answer wins; every later one is refused.

| Capability | Adds |
|------------|------|
| `questions-v1` | Ids, twin buttons, the list of what waits, the answer route. |
| `questions-text-v1` | The person's own words answer the question. |
| `questions-lookup-v1` | The app looks up one question before it sends an answer. |

General button syntax: [content.md](content.md). Error envelope: [errors.md](errors.md). SDK helpers named here are SDK 0.5.0; full SDK docs: [sdk/deliveries-questions-and-shortcuts.md](../sdk/deliveries-questions-and-shortcuts.md).

## Concept: question ids and twin buttons

- **The server owns each question:** id, kind, one-line summary, options (if any), state and optional deadline. The app never creates questions; it answers them by id with the token of the connection the question came from (for a feed-thread question, any token of the person it is for).
- **Id:** `q` + 26 characters of `a-z2-7`, 27 in all. The app checks this shape before putting an id in a URL path. Make ids unguessable: SDK `newQuestionId()` (130 random bits) or `questionIdFor()` (derived from your own name with a server secret, so re-registering keeps the id).
- **Kinds:** `choice` is answered with an option, `o1` to `o6`, at most 6 options. Every other kind is yes-or-no; the SDK default is `confirmation`. `approval`, `command`, `confirmation` and `repeat` are *protected*: with the device setting "Require unlock to approve", Yes and Reply on them need an unlocked iPhone. Use a protected kind for anything with consequences.
- **States:** `pending`, `answered`, `expired` (past its deadline), `cancelled` (withdrawn by the server).
- **Twins.** A yes-or-no question ends its message with:

  ```
  Button: Yes | sendMessage: Yes
  Button: Yes | answerQuestion: q7k2m4n6p3r5s7t2v4w6x3y5zab:yes
  Button: No | sendMessage: No
  Button: No | answerQuestion: q7k2m4n6p3r5s7t2v4w6x3y5zab:no
  ```

  The app replaces the closest `sendMessage` button above a twin with the same title, so the person sees one button per pair. A twin with no such button is kept as its own button. Clients that do not know questions show the plain buttons, which send their words as a chat message.
- **When the app uses twins:** unless `/health` says the server lacks `questions-v1` (a server not heard from yet counts as having it); then twin lines are ignored. See [capabilities-and-health.md](capabilities-and-health.md).
- **Not cryptographic.** The id plus the person's token is the permission to answer; a button carries no proof of who wrote it. Hence the [rules for servers](#rules-for-servers).
- **Closed buttons.** The app remembers on the device which questions no longer wait: answered by it, refused with 409 or 410, ended per a lookup or a reply's `questions` field, or dropped from the pending list while their notification was shown. Their buttons stop acting: the chosen one is marked, the others closed, also on Apple Watch.

### Telling the app what a message asks

A reply or delivery item whose buttons answer questions can carry `questions`: one entry per question, in button order.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The question id. Entries with an invalid or repeated id are dropped. |
| `kind` | string | The kind, for example `confirmation` or `choice`. |
| `state` | string | `pending`, `answered`, `expired` or `cancelled`. Missing counts as `pending`. |
| `expiresAt` | string, optional | ISO 8601. Only while the question waits and has a deadline. |

SDK: `questionRefs(msg, [question])`. The field belongs to `ReplyItem` and `DeliveryItem`, not the published `PocketHookResponse`; see [reply-items.md](reply-items.md).

## answerQuestion value grammar

```
Button: <title> | answerQuestion: <questionId>:<answer>
```

| Part | Rule |
|------|------|
| `<title>` | Exactly the title of the plain `sendMessage` button it replaces. |
| `<questionId>` | `q` + 26 characters of `a-z2-7`. Surrounding spaces are ignored. |
| `<answer>` | `yes`, `no`, or `o1` to `o99` with no leading zero (`o01` is invalid), matched case-insensitively. Today options go up to `o6`. |

The value must contain exactly one `:`; a line that breaks any rule is ignored. A choice uses one pair per option (`...:o1`, `...:o2`). SDK: only `questionButtons(id, labels?)` and `choiceButtons(id, options)` write these lines; `parseButtons(msg, { answeringQuestions: true })` reads them; `isQuestionId()` checks an id.

## GET /questions?pending=1

What waits for an answer from this token's person in the chat. The app uses it for question notifications (summary and options), withdrawing stale notifications, Siri and Shortcuts, and Apple Watch.

- **Method and path:** `GET <server URL>/questions?pending=1`, or `GET <server URL>/questions?pending=1&threads=1`
- **Auth:** `Authorization: Bearer <token>`. Only that token's person's questions. See [transport-and-auth.md](transport-and-auth.md).
- **Capability:** `questions-v1`. `threads=1` needs `feed-v1` as well.

### Request

No body. `Accept: application/json`, HTTP cache bypassed, 10-second timeout.

| Query parameter | Value | Meaning |
|-----------------|-------|---------|
| `pending` | `1` | Always sent. Only questions that still wait. |
| `threads` | `1` | Optional. Also the feed-thread questions that wait for this person. |

### Response

`200`, `Content-Type: application/json` (the SDK adds `Cache-Control: no-store`).

| Field | Type | Meaning |
|-------|------|---------|
| `questions` | array | Waiting questions, oldest first; chat questions, then (with `threads=1`) thread questions. Leave out questions past their deadline. |

Each element:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `id` | string | yes | The question id. |
| `kind` | string | yes | `choice`, or a yes-or-no kind. |
| `summary` | string | yes | One line in the person's language; the notification body. The SDK flattens it to at most 200 characters so it never reads as a button. |
| `state` | string | no | `pending`. |
| `askedAt` | string | no | ISO 8601 UTC. Apple Watch places the question in its chat by it. |
| `expiresAt` | string or null | no | ISO 8601 UTC. `null`: no deadline. |
| `sessionId` | string or null | no | The chat it was asked in; `null` for a thread question. A Reply that falls back to an ordinary message goes to this chat. |
| `options` | array | for `choice` | In order; each has `id` (`o1`...) and `title`. Never include the words an option sends. Invalid options are dropped, the question kept. |
| `threadId` | string | thread questions | Its thread. |
| `ignored` | boolean | thread questions | Whether the person set it aside. |

One element without a string `id`, `kind` or `summary` makes the app reject the whole list. Never put server-side data (what you need to carry out the answer) here.

### Errors

| Status | Meaning to the app |
|--------|--------------------|
| `401` | Authentication failed. See [transport-and-auth.md](transport-and-auth.md). |
| Any other non-2xx, or an unreadable body | List unavailable. The app keeps what it had: no notification built from it, existing ones stay. |

### Example

```bash
curl -s 'https://home.example.com/questions?pending=1' \
  -H 'Authorization: Bearer <token>' -H 'Accept: application/json'
```

```json
{
  "questions": [
    {
      "id": "q7k2m4n6p3r5s7t2v4w6x3y5zab",
      "kind": "confirmation",
      "state": "pending",
      "summary": "Turn on the hall lights?",
      "askedAt": "2026-11-21T09:30:00Z",
      "expiresAt": "2026-11-21T09:35:00Z",
      "sessionId": "home"
    }
  ]
}
```

SDK: `pendingQuestions(store, owner)`, `questionsResponse(list)`; with `threads=1`, `threadQuestionsResponse(chatQuestions, await threadQuestionsJSON(store, viewer))`.

## GET /questions/\<id\>

Looks up one question in any state, and changes nothing. Before sending Yes, No or an option from a notification or shortcut, the app checks here that the question still waits; if not, it says why (answered, expired, withdrawn or gone) and sends nothing. Reply never uses a lookup.

- **Method and path:** `GET <server URL>/questions/<id>`
- **Auth:** `Authorization: Bearer <token>`. The question must belong to this token's person, or, for a thread question, be meant for them.
- **Capability:** `questions-lookup-v1`, used only when the last `/health` read listed it. A notification action never waits for `/health`.

### Request

No body. `Accept: application/json` and `Accept-Language` (write `error.message` in that language). HTTP cache bypassed, 10-second timeout.

### Response

`200`, `Content-Type: application/json`. Every field of a list element, plus:

| Field | Type | Meaning |
|-------|------|---------|
| `state` | string | `pending`, `answered`, `expired` or `cancelled`. Missing or unknown: the app sends the answer as if there were no lookup. |
| `answer` | string or null | Once answered: `yes`, `no`, an option, or `text`. Otherwise `null`. |
| `answeredAt` | string or null | ISO 8601 UTC, or `null`. |
| `threadId` | string or null | The thread of a thread question; `null` for a chat question. |
| `ignored` | boolean, optional | Thread questions only. |

### Errors

| Status | Code | Meaning to the app |
|--------|------|--------------------|
| `404` | `NOT_FOUND` | The question is gone. Use it alike for an unknown id, another person's question, one no longer kept, or a malformed id. The code is required: a `404` without it means the route is missing, and the app sends the answer anyway. |
| `403` | `LOCAL_ONLY_ROUTE` | The question is not available on this connection (for example, only on the home network). The app sends nothing, treats the question as closed and shows your `message`. |
| `401`, another `403` | any | The app sends the answer anyway; the answer route's refusal says why. |
| `5xx` or no connection | | Same: the answer is sent anyway. |

### Example

```json
{
  "id": "q7k2m4n6p3r5s7t2v4w6x3y5zab",
  "kind": "confirmation",
  "state": "answered",
  "summary": "Turn on the hall lights?",
  "askedAt": "2026-11-21T09:30:00Z",
  "expiresAt": "2026-11-21T09:35:00Z",
  "sessionId": "home",
  "answer": "yes",
  "answeredAt": "2026-11-21T09:31:12Z",
  "threadId": null
}
```

SDK: `findQuestion(store, owner, id)`, `questionLookupResponse(question)`; for threads `findThreadQuestion()`, `threadQuestionLookupResponse()`. `matchQuestionRoute(method, path)` tells the list, lookup and answer routes apart.

## POST /questions/\<id\>/answer: button answers

Sent for a twin tap in the chat, a Yes, No or option notification action, or Siri.

- **Method and path:** `POST <server URL>/questions/<id>/answer`
- **Auth:** `Authorization: Bearer <token>`. Only that token's person; for a thread question, any token of the person it is for.
- **Capability:** `questions-v1`

### Request

`Content-Type: application/json`, `Accept: application/json`. One attempt, 90-second timeout (an answer may start long work), never retried. The SDK accepts bodies up to 160,000 bytes (`MAX_ANSWER_BODY_BYTES`), room for a 10,000-character text answer as JSON escapes.

| Field | Type | Meaning |
|-------|------|---------|
| `answer` | string | `yes` or `no` for a yes-or-no question, or an option id (`o1`...) for a choice. Lower case. |

A body has `answer` or `text`, never both.

### Response

`200`, `Content-Type: application/json`.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The question id. |
| `state` | string | `answered`. |
| `answer` | string | What it was answered with. |
| `msg` | string | The reply, shown in the chat and the result notification. May be empty. |
| `continues` | boolean, optional | `true` when `msg` is a holding line and the work goes on; its reply comes later as a delivery. Needs `after-yes-activity-v1`: see [live-events-and-activity.md](live-events-and-activity.md#after-yes-activity-after-yes-activity-v1-and-continues). |
| `threadId` | string | Thread questions only. |

The app takes **every 200 as answered**, whatever the body says. Refuse a tap you cannot apply with a 4xx.

### Errors

Error envelope from [errors.md](errors.md), with `state` beside `error` where listed. The app shows `error.message` (write it in the person's language), or its own text when missing.

| Status | Code | `state` | When | What the app does |
|--------|------|---------|------|-------------------|
| `400` | `BAD_REQUEST` | | Malformed body, or an answer that does not fit (yes to a choice, a missing option). | Shows the message. |
| `404` | `NOT_FOUND` | | No such question for this person. | Shows the message. |
| `409` | `ALREADY_ANSWERED` | `answered` | Someone answered it first. | Stops offering it: buttons close, notification goes away. |
| `410` | `EXPIRED` | `expired` | Its deadline passed. | Same as 409. |
| `410` | `WITHDRAWN` | `cancelled` | The server withdrew it. | Same as 409. |
| `429` | `BUSY` | | Try later; nothing was done. | Shows the message; the question stays live. |
| `401`, `403` | | | Token refused, or access ended. | Shows the message. For a thread question, tries the person's other tokens first. |
| `5xx`, timeout | | | | Says the answer could not be confirmed. No retry. |

### Example

```bash
curl -s -X POST 'https://home.example.com/questions/q7k2m4n6p3r5s7t2v4w6x3y5zab/answer' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{"answer":"yes"}'
```

```json
{ "id": "q7k2m4n6p3r5s7t2v4w6x3y5zab", "state": "answered", "answer": "yes", "msg": "The hall lights are on." }
```

SDK: `parseAnswer(body)`, `settleQuestion(store, owner, id, answer)` (exactly one call ever gets `answered`), `answerResponse({...})`, `answerRefusal(outcome, messages?)`, `errorResponse(429, "BUSY", ...)`, `withdrawQuestion()`.

## POST /questions/\<id\>/answer with text (questions-text-v1)

When the person uses **Reply** on a question notification, a server with `questions-text-v1` gets the typed or dictated words on the question. Without it, the app sends them as an ordinary chat message to the question's `sessionId` ([chat-request.md](chat-request.md)).

- **Method and path:** `POST <server URL>/questions/<id>/answer`
- **Auth:** `Authorization: Bearer <token>`
- **Capability:** `questions-text-v1`, with `questions-v1`. Advertise it only if you read the text. Without it, refuse a `text` body with `400` (SDK: `parseAnswer(body, { text: false })`).

### Request

Same headers, timeout and single attempt as a button answer.

| Field | Type | Meaning |
|-------|------|---------|
| `text` | string | The person's words. Not empty, at most 10,000 characters. Trim surrounding whitespace. |

### Response

`200`, `Content-Type: application/json`, one of two outcomes.

**Answered:**

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The question id. |
| `state` | string | `answered`. |
| `answer` | string | `yes`, `no`, an option id, or `text` for a choice answered with words matching no option. |
| `msg` | string | The reply. |
| `continues` | boolean, optional | As for a button answer. |

**Pending:** the words were neither yes nor no; the server handled them as an ordinary message in the question's chat. The question still waits, and the app shows `msg` in place of its notification, with the same actions.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The question id. |
| `state` | string | `pending`. Do not send `answer`. |
| `msg` | string | The reply to the message. |

Deciding is yours. For a choice, SDK `matchOption(question, text)` finds an option whose words, or else title, equal the text (case and surrounding whitespace ignored); settle with it, or with `text` when nothing matches. For yes-or-no, settle only if the words clearly say yes or no. Check the question still waits before reading the words (SDK: `closedOutcome(await findQuestion(...))`).

### Errors

Same refusals as a button answer: `400`, `403`, `404`, `409` (`ALREADY_ANSWERED`), `410` (`EXPIRED`, `WITHDRAWN`), `429` (`BUSY`). After `409` or `410` the app stops offering the question.

### Example

```bash
curl -s -X POST 'https://home.example.com/questions/q7k2m4n6p3r5s7t2v4w6x3y5zab/answer' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{"text":"Only the hall, not the kitchen"}'
```

```json
{ "id": "q7k2m4n6p3r5s7t2v4w6x3y5zab", "state": "pending", "msg": "The kitchen lights are off. Should I still turn on the hall?" }
```

## POST /questions/\<id\>/ignore

Sets a feed-thread question aside for the person it is for, or shows it again. It still waits and can be answered; it only stops counting for that person (no "needs reply" on their card, out of their pending filter and count, `ignored: true` on the post's question). Idempotent; the person's other devices see it through feed changes. Chat questions have no ignore.

- **Method and path:** `POST <server URL>/questions/<id>/ignore`
- **Auth:** `Authorization: Bearer <token>`. Only the person the question is for.
- **Capability:** `feed-v1`

### Request

`Content-Type: application/json`, `Accept: application/json`, `Accept-Language`. 15-second timeout.

| Field | Type | Meaning |
|-------|------|---------|
| `ignored` | boolean | `true` to set aside, `false` to show again. Ignore unknown fields. |

### Response

`200`, `Content-Type: application/json`.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | The question id. |
| `ignored` | boolean | What is now true. |

### Errors

The feed's error envelope ([feed-writing-and-visibility.md](feed-writing-and-visibility.md)).

| Status | Code | When |
|--------|------|------|
| `400` | `BAD_REQUEST` | `ignored` missing or not a boolean. |
| `404` | `NOT_FOUND` | No such question for this person (unknown, a chat question, someone else's, or a thread they left). |
| `404` | `FEED_DISABLED` | The feed is off on the server. |
| `405` | | Any method other than POST. Send `Allow: POST`. |

### Example

```bash
curl -s -X POST 'https://home.example.com/questions/qm3n5p7r2s4t6u2v4w6x3y5z7ac/ignore' \
  -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' \
  -d '{"ignored":true}'
```

```json
{ "id": "qm3n5p7r2s4t6u2v4w6x3y5z7ac", "ignored": true }
```

SDK: `matchThreadIgnoreRoute()`, `parseIgnore()`, `ignoreThreadQuestion()`; `serveFeed()` serves it with the feed routes.

## How an answer joins the local chat

The server does **not** deliver an answered exchange again. After a `200`, the app adds to its copy of the chat the person's answer (the tapped title, or their Reply words) and then the server's `msg` (nothing if empty). The exchange always comes after the question's message; if the answer came from a notification first, the app adds it after the next pending-results fetch. A `pending` text reply is added the same way, and the real answer can still follow.

Do not repeat the exchange in a later delivery or reply. With `continues: true`, the later delivery carries only the result of the work ([live-events-and-activity.md](live-events-and-activity.md)). Thread questions keep the exchange in the thread instead (below).

## What notification actions send

The app builds a question notification when a pending-results job has `kind: "question"` and a `questionId` ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)) and `/health` lists `questions-v1`; otherwise the job gets an ordinary notification. It reads `GET /questions?pending=1` for the matching `summary` and `options`; a question missing from the list gets no question notification. Apple Watch shows the same actions. Settings: [ios/notifications-siri-and-shortcuts.md](../ios/notifications-siri-and-shortcuts.md).

| Action | Shown for | What the app sends |
|--------|-----------|--------------------|
| No | yes-or-no kinds | With `questions-lookup-v1`, first `GET /questions/<id>`. Then `POST /questions/<id>/answer` `{"answer":"no"}`. |
| Yes | yes-or-no kinds | The same, with `{"answer":"yes"}`. Protected kinds need an unlocked iPhone when the person turned that on. |
| Option | `choice`; up to 3 options, with a note when there are more. | The same, with `{"answer":"o<n>"}`. |
| Reply | every question | With `questions-text-v1`: `POST /questions/<id>/answer` `{"text": "..."}`, no lookup. Without it: an ordinary chat message to the question's `sessionId`. Protected kinds follow the unlock setting, because a typed "yes" approves. |

Order: No, Yes, Reply; for a choice, Reply before the options. Afterwards the notification shows the outcome: `msg` quietly when answered, `msg` with the question's actions after a `pending` text reply, or the message after a refusal or failure. Notifications of questions that left the pending list are removed. Siri and Shortcuts use the same route ([siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md)).

## Questions in feed threads

With `feed-v1`, a server can ask a question in a thread post meant for one person; only that person is served its buttons. Thread questions:

- appear only in `GET /questions?pending=1&threads=1`, each with `threadId`, `ignored` and `sessionId: null`;
- are answered with the same `POST /questions/<id>/answer` from any device and token of that person; the `200` body also carries `threadId`;
- on a server without `questions-text-v1`, Reply words become an ordinary post in the thread;
- can be set aside with `POST /questions/<id>/ignore`;
- keep the answered exchange **in the thread** as two posts everyone in it sees (the person's words or tapped title, and the server's reply); the app reads the thread again instead of adding to the chat.

The post's `question` object and the card states `needs_reply` and `waiting`: [feed-reading.md](feed-reading.md). SDK helpers: [sdk/deliveries-questions-and-shortcuts.md](../sdk/deliveries-questions-and-shortcuts.md#feed-questions).

## Rules for servers

- **Only the server answers for the person.** Write `answerQuestion` lines only for ids you stored (SDK: only `questionButtons()` and `choiceButtons()`). An id nobody stored answers nothing.
- **Clean everything a model wrote**, and web pages, mail and tool output: remove every line any client could read as an answer button, before adding your own buttons. While a question waits in that chat, also remove the model's other buttons except a single link button. Clean past replies the same way before giving them to a model as history, so no model reads an id. SDK: `sanitizeModelButtons(msg, { questionWaits: true })`.
- **Never take a message with a non-null `origin` as the person's yes.** For clients that send no `origin`, also do not take a message equal to a model-written button's words as a yes (SDK: `modelButtonWords()`). See [siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md).
- **Give every yes-or-no question both a Yes and a No button.** A yes-or-no question whose only button is Yes is not counted as waiting, and in the chat it is read as an undo offer with a short time limit.
- **Settle once.** Act only when *this* call moved the question from pending to answered; refuse every other call with `409` or `410`.
- **Keep ended questions for days**, so old buttons get `409` or `410` rather than `404` (SDK: `pruneQuestions()` with a cut-off of about a week).
- **Keep the summary safe for a lock screen.** It appears in notifications and on Apple Watch.

More: [security-for-servers.md](security-for-servers.md). Mac Server support: [mac-server/protocol-support.md](../mac-server/protocol-support.md).

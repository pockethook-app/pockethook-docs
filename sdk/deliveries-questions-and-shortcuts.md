---
title: Deliveries, kept requests, questions and shortcut claims (SDK 0.5.0)
audience: server implementer
applies_to: SDK 0.5.0; iPhone app 2.0
status: stable
---

# Deliveries, kept requests, questions and shortcut claims

How to serve deliveries, kept requests, questions and shortcut claims with the TypeScript SDK. Stateful functions take a `Store` and an `owner` (whose state it is); the SDK has no router and no authentication. The wire rules are in [protocol/deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md), [protocol/questions.md](../protocol/questions.md) and [protocol/siri-shortcuts-share-and-origin.md](../protocol/siri-shortcuts-share-and-origin.md). Stores, poll keys and tokens: [sdk/state-stores-and-pairing.md](state-stores-and-pairing.md). Reading the chat request and headers: [sdk/chat-basics.md](chat-basics.md), [sdk/requests-content-and-capabilities.md](requests-content-and-capabilities.md).

> Everything here is in SDK 0.5.0. See [reference/conventions-and-versioning.md](../reference/conventions-and-versioning.md).

## Summary

| Area | Capability | Routes you serve |
|------|------------|------------------|
| Deliveries | `result-acks-v1` | the pickup on `POST /`, `POST /deliveries/ack`, `GET <polling URL>` |
| Kept requests | `chat-requests-v1`, `intent-jobs-v1` | `POST /` with a request id, `POST /chat-requests/cancel`, `POST /intent-jobs/status` |
| Questions | `questions-v1`, `questions-text-v1`, `questions-lookup-v1` | `GET /questions?pending=1`, `GET /questions/<id>`, `POST /questions/<id>/answer` |
| Shortcut claims | `shortcut-claims-v1` | `POST /shortcuts/claim` |

Every route except the poll needs the person's token ([protocol/transport-and-auth.md](../protocol/transport-and-auth.md)). Advertise a capability only once its routes are served ([protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md)).

### Errors the helpers throw

Catch them around your router and answer with `errorResponse(status, code, message)` ([protocol/errors.md](../protocol/errors.md)).

| Error | `status` | `code` | Thrown by |
|-------|----------|--------|-----------|
| `InvalidRequestError` | 400 | `BAD_REQUEST` | `parseAck`, `parseCancel`, `parseStatusRequest`, `parseAnswer`, `parseShortcutClaim` (also for a body over the parser's own limit), `claimRequest` (missing or malformed request id) |
| `RequestIdConflictError` | 409 | `REQUEST_ID_CONFLICT` | `claimRequest` |
| `BodyTooLargeError` | 413 | none | `readBodyBytes(req, maxBytes)`; answer it with `413` |
| `StoreConflictError` | none | none | conditional writes that keep losing to other writers of one key; retry the call |

## Deliveries

`deliveryItems(deliveryId, items)` stamps one answer's items without state: each gets `deliveryId`, `deliveryCount` and `messageId` (SHA-256 of `"<deliveryId>:<index>"`, 64 lowercase hex, also `messageId(deliveryId, index)`). It throws for an empty id or list. Stamp all items of an answer or none. `nothingPending()` gives `[{"msg":"false"}]`.

```ts
await createDelivery(store, owner, text("Your weekly report is ready"), { kind: "result", name: "Weekly report" });

if (isFetchPending(chatRequest)) {
  const headers = readPocketHookHeaders(request);
  const items = await pickup(store, owner, { acks: headers.resultAcks });
  return toResponse(await protectShortcuts(store, owner, items, { supported: headers.shortcutClaims }));
}
```

`createDelivery(store, owner, items, options?)` returns the `StoredDelivery`:

| Option | Default | Meaning |
|--------|---------|---------|
| `name` | `"Result"` | Poll label, at most 120 characters; never the content |
| `ok` | `true` | Whether it went well |
| `kind` | `"notice"` | `result`, `reply`, `reminder`, `notice`, `question` or `conversation` |
| `questionId` | none | Needs `kind: "question"` |
| `sessionId`, `requestId` | `null` | The chat and kept request it belongs to |
| `deliveryId` | random UUID | 1 to 128 visible ASCII characters without `/` |
| `jobId` | owner's next counter value | Poll id; deliveries are offered in this order |
| `pending` | `true` | `false` stores it as already confirmed; never offered |
| `now` | current time | Epoch milliseconds, for tests |

Items are stored unstamped and stamped on the way out (`stampedItems(delivery)`). Repeating with the same `deliveryId` and items returns the stored delivery; other items under that id throw.

`pickup(store, owner, { acks, limit?, now? })` returns `nothingPending()` when nothing waits; with `acks: true`, every waiting delivery's items, oldest first, stamped, still pending until confirmed; with `acks: false`, unstamped items, counted as delivered.

Also: `findDelivery(store, owner, deliveryId)` (`null` for unknown or foreign), `pendingDeliveries(store, owner, { limit? })` (oldest first by `jobId`), `pruneDeliveries(store, owner, { acknowledgedBefore })` (removes confirmed deliveries and their kept requests; prune in days, since a pruned request id is new again).

### POST /deliveries/ack

- **Method and path:** `POST /deliveries/ack`
- **Auth:** the person's token. Confirm only that owner's deliveries.
- **Capability:** `result-acks-v1`
- **SDK:** `parseAck(body)`, `acknowledgeDeliveries(store, owner, ids)`, `ackResponse()`, limits `MAX_ACK_IDS` (100) and `MAX_ACK_BODY_BYTES` (16,384)

| Field | Type | Rule enforced by `parseAck` |
|-------|------|------------------------------|
| `ids` | array of strings | 1 to 100 ids, each a non-empty string of at most 128 characters; duplicates are folded, order kept |

Response: `ackResponse()` gives `200`, `Cache-Control: no-store`.

| Field | Type | Meaning |
|-------|------|---------|
| `acknowledged` | boolean | Always `true` |

`acknowledgeDeliveries` returns how many it confirmed; unknown, already confirmed and foreign ids are skipped. Errors: `400` for any other body; `413` from `readBodyBytes` over 16,384 bytes (`400` if `parseAck` gets the larger body); `401` from your token check.

```ts
const ids = parseAck(await readBodyBytes(request, MAX_ACK_BODY_BYTES));
await acknowledgeDeliveries(store, owner, ids);
return ackResponse(); // 200 {"acknowledged":true}
```

### GET <polling URL>

- **Method and path:** `GET <polling URL>`; the pairing helpers default it to `<root>jobs/<pollKey>`
- **Auth:** none. Resolve the key with `resolvePollKey(store, key)`.
- **Capability:** `result-acks-v1`
- **SDK:** `pollJobs(deliveries, questions?)`, `pollBody(jobs)`, `pollResponse(request, jobs)`; with summaries, `pollBodyWith(jobs, extras)` and `pollResponseWith(request, jobs, extras)`

Request: no body, no query. Response: `200`, `Cache-Control: no-store`; JSON for `Accept: application/json`, otherwise the text `true` or `false`.

| Field | Type | Meaning |
|-------|------|---------|
| `pending` | boolean | `true` when there is any job |
| `jobs` | array | One entry per waiting delivery |
| `feed` | object | Only through `pollBodyWith` |
| `direct` | object | Only through `pollBodyWith` |

Each job, from a `StoredDelivery`:

| Field | Type | Source |
|-------|------|--------|
| `id` | integer | the delivery's `jobId` |
| `name` | string | the label, cut to 120 characters, `"Result"` when blank |
| `ok` | boolean | the delivery's `ok` |
| `completed_at` | integer or null | epoch milliseconds |
| `kind` | string | the delivery's kind |
| `questionId` | string | with `kind: "question"` only |
| `questionExpiresAt` | string | ISO 8601 UTC, only when you pass the owner's questions and that question waits with a deadline |
| `questionRole` | `"undo"` or `"coordination"` | only through `pollBodyWith`, with `kind: "question"` and a `questionId` |

`pollBody` throws a `TypeError` for any job the app would not read and drops unknown fields, including `late` and `scheduled_at`; to send those, write the poll body yourself.

| Object | Fields | Checks |
|--------|--------|--------|
| `feed` (`FeedSummary`) | `token`, `unread`, `pending`, `attention?` | `token` is 1 to 200 visible ASCII characters without `"` or `\`; counts are whole numbers of 0 or more |
| `direct` (`DirectSummary`) | `token`, `unread` | the same |

Sources of the summaries: [sdk/feed-direct-and-calls.md](feed-direct-and-calls.md). Errors: none; answer an unknown key with `pollResponse(request, [])`, never `404`.

```ts
const owner = await resolvePollKey(store, path.slice("/jobs/".length));
if (owner === null) return pollResponse(request, []);
return pollResponse(request, pollJobs(await pendingDeliveries(store, owner), await pendingQuestions(store, owner)));
```

## Kept requests

`requestSource(headers, { chatRequests? })` returns `"intent"` (`x-pockethook-intent: 1`), `"share"` (`x-pockethook-share: 1`), `"chat"` (a request id with `x-pockethook-result-acks: 1`; pass `chatRequests: false` while `chat-requests-v1` is not advertised) or `null` (plain chat, keep nothing). Check `isPing()` and `isFetchPending()` first.

```ts
const headers = readPocketHookHeaders(request);
const source = requestSource(headers);
if (source === null) return toResponse(await reply(chatRequest));
const { created, request: kept } = await claimRequest(store, owner, {
  requestId: headers.requestId, sessionId: chatRequest.sessionId, chatInput: chatRequest.chatInput,
  origin: chatRequest.origin, source, silent: headers.silent,
});
if (created) {
  void (async () => { // on serverless, hand this to waitUntil
    const running = await startRequest(store, kept.requestId);
    if (running) await finishRequest(store, running.requestId, text(await work(running.chatInput)));
  })();
}
return respondToRequest(store, kept, { headers, capabilities, shortcutClaims: true, signal: request.signal });
```

| Function | Returns and rules |
|----------|-------------------|
| `claimRequest(store, owner, input)` | `{ created, request }`. A new id is stored `pending` with a `jobId`; `created: true` means start the work. The same id with the same owner, conversation, words, sender and `silent` gives `created: false` (`origin` is not compared). Anything different, including another owner's id, throws `RequestIdConflictError`. A missing id throws for `"chat"` and `"intent"`; a share gets a random one. Ids are 1 to 128 visible ASCII characters. `silent` counts only for `"intent"`. Concurrent claims create once |
| `startRequest(store, requestId)` | the request, now `running`, or `null` when it is no longer `pending` |
| `finishRequest(store, requestId, items, options?)` | the items become a delivery (kind `"reply"`, the request's `jobId`); the request becomes `completed`, or `failed` with `ok: false`. First finish wins; later ones return `null`. A silent request's result is stored as delivered. Options: `ok`, `stopped`, `name` (default `"Reply"`), `kind`, `questionId`, `now`. A failure still needs items |
| `respondToRequest(store, request, options)` | finished: `200` with the delivery, stamped when the client sent `x-pockethook-result-acks: 1` and it is not silent; otherwise `202` from `acceptedResponse(requestId, jobId, status)`; a share always `202` |
| `accepted(requestId, jobId, status?)` | the `202` body `{"accepted":true,"requestId","jobId","status"}`; `jobId` must be an integer, `status` `"pending"` or `"running"` |
| `findRequest(store, owner, requestId)` | `null` for unknown or foreign |
| `waitForRequest(store, requestId, { timeoutMs, intervalMs?, signal? })` | waits for the request to finish |
| `unfinishedRequests(store)` | every owner's `pending` or `running` requests, oldest first |

Before a `202`, `respondToRequest` holds the request: chat unless `x-pockethook-wait: 0`, for `CHAT_REQUEST_WAIT_MS` (25 s); Siri and Shortcuts only with `x-pockethook-wait: 1`, for `INTENT_WAIT_MS` (20 s). Options: `waitMs`, `intervalMs` (default 250 ms), `signal` (ends the wait, not the work), `capabilities` (header on a `202`), `shortcutClaims` (action ids when the client sent `x-pockethook-shortcut-claims: 1`). Your HTTP idle timeout must be longer than the hold.

After a restart, recovery needs a persistent store (not `memoryStore()`). Recommended: run `pending` requests through `startRequest`; finish `running` ones with a note that the outcome is unknown.

```ts
for (const kept of await unfinishedRequests(store)) {
  if (kept.status === "pending") startWork(kept);
  else await finishRequest(store, kept.requestId, text("The server restarted while this was running. It may not have finished."), { ok: false });
}
```

### POST /chat-requests/cancel

- **Method and path:** `POST /chat-requests/cancel`
- **Auth:** the person's token
- **Capability:** `chat-requests-v1`
- **SDK:** `parseCancel(body)`, `stopRequest(store, owner, requestId, { note })`, `isStopRequested(store, requestId)`, `cancelResponse(requestId, outcome)`

Request (at most 4,096 bytes):

| Field | Type | Rule enforced by `parseCancel` |
|-------|------|--------------------------------|
| `requestId` | string | 1 to 128 characters after trimming spaces |

| Request state | What `stopRequest` does | Outcome |
|---------------|--------------|---------|
| Not started | Ends it with `note` as its delivery | `cancelled` |
| Running | Records the stop for `isStopRequested`; the work ends with its own note and `finishRequest(..., { stopped: true })` | `cancelled` |
| Already stopped | Nothing | `cancelled` |
| Finished by itself | Nothing | `already_finished` with `completed` or `failed` |
| Unknown, foreign, or from Siri, Shortcuts or a share | Nothing | `not_found` |

Write `note` in the person's language.

| Outcome | Status | Body |
|---------|--------|------|
| `cancelled` | 200 | `{"requestId", "state": "cancelled"}` |
| `already_finished` | 409 | error `ALREADY_FINISHED`, with `state` `completed` or `failed` |
| `not_found` | 404 | error `NOT_FOUND` |

Errors: `400` for any other body.

```ts
const id = parseCancel(await readBodyBytes(request, 4_096));
return cancelResponse(id, await stopRequest(store, owner, id, { note: text("Reply stopped.") }));
```

### POST /intent-jobs/status

- **Method and path:** `POST /intent-jobs/status`
- **Auth:** the person's token
- **Capability:** `intent-jobs-v1` or `chat-requests-v1`; a server that advertises either must serve it
- **SDK:** `parseStatusRequest(body)`, `requestStatuses(store, owner, ids)`, `statusResponse(entries)`, limit `MAX_STATUS_IDS` (50)

Request (at most 16,384 bytes):

| Field | Type | Rule enforced by `parseStatusRequest` |
|-------|------|----------------------------------------|
| `requestIds` | array of strings | at most 50 ids, each 1 to 128 characters; duplicates are folded |

Response: `200`.

| Field | Type | Meaning |
|-------|------|---------|
| `jobs` | array | one entry per id the owner has; unknown and foreign ids are absent |
| `jobs[].requestId` | string | the id |
| `jobs[].status` | string | `pending`, `running`, `completed` or `failed`; the last two are final |
| `jobs[].delivered` | boolean | whether the result reached the app |

`requestStatuses` also repairs an interrupted finish. `statusResponse` throws for a missing field or unknown status. Errors: `400` for any other body.

```json
{"jobs":[{"requestId":"3F2504E0-4F89-11D3-9A0C-0305E82C3301","status":"completed","delivered":false}]}
```

## Questions

```ts
const question = await askQuestion(store, owner, {
  summary: "Send the mail to the whole team?", sessionId: chatRequest.sessionId,
  expiresInMs: 5 * 60_000, data: { draft: 12 },
});
const msg = withButtons("Send the mail to the whole team?", questionButtons(question.id));
return toResponse([{ msg, questions: questionRefs(msg, [question]) }]);
```

`askQuestion(store, owner, input)` returns a `QuestionRecord`:

| Input | Meaning |
|-------|---------|
| `summary` | In the person's language; flattened to one line of at most 200 characters |
| `options` | 1 to 6 (`MAX_QUESTION_OPTIONS`), each `{ title, text? }`, numbered `o1`, `o2`… |
| `kind` | `"confirmation"` without options, `"choice"` with them; each needs the other |
| `sessionId` | The chat it is asked in |
| `expiresInMs` | Deadline; none by default |
| `data` | JSON for acting on the answer; never leaves the server |
| `id` | A stable id from `questionIdFor(secret, identity)`; an existing id returns the stored question |

Ids are `q` plus 26 characters of `a-z2-7`. `newQuestionId()` draws 130 random bits; `questionIdFor` needs a secret of at least 16 bytes, one per server, never shown.

| Function | Use |
|----------|-----|
| `findQuestion(store, owner, id)` | `null` for unknown, foreign, pruned or malformed; past its deadline it becomes `expired` |
| `pendingQuestions(store, owner)` | waiting questions, oldest first |
| `withdrawQuestion(store, owner, id)` | ends it as `cancelled` |
| `pruneQuestions(store, owner, { settledBefore })` | removes ended questions; keep them for days |
| `questionButtons(id, labels?)` | a plain button and its `answerQuestion: <id>:yes` or `:no` twin for each answer; `labels.yes`, `labels.no` (default `Yes`, `No`, must differ), `yesText`, `noText` |
| `choiceButtons(id, options)` | one pair per option, twins `answerQuestion: <id>:o<n>`; pass `question.options` |
| `withButtons(msg, lines)` | appends button lines |
| `questionRefs(msg, questions)` | the `ReplyItem.questions` field: `id`, `kind`, `state`, `expiresAt` per question the buttons answer, in button order (a `ReplyItem` field, not in the published `PocketHookResponse` type) |
| `questionIds(msg)` | ids a message's buttons answer |
| `sanitizeModelButtons(msg, { questionWaits? })` | `{ msg, removed }`: strips every line any client could read as an answer button from foreign text; with `questionWaits: true`, every other button line but one link button |
| `modelButtonWords(msg)` | words a model reply's plain buttons would send; never take them as a yes |

`questionButtons` and `choiceButtons` are the only SDK functions that write `answerQuestion`. Sanitize before adding your own buttons, and sanitize history the same way. To announce a later question, create a delivery with `kind: "question"` and pass the owner's questions to `pollJobs`.

### GET /questions?pending=1

- **Method and path:** `GET /questions?pending=1`; with `&threads=1` for feed-thread questions too
- **Auth:** the person's token
- **Capability:** `questions-v1`
- **SDK:** `matchQuestionRoute(method, path)` gives `{ route: "list" }`; `questionsResponse(await pendingQuestions(store, owner))`

Request: no body; `matchQuestionRoute` ignores the query, so read `threads` yourself. Response: `200 {"questions": [...]}`, waiting questions only. Each element (`questionJSON`): `id`, `kind`, `state`, `summary`, `askedAt`, `expiresAt` (ISO 8601 UTC or `null`), `sessionId` (or `null`), and for a choice `options` with `id` and `title`; never `data` or what an option sends. Errors: `401` from your token check.

```json
{"questions":[{"id":"qabcdefghijklmnopqrstuvwxyz","kind":"confirmation","state":"pending","summary":"Send the mail to the whole team?","askedAt":"2026-11-21T10:00:00Z","expiresAt":"2026-11-21T10:05:00Z","sessionId":"s-1"}]}
```

### GET /questions/\<id\>

- **Method and path:** `GET /questions/<id>`
- **Auth:** the person's token
- **Capability:** `questions-lookup-v1`
- **SDK:** `matchQuestionRoute` gives `{ route: "lookup", id }`; `questionLookupResponse(await findQuestion(store, owner, id))`

Request: no body; the id is returned unchecked (at most 64 characters). Response: `200` with the list element in any state, plus `answer` (or `null`), `answeredAt` (ISO 8601 or `null`) and `threadId: null`. Errors: `404 NOT_FOUND` when the owner has no such question.

```ts
if (route?.route === "lookup") return questionLookupResponse(await findQuestion(store, owner, route.id));
```

### POST /questions/\<id\>/answer

- **Method and path:** `POST /questions/<id>/answer`
- **Auth:** the person's token
- **Capability:** `questions-v1`; text answers need `questions-text-v1`
- **SDK:** `matchQuestionRoute` gives `{ route: "answer", id }`; `parseAnswer(body, { text })`, `settleQuestion`, `matchOption`, `closedOutcome`, `answerResponse`, `answerRefusal`; limit `MAX_ANSWER_BODY_BYTES` (160,000)

Request, one of (never both):

| Field | Type | Rule enforced by `parseAnswer` |
|-------|------|--------------------------------|
| `answer` | string | `yes`, `no`, or an option `o1` to `o99`, lower case |
| `text` | string | trimmed, 1 to 10,000 characters; refused with `{ text: false }` on a server without `questions-text-v1` |

`settleQuestion(store, owner, id, answer)` is the only way a question becomes answered; exactly one call gets `answered`, and only then act on `question.data`. For text: call `closedOutcome(await findQuestion(...))` first; for a choice, `matchOption(question, text)` matches an option's words, else its title (settle with it or with `"text"`); for yes-or-no, decide yourself, or settle nothing and answer `answerResponse({ id, state: "pending", msg })`.

Response: `answerResponse({ id, state, answer?, msg })` gives `200`. The app treats every `200` to a tap as answered, so refuse a tap you cannot apply.

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string | the question id |
| `state` | string | `answered`, or `pending` for a text that was neither yes nor no |
| `answer` | string | with `answered` only: `yes`, `no`, an option, or `text` |
| `msg` | string | what the chat would have replied |

Errors, from `answerRefusal(outcome, messages?)` (`messages` localizes `error.message`):

| Outcome | Status | Code | `state` |
|---------|--------|------|---------|
| `already_answered` | 409 | `ALREADY_ANSWERED` | `answered` |
| `expired` | 410 | `EXPIRED` | `expired` |
| `withdrawn` | 410 | `WITHDRAWN` | `cancelled` |
| `not_found` | 404 | `NOT_FOUND` | none |
| `invalid` | 400 | `BAD_REQUEST` | none |

A wrong-kind answer is `invalid` only for the owner, `not_found` for anyone else. For "try again later", use `errorResponse(429, "BUSY", ...)`.

```ts
const parsed = parseAnswer(await readBodyBytes(request, MAX_ANSWER_BODY_BYTES), { text: true });
if ("answer" in parsed) {
  const outcome = await settleQuestion(store, owner, route.id, parsed.answer);
  if (outcome.outcome !== "answered") return answerRefusal(outcome);
  const msg = await carryOut(outcome.question.data, parsed.answer);
  return answerResponse({ id: route.id, state: "answered", answer: parsed.answer, msg });
}
```

### Feed questions

With `feed-v1`, a question can be asked in a thread post for one person, stored under the thread's own owner:

| Function | Use |
|----------|-----|
| `threadQuestionOwner(threadId)` | the owner for `askQuestion` |
| `postThreadQuestion(store, blobs, dir, threadId, { question, for, msg, ... })` | posts it, adding buttons when `msg` lacks them; only `for` gets them |
| `findThreadQuestion(store, viewer, id)` | for the lookup and answer routes, with the `owner` to settle under; check it before the chat lookup |
| `threadQuestionsJSON`, `threadQuestionsResponse` | the list for `GET /questions?pending=1&threads=1`, chat questions first |
| `threadQuestionLookupResponse(found)` | `GET /questions/<id>` with its `threadId` |
| `answerThreadQuestion(...)`, `threadAnswerResponse(...)` | after `answered`: two thread posts and an answer with `threadId` |
| `ignoreThreadQuestion(store, viewer, id, ignored)` | `POST /questions/<id>/ignore`; `serveFeed()` serves it |

Feed wiring: [sdk/feed-direct-and-calls.md](feed-direct-and-calls.md).

## Shortcut claims

`protectShortcuts(store, owner, items, { supported, source?, now? })` gives every item whose `shortcut` is a string a `shortcutActionId` (64 lowercase hex) and stores the action unclaimed:

- A stamped item gets its delivery item's id, the same on every hand-over.
- Other items get a new id each time, unless you pass `source` (for example `"request:" + requestId`).
- An existing id on an item is replaced.
- With `supported: false` (no `x-pockethook-shortcut-claims: 1`) nothing is added; remove `shortcut` and `data` yourself if that client should not run it.

Call it last, on exactly what is sent; `respondToRequest()` does it with `shortcutClaims: true`. Serve the claim route before emitting any ids. `shortcutActionId(owner, source, itemKey)` is the underlying hash. `pruneShortcutActions(store, { createdBefore })` never removes an action whose delivery is still kept; prune deliveries first.

### POST /shortcuts/claim

- **Method and path:** `POST /shortcuts/claim`
- **Auth:** the person's token
- **Capability:** `shortcut-claims-v1`
- **SDK:** `parseShortcutClaim(body)`, `claimShortcut(store, owner, actionId, claimant)`, `claimResponse(granted)`, limit `MAX_SHORTCUT_CLAIM_BODY_BYTES` (2,048)

| Field | Type | Rule enforced by `parseShortcutClaim` |
|-------|------|----------------------------------------|
| `actionId` | string | 64 lowercase hex characters |
| `claimant` | string | a UUID in either letter case, naming the app installation; returned as written |

`claimShortcut` returns `true` only for the first claim of an action of this owner, even under concurrency; never again, with no expiry. Unknown or foreign actions give `false` without using the permission up.

Response: `claimResponse(granted)` always gives `200`.

| Field | Type | Meaning |
|-------|------|---------|
| `granted` | boolean | whether this installation may run the Shortcut now |

Errors: `400` for any other body. If the store fails, answer anything but `200`.

```ts
const { actionId, claimant } = parseShortcutClaim(await readBodyBytes(request, MAX_SHORTCUT_CLAIM_BODY_BYTES));
return claimResponse(await claimShortcut(store, owner, actionId, claimant)); // 200 {"granted":true|false}
```

## Security rules

- **Origin is never consent.** A message whose `origin` is not `null`, or one equal to a `modelButtonWords()` word, is never the person's answer.
- **Pass the owner of the token**, never one from the request body.

Full list: [protocol/security-for-servers.md](../protocol/security-for-servers.md). Running in production: [sdk/operations-and-known-deviations.md](operations-and-known-deviations.md).

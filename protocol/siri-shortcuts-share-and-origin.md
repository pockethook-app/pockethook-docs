---
title: "Siri, Shortcuts, the Share sheet, shortcut claims and message origin"
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Siri, Shortcuts, the Share sheet, shortcut claims and message origin

Siri, Shortcuts and the Share Extension send the ordinary chat `POST` ([chat-request.md](chat-request.md)) with extra `x-pockethook-*` headers, plus `origin` when the person did not type the words. A reply item can name an iOS Shortcut to run, and `POST /shortcuts/claim` makes each run happen at most once. Request ids, `202`, the pickup and `POST /intent-jobs/status`: [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).

Capabilities (advertised in `GET /health`, see [capabilities-and-health.md](capabilities-and-health.md)): `intent-jobs-v1` (Siri, Shortcuts and silent requests), `origin-v1` (your server reads `origin`), `shortcut-claims-v1` (one-time Shortcut permissions). Share requests and Shortcuts from replies need none.

## Requests from Siri and Shortcuts (intent-jobs-v1)

The "Send Message with PocketHook" intent has three parameters: Server, Message and Wait for Response (on by default). It runs in the background and saves the message in the chat history. Siri phrases are in [ios/notifications-siri-and-shortcuts.md](../ios/notifications-siri-and-shortcuts.md).

Before each intent message the app asks `GET <server URL>/health` (5 s timeout) and looks for `intent-jobs-v1` in `X-PocketHook-Capabilities`.

- **Without it:** with Wait for Response on, the app sends an ordinary chat request (no `x-pockethook-intent`, normal chat timeout). With it off, the intent fails with "This server does not support asynchronous PocketHook intents".
- **With it:** the two-step flow below.

### The two-step flow

Both steps are the chat `POST` with the same body and request id. Besides `Authorization`, `Content-Type`, `x-pockethook-result-acks: 1` and `x-pockethook-shortcut-claims: 1`, they carry:

| Header | Step 1 | Step 2 |
|--------|--------|--------|
| `x-pockethook-intent` | `1` | `1` |
| `x-pockethook-request-id` | the message's id (a UUID) | the same id |
| `x-pockethook-wait` | `0` | `1` |
| `x-pockethook-silent` | `0` (or `1`, see below) | the same |
| App timeout | 10 s | 24 s |

1. **Step 1 (acknowledge).** Take ownership of the work and answer at once, usually `202 {"accepted": true, "requestId": "...", "jobId": <integer>}`. A `200` with the reply items is also accepted if the work is already done; the app stops there.
2. **Step 2 (wait).** Sent only when Wait for Response is on and step 1 returned `202`. Hold the request up to 20 s; answer `200` with the reply if it finishes, otherwise `202` again. Intents get 20 s, not the 25 s hold of chat-screen messages.

| Outcome | Intent result |
|---------|---------------|
| `200` with items | The last item's `msg` is spoken or shown. The items are saved in the chat and their Shortcuts run ([below](#running-shortcuts-from-replies)). |
| `202` on step 2, or step 2 timed out | "Message sent. No response yet." The reply arrives later through the pickup. |
| `202` on step 1 with Wait for Response off | "Message sent." |
| Step 1 timed out | Reported as sent. The app keeps the request id and asks `POST /intent-jobs/status` the next time it is active, instead of resending. |

The intent returns the reply's `msg`, `data` and `shortcut` to the Shortcuts app, leaving out `shortcut` when the item has a `shortcutActionId`.

### The 202 body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `accepted` | boolean | Yes | Must be `true`. |
| `requestId` | string | Yes | The request id the app sent. |
| `jobId` | integer | Yes | Your server's number for this job. Must be a JSON integer; a string, a decimal or a missing value is an invalid response. |
| `status` | string | No | `pending` or `running`. Not read by the app. |

A `202` that does not decode this way is an error ("invalid response format"), not a queued message.

### Rules for your server

- The same request id with the same content is the same work: run it once, whichever step arrives first, and answer both. Different content under a used id is a conflict ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)).
- The work must outlive step 1's HTTP response (on serverless hosts, an explicit keep-alive such as `waitUntil`).
- Intent requests cannot be stopped: `POST /chat-requests/cancel` answers `404` with `NOT_FOUND` for them.
- Your HTTP front end must allow a request to stay open 20 s without sending data.
- For any 4xx other than `401`, the app shows `error.message` from the [errors.md](errors.md) envelope, or "Client error" if it cannot read one.

### Example: step 1

```http
POST /pockethook HTTP/1.1
Host: home.example.com
Authorization: Bearer <token>
Content-Type: application/json
x-pockethook-result-acks: 1
x-pockethook-shortcut-claims: 1
x-pockethook-intent: 1
x-pockethook-request-id: 3F2504E0-4F89-11D3-9A0C-0305E82C3301
x-pockethook-wait: 0
x-pockethook-silent: 0

[{"sessionId":"550e8400-e29b-41d4-a716-446655440000","action":"sendMessage","chatInput":"Is the garage door closed?"}]
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"accepted":true,"requestId":"3F2504E0-4F89-11D3-9A0C-0305E82C3301","jobId":417,"status":"running"}
```

Step 2 is the same request with `x-pockethook-wait: 1`.

## Silent requests (x-pockethook-silent)

The "Send Data to Server" intent (Server, Data, Wait for Response, on by default) sends text without adding anything to the chat. Same flow as above, except:

- `x-pockethook-silent: 1` ("Send Message with PocketHook" always sends `0`).
- The body carries `"origin": "shortcut"`.
- The request id is a fresh UUID the app does not keep; a step 1 timeout is not reconciled later.

On a `200` the intent shows "Data sent" and only the first item counts: its Shortcut runs (claimed if it has a `shortcutActionId`), with `data` unwrapped: an object's keys go at the top level of the input (next to `context`, `timestamp` and `app`), any other value under `data`. The intent returns its `msg`, `data` and, without an action id, `shortcut`.

Keep the result as already delivered, so it never appears in the poll, the pickup or the chat. `silent` only means something with `x-pockethook-intent: 1`; ignore it elsewhere.

## Share sheet requests (x-pockethook-share)

The Share Extension sends text, links and files (file markers in `chatInput`, [attachments.md](attachments.md)), only to `https` server URLs, whatever the server advertises.

| Header or field | Value |
|-----------------|-------|
| `x-pockethook-share` | `1` |
| `x-pockethook-request-id` | a new id for this share |
| `Accept` | `application/json` |
| `origin` (body) | `share` |
| App timeout | 15 s |

It does **not** send `x-pockethook-result-acks` or `x-pockethook-shortcut-claims`.

- **No length limit.** `chatInput` can be far longer than the chat screen's 10,000 characters. Do not reject it for length.
- **Always queue, answer `202`.** Do the work in the background; the reply reaches the person through the pickup.
- A `200` with items within 15 s also works: items with a non-empty `msg` other than `"false"` (and their `url`) show in the chat when the app next opens. Any `202` means "no reply now", whatever its body. A status outside 200 to 299, or no answer in 15 s, shows the share as failed.
- Do not stamp action ids on a reply returned in the share response itself; a reply delivered later through the pickup can carry them.
- A share cannot be stopped.

## Message origin (origin-v1)

When the person did not type or dictate the words, the app adds `origin` to the chat request body (intents and shares included) and to thread posts ([feed-writing-and-visibility.md](feed-writing-and-visibility.md)). Typed and dictated words carry no field.

| Value | The words came from |
|-------|---------------------|
| `button` | A button the person tapped: of a reply, a dashboard, a form or a carousel. |
| `option` | An option of a choice your server asked ([questions.md](questions.md)). |
| `link` | A `pockethook://send` link (also from another app), sent from its confirmation sheet or from the composer it filled, unchanged ([content.md](content.md)). |
| `shortcut` | An App Intent whose words a Shortcut filled in. |
| `share` | The Share Extension. |

- **Absence means typed or dictated.** If the intent's Message is empty and Siri asks the person, the answer carries no `origin`. Words a Shortcut hands to the intent, including an "Ask Each Time" answer, carry `shortcut`.
- **Filled composer.** Words a link or Shortcut put in the composer keep that origin if sent unchanged; once the person replaces them, they are typed.
- **Retries keep their origin.** The app remembers each non-typed origin for 30 days (at most 500 entries); a retry or reconciled request sends the same body.
- **Sent to every server**; advertising `origin-v1` says your server reads it.

| `origin` | Kind | May it answer a waiting choice? |
|----------|------|-------------------------------|
| absent or `null` | typed | Yes. |
| `button`, `option` | tap | Only a choice whose option it repeats. |
| `link`, `shortcut`, `share` | foreign | No. |
| any other value, or a non-string | foreign | No. |

The app sends only the five lowercase values; a stored origin it does not know is sent as `link`. The SDK `readOrigin` matches the five values exactly and returns `"unknown"` otherwise. The Mac Server also reads `typed` and `dictated` as typed, ignoring case and surrounding spaces.

### Safety rule: words the person did not type are never consent

- They **waive no confirmation**: if your server would ask first, it still asks.
- They **approve nothing that is waiting**. Only a `button` or `option` tap repeating one of a choice's options may answer it; `link`, `shortcut` and `share` words answer nothing, even if they repeat an option exactly.
- Keep comparing words as a second line: text matching a button your server showed is still a tap.
- A server that ignores the field loses only this protection.

See [questions.md](questions.md) and [security-for-servers.md](security-for-servers.md).

## Running Shortcuts from replies

Any reply item can ask the app to run an iOS Shortcut. No capability needed. Full item format: [reply-items.md](reply-items.md).

| Field | Type | Description |
|-------|------|-------------|
| `shortcut` | string | The Shortcut's exact name. 1 to 100 characters: letters, digits, spaces, `-` and `_`. Other names are skipped. |
| `data` | object, array, string, number or boolean | Optional. Passed to the Shortcut unchanged. |
| `shortcutActionId` | string | Set only by a server with `shortcut-claims-v1`. See below. |

The Shortcut receives a JSON text input with these keys:

| Key | Description |
|-----|-------------|
| `data` | The item's `data` (`null` when absent). |
| `previousResult` | From the second Shortcut of a reply on: the app's launch record for the Shortcut before it, `{"success": true, "shortcut": "<name>", "launched": true}`, not that Shortcut's own output. Absent for the first one or when the previous one failed. |
| `context` | `server_triggered`. |
| `timestamp` | Launch time, ISO 8601. |
| `app` | `PocketHook`. |

If the serialised input exceeds 1 MB (1,048,576 bytes), the Shortcut gets `{}`.

- Items run in order; a failed Shortcut does not stop the rest.
- After each Shortcut not on the last item, the app waits the person's delay (0.5 to 10 s in 0.5 s steps, default 2 s).
- Each Shortcut has a timeout the person picks: 30 s, 1 min, 2 min or 5 min (default 5 min).
- The same Shortcut name never runs twice at once; a second launch is skipped.
- The person can turn this off (Settings, under Automation, "iOS Shortcuts"); the reply text still shows.
- The app adds a chat notice only when an action with an action id failed or its outcome is unknown.

A button with the `triggerShortcut` action runs a Shortcut by name with no input; see [reply-items.md](reply-items.md).

## POST /shortcuts/claim (shortcut-claims-v1)

A reply can arrive more than once (redelivery, retries, two devices). The app asks permission before running a stamped Shortcut; grant each action once, ever (no expiry), to the first device that asks.

**Method and path:** `POST <server URL>/shortcuts/claim` (appended to the server URL, path included; see [transport-and-auth.md](transport-and-auth.md)).

**Auth:** `Authorization: Bearer <token>`.

**Capability:** `shortcut-claims-v1`. The app never checks this name: it claims whenever an item carries a `shortcutActionId`. It sends `x-pockethook-shortcut-claims: 1` on every chat request, on `GET /health` and on the pickup.

**Request:** `Content-Type: application/json`, at most 2,048 bytes.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `actionId` | string | Yes | The item's `shortcutActionId`: exactly 64 lowercase hexadecimal characters. |
| `claimant` | string (UUID) | Yes | The app install id, created once per installation. Names the installation, not the person. Either letter case. |

**Response:** always `200` for a well-formed claim, with `Cache-Control: no-store`.

| Field | Type | Description |
|-------|------|-------------|
| `granted` | boolean | `true` only for the first claim of this action by this owner. `false` for every later claim (same claimant included) and for an id that is unknown or belongs to another owner, without saying which. |

**Errors:**

| Status | When |
|--------|------|
| `400` | Body not JSON or too large, `actionId` not 64 lowercase hex characters, or `claimant` not a UUID. |
| `401` | Missing or wrong token. |
| `5xx` | Your store failed. Answer anything but `200`: the app then leaves the Shortcut alone. |

A refusal is always `200 {"granted": false}`.

**Example:**

```bash
curl -s https://home.example.com/pockethook/shortcuts/claim \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"actionId":"9f2c4e1a7b3d5f6081a2b3c4d5e6f708192a3b4c5d6e7f8091a2b3c4d5e6f7a8","claimant":"6B29FC40-CA47-1067-B31D-00DD010662DA"}'
# => {"granted":true}   (the same call again: {"granted":false})
```

### What the app does with the answer

The app claims once, 10 s timeout, right before launch, and never retries.

| Answer | The app |
|--------|---------|
| `200 {"granted": true}` | Runs the Shortcut. |
| `200 {"granted": false}` | Does not run it or ask again. The reply text still shows; no chat notice. |
| Any other status, unreadable body, no answer in 10 s, or an `actionId` that is not 64 lowercase hex | Does not run it or retry. Adds a chat notice naming the Shortcut: "Shortcut authorization could not be confirmed. It has not been launched here or retried automatically." |
| Granted, but the launch fails, times out or has an unknown outcome | Adds a chat notice naming the Shortcut with the reason, for example "The shortcut outcome could not be verified. It will not be repeated automatically." |

### Issuing action ids

- Serve `POST /shortcuts/claim` before emitting any `shortcutActionId`; otherwise the claim fails and the Shortcut never runs.
- Stamp ids only when the request carried `x-pockethook-shortcut-claims: 1`. A client without it (the Share Extension, an older app) runs whatever Shortcut it is handed; strip `shortcut` and `data` yourself if you would rather it did not.
- The same item gets the same id every time it goes out. For a delivery item, derive it from the owner, the delivery id and the item's `messageId`. A plain reply sent once can get a fresh id.
- Replace any `shortcutActionId` already on an item; only ids your server issued go out.
- Store the action unclaimed when issued and never overwrite an existing record.
- When pruning, never remove an action whose delivery you still keep.

SDK helpers (`protectShortcuts`, `parseShortcutClaim`, `claimShortcut`, `claimResponse`, `pruneShortcutActions`) are in [sdk/deliveries-questions-and-shortcuts.md](../sdk/deliveries-questions-and-shortcuts.md).

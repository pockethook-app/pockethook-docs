---
title: Which protocol capabilities the Mac Server offers
audience: server implementer, Mac Server owner
applies_to: Mac Server beta 0.1.x; iPhone app 2.0; SDK 0.5.0 where the SDK is compared
status: stable
---

# Which protocol capabilities the Mac Server offers

The Mac Server lists its capabilities in the `X-PocketHook-Capabilities` header of `GET /health`, and the app shows only what is listed. Most are always advertised; a few follow owner settings or safe mode. How the header works is in [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md).

## Always advertised

| Capability | What it gives the app | Defined in |
|---|---|---|
| `intent-jobs-v1` | Siri and Shortcuts requests are kept and answered later. | [protocol/siri-shortcuts-share-and-origin.md](../protocol/siri-shortcuts-share-and-origin.md) |
| `shortcut-claims-v1` | Shortcuts with an action id are claimed once. | [protocol/siri-shortcuts-share-and-origin.md](../protocol/siri-shortcuts-share-and-origin.md) |
| `origin-v1` | The server reads whether words were typed, tapped, from a link, a shortcut or a share. | [protocol/siri-shortcuts-share-and-origin.md](../protocol/siri-shortcuts-share-and-origin.md) |
| `result-acks-v1` | Deliveries with ids and receipts. | [protocol/deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md) |
| `uploads-v1`, `multi-attachments-v1`, `video-v1` | Attachments, several files per message, videos, and upload limits in `/health`. | [protocol/attachments.md](../protocol/attachments.md) |
| `questions-v1`, `questions-text-v1`, `questions-lookup-v1` | Questions with buttons, free-text answers, and fetching one question by id. | [protocol/questions.md](../protocol/questions.md) |
| `status-v1` | The JSON status of `/health` (`ok`, `attention`, `safe_mode`). | [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md) |
| `relocate-v1` | A paired device can be moved to another address of the same Mac. | [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md) |
| `mentions-v1`, `avatars-v1`, `people-avatars-v1`, `chat-links-v1` | Mentions, pictures of assistants and people, and fetching what a reply carried from another device. | [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md) |
| `chat-voice-v1` | Voice mode in the chat. | [protocol/attachments.md](../protocol/attachments.md#voice-mode-chat-voice-v1) |
| `chat-duplex-v1` | Calls from the app. | [protocol/calls.md](../protocol/calls.md) |

It also always advertises `duplex-approval-lock-v1`, which the app does not read (it uses a [first-party key of the call offer](../protocol/calls.md#offer-keys-that-are-first-party)), and, from beta 0.1.187, `dashboard-integrity-v1`, which says it checks its dashboard pages for changes made outside PocketHook ([Dashboards](dashboards.md#private-web-internet-and-workspace)), and, while it has its end-to-end identity, `e2e-v1`; the app reads neither (it checks the identity pinned from the pairing QR). Other servers should not advertise them.

Two of these answer per person:

- **Voice mode in the chat (`chat-voice-v1`).** `GET /chat/voice` answers `{"available": true, "reason": "ready"}`, or `{"available": false, "reason": ...}` with: `forbidden` when the person's page has «Allow this user to receive voice replies» off, `disabled` when the assistant's Voice page has «Reply with audio in chat» off, `unconfigured` when the chosen cloud voice has no voice or key set, and `unavailable` while the server is in safe mode.
- **Calls (`chat-duplex-v1`).** The call offer at `GET /chat/duplex` is `available: true` (reason `ready`) only when the assistant's Voice page has «Calls» on with a working «Call engine», the person may call, and the server is not in safe mode. With «Calls» on but saved settings that cannot hold a call, the reason is `invalid_settings`; otherwise `disabled_or_unavailable`. Setup: [voice-mail-and-threads.md](voice-mail-and-threads.md).

## Advertised depending on settings

| Capabilities | Setting that controls them (Mac app) | Default | When the capability is withdrawn |
|---|---|---|---|
| `chat-requests-v1`, `chat-activity-v1`, `after-yes-activity-v1` | Network › Server › «Messages that are never lost», and not in safe mode | On | The server ignores the app's request id and answers each chat message directly. `POST /chat/activity` answers `404`. |
| `events-v1`, `identity-events-v1` | Network › Server › «Live updates» | On | `GET /events` answers `404`. The app polls instead. |
| `feed-v1`, `feed-visibility-v1`, `feed-visibility-v2` | Threads and messages › «Feed of threads» › «Threads in the app» | On | Every `/feed` route answers `404` with the code `FEED_DISABLED`. Nothing is deleted. |
| `direct-v1`, `direct-clear-v1` | Threads and messages › «Messages between people» › «Messages in the app» | Off | Every `/direct` route answers `404` with the code `DIRECT_DISABLED`. Nothing is deleted. |

- **Safe mode** (Maintenance › Keep running › «Safe mode», switch «Pause tasks after repeated unexpected stops»): work waits for «Resume all», `/health` status is `safe_mode`, the three durable-request capabilities are withdrawn, and chat voice and calls are unavailable. The feed stays advertised; a thread's turn waits. See [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md).
- Other feed settings, and «Who can write to whom» under «Messages between people», change what the routes allow, not the capabilities; see [voice-mail-and-threads.md](voice-mail-and-threads.md).
- The app caches `/health`, so a changed setting can take some minutes to show on the iPhone.
- Network settings: [networking-and-remote-access.md](networking-and-remote-access.md).

## First-party features

The Mac Server also advertises names for features only it and the iPhone app use: the end-to-end encrypted connection, native push and incoming calls through PocketHook's relay, new connections without a QR, people without an assistant, settings and server pages opened from the app, and clearing a chat with a saved summary. The encrypted connection and native push are advertised while the server has its end-to-end identity, with data protection on or off; clearing a chat is withdrawn in safe mode. These names are not part of the public contract and a server of your own must not advertise them. See [protocol/first-party-features.md](../protocol/first-party-features.md).

## Defaults that differ from the SDK

Both choices are valid; the app works with either.

| Value | Mac Server | SDK 0.5.0 |
|---|---|---|
| Lifetime of a pairing QR shown on the Mac | 5 minutes; 24 hours with «Valid 24 h (to send it)» | `createPairingCode()`: 10 minutes unless you pass `ttlMs` (at most 30 days) |
| Lifetime of a QR the app asks for with `POST /app-pairing/code` (another device of the same person) | 5 minutes | Your server's choice, through the same `ttlMs` |
| Largest request body, other than uploads | 262,144 bytes (256 KiB) for every route of the API listener. A larger body is answered `413` with the error envelope, `{"error":{"code":"TOO_LARGE","message":"Request exceeds 256 KB."}}`, and is not processed. | No overall limit: each SDK parser reads at most its own small size (for example 4,096 bytes for a pairing redeem), and the limit on the whole HTTP body is your server's to set. |
| Largest upload | Its own limits, sent to the app in the `uploads` object of `/health` | Its own limits, sent the same way |

QR codes for owners: [setup-and-pairing.md](setup-and-pairing.md); wire format: [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md).

## See also

- [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md): the header, the capability table and `GET /health`.
- [quickstart/conformance-checklist.md](../quickstart/conformance-checklist.md): what a server of your own must answer for each capability.
- [sdk/operations-and-known-deviations.md](../sdk/operations-and-known-deviations.md): where the SDK and the Mac Server behave differently in operation.

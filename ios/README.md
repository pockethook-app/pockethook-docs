---
title: "PocketHook for iPhone"
audience: iPhone user, AI agent
applies_to: iPhone app 2.0
status: stable
---

# PocketHook for iPhone

PocketHook is the iPhone app for the server you run. It talks over HTTPS to the servers you add and shows what they send back. A server can be the PocketHook Mac Server, a server built with the PocketHook SDK, or any HTTPS endpoint that speaks the [public protocol](../protocol/overview.md).

- Each server you add is a separate connection with its own chat; you can add several and switch between them.
- The app reads each server's capabilities from `GET <server URL>/health` and hides any feature whose capability is not listed. A 404 or 405 from `/health` counts as no capabilities.
- Only HTTPS addresses are accepted; `http://` is refused. See [quickstart/https-for-your-server.md](../quickstart/https-for-your-server.md).
- Tokens are stored in the iOS Keychain on the device.

## Requirements

| Device | Requirement |
|--------|-------------|
| iPhone | iOS 26 or later |
| iPad | iPadOS 26 or later |
| Mac | A Mac with Apple silicon, running the iPad app |
| Apple Watch | watchOS 26 or later, with the companion app (see [ios/watch-icloud-and-appearance.md](watch-icloud-and-appearance.md)) |
| Server | At least one server reachable from the device over HTTPS, with a certificate the device trusts |

Settings › About shows «App Version», «Build» and «iOS Version».

## Free and Pro

Chat and Settings are free. The Feed, Phone, Dashboard and Links tabs come with PocketHook Pro; without Pro they are hidden. What each tab needs is in [ios/pro-and-tabs.md](pro-and-tabs.md).

## Getting started

### First launch

1. **Welcome.** Tap «Get Started».
2. **Connect Your Server.** Add a server by QR code or by hand. «Skip for now» goes to the last step; you can add a server later from Settings.
3. **You're All Set!** Tap «Start Chatting».

### Add a server by QR code

For servers that show a pairing QR code: the Mac Server ([mac-server/setup-and-pairing.md](../mac-server/setup-and-pairing.md)) or any server implementing [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md).

1. Tap «Add server or scan QR» (later, the «Add server» sheet in Settings; see [ios/servers-and-settings.md](servers-and-settings.md)).
2. Tap «Scan QR», or «Import QR image» to read the code from a picture.
3. Check the address shown, then tap «Connect to this server». The server sends back the name, address and token; you do not type a token.
4. Choose «Sync this server with iCloud», then tap «Add».
5. Back on Connect Your Server, tap «Skip for now» to finish.

A code works once and only for a short time; if it has expired or been used, create a new one on the server. Without camera access, allow it in iOS Settings or use «Import QR image».

### Add a server by hand

For servers without a pairing QR code, such as [quickstart/minimal-server.md](../quickstart/minimal-server.md).

| Field | What to enter |
|-------|---------------|
| Server URL | The full HTTPS address that receives chat messages, for example `https://home.example.com/chat`. It must start with `https://`. |
| Authentication Token | The token your server expects in `Authorization: Bearer <token>`. At least 8 characters. |

Tap «Connect». The «Add server» sheet has the same fields plus «Name», the name shown for this connection.

### Test the connection

«Connect» sends the chat message `ping` to the server URL with your token; any normal chat reply passes. (A connection with a health check URL set is tested against that URL instead; see [ios/servers-and-settings.md](servers-and-settings.md).)

Success shows «Connection successful» with the response time in milliseconds. Failure shows «Connection failed» or a more specific reason and stays on the step. See [protocol/chat-request.md](../protocol/chat-request.md), [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md) and [ios/troubleshooting.md](troubleshooting.md).

## What your server must support for each feature

The app reads the `X-PocketHook-Capabilities` header of `GET /health`. If a server stops listing a capability, its feature disappears for that server. The full list of names is in [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md).

| What you see in the app | Capability | Protocol page |
|-------------------------|------------|---------------|
| Chat: send a message and read the reply | none (any server that answers `POST <server URL>`) | [protocol/chat-request.md](../protocol/chat-request.md), [protocol/reply-items.md](../protocol/reply-items.md) |
| Server status lines above the chat input, and the status in the server list | `status-v1` | [protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md) |
| The server's own name and picture | `avatars-v1` | [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md) |
| A new name or picture shows at once | `identity-events-v1` | [protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md) |
| Messages are never lost or sent twice when the connection drops | `chat-requests-v1` | [protocol/deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md) |
| Siri and Shortcuts requests answered later, in the chat | `intent-jobs-v1` | [protocol/siri-shortcuts-share-and-origin.md](../protocol/siri-shortcuts-share-and-origin.md) |
| What the server is doing, shown while you wait | `chat-activity-v1` | [protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md) |
| Activity after you answer "yes" to a question | `after-yes-activity-v1` | [protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md) |
| New replies arrive without reopening the app | `events-v1` | [protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md) |
| Questions answered with buttons, each tied to its own question | `questions-v1` | [protocol/questions.md](../protocol/questions.md) |
| Answer a question by typing | `questions-text-v1` | [protocol/questions.md](../protocol/questions.md) |
| A question opened from a notification is fetched by its id | `questions-lookup-v1` | [protocol/questions.md](../protocol/questions.md) |
| Several files in one message | `uploads-v1` (or `intent-jobs-v1`), with limits from `multi-attachments-v1` | [protocol/attachments.md](../protocol/attachments.md) |
| Videos as attachments | `video-v1` | [protocol/attachments.md](../protocol/attachments.md) |
| Voice mode in the chat options | `chat-voice-v1` | [protocol/attachments.md](../protocol/attachments.md#voice-mode-chat-voice-v1) |
| What a reply carried shows on your other devices too | `chat-links-v1` | [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md) |
| Mentioning people with @ | `mentions-v1` | [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md) |
| Pictures of people | `people-avatars-v1` | [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md) |
| Feed tab with threads (Pro) | `feed-v1` | [protocol/feed-reading.md](../protocol/feed-reading.md) |
| Private and open threads | `feed-visibility-v1`, `feed-visibility-v2` | [protocol/feed-writing-and-visibility.md](../protocol/feed-writing-and-visibility.md) |
| Direct messages with people of the server | `direct-v1` | [protocol/direct-messages.md](../protocol/direct-messages.md) |
| Clear a direct conversation for yourself | `direct-clear-v1` | [protocol/direct-messages.md](../protocol/direct-messages.md) |
| Phone tab and calls (Pro) | `chat-duplex-v1` | [protocol/calls.md](../protocol/calls.md) |
| Move a paired device to another address of the same server | `relocate-v1` | [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md) |
| Dashboard tab (Pro) | none: an HTTPS page address set for the server | [protocol/dashboard-tab-page.md](../protocol/dashboard-tab-page.md) |

Some features work only with the PocketHook Mac Server (server-side settings, push notifications and incoming calls, end-to-end protection, connections offered without a QR code); see [protocol/first-party-features.md](../protocol/first-party-features.md).

## Pages about the iPhone app

| Page | What it covers |
|------|----------------|
| [ios/servers-and-settings.md](servers-and-settings.md) | Adding, editing, moving, removing and switching servers; every setting |
| [ios/chat-and-attachments.md](chat-and-attachments.md) | The chat, the composer, attachments, dictation, mentions and chat options |
| [ios/pro-and-tabs.md](pro-and-tabs.md) | The tabs, what Pro adds and what each Pro tab needs |
| [ios/feed-people-and-calls.md](feed-people-and-calls.md) | The Feed, people, direct messages and voice calls |
| [ios/dashboard-and-links.md](dashboard-and-links.md) | The Dashboard and Links tabs |
| [ios/notifications-siri-and-shortcuts.md](notifications-siri-and-shortcuts.md) | Notifications, questions from notifications, Siri, Shortcuts and the Share extension |
| [ios/watch-icloud-and-appearance.md](watch-icloud-and-appearance.md) | The Apple Watch app, iCloud sync, appearance, iPad and Mac layouts, languages |
| [ios/privacy-and-permissions.md](privacy-and-permissions.md) | What the app stores, what it sends and the permissions it asks for |
| [ios/troubleshooting.md](troubleshooting.md) | Connection problems and features that do not appear |

Terms are defined in [reference/glossary.md](../reference/glossary.md).

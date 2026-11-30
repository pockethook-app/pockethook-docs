---
title: Servers and settings
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Servers and settings

PocketHook connects to servers you run; save as many as you like at no cost. The wire side is in the [protocol pages](../protocol/overview.md); terms are in the [glossary](../reference/glossary.md).

## Manage servers

Open **Settings › Servers › Manage servers**. **On this device** lists saved servers with the one in use checked, its sync state and [status](#per-server-settings). **Available in iCloud** lists servers from your other devices; tap one to use it, or **Refresh iCloud**.

| Action | How |
|--------|-----|
| Switch | Tap the server's name at the top of the chat, or press and hold a server, **Use this server**. |
| Rename | Swipe left or press and hold, **Rename**. Up to 80 characters, this iPhone only. |
| Remove | Swipe left or press and hold, **Remove** (only with more than one server). Clears its credentials on this iPhone; nothing is deleted on the server or in iCloud, and shortcuts pointing to it stop working here. |

## Add a server

**With a QR code**: tap **Add server**, then **Scan QR**, **Choose QR from Photos** or **Import QR from Files**, check the address and tap **Connect to this server**. Each QR works once, for a time the server sets (five minutes on the [Mac Server](../mac-server/setup-and-pairing.md)). The server is saved with its name, token and addresses, health check and background tasks on. Cancelling after the code was accepted spends it. Error messages are in [troubleshooting](troubleshooting.md); the exchange is in [pairing and setup](../protocol/pairing-and-setup.md).

**By hand**: fill in the fields and tap **Add**. Health check and background tasks start off; no end-to-end encryption and no moving by QR ([manual setup](../protocol/pairing-and-setup.md#manual-setup)).

| Field | Rule |
|-------|------|
| Name | Required, up to 80 characters. |
| Server URL | Required, `https://` with a host name. A path is allowed; chat messages go to it exactly as typed. |
| Authentication Token | Required, 8 to 2,048 characters, no spaces or control characters ([token rules](../protocol/transport-and-auth.md#token-rules-in-the-app)). Kept in the iOS Keychain. |

**Sync this server with iCloud** syncs its name, icon, settings and delivered messages; the token goes through iCloud Keychain ([iCloud](watch-icloud-and-appearance.md)).

## Move a server to a new address

For servers with `relocate-v1`; token, chats and settings stay ([exchange](../protocol/pairing-and-setup.md#moving-to-a-new-address-relocate-v1)).

1. Make the move QR on the server ([Mac Server](../mac-server/networking-and-remote-access.md)).
2. Tap **Move a server to a new address** and scan, choose or import it.
3. Tap **Move**. The address is saved only once the new one answers.

If it is not reachable yet, **Finish moving …** retries and **Discard this move** drops it. A server paired with end-to-end encryption can change address only this way.

## Encrypted connections

Servers such as the Mac Server pair with end-to-end encryption; the app then uses that address only encrypted and checks its identity ([first-party features](../protocol/first-party-features.md)). A lock next to the name at the top of the chat shows it.

| Case | What to do |
|------|------------|
| Encrypted QR for an address saved without encryption | **Protect existing connection** keeps chats, credentials and settings. |
| QR with a different identity | Verify on the server, turn on **I verified the new identity on the Mac Server**. |
| No identity, for an address with one | Refused. If you replaced the server yourself: **Forget the encrypted identity of this address…**, **Forget identity**. |
| The Mac Server's data protection was turned on or off | Nothing to do: the iPhone stays paired with the same identity. |

## Per-server settings

Tap a server in Manage servers. Changes save after about two seconds; **Server URL** and **Authentication Token** wait for **Save and Test Connection** or **Done**. **Server icon**, **Styles** and iCloud: [Apple Watch, iCloud and appearance](watch-icloud-and-appearance.md).

| Setting | Default | Notes |
|---------|---------|-------|
| Server URL | From QR or typed | `https://`; locked when encrypted. |
| Authentication Token | From QR or typed | 8 to 2,048 characters, no spaces. |
| Test Connection | | Health check URL if on, otherwise sends `ping`. |
| Health Check | On by QR, off by hand | URL: `https://`, plain `GET`, expects `true` ([format](../protocol/transport-and-auth.md#get-plain-health-check-url)). |
| Background Tasks | On by QR, off by hand | Needs notification permission. |
| Polling URL | From QR or empty | `https://`. |
| Check Interval | 15 minutes | 5, 15, 30 minutes, 1 or 2 hours; iOS sets the real timing ([cadence](../protocol/deliveries-and-durable-requests.md#app-polling-cadence)). |
| Fetch Message | `fetchPendingTasks` | Sent to pick up waiting items. |
| Messages that are never lost | On, this iPhone only | With `chat-requests-v1` ([durable requests](../protocol/deliveries-and-durable-requests.md#durable-requests-chat-requests-v1)). |
| Request Timeout | 60 s | 1 to 600 s, step 5 s ([waits](../protocol/deliveries-and-durable-requests.md#waits-and-timeouts)). |
| Resource Timeout | 60 s | 30 to 600 s, step 10 s. |

**Server status** appears for servers with `status-v1` ([status](../protocol/capabilities-and-health.md#server-status-status-v1)), checked at most every 15 minutes. **Voice conversation destination** chooses where a call's conversation goes: **Server default**, **Chat**, **New thread for each call** or **Call only · summarized memory** ([calls](feed-people-and-calls.md)).

## The Settings screen

| Section | Settings | Default | See |
|---------|----------|---------|-----|
| PocketHook Pro | Plan status | | [Pro and tabs](pro-and-tabs.md) |
| People | **Messages** | | [Feed, people and calls](feed-people-and-calls.md) |
| Automation | **iOS Shortcuts** | On | [Shortcuts](notifications-siri-and-shortcuts.md) |
| | **Delay Between Shortcuts**: 0.5 to 10 s, step 0.5 s | 2.0 s | |
| | **Shortcut Timeout**: 30s, 1, 2 or 5 min | 5 min | |
| | **Allow links to send messages**, **Auto-Open URLs** | Off, this iPhone only | [Dashboard and links](dashboard-and-links.md) |
| Questions from your servers | **Require unlock to approve**, **Approve with Siri while locked** | Off | [Siri](notifications-siri-and-shortcuts.md) |
| Push notifications | **Native push notifications** | Off | [Notifications](notifications-siri-and-shortcuts.md) |
| Photos | **Photo links** | Off, this iPhone only | [Chat](chat-and-attachments.md) |
| Web Content in Replies | **Load web images in HTML replies** | Off, this iPhone only | [Privacy](privacy-and-permissions.md) |
| Navigation | **Show tab labels** | On | [Pro and tabs](pro-and-tabs.md) |
| Language | **App Language**, **Dictation Language**: 39 languages | System; dictation: first preferred language | English, Spanish and German complete |
| Data Management | **Message Limit**: 500 for the server in use, oldest deleted | 500 | [Chat](chat-and-attachments.md) |
| Watched Videos | **Keep Up To** 250 MB, 500 MB, 1 GB or 2 GB | 500 MB, this iPhone only | [Chat](chat-and-attachments.md) |
| About | **App Version**, **Build**, **iOS Version** | | |

The shortcut and language settings are saved with the server in use when you open Settings.

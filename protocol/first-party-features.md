---
title: Features only the iPhone app and the Mac Server use together
audience: server implementer, AI agent, Mac Server owner
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; not covered by SDK 0.5.0
status: stable
---

# Features only the iPhone app and the Mac Server use together

Some iPhone app features work only with the Mac Server, because they rely on mechanisms PocketHook runs itself: an end-to-end encrypted connection, native push and incoming calls through PocketHook's relay, and a few Mac Server pages and conversations. They are not part of the public contract: their wire formats are undocumented, can change without notice, and the SDK does not implement them. A third-party server must not advertise their capability names, or the app would try mechanisms your server cannot provide. This page says what each feature does for the person and what a third-party server gets instead. Everything any server can implement starts at [overview.md](overview.md).

## Capability names to leave out

The app recognises these names, and only the Mac Server serves them. Do not list them in `capabilities` of your `GET /health` answer. How capabilities work in general is in [capabilities-and-health.md](capabilities-and-health.md).

| Name | Feature on this page |
|---|---|
| `push-v1` | [Native push notifications](#native-push-notifications) and [incoming calls](#incoming-calls) |
| `connection-offers-v1` | [New connections without a QR](#new-connections-without-a-qr) |
| `no-assistant-v1` | [People-only connections](#people-only-connections) |
| `conversation-groups-v1` | [Conversation groups](#conversation-groups) |
| `assistant-settings-v1` | [Server settings page](#server-settings-page) |
| `chat-closing-v1` | Clearing a chat with a saved summary; its status is described in [live-events-and-activity.md](live-events-and-activity.md) |

The Mac Server also advertises `duplex-approval-lock-v1`, `duplex-audio-state-v1`, `dashboard-integrity-v1` and, while it has its end-to-end identity, `e2e-v1`. The app reads none of them: it checks the identity pinned from the QR, and audio state is part of the public call offer ([call extensions](#call-extensions)). Leave them out too.

The [server pages shown inside the app](#server-pages-inside-the-app) have no capability name in `/health`.

## End-to-end encrypted connection

When a person pairs with a Mac Server by scanning its QR code, the connection between the app and that Mac is end-to-end encrypted; the QR carries a fingerprint the app checks. From then on:

- The app knows the Mac's identity. Every request and answer on that connection is encrypted on top of HTTPS, so a proxy, tunnel or certificate in between cannot read or change it.
- The app never falls back to plain HTTPS for that address, not even offline. The saved identity survives a new token.
- A `GET /health` answer with a `4xx` other than `404`, `405`, `408` and `429` keeps the capabilities the app knew for that connection; on a connection without end-to-end encryption it clears them ([capabilities-and-health.md](capabilities-and-health.md#how-the-app-asks)). `404` and `405` clear them on both.
- If the Mac answers with a different identity, the app refuses it: "The server identity differs from the saved QR. Verify the Mac Server before pairing again."
- The chat shows a small lock with the text "App–Mac connection encrypted" only when every route the app may use for that conversation is encrypted. When one route is not, the lock is not shown.

The key exchange is hybrid post-quantum (ML-KEM-768 together with X25519) and the content is sealed with AES-256-GCM; the algorithms are named in [reference/cryptography.md](../reference/cryptography.md).

What it does not protect: it covers the hop between the iPhone app and the Mac. It is not encryption between people, and it does not cover the model providers or other services the Mac Server uses on its side.

Several features on this page need this connection: native push, incoming calls and the server pages shown inside the app. A connection set up by hand, and any third-party server, uses ordinary HTTPS with a bearer token, described in [transport-and-auth.md](transport-and-auth.md). The QR field that carries the fingerprint is listed in [pairing-and-setup.md](pairing-and-setup.md); third-party servers leave it out.

## Native push notifications

The app can get native notifications from a Mac Server while it is closed. The relay that delivers them works like a doorbell: it does not receive or store conversation content. When the person chose to see sender names or previews, the app fetches those details straight from the Mac over the encrypted connection.

Native push is offered only when all of these hold:

- The connection is end-to-end encrypted ([end-to-end encrypted connection](#end-to-end-encrypted-connection)).
- The Mac Server owner turned on Network › Push notifications › "Allow native push notifications". It is off by default.
- The person turns it on in the app, per server, under "Push notifications" › "Native push notifications", and accepts the consent message "Enable PocketHook push notifications?".

Without these, the app shows "Enable push in your Mac Server and protect this connection first."

In the app the person also picks "Notification details": "Generic notice" (the default), "Sender name" or "Message preview". A notification that was already read, or is old, still opens the thread or conversation it is about, with its generic text; reading a thread or a conversation withdraws the notifications already delivered for it. If the Mac Server tells the app, over the encrypted connection, that it no longer knows this iPhone's registration (after its data protection changed), the app registers again with a new secret and the same choices; nothing is asked of the person. Turning push off on the iPhone removes the device from the Mac and the relay; if the Mac cannot be reached, the app retries the removal when it is connected again. What the relay receives and keeps is listed in the app's [privacy policy](https://pockethook.app/privacy/); for the person's side see [ios/notifications-siri-and-shortcuts.md](../ios/notifications-siri-and-shortcuts.md), and for the owner's side see [mac-server/networking-and-remote-access.md](../mac-server/networking-and-remote-access.md).

## Incoming calls

A Mac Server can ring the iPhone: the call appears on the iPhone's own call screen, and voice starts only after the person answers, over the encrypted connection. The ring itself carries no content.

Incoming calls need native push to be set up for that server, and the person must turn on "Allow voice invitations" in the same section. It is off by default. Calls are part of PocketHook Pro: without Pro the app tells the Mac Server not to ring this iPhone, and keeps the person's choice for when Pro is back. Which tabs and features need Pro is in [ios/pro-and-tabs.md](../ios/pro-and-tabs.md). The app asks iOS not to add these calls to the Phone app's call history.

On the Mac, the owner can test both under Network › Push notifications with "Send test notification" and "Test incoming call".

Calls the person places from the app to a server are not first-party: any server can offer them, see [calls.md](calls.md).

## New connections without a QR

A Mac Server can hand an iPhone a new connection for the same person, for example the chat with a second assistant on the same Mac, without a new QR. The app adds it in the background, without a prompt and without changing the chat on screen.

The app takes such an offer only when it comes from the same server address as the connection that received it, and with exactly the same server identity that connection already trusts. If it does not take an offer (another chat on this iPhone already took it, it could not be trusted, or three tries failed), it tells the Mac Server, which then offers a QR in the person's chat instead.

This is the one case in which a pairing redeem carries the device's existing token; see [transport-and-auth.md](transport-and-auth.md).

## People-only connections

A person can be paired with a Mac Server only for messages with other people and the Feed, with no chat of their own on that server. The app saves this connection like any other but does not list it among the chats.

The Mac Server marks such a pairing with `noAssistant: true` in its redeem answer. Other servers leave the field out: the app reads it in any server's redeem answer, without checking a capability.

When the Mac Server later gives that person an assistant, the same connection is reused: the first message arrives through normal polling and the chat appears by itself, with no new QR. The app checks for this when it returns to the foreground.

Direct messages and the Feed themselves are public: see [direct-messages.md](direct-messages.md), [feed-reading.md](feed-reading.md) and [feed-writing-and-visibility.md](feed-writing-and-visibility.md).

## Conversation groups

On a Mac Server, the person can start group conversations with several people. Groups appear in the list of chats next to the server's chats and the people the person writes to. They are built on the same durable threads as the Feed, but they work even when the person has not turned on the Feed tab, and the person's notification preference for the Feed also covers groups.

When no server offers groups, the app says "Your server does not offer conversation groups yet."

## Server settings page

For a Mac Server assistant, the app can open that assistant's settings page on the Mac ("Settings on the server"). The page opens in a separate browser view inside the app, signed in with a one-use login the Mac issues for that request, so the person does not type a password and the Dashboard tab is not touched. The app accepts only a login on the same server; it never opens another site this way.

What the owner can change: [mac-server/managing-by-chat.md](../mac-server/managing-by-chat.md), [mac-server/people-assistants-and-profiles.md](../mac-server/people-assistants-and-profiles.md).

## Server pages inside the app

Over the encrypted connection, the app shows some of the Mac Server's own web pages inside the app, so they stay encrypted end to end and private pages work without a separate sign-in:

- The Mac Server's panel pages, such as the [server settings page](#server-settings-page).
- Each assistant's dashboard web, shown in the Dashboard tab.
- Web pages that the Mac Server shares from its programming machines. When their session expires, the app signs in again and returns to the same page.

Each kind of page keeps its own sign-in; one page cannot use another's. Any server can show a page in the Dashboard tab over ordinary HTTPS, described in [dashboard-tab-page.md](dashboard-tab-page.md). The Mac Server's side is in [mac-server/dashboards.md](../mac-server/dashboards.md).

## Feed item fields

The Mac Server marks feed items it posts with `itemPost` (a title and an image, drawn before the text) and the task of a feed subscription with `subscription: true` (shown as «Subscription»). Both are first-party in app 2.0; other servers leave them out.

## Protected pictures and resources in replies

A Mac Server can send HTML replies and photo comparisons whose pictures, fonts and media come from other websites. The app never fetches those directly: it asks the Mac, which fetches them and sends them back. The websites never learn the iPhone's address or when the person read the reply. An older app that does not understand this shows the plain fallback text the reply carries.

This has no capability name. How any server's HTML replies load images is in [content.md](content.md); comparisons are in [components-dashboard.md](components-dashboard.md).

## Call extensions

Two extensions to calls placed from the app exist:

- **Approval lock (first-party).** During a call the app tells the Mac Server whether the iPhone is locked and what the person allowed in Settings › "Questions from your servers". A spoken "yes" on a locked iPhone then approves a protected question only under the same rule Siri follows: only when "Approve with Siri while locked" is on, and never while the stricter "Require unlock to approve" is on. Both are off by default. A spoken "no" always works. Only the Mac Server asks for this.
- **Audio state (public).** The app can tell a server whether it is playing the server's audio and whether the person seems to be speaking. This is part of the public call offer in SDK 0.5.0, described in [calls.md](calls.md); no separate capability name is needed.

## What third-party servers get instead

A server you build gets the same delivery guarantees by other means:

- **Background checks.** With any server, the app looks for waiting results during iOS background refresh and raises a local notification. No timing is promised: with the app closed, a notice can take minutes or longer. See [deliveries-and-durable-requests.md](deliveries-and-durable-requests.md).
- **Live notices and polling.** While the app is open it holds a live-notice stream (`events-v1`) and polls, so updates arrive quickly. See [live-events-and-activity.md](live-events-and-activity.md).
- **Transport.** HTTPS with a certificate iOS trusts and a bearer token. See [transport-and-auth.md](transport-and-auth.md) and [quickstart/https-for-your-server.md](../quickstart/https-for-your-server.md).
- **Calls.** Calls the person places from the app, with audio state. See [calls.md](calls.md).
- **New connections.** A pairing QR or link per connection. See [pairing-and-setup.md](pairing-and-setup.md).

Security advice: [security-for-servers.md](security-for-servers.md). Checks before release: the [conformance checklist](../quickstart/conformance-checklist.md).

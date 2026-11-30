---
title: "Notifications, questions, Siri and Shortcuts"
audience: iPhone user, AI agent
applies_to: iPhone app 2.0
status: stable
---

# Notifications, questions, Siri and Shortcuts

## Summary

Notices come from background checks (any server) or native push (Mac Server, encrypted connection). This page also covers answering questions, Shortcuts, Siri, controls and `pockethook://` links.

## Background checks

Turn on **Background Tasks** per server and set its `https://` **Polling URL** ([per-server settings](servers-and-settings.md#per-server-settings)). iOS decides the timing. Each check posts one notice per new waiting result, clears answered questions, checks the Feed and messages, and updates a paired Apple Watch. A plain `true` poll answer gives one "Pending Tasks" notice. Wire format: [deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md).

## Native push (Mac Server only)

Off by default, per server; needs an end-to-end encrypted connection and a server offering push, which your own server cannot ([first-party-features.md](../protocol/first-party-features.md#native-push-notifications)).

1. **Settings** > **Push notifications** > turn on **Native push notifications**, then tap **Enable**.
2. If it stays at "Activating push notifications…", tap **Retry activation**.
3. Choose **Notification details** and optionally **Allow voice invitations**, then tap **Save notification preferences**.

**Notification details**: Generic notice (default), Sender name, or Message preview. Turning push off revokes it at once. A notification you already read, or an old one, still opens its thread or conversation; reading a thread or a conversation removes its delivered notifications.

A Mac Server whose data protection is turned off on the Mac sends one notice to its administrators' iPhones with notifications on. Nothing changes on the iPhone; if you did not expect it, look at the Mac. Relay: [privacy](privacy-and-permissions.md#the-push-relay-for-mac-server-push); calls: [incoming calls](feed-people-and-calls.md#incoming-calls-mac-server-only).

## Questions: Yes, No and Reply

Servers with `questions-v1` can ask and wait ([questions.md](../protocol/questions.md)).

Notices show **No**, **Yes**, **Reply** (or, for `choice`, **Reply** and up to three options). **Reply** answers if the server has `questions-text-v1`; otherwise it is sent as a chat message.

| Setting | Default | Effect |
|---------|---------|--------|
| Require unlock to approve | Off | Yes and Reply on protected questions need an unlocked iPhone (so do some Siri Feed actions). Off: anyone holding your iPhone or watch can approve. |
| Approve with Siri while locked | Off | Lets Siri and Shortcuts approve protected questions while locked. Unavailable while the first is on. |

Protected kinds: `approval`, `command`, `confirmation`, `repeat` (and, for Siri, no kind). While locked, Siri cannot approve one by sending words to the chat or thread where it waits, either.

## Feed and message notifications

From background checks only. **Settings > Feed > Feed notifications**:

| Level | Notifies for |
|-------|--------------|
| Mentions and replies (default) | Questions for you, server replies to you, mentions, threads you were added to |
| All | Also any other post by a person, or by the server in a shared thread |
| None | Nothing |

Muted and archived threads notify only for questions. Direct messages notify per new message unless muted, archived or blocked ([people and messages](feed-people-and-calls.md#people-and-messages)).

## Shortcuts actions

- **Send Message with PocketHook** (Server, Message, Wait for Response: on; with no server chosen it goes to your only chat, or Siri asks which one when there are several; a server that is gone or has no chat stops with an error instead of sending elsewhere) and **Send Data to Server** (Server, Data; not added to the chat) return `{"msg": "...", "shortcut": "...", "data": ...}`.
- **Extract Message**, **Extract Data**, **Extract Shortcut** read those fields.
- **Add Local Message** (Message Type: User or Server, default User) saves to the chat without sending.
- **Call a Server** opens the app; needs Pro. Siri calls: [Siri and CarPlay](feed-people-and-calls.md#voice-calls).

Shortcut-filled words count as not typed by you ([two-step flow](../protocol/siri-shortcuts-share-and-origin.md#requests-from-siri-and-shortcuts-intent-jobs-v1), [`origin-v1`](../protocol/siri-shortcuts-share-and-origin.md#message-origin-origin-v1)).

Feed actions need the Feed on ([pro-and-tabs.md](pro-and-tabs.md)), except Get Pending Questions and Answer a Question. All run in the background:

- **Post to the Feed**: Text, Server, People, Files, Wait for Response (on).
- **Reply in a Thread**: Thread, Text, Files, Wait for Response (on).
- **Get Threads**: List (All, Pending, Unread, Shared, Of a Server, Archived), Server, Limit (1 to 50, default 10).
- **Read a Thread**: Thread, Posts (1 to 50, default 10), Mark as Read (off).
- **What's Pending in the Feed**, **Get Pending Questions**, **Answer a Question**, **Archive a Thread**, **Mute a Thread**.

**Open the Feed**, **Open a Thread** and **New Thread in PocketHook** open the app.

## Siri phrases

Examples (English; each has variants): "Ask PocketHook", "Ask *server* with PocketHook", "Send a message to *server* with PocketHook", "Start a PocketHook call with *server*", "Add message to PocketHook", "Post on PocketHook", "What's pending in PocketHook", "Reply in a PocketHook thread", "Read a PocketHook thread", "Answer a PocketHook question", "Get my PocketHook threads", "Open the PocketHook Feed".

## Shortcuts your server runs

A reply can name iOS Shortcuts to run ([protocol](../protocol/siri-shortcuts-share-and-origin.md#running-shortcuts-from-replies), run-once with `shortcut-claims-v1`). Settings > **Automation**:

| Setting | Values | Default |
|---------|--------|---------|
| iOS Shortcuts ("Allow server to trigger iOS Shortcuts") | On or off | On |
| Delay Between Shortcuts | 0.5 to 10 seconds, steps of 0.5 | 2 seconds |
| Shortcut Timeout | 30s, 1 min, 2 min, 5 min | 5 min |

On a Mac, **Local shortcuts on Mac** runs them there; link it from the Mac Server.

## Controls and Spotlight

- **New Thread control**: Control Center, Lock Screen or Action Button.
- No Home Screen widgets; see [watch complications](watch-icloud-and-appearance.md#complications-smart-stack-and-control) and [call Live Activity](feed-people-and-calls.md#voice-calls).
- **Find Threads in Spotlight** (Settings > Feed > Search, on by default).

## Links into the app (pockethook://)

| Link | What it does |
|------|--------------|
| `pockethook://send?msg=Hello` | Fills the message field (max 10,000 characters). **Allow links to send messages** (Automation, off) asks, then sends; a bare yes or no is never sent. |
| `pockethook://settings` | Opens Settings. |
| `pockethook://call` | Opens the Phone tab. |
| `pockethook://local-shortcuts?...` | On a Mac, links the Mac Server's local shortcuts; ignored on iPhone. |

See also [Auto-Open URLs](dashboard-and-links.md#opening-links-automatically) and [server links](../protocol/links-mentions-and-avatars.md).

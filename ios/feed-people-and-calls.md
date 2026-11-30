---
title: "Feed, people and calls"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Feed, people and calls

Each part appears only when a server lists its capability in `GET /health` ([capabilities](../protocol/capabilities-and-health.md)). See also [Pro](pro-and-tabs.md), the protocol pages ([feed reading](../protocol/feed-reading.md), [feed writing](../protocol/feed-writing-and-visibility.md), [direct messages](../protocol/direct-messages.md), [calls](../protocol/calls.md)) and the [SDK](../sdk/feed-direct-and-calls.md).

| Part | Pro | Capability | Where |
|------|-----|------------|-------|
| Feed | Yes | `feed-v1` (visibility: `feed-visibility-v1`, `feed-visibility-v2`) | Feed tab; Settings › PocketHook Pro › Feed |
| Messages between people | No | `direct-v1` (clear history: `direct-clear-v1`) | Header switcher › «People»; Settings › «People» › «Messages» |
| Messages and feed only | No | `no-assistant-v1` (first-party, Mac Server) | Connection shows «Messages and the feed» |
| Voice calls | Yes | `chat-duplex-v1` | Phone tab; Settings › PocketHook Pro › Phone; server settings › «Voice calls» |
| Incoming calls | Yes | First-party (Mac Server) | Settings › «Push notifications» › «Allow voice invitations» |

## Feed

Settings › PocketHook Pro › Feed › «Use PocketHook with»: «Chat» (default), «Chat and Feed», or «Feed» (no Chat tab; chats move under the «Chats» filter). Without a `feed-v1` server the picker is locked («Your servers don't have the Feed yet»).

**Threads.** Pencil › «New thread»: text up to 10,000 characters, `@` mentions, «Post». «Private» limits the thread to those mentioned; the sheet shows the server's rules. A thread lives on one server.

**Items from feeds.** A thread that says «Subscription» comes from a feed the server follows for you: each new item has its own thread, with its title in bold, its image under the title, then its sentences and a link. A daily digest is one thread a day, one line per item, without images. A scheduled task shows how often it runs instead, such as «Daily task». On the Mac Server, change or stop a subscription by asking in the chat ([feed subscriptions](../mac-server/feed-subscriptions.md)).

**Filters:** «All», «Pending» ([questions](../protocol/questions.md) for you), «Shared», «Unread», one per server, «People only», «Chats» («Feed» mode). «Search your threads» matches titles, posts and file names.

**Thread menu** (each item only where the server allows it):

| Action | Effect |
|--------|--------|
| «Archive» / «Restore» | Hides it for you only. |
| «Mute» / «Unmute» | No notifications, except questions for you. |
| «Add people» | They see the whole thread; asks to confirm. |
| «Leave thread» | Your posts stay. |
| «Make Private» / «Open to …'s Members» | Visibility, where offered. |
| «Change Title…» / «Remove Title» | 1 to 80 characters. |
| «Remove from memory» / «Use as memory again» | Server forgets or resumes learning from it. |
| «What was learned here» | What servers keep from it. |
| «Delete for everyone» | Cannot be undone. |

**Feed settings:**

| Setting | Values |
|---------|--------|
| «Feed notifications» | «All», «Mentions and replies», «None» |
| «Archived threads», «Scheduled tasks» | Lists |
| «Appearance» | «Theme»: «Automatic», «Light», «Dim», «Black»; «Accent color»: «Blue», «Purple», «Pink», «Orange», «Yellow», «Green», «Teal», «Gray» ([appearance](watch-icloud-and-appearance.md)) |
| «Find Threads in Spotlight» | On (default) / Off |
| «Count threads on the watch» | On (default) / Off |

**«Coordinate threads and servers»** (per server that offers it):

| Setting | Values | Default |
|---------|--------|---------|
| «Look for related threads» | On / Off | On |
| «When it finds one» | «Always ask», «Do it when sure, with Undo», «Only let me know» | «Always ask» |
| «Pass requests to other servers» | «Ask first», «Do it on its own», «Never» | «Ask first» |

The server's limits show as «At most N servers per message and M requests passed on a day.»

## People and messages

Carried by a shared server listing `direct-v1`; only the two people see a conversation.

- **Header switcher.** Tap the name at the top of the chat: «Servers» and «People».
- **«Receive messages».** Settings › «People» › «Messages», one switch per server. Off stops sending and receiving there. Same page: «Archived», «Messages as memory», «Blocked people» (with «Unblock»).
- **Block.** Conversation «…» menu or the person's name › «Block …» › «Block». Neither can write; they are not told.
- **Conversation menu:** «Styles», «Mute» / «Unmute», «Archive» / «Restore», «Use as memory…» (both people must allow), «Clear chat» (needs `direct-clear-v1`; clears only your copy), «Block …» / «Unblock …». Only the sender can delete a message, for both; messages cannot be edited.
- **«Contact».** Tap the name: picture, «Connection», «Styles», actions.
- **`no-assistant-v1`.** The connection shows «Messages and the feed»: no chat, dashboard or calls.

## Voice calls

Voice only, one call at a time. Phone tab › «Choose a server» › «Call»; also Siri and the «Call a Server» Shortcuts action, not from inside a chat. Needs microphone permission.

- **During a call:** «Mute» / «Unmute», «Hang up», and «Call limit reached» if the server sets a maximum. Sending to another chat ends the call.
- **What you send in that chat during a call** (with the Mac Server): a photo, a document, audio, a video or a written message goes to the call, and the chat does not reply in writing. When you are not speaking, the call says it got it and does what you asked, or asks what to do with it. A tapped button, a link, a typed yes to a question waiting in the chat, or a message that mentions someone is answered in the chat as usual. If you hang up first, the chat answers it. You can also refer to anything you sent in the last 30 days («the photo from this morning»). Mac side: [voice-mail-and-threads.md](../mac-server/voice-mail-and-threads.md#calls).
- **Settings › PocketHook Pro › Phone › «Calls»:** «Microphone bars», «Speaker bars», «Connecting tone» (on by default).
- **Server settings › «Voice calls»:** read-only «Voice» and «Language», and «Voice conversation destination»: «Server default» (default), «Chat», «New thread for each call», «Call only · summarized memory».
- **Siri.** Settings › PocketHook Pro › Phone › «Siri»: «Siri Permission», «Allow Siri to Start Calls», then «Hey Siri, call Home with PocketHook». Siri matches connection names, not contacts; CarPlay uses its own call screen. See [Siri and Shortcuts](notifications-siri-and-shortcuts.md).
- **«Calls with iPhone Locked»** (off by default). On lets anyone holding your locked iPhone call a server; just after locking, Siri may call even with it off.
- **Live Activity** on the Lock Screen and Dynamic Island: state, mute and end; no transcript. Calls are not added to the Phone app's history.

## Incoming calls (Mac Server only)

Uses the Mac Server's first-party push path ([first-party features](../protocol/first-party-features.md)); needs Pro.

1. Turn on push for the server in Settings › «Push notifications».
2. Turn on «Allow voice invitations».
3. Tap «Save notification preferences».

The call rings on the system call screen. Answer, or «Decline · send to chat» so the server writes in the chat instead; a timeout or silenced call is not a decline. Mac side: [voice-mail-and-threads.md](../mac-server/voice-mail-and-threads.md).

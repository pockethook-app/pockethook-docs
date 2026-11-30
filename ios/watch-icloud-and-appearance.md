---
title: "Apple Watch, iCloud, appearance, languages and other devices"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Apple Watch, iCloud, appearance, languages and other devices

## Apple Watch

Free, not part of Pro. Needs watchOS 26 or later; everything goes through the paired iPhone, never directly to a server.

- «Open PocketHook on your iPhone…»: open the iPhone app once.
- «Update PocketHook»: the two apps are different versions.
- «iPhone not reachable»: showing what was saved last.
- «Not set up»: the server's address or token is missing on the iPhone.

### Servers and chats

«Servers» lists each server with its current chat and unread count.

- Long messages end with «Open on iPhone to read it all.»; videos show «Watch on iPhone».
- «Reply» opens the system text field (dictate, Scribble or type). «Quick replies» offers Yes, No, OK, Thanks and Later.
- Send states: «Sending…», «Waiting for the reply», «Waiting for your iPhone», «Not sent» with «Send again» (never sent twice).
- «Chat cleared on iPhone»: write again in the current chat.

### Questions

A server question ([protocol/questions.md](../protocol/questions.md)) appears as «Question from your server».

- Buttons work only when the server lists `questions-v1`; otherwise «This server can't take answers here». «Reply with text» needs `questions-text-v1`.
- «Ignore» hides it (nothing is sent for a chat question); «Show» brings it back. «Undo» appears while the server offers it.
- Afterwards: «Your answer: …», or «No longer waiting for an answer».

Forwarded notifications: [notifications-siri-and-shortcuts.md](notifications-siri-and-shortcuts.md).

### Threads

With the Feed in use on the iPhone ([feed-people-and-calls.md](feed-people-and-calls.md)) and a server listing `feed-v1`, a «Threads» row shows each thread as «Needs your reply», «Working», «Done» or «Waiting for a reply». «Count threads on the watch» (Settings › PocketHook Pro › Feed, on by default) adds unread or waiting threads to the watch-face count; a muted thread counts only while it waits for your reply. Server side: [protocol/feed-reading.md](../protocol/feed-reading.md), [protocol/feed-writing-and-visibility.md](../protocol/feed-writing-and-visibility.md).

### Complications, Smart Stack and control

| Shape | Shows | A tap opens |
|-------|-------|-------------|
| Circular | Badge for all unread on every server plus counted threads; «9+» above nine. | Servers list, or threads when only threads are new. |
| Inline | «N unread», or «PocketHook». | Same as circular. |
| Rectangular / Smart Stack | The current server: pending questions or unread count, and «Reply 5 min ago», «No replies yet» or «Server not reachable». | That server's chat, at the first pending question. |

The control «Write in PocketHook» opens the last server's chat with Reply ready.

The Watch app is in English, Spanish and German only.

## iCloud sync

Per server, off by default, across devices on one iCloud account.

- **Turn on**: «Sync this server with iCloud» in the add sheet, or tap the server name › «iCloud». The server list shows «iCloud sync enabled» or «On this device».
- **Another device**: the server list's «Available in iCloud» section lists synced servers not yet added; tap one. «Refresh iCloud» checks again. Credentials arrive through iCloud Keychain, which must be on for both devices («Waiting for iCloud Keychain…» until they do).
- **Turn off**: switching it off keeps a local copy; other devices keep their setting. «Remove from iCloud» stops sync on every device and deletes the cloud copy; local copies and the server are untouched. To sync again, add it as a new server.

| Synced | Where |
|--------|-------|
| Name, icon, settings, chat appearance, delivered messages, saved links, Feed appearance | iCloud (your private database) |
| Address, token, pinned identity of an end-to-end encrypted server | iCloud Keychain only |

Stays on one device: drafts, pending sends (retried only by the device that created them), the selected server, and device preferences such as opening links, loading web content in HTML replies and photo links. See [privacy-and-permissions.md](privacy-and-permissions.md).

## Appearance

### Chat styles

Server settings › «Appearance» › «Styles», or the chat's menu › «Styles» (people and groups: their options).

- «Chat background»: «Choose from Photos» or «Choose image file»; «Remove background». «Apply background to all servers».
- Bubble colours for «Your messages» and «Server replies» («Received messages» with people); «Reset bubble colors».
- «Bubble opacity» (Reduce Transparency keeps bubbles opaque) and a «Preview».

Styles are per chat and never sent to the server or other people.

### Server icon and pictures

Server settings › «Appearance» › «Server icon»: one emoji, or «Use default icon». A server with `avatars-v1` ([protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md)) shows its own picture instead.

Tapping the avatar in server settings or a contact page opens the picture full screen with «Save», «Share» and «Close».

## Languages

Settings › «Language»:

- «App Language»: «System Default» plus 39 languages, including regional variants.
- «Dictation Language»: chosen separately.

English, Spanish and German are complete. Other languages are partial: missing text falls back to the base language (for example Español (México) to Spanish, Português (Portugal) to Português (Brasil)), then English. Reply language is up to the server.

## iPad, Mac and the foldable iPhone

- **iPad (regular width) and Mac**: tabs are in a header at the top. On Chat, the chat list opens from a top-left button. iPad can show a sidebar instead (button at the header's left). «Show tab labels» works here ([pro-and-tabs.md](pro-and-tabs.md)).
- **Foldable iPhone (iOS 27.1 or later)**: the system tab bar sits on a side edge. Unfolded, the inner screen splits at the fold: the right half keeps what the outer screen showed, and what you open goes on the left (the Feed too). The outer screen and Split View use one column.

Related: [servers-and-settings.md](servers-and-settings.md), [troubleshooting.md](troubleshooting.md).

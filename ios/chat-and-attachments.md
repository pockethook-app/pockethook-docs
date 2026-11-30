---
title: "Chat and attachments"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Chat and attachments

The Chat tab is where you write to your servers and read their replies. Chat and Share are free. What appears depends on each server's capabilities ([protocol/capabilities-and-health.md](../protocol/capabilities-and-health.md)); anything a server does not support is not shown.

## Conversations and groups

- Each server has its own chat; switch servers from the header ([servers-and-settings.md](servers-and-settings.md)).
- «Chats» lists your conversations; use «Search conversations» to find one. «Archived chats» appears only while the Feed is on ([feed-people-and-calls.md](feed-people-and-calls.md)).
- «New conversation» (the pencil): on a server that lists `conversation-groups-v1`, choose participants under «Servers» and «People», optionally fill «Group name (optional)», and tap «Create». Otherwise the app says «Your server does not offer conversation groups yet.»
- In a group with several servers, the «Coordinator» replies unless you address another server with `@`.
- A connection only for people and the feed has no chat until its server opens one for you.
- A lock at the top means the connection is end-to-end encrypted ([protocol/first-party-features.md](../protocol/first-party-features.md)). It protects what travels between this iPhone and the server, not what the server keeps on its own disk; on a Mac Server that is its data protection, turned on or off only on the Mac ([encryption, backups and recovery](../mac-server/encryption-backups-and-recovery.md)).
- Calls start from the Phone tab or Siri, not the chat.

## Composer

From left to right: «Add attachment» (+), the «Message» field with «Dictation» inside, and send.

- **Length.** Up to 10,000 characters, including the markers of attached files. A counter appears below 500 remaining (orange below 500, red below 100). Longer messages are refused.
- **Return.** On iPhone and iPad it inserts a new line; on a Mac it sends, and Shift-Return inserts a new line.
- **Paste** an image to attach it.
- **Dictation.** Tap the waveform to start and stop. Language is set under «Dictation Language» (39 languages). Off during a voice call.
- **Mentions.** On a server that lists `mentions-v1`, `@` shows who you can mention; elsewhere it is plain text ([protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md)). On a Mac Server, mentioning another of your servers there that lets this one ask it (`@name` and your question) asks it, and the answer comes back in this chat ([asking another of your assistants](../mac-server/people-assistants-and-profiles.md#asking-another-of-your-assistants)).
- **Draft.** Each conversation keeps its own draft and attached files.

## Message states and offline sending

| Label | Meaning |
|-------|---------|
| «Sending...» | On its way; upload percentage shown while files upload. |
| «Sent» | The server received (or, with durable requests, stored) it. |
| «Sends when back online» | Written offline; sent by itself when the connection returns. |
| «Failed» | Did not go. Tap «Retry». |

- Messages go one at a time; the send button shows an hourglass meanwhile.
- Offline, the status bar says «Offline - messages will be queued». Queued messages are sent in order when the connection returns, but only within 30 minutes; older ones wait for «Retry».
- A message that may already have reached the server is never resent automatically; it shows «Failed».
- With two or more failures, the status bar shows «N messages not sent» and «Retry All» (in order, once each).
- **«Messages that are never lost».** With a server that lists `chat-requests-v1`, replies still arrive if the app closes or the connection drops, and nothing is answered twice. On by default; turn it off per server in that server's settings ([protocol/deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md)).

## Stop

While a reply is being prepared, the send button becomes «Stop»; tap it to ask the server to stop. It is greyed out while the request travels and after the server accepts it, until the final reply. It appears only with `chat-requests-v1` and «Messages that are never lost» on.

## Chat options

The «Chat options» menu («…», top right):

| Item | When it appears | What it does |
|------|-----------------|--------------|
| «Settings on the server» | Server lists `assistant-settings-v1` | Settings the server provides for this chat. |
| «Voice mode» | Always | Spoken replies on or off (checkmark when on). Needs `chat-voice-v1` and voice enabled for you. |
| «Clear chat» | Always; greyed out when empty or sending | Starts a new chat after confirmation. |

Voice mode errors: «This server does not support chat voice mode.», «Voice mode is not enabled on the server. Ask its administrator to enable it.», «Voice replies are not allowed for your user on this server.», «Voice mode is unavailable. Check the server's voice configuration and your connection.», «The connection changed. Activate voice mode again.»

«Clear chat» removes the messages and queued sends. On a server that lists `chat-closing-v1`, the server may first save a summary; if it cannot, the app offers «Clear without a summary». On other servers only this iPhone is cleared.

## Replies

A reply can contain Markdown, HTML, images, audio, video and files (tap to open full screen; «No longer on the server» if gone), buttons, questions with answer buttons, native components, «Link» pills and photo links. Photo links show photos from your library, which never leave the iPhone; proposed actions apply only after you confirm. Turn them off with Settings › Photos › «Photo links». Formats: [protocol/reply-items.md](../protocol/reply-items.md), [protocol/content.md](../protocol/content.md), [protocol/components.md](../protocol/components.md), [protocol/questions.md](../protocol/questions.md); links: [dashboard-and-links.md](dashboard-and-links.md).

The iPhone keeps the last 500 messages.

## Attachments

Tap + and choose «Take Photo» (with a camera), «Photo Library», «Videos» or «Choose File», or paste an image. Files appear above the composer with progress; you can remove or reorder them. They upload when you send; if one fails, the draft is kept and only missing files upload again.

| Server lists | What you can attach |
|--------------|---------------------|
| Nothing about uploads | One file per message. |
| `uploads-v1` (or `intent-jobs-v1`) | Up to 10 files, up to 4 photos, 25 MB each. |
| `multi-attachments-v1` with upload limits | The counts, sizes and types the server states. |
| `video-v1` | Videos up to the stated size (500 MB if unstated). |

Photos go as JPEG. A video over the limit is made smaller first. If the server does not take videos, «Send as File» sends it as a plain file. A people-and-feed connection has no + unless its server offers uploads. Details: [protocol/attachments.md](../protocol/attachments.md).

## Share › PocketHook

In any app's Share sheet, choose PocketHook, optionally type a comment («What do you want me to do with this?»), pick «Server» if you have several, and tap «Post». At once: text, up to 10 links, 5 images, 3 files and 3 videos. It goes as one message to that server's current chat; the reply arrives in the app and as a notification. Limits are the server's (25 MB per file, 500 MB per video if unstated), with «Send as File» for unplayable videos.

## Errors

**Chat**

| Message | What to do |
|---------|------------|
| «Message is too long (max 10000 characters)» | Shorten it or attach fewer files. |
| «This server takes one file per message.» / «Up to N files per message.» | Remove files. |
| «Up to N photos per message: the server looks at that many.» | Send the rest separately. |
| «“name” is larger than SIZE.» / «The server doesn't take files like “name”.» | Size or type refused by the server. |
| «That file is empty.» / «Couldn't read that file.» | Pick it again. |
| «Not uploaded. Tap to retry.» | Tap the file. |
| «Not uploaded. Remove it to send the rest.» | Remove it. |
| «Your space for files on this server is full.» | Delete files on the server or wait for them to expire. |
| «The server is almost out of disk space. Try again later.» | Try later. |
| «Couldn't upload the attachment. Check your connection and try again.» | Send again; the draft is kept. |
| «Enter this server's credentials on this device before sending messages.» | Tap «Enter credentials». |

Recoverable alerts offer a button: settings for authentication, «Retry» for a failed send, reconnect for a lost connection. Codes: [protocol/errors.md](../protocol/errors.md).

**Share sheet**

| Message | Meaning |
|---------|---------|
| «Set up your server in PocketHook first, then try sharing again.» | No server yet. |
| «Your servers here are for messages with people and the feed only, so there is no chat to share to. …» | No server gives you a chat. |
| «This server doesn't take videos. Nothing was sent.» | Remove the video or pick another server. |
| «This video is larger than the SIZE this server takes. Nothing was sent.» | Video too large. |
| «“name” is larger than the SIZE this server takes. Nothing was sent.» / «This server doesn’t take files like “name”. Nothing was sent.» | File size or type refused. |
| «Some files can’t go» / «Not everything could be loaded», with «Send the Rest» | Send without those items, or «Cancel». |
| «What you shared couldn’t be loaded. Nothing was sent.» | Nothing could be read. |
| «The message couldn't be handed off for sending: …» | Content kept; tap «Post» again. No second copy is sent. |

Other problems: [troubleshooting.md](troubleshooting.md).

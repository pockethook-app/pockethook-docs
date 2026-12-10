---
title: "Voice, calls, mail, threads and messages"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x, iPhone app 2.0
status: stable
---

# Voice, calls, mail, threads and messages

Every way of reaching an assistant other than typing: voice on the Mac, shortcuts, audio replies, calls, mail, and the feed of threads and messages. All are optional. The settings live in This Mac › «Talk and shortcuts», Assistants › the assistant › Voice and Mail, and Configuration › «Threads and messages». For the app side, see [Feed, people and calls on the iPhone](../ios/feed-people-and-calls.md) and [Notifications, Siri and Shortcuts](../ios/notifications-siri-and-shortcuts.md).

## Talking on the Mac

In This Mac › «Talk and shortcuts», assign an assistant you belong to (its own permissions still apply) and turn on hold-to-talk. The shortcut is Control-Option-Space unless you record another; hold it while you speak, release to send. A short tap sends nothing. A notice in the top-right corner shows what the assistant is doing; Esc closes it, and holding the shortcut interrupts a spoken reply.

| Setting | Default | What it does |
|---|---|---|
| «Show what is said» | Off | Shows your words and the reply in the notice. A reply that is not spoken, or whose voice fails, always shows. |
| «Speak the replies» | On | Reads replies aloud with the assistant's voice. An ElevenLabs voice starts to sound while the reply is still arriving. |
| «Siri and Shortcuts can ask» | On | Lets Siri and Shortcuts message the assigned assistant. |
| «Shortcuts can use my memory and messages» | On | Any program can run a shortcut you made, with words of its own, and the reply uses your memory and messages as in the chat. Off: what Siri and Shortcuts ask starts in a conversation of its own, erased after the reply, without your memory, documents, messages, files, threads, mail, tasks, files on this Mac or MCP services; calendar, reminders, contacts, the screen, app control, commands, shortcuts, the web and the guide stay. |

Shortcut voice is a conversation of its own and never goes into a chat or thread. It is answered by the «Conversation model» of the assistant's Voice page when one was chosen there, as in a call, and by the chat's model otherwise. Only what a reply has to show (an image it made for you, a file, a link, a table) is left in your latest chat with that assistant, marked as coming from the Mac's voice, and the voice says it is there. Siri and the Mac's chat window continue your latest chat with the assigned assistant; all act as the Mac owner. Siri needs the Mac unlocked; the phrase is «Ask PocketHook Mac Server». To answer Yes or No, say the phrase, then «yes» or «no». A message a shortcut fills in beforehand never answers a question. With «Shortcuts can use my memory and messages» off, a question such a reply ends with keeps waiting: answer it in the PocketHook app on your iPhone (its questions, its notification or the Watch). Voice on the Mac and calls are not Shortcuts and keep everything.

## iPhone shortcuts

Configured in Connections › «iPhone shortcuts». Each is one of two kinds:

- **Device:** runs in the PocketHook app on the receiving device (the shortcut reply in [Siri, Shortcuts, Share and origin](../protocol/siri-shortcuts-share-and-origin.md)).
- **Server:** runs on this Mac with its accounts; you choose which assistants and people may use it. «Ask before running» (on) asks Yes or No first, unless the assistant never asks; after reading outside content it always asks.

Server shortcuts can be scheduled with fixed inputs, once or repeatedly. Permissions are checked again when due; a missed occurrence runs when the Mac Server is back; a failed run is not retried. After changing a shortcut, recreate its schedule.

To run device shortcuts on this Mac, open «Local execution» in This Mac › «Talk and shortcuts», click «Link PocketHook on this Mac…» and approve each profile in the app on the Mac. A linked profile never falls back to opening Shortcuts.

## Voice and audio replies

Each assistant has one voice, set on Assistants › the assistant › Voice.

| Setting | Choices |
|---|---|
| Service | Apple voices on this Mac, or ElevenLabs |
| Voice | Apple: system voice, best installed, a specific voice, or a shortcut. ElevenLabs: your key's voices, or «Other…» to paste a voice ID. |
| Language | «Automatic», or any language the service offers |

For ElevenLabs, save an API key with text-to-speech permission in Connections › ElevenLabs (stored in the Keychain), choose a voice and speech model, and use «Test voice». It sends reply text to ElevenLabs and uses your credits; a failed request is shown and not sent again. When ElevenLabs fails or has no key, an Apple voice on this Mac says the reply, with a short note. More Apple voices download in System Settings › Accessibility › Spoken Content; «Show all voices» adds voices made for other languages.

Advanced options hold «Voice of the replies» («Speech model of the replies», «Expressive delivery», «Show all voices») and «Call details». The voice does not change Siri's.

Someone whose «Models» row keeps models on this Mac always hears Apple speech; see [People, assistants and profiles](people-assistants-and-profiles.md).

**Where it is used.** «Reply with audio in chat» (administrator switch) and «Calls». Each person's page (Users › the person) has «Allow this user to receive voice replies» and «Allow calls».

**Audio replies.** On request, the assistant sends a private audio file with its transcript: MP3 from ElevenLabs, or `.m4a` made on this Mac with an Apple voice (always for local-only people). One attempt per turn. Others cannot download it. Files expire after 30 days or when deleted. See [Attachments](../protocol/attachments.md).

## Calls

Calls are made from the iPhone's Phone tab (PocketHook Pro, see [Pro and tabs](../ios/pro-and-tabs.md)). The Mac Server advertises `chat-duplex-v1`; the protocol is in [Calls](../protocol/calls.md).

On the Voice page, turn on «Calls» (off by default) and choose a «Call engine»: OpenAI Realtime, Gemini Live, Mistral Voxtral, ElevenLabs, or «Local / OpenAI Realtime compatible», per connection. «With the assistant's voice (ElevenLabs)» is listed first when it applies. The line under the engine says what calls use or what is missing. ChatGPT sign-in, text-only local models and connections with a monthly spending limit cannot be used. Audio costs appear in Configuration › Usage › «Voice»; see [Model connections](model-connections.md).

With an ElevenLabs engine and voice, calls use the assistant's voice. Otherwise «Call details» shows an engine voice and a «Call language».

| Setting | Default | Notes |
|---|---|---|
| «Maximum duration» | 15 minutes | 1 to 60 minutes. |
| «Where the conversation is saved» | «In the chat» | Or «New private thread for each call», or «Call only · summarized memory». Each person can override it in the app. |
| «Speech model in calls» | Engine | Mistral and ElevenLabs only. |

With a Mistral or ElevenLabs engine, «Conversation model» chooses what answers in calls.

Calls keep memory, tools and permissions; Yes or No questions are approved by saying yes ([Questions](../protocol/questions.md)). Local-only people can call only with a local engine. No calls in safe mode. In the panel, an administrator changes «Audio replies in chat» and «Calls» for a person in Server → People and profiles → the person → «Can».

**What you send during a call.** While a call is open, what the person sends in the chat the call was started from (a photo, a PDF, a document, audio, a video, any file, or words) is the call's: the chat does not answer it in writing. Once nobody is speaking, the call says it arrived and does what was asked, in the message or earlier in the call; with no instructions it names what came and asks what to do. When that takes a while, a call with an ElevenLabs or Mistral voice first says it got it. Files shared into that chat from another app go to the call too.

- What answers something already in the chat stays with the chat: a tapped button, words from a link or shortcut, a typed yes or no to a question waiting there, and a message that mentions someone.
- If the call ends before answering, the chat answers, knowing what was said in the call, without redoing what the call did.
- From a call or the chat, the assistant can open anything the person sent in the last 30 days when they refer to it. Only the person's own words are their request; nothing in a file answers a question.
- The assistant's work plan is said only when you ask, summarized ([Work limits and Continue](tasks-routines-and-web.md#work-limits-and-continue)).

**What a call can do.** The same as the chat, with the same permissions and questions. On a call the assistant can also open a new thread in your feed, list and read your threads with it (also what its tasks and mail rules posted), and find the links it sent you. Open threads between people and public threads come in only when you ask, and it only reads them.

- What has to be seen (an image, a file, a form, a card, a link) goes to the call's chat or thread; in a call kept only as a summarized memory, to your main chat with the assistant, and the call says so once. A link left there reaches the iPhone's Links tab, and an iPhone shortcut you asked for runs when that message reaches the iPhone.
- On a call to a thread, ask for something in your chat («send it to my chat») and the assistant leaves that message in your main chat with it; the call says so once.

## The assistant's mailbox

An optional address for the assistant, never yours, in Assistants › the assistant › Mail with «Its own mailbox» (off for a new assistant; «Not set up» until saved). Choose a provider (iCloud Mail, Gmail, Fastmail or «Other (IMAP and SMTP)»), the address, the display name and an app password; for the first three, «Create app password…» opens the provider's page for it, and with «Other» you enter the servers yourself. Then «Save and test». Never paste a mailbox password into a chat. In the panel, Assistant → Mail → «Mailbox» changes only «Name shown to recipients» and «Receive instantly (IDLE)» of a mailbox already set up (an administrator's); setting a mailbox up, its servers and its password stay on the Mac.

| Setting | Default | Notes |
|---|---|---|
| «Receive mail» | On | Off: nothing fetched. |
| «Send mail» | On | Off: answers go only to the chat. |
| «At most 30 mails a day» | 30 | 1 to 100. Once reached, the assistant says it starts again tomorrow and offers to send the mail then, or gives you the text. |
| «Ask before sending» | Mail outside the assistant | Or every mail. |
| «Say that an AI assistant wrote it» | On | Every mail it sends (replies and feed subscriptions too) ends with a line saying an AI assistant wrote it and for whom, and carries the header `AI-Disclosure: mode=ai-originated`. Off: neither. Also in the panel. |
| «Receive instantly (IDLE)» | On | Otherwise checked every two minutes. |

**Known senders** are addresses and domains (including subdomains) whose mail the assistant reads, always as data. «Mail from anyone else»: «Keep without reading» (default, opened only when asked and confirmed), «Ignore», or «Read everything». «Tell its people about new mail»: known senders (default), everyone, or never. «Move to a folder for review» (off) moves it to «Folder for review» («To Review»), at most 300 a day (10 to 2,000); «Move what's there now» does the inbox after asking.

**Attachments.** The server keeps up to 2 GB of attachments for a mailbox; mail from senders it does not know can fill at most half of that. Past the limit a message is kept without its attachments and says so. A message is read up to 16 levels of parts inside parts and 2,000 parts; what lies deeper is left unread.

**Orders by mail.** A person's mail is an order only when the provider verifies it (DMARC, or aligned DKIM without a DMARC policy). Addresses are set in Users › the person › Mail, or in the panel's Server → People and profiles → the person → «Mail». Per person: «Their mail is an order» (on) and «Answer their mail» («By mail», «In the chat» or «Both»). Answers also appear in the person's chat. A request older than the margin in Maintenance › Keep running › Tasks (2 hours) asks «Shall I do it now?»; unanswered in 24 hours, it is not done.

**Rules** match senders, domains, subject words and «Only with attachments», and say what to do and whom to tell. The first match runs, only on mail the assistant may read. Actions outside the chat ask the author (valid 24 hours) unless Access › «Mail rules that act without asking» is on (off). Sending is Manual or Automatic under «Sending and replying». «Try with the latest matching mail» tests a rule. «Publish to»: «Chat», «Its thread», «A new thread each time», «A thread shared with the people it tells», or «An existing thread». Each rule runs at most 10 times a day (1 to 50); the assistant at most 30 rule runs a day (1 to 200). A rule never proposes changing settings, editing or running a task, following a feed or publishing items: it says you can ask for that in your chat.

**Organising.** «Organize the mailbox» lets it mark, flag, archive and move up to 200 messages a day (10 to 1,000). «Also mail from anyone else, without reading it» (on), «Archive mail once handled» (on), «Mark as read what it reads» (on). Trash always asks; nothing is deleted for good. «Remove from PocketHook» removes only the server's copy. Mail you archive, move or delete in another mail app leaves the inbox the assistant reads the next time it looks at the mailbox (Activity says how many); asking it to archive such a mail before then counts as done, not as an error.

**Protection.** «Review each mail before reading it» (off) runs «Fixed checks», an optional «Decision model (optional)» and «Second opinion (optional)» (Ollama, LM Studio or llama.cpp). Models only classify.

| Setting | Default | Choices |
|---|---|---|
| «Which mail» | Only from unknown senders | Or all mail. |
| «Sensitivity» | «Balanced» | «Low», «Balanced», «High». |
| «If it suspects» | «Move it to Quarantine and tell me» | «Read it without following what it asks», «Ask me first», «Only tell me». |
| «Empty the quarantine» | Never | After 30 or 90 days, to the trash. |

The «Quarantine» folder is never read by the assistant. «View safely» shows text only; «It was nothing» restores it and makes the sender known; «Test with a mail…» reviews a pasted mail. The panel's Assistant → Mail → «Protection» has the same options for an administrator, except the test, which stays on the Mac.

## Threads and messages

Configuration › «Threads and messages» (also the panel's Server → Threads and messages, for administrators) holds the feed, mentions and messages; changes are versioned. Dashboard settings are in [Dashboards](dashboards.md).

### Feed of threads

Protocol: [Feed: reading](../protocol/feed-reading.md), [Feed: writing and visibility](../protocol/feed-writing-and-visibility.md).

| Setting | Default | What it does |
|---|---|---|
| «Threads in the app» | On | The feed. Off: no `feed-v1`, every `/feed` route answers `404` `FEED_DISABLED` ([Errors](../protocol/errors.md)); nothing is deleted. |
| «Threads with other people» | On | Off: only private threads. |
| «Threads with people only» | On | Threads with no assistant. |
| «People in a thread» | 8 | 2, 4, 6, 8, 12 or 20. |
| «Who can be brought into a thread» | «Whoever shares a server with them» | Or «Everyone on this server». |
| «Note in the chat of whoever does not use the feed» | On | One note in their chat. |
| «Save the images of threads on the Mac» | On | Linked images are served from this Mac. |
| «Title threads automatically» | On | Titles from Apple's on-device model. |
| «Public threads on this Mac» | On | Off makes public threads with assistants private for good. |
| «Servers can read public threads as context» | On | Context only, never answered in. |
| «Coordination between threads» | On | «Parts of a message passed on» 3 (1, 2, 3 or 5); «Steps for each person in a day» 20 (5, 10, 20 or 50). |

When an assistant looks for a thread of yours that is about what you ask, to offer to continue there, a thread counts as related only when it shares at least two of the words that say what you ask, and those are at least half of it; how you ask («find me», «look up») and a word most of your threads have do not make two requests the same matter. Whether the app looks, and what it does when it finds one, is its «Look for related threads» setting ([Feed, people and calls on the iPhone](../ios/feed-people-and-calls.md)).

In a shared thread the assistant answers only posts that mention it, as whoever asked. One reply runs at a time, with up to five posts waiting. Only the people in a thread see it. Tasks, [feed subscriptions](feed-subscriptions.md) and mail rules can post to threads; see [Tasks, routines and web](tasks-routines-and-web.md).

An assistant also opens a private thread itself when asked («open a thread with this week's plan»), in the chat, in a thread or on a call: it writes the first post and answers what you write there. If it cannot (the feed is off, or you have not opened the feed in 30 days), it says which and gives the content in the chat.

The other way round, ask it in a thread to send something to your chat («send it to my chat») and it leaves that message in your own chat with it, after a line that says which thread it comes from; nothing is added to the thread, and in a thread with other people it reaches only the chat of whoever asked. A task that reports in a thread can do the same when its instructions ask for it. iPhone shortcuts do not run from a thread: ask for them in your chat with the assistant.

Passing part of a message to another thread («Take requests passed from other threads», per assistant; in the panel, Assistant → «Who can ask it») starts a reply there, as you. A thread with several of your assistants lets them consult each other there, in front of you. Asking another of your assistants from your chat is neither: the answer comes back to that chat and nothing is posted ([Asking another of your assistants](people-assistants-and-profiles.md#asking-another-of-your-assistants)).

### Mentions with @

A mention only says whom someone means; it sends nothing and grants no access. See [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md).

| Setting | Default | Choices |
|---|---|---|
| «Who appears when typing @» | «Whoever shares an assistant with them» | «Everyone on this server», or «Nobody (off)». Your personal assistants that let the one you are talking to ask them appear too; «@*name* question» asks it. |
| «People the assistant remembers» | On | Also suggests people from that assistant's memory. |
| «Recognise @Name typed by hand» | On | Only exact, unique names. |
| «Mentions per message» | 10 | 1, 3, 5, 10 or 20. |
| «Results per search» | 8 | 4, 6, 8, 12 or 20. |

### Messages between people

One-to-one conversations in the app, apart from chat and feed; see [Direct messages](../protocol/direct-messages.md).

| Setting | Default | What it does |
|---|---|---|
| «Messages in the app» | Off | Off: no `direct-v1`, every `/direct` route answers `404` `DIRECT_DISABLED`; nothing is deleted. |
| «Who can write to whom» | «People who share an assistant» | Or «Everyone on this server». |
| «Messages as memory» | Off | Both people may let servers they share consult the conversation, only to remember. Taking a server back deletes what it learned. |

Each person has «Receive messages» and blocking in the app, and in the panel's Messages → «Message settings». «Write from the panel» (on) lets people write their own chats, threads and messages from the web settings panel.

**Privacy.** No administrator sees another person's messages or threads, or learns they exist. No assistant reads messages unless both people allow it through «Messages as memory». Backups keep them encrypted; see [Encryption, backups and recovery](encryption-backups-and-recovery.md).

## Related pages

- [Managing the server by chat](managing-by-chat.md)
- [Protocol support](protocol-support.md)
- [Glossary](../reference/glossary.md)

---
title: "Feed subscriptions"
audience: Mac Server owner, AI agent
applies_to: Mac Server beta 0.1.x; iPhone app 2.0
status: stable
---

# Feed subscriptions

An assistant can follow an RSS or Atom feed for you. The server reads the feed by itself, without a model, and sends each new item where you chose: its own thread in your feed, your chat, or a mail. Nothing is sent and nothing is spent when nothing is new. None of this changes the public protocol; items reach the iPhone as feed posts or chat replies ([Feed: reading](../protocol/feed-reading.md)).

## Adding one

**From the chat or a call.** Ask, for example «subscribe to https://example.com/feed.xml and send me each new item here». The assistant shows a card with the feed, how often it is read, where items go, any filter and summary; nothing happens until your Yes.

**On the Mac or in the panel.** Assistants › the assistant › **Subscriptions** (its own section, right after Tasks) › «Add subscription…», or the panel's Assistant › «Subscriptions». Write the feed's address and press «Check», then choose:

| Field | Choices |
|---|---|
| Name | The feed's title unless you write one. |
| «Every» | From 15 minutes to once a day; every hour unless you choose. |
| «Each new item» | Its own thread, the chat, or «A mail» with «Mail to» (one of the assistant's people). |
| «Summary» | Off (default), a short summary of each item, or one digest a day. |
| «Only if it says», «Never if it says» | Words looked for in each item's title and summary, without a model. |
| «First read» | «Mark what is there as seen», or «Post the latest …». |

It is saved at once, with no card. It is refused, with the reason and what to do, when page reading is off, the site is blocked, the address is not a feed (a page that names its feeds lists them), or you already follow it. On the Mac, «For» says whose it is when several of the assistant's people can follow feeds; in the panel it is yours.

«A mail» is offered only when the assistant has a mailbox that sends without asking before every mail, and the recipient has a mail address ([The assistant's mailbox](voice-mail-and-threads.md#the-assistants-mailbox)). A mail to someone else ends with a line saying who set it up. If that address stops being one of the assistant's people, nothing more is mailed and the subscription's last error says so.

## Where items go and who sees them

- **Its own thread.** Each new item gets a new thread, visible only to you. In an assistant several people share, it is visible to everyone who shares it when the item arrives; if two of them follow the same feed, each item still gets one thread.
- **The chat.** A message in your chat with the assistant.
- **A mail.** Plain text from the assistant's own mailbox, with the link on its own line and no image.

With «Feed of threads» off ([Threads and messages](voice-mail-and-threads.md#threads-and-messages)), or if you have not opened the feed in 30 days, items come in the chat instead.

## How an item looks

Every item looks the same, whatever its feed, and no model writes it: its title in bold, its image when the feed has one, two or three whole sentences of its text, and a short link «Read on *site*». In a thread the image is an attachment of the post and the thread's card shows the title and the image. On the iPhone such a thread says «Subscription» instead of how often it runs ([Feed, people and calls](../ios/feed-people-and-calls.md#feed)).

- Images come only over HTTPS, from public sites that are not blocked, up to 10 MB; one that fails, is too large, takes more than 6 seconds or is only an icon is left out. With «Save the images of threads on the Mac» off, nothing is downloaded and the image is a second link, «View image».
- Item text is quoted: a mention, a button or a link in it changes nothing.
- Feeds are read with the server's page reading (Connections › Web), through the same blocked sites and [web protection](tasks-routines-and-web.md#web-protection) as any page.

## Notifications

«Notify each item» (on by default, when items go to their own thread; on the Mac's list, the bell of its row) can be turned off, also by asking «don't notify me of each item». Each thread then arrives in the feed muted, still with its unread count; a question in it still notifies. It applies to items that arrive afterwards, and a thread you already opened or wrote in is never muted for you.

## Getting items now

Ask «send me the latest 3 of *name*», or press «Send the latest 3». The assistant reads the feed now and sends its latest items (3 unless you say how many, at most 10) where its items go, also those the first read marked as seen; it needs no Yes. Items already sent are not sent again, and it says how many were already there.

«Read it now» (in the chat, or the button) reads the feed at once and says how that read ended: what came, nothing new, why it failed, or that the subscription is paused. If a read is already under way, it waits for that one.

## Summaries and limits

- A short summary takes the place of the item's sentences. A daily digest is one thread (or message, or mail) a day, one line per item with its title and link, from 8:00 unless you choose another hour.
- Only summaries use a model (the assistant's Tasks model), at most «Items summarized per day» (20); after that items come without one and the chat says so once.
- At most «Items published per task run» (20) per read and «Items published per day» (100); the rest comes on the next read or the next day.
- After «Feed subscription pauses after … failures» (5 in a row) the subscription pauses itself and the chat says so once, with how to resume it.

These are in the [work limits](tasks-routines-and-web.md#work-limits-and-continue).

## Managing them

In the chat («which feeds do I follow?», «pause the subscription to *name*», «send them by mail instead», «stop following it»), on the Mac or in the panel. Each subscription shows where its items go, its last read and its last error, with «Read now», «Send the latest 3», «Change», «Active» and «Remove». From the chat, creating, changing and removing ask for your Yes; pausing, resuming, reading now and sending the latest do not. Removing one keeps what already came.

Sites without a feed cannot be followed this way. For them, or for choices that need judgement («only the important ones»), ask for a scheduled task that reads the page with a model ([Tasks that post each new item](tasks-routines-and-web.md#tasks-that-post-each-new-item)).

## Related pages

- [Tasks, routines and the web](tasks-routines-and-web.md)
- [Voice, mail and threads](voice-mail-and-threads.md)
- [Feed, people and calls on the iPhone](../ios/feed-people-and-calls.md)

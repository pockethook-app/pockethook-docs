---
title: "Tabs and PocketHook Pro"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Tabs and PocketHook Pro

The iPhone app has up to six tabs: Chat, Phone, Feed, Dashboard, Links and Settings. Chat and Settings are free. Phone, Feed, Dashboard and Links come with PocketHook Pro, and each of them also needs a server or a setting that gives it something to show. Prices and how to buy are shown in the app and on the App Store.

## The tabs

A tab appears only when it has something to show.

| Tab | Needs Pro | When it appears |
|-----|-----------|-----------------|
| Chat | No | Always, except in the Feed mode «Feed». In that mode there is no Chat tab: each server's chat is under the Feed's «Chats» filter. |
| Phone | Yes | At least one of your servers lists the capability `chat-duplex-v1` and says calls are available. The tab also shows while a call is in progress or ringing. |
| Feed | Yes | The Feed mode is «Chat and Feed» or «Feed». The mode can be chosen once one of your servers lists the capability `feed-v1`. |
| Dashboard | Yes | At least one server has «Show in Dashboard» on and a page address that starts with `https://`. |
| Links | Yes | «Show Links tab» is on for at least one of your servers. It is on by default, and the tab appears even when it has no links yet. |
| Settings | No | Always. |

Notes:

- The Feed mode is set in Settings › PocketHook Pro › Feed. The default mode is «Chat», which shows no Feed tab. Changing the mode never moves or copies a message.
- A connection used only for messages with people and the feed (no chat with the server itself) has nothing to call and no dashboard, so it does not make the Phone or Dashboard tab appear.
- Tapping the Dashboard tab again reloads its page. Tapping the Links tab again reloads the list.
- A part of the app whose server capability is missing is absent, never shown locked. The full list of capabilities and what each one turns on is in [ios/README.md](README.md).

What a server must do for each tab:

- Phone: [protocol/calls.md](../protocol/calls.md)
- Feed: [protocol/feed-reading.md](../protocol/feed-reading.md) and [protocol/feed-writing-and-visibility.md](../protocol/feed-writing-and-visibility.md)
- Dashboard: [protocol/dashboard-tab-page.md](../protocol/dashboard-tab-page.md)
- Links: [protocol/links-mentions-and-avatars.md](../protocol/links-mentions-and-avatars.md)

How to use each tab is in [ios/feed-people-and-calls.md](feed-people-and-calls.md) and [ios/dashboard-and-links.md](dashboard-and-links.md).

## What PocketHook Pro includes

Settings › PocketHook Pro is the first row of Settings; beside it the row shows whether Pro is active. The page lists, under «Included in Pro»:

| Feature | What the page says it adds |
|---------|----------------------------|
| Feed | Threads from your servers and the people you talk to, all in one place. |
| Phone | Voice calls with your server, from the Phone tab or with Siri. |
| Dashboard | Your server's own web page, one tap away. |
| Links | Every link you receive, saved and easy to find. |

Each row opens that feature's settings (Feed mode and options; call look, sound and Siri settings; «Show in Dashboard» and page address per server; «Show Links tab»). Voice calls need Pro wherever they start: the Phone tab, an incoming call or Siri.

## Always free

The page lists, under «Always free»:

- Chat with your servers and with people, groups included.
- As many servers as you like.
- Shortcuts, Siri messages and the Share sheet.
- Notifications, questions and background results.
- The Apple Watch app.
- Settings, including «Show tab labels».

## Without Pro

When Pro is not active:

- The Phone, Feed, Dashboard and Links tabs are hidden.
- Settings › PocketHook Pro still lists the four features, each with a lock. Each one opens its page with «… is part of PocketHook Pro» and «On the free plan you can see these settings but not change them. Get Pro to turn them on.», the settings greyed out, and the buttons to get or restore Pro.
- The app works as in the Feed mode «Chat»: it tells your servers so and stops reading the feed. The mode you chose stays saved and is used again when Pro comes back. What a server sees is in [protocol/feed-reading.md](../protocol/feed-reading.md).
- A call is refused with «Voice calls are part of PocketHook Pro. Unlock it in Settings → PocketHook Pro.» The app also tells your servers to stop ringing this device for incoming calls.
- A call in progress is never cut when Pro ends; the change applies from the next call.
- Threads, saved links, dashboard addresses and call settings are kept and come back with Pro.

## Show tab labels

Settings › Navigation › «Show tab labels» shows or hides the tab names. It is on by default.

- iPhone: the tab bar sits at the bottom of the screen, with each name under its icon, and hides while the keyboard is open.
- iPad (full width) and Mac: the tabs are drawn at the top of the window, as names when labels are on and as icons when they are off. On iPad a button switches to a sidebar instead.

The foldable iPhone uses the system's tab bar; see [ios/watch-icloud-and-appearance.md](watch-icloud-and-appearance.md).

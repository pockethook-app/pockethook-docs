---
title: "Dashboard and Links tabs"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Dashboard and Links tabs

The Dashboard tab shows a web page one of your servers offers, one page per server. The Links tab collects the links your servers have sent you, from all servers in one list. Both tabs need PocketHook Pro; saving links and opening them automatically are free ([Pro and tabs](pro-and-tabs.md)). Implementers: see [A web page for the Dashboard tab](../protocol/dashboard-tab-page.md).

## Dashboard tab

Choosing a page does not change which server the chat talks to. The tab appears when you have Pro and at least one server has "Show in Dashboard" on with a valid `https` page address. A connection only for messages with people and the feed has no Dashboard page. To change a Mac Server dashboard, ask in the chat ([Mac Server dashboards](../mac-server/dashboards.md)).

**Choosing a page.** When more than one server has a page, or none is chosen yet, tap the chooser button at the top right (in the header on a wider screen) and pick a server.

- The first time, the tab opens the page of the server you are chatting with, or the first available. After that it remembers your choice on this device.
- If the chosen page is no longer available, the tab shows "Choose a Dashboard" until you pick one; it does not switch by itself.

**Reloading.** Tap the Dashboard tab again while it is open, or pull down on the page.

## Setting the page address

Settings › PocketHook Pro › Dashboard. With no server added, the screen offers "Manage servers". Each server has its own section:

| Setting | What it does |
|---|---|
| Show in Dashboard | Turns this server's page in the Dashboard tab on or off. |
| Page address | The web address of the page, shown when "Show in Dashboard" is on. The placeholder is `https://example.com/dashboard`. |

- **From pairing.** If the server offers a page, pairing fills in "Page address" and turns "Show in Dashboard" on; pairing again applies what the server sends then ([pairing and setup](../protocol/pairing-and-setup.md)).
- **Typed by you.** For a server added by hand, turn on "Show in Dashboard" and type the address; the app never guesses it.
- Only `https` addresses are accepted; any other shows a message under the field and is not saved.
- Turning the switch off is saved at once; turning it on is saved only once the field holds a valid address. The address is saved when you tap Done, leave the field or leave the screen.
- Without Pro you can see these settings but not change them ("Dashboard is part of PocketHook Pro").

## Links tab

The tab lists links from all your servers, newest first. A link is saved when a server's reply carries one (the reply's `url` field, see [reply items](../protocol/reply-items.md)) and when you open a link from a message. Each address is saved once per server; a deleted link that arrives again is saved again. Each row shows a page preview (or the address), the host, the server's name and picture, and how long ago it was saved.

Empty, the tab shows "No links yet". If the list cannot be read, it shows "Unable to Load Links" with "Retry".

With a Mac Server, the assistant can find the links it sent you too: ask in the chat or on a call ("the recipe link you sent me").

**Searching and filtering.** "Search links or servers" searches addresses, the text of the message that carried each link, and server names. With more than one server, the filter button next to the field shows one server's links, or "All". Pull down to reload.

| Action | How |
|---|---|
| Open | Tap the row. A web link opens in your browser. A link that runs a shortcut asks you first, as it does in the chat. A photo link opens in the app when Settings › Photos › "Photo links" is on; otherwise the app says photo links are turned off. |
| Copy | Touch and hold the row, then "Copy". |
| Share | Touch and hold the row, then "Share". |
| Delete | Swipe the row to the left. Deleting removes the link from the list only; it does not change anything on the server. |

Links are kept per server on the device and travel with that server's data when iCloud sync is on ([watch, iCloud and appearance](watch-icloud-and-appearance.md)).

**Showing or hiding the tab.** Settings › PocketHook Pro › Links › "Show Links tab", on by default. The switch is stored for the server selected at that moment, and the tab shows when you have Pro and at least one server has it on. To hide the tab, turn the switch off with each server selected. Links are saved whether the tab is shown or not.

## Opening links automatically

Settings › Automation › "Auto-Open URLs". Free, off by default, kept on this device only.

- When on, a web link in a server's reply opens at once in a browser view inside the app, and is also saved to the Links tab.
- Links to other apps, including shortcut links, always wait for you to tap them in the message.

## Related pages

- [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md): which links a server can send and how the app treats them.
- [Troubleshooting](troubleshooting.md): when a tab does not appear or a page does not load.

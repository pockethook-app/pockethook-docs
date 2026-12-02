---
title: Troubleshooting the Mac Server
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Troubleshooting the Mac Server

For problems on the iPhone side (missing tabs, notifications, a refused QR), see [Troubleshooting the iPhone app](../ios/troubleshooting.md).

## Order of checks

Stop at the first layer that fails; a working layer says nothing about the next.

| Layer | Check | More |
|---|---|---|
| 1. The Mac | On, logged in, awake, PocketHook open. After a power cut with FileVault, someone must type the Mac's password first. Menu bar icon dimmed with a stop sign: not serving, the menu offers «Start the server again». Warning sign: something needs attention. A stopped service starts in Network › Server. How it has gone (Maintenance › Keep running) shows interruptions of the last 30 days. | [Menu bar icons](maintenance-usage-and-costs.md#how-it-has-gone) |
| 2. The connection | Tailscale connected on the Mac and the iPhone, then «Check again» in Network › Tailscale. If enabling the route fails, your Tailscale account may need HTTPS or Serve on. Do not open Tailscale Funnel by hand on PocketHook's port; use «Access without Tailscale on the iPhone». Failing routes show in Network › Routes and Home › To review. | [Networking](networking-and-remote-access.md), [HTTPS](../quickstart/https-for-your-server.md) |
| 3. Pairing | The QR has not expired and the device is not revoked; generate a fresh QR if needed. | [Setup and pairing](setup-and-pairing.md) |
| 4. Models | Status and sign-in in Connections. A model can be signed out, out of quota or down while the network works. | [Model connections](model-connections.md) |
| 5. Actions | The person's capabilities and the macOS privacy permissions for that action. Control of apps and screen captures also need the Mac unlocked; screen captures need Screen Recording for PocketHook Mac Server (System Settings › Privacy & Security › Screen & System Audio Recording), then reopening PocketHook. Some actions ask for a «Yes» first. | [People](people-assistants-and-profiles.md), [Tools](tools-commands-skills-and-mcp.md), [Managing by chat](managing-by-chat.md) |

What an assistant reports about the server is its configuration at the start of the request, not a live test. The built-in help stays readable on the Mac when an assistant cannot answer.

## Common problems

### The Mac sleeps and the iPhone cannot reach it

Set Maintenance › Keep running › Keep the Mac awake to «While it works» (default) or «Whenever it is plugged in». A closed laptop sleeps anyway unless it has power, a display, a keyboard and a mouse connected. PocketHook never changes energy settings; How it has gone recommends some. See [Keep running](maintenance-usage-and-costs.md). To check whether PocketHook is keeping the Mac awake:

```sh
pmset -g assertions
```

### PocketHook closed and did not come back

In Maintenance › Keep running, turn on «Start at login» and «Reopen if it closes unexpectedly». Reopening covers a crash or «Force Quit», not «Quit PocketHook» or another copy taking its place.

### The menu says the server is in safe mode

After several unexpected closes in a row (3 within 10 minutes by default), the server and panel start but tasks, commands, mail, memory rebuilds and backups are held. See [Safe mode](maintenance-usage-and-costs.md#safe-mode).

1. Choose «See what happened» in the menu.
2. Fix or turn off what caused the crashes, if you can tell.
3. Choose «Resume all».

### PocketHook says a database is damaged

If the people and devices, tasks or programming tasks database cannot be opened, PocketHook stays open with the server stopped, names the file and the reason, and leaves the file unchanged. Either:

- «Restore from a backup…» (see [Encryption, backups and recovery](encryption-backups-and-recovery.md));
- replace the file with a copy, for example from Time Machine, while PocketHook is closed; or
- «Set aside and start again…»: the damaged file is kept beside a new one. If it was the people and devices database, everyone pairs again.

The decisions and operations record databases are set aside and recreated automatically; Maintenance › History and records says when.

A database file PocketHook cannot read is never set aside by itself or replaced by an empty one. When the server opens and such a file still does not open, the repair view («Set aside and start again…») or Maintenance › Diagnostics («Set aside…») offers to set it aside: after your Yes it is moved beside it with «damaged» and the date in its name, so moving it back undoes it.

With data protection on:

- If more than one database does not open with this Mac's key at launch, PocketHook does not start and sets nothing aside: it is a problem with the key, not damaged data. Quit and open it again; if it repeats, restore a backup.
- If one of an assistant's databases is damaged, Maintenance › Diagnostics offers «Set aside and start empty…» or «Restore from a backup…».
- A database found unprotected («PocketHook found … unprotected: another program changed it, or it came from outside.») is never opened, converted or set aside by itself. In the Mac's window only, choose «Restore from a backup…» or «Use this file (another program changed it)…»; at the next start PocketHook asks once more, then protects that file and uses it, keeping its earlier copy.

### PocketHook does not start, or says another copy is running

| Message at launch | What to do |
|---|---|
| «Another copy of PocketHook is starting» | Another copy is opening the same data. PocketHook tries again by itself; if it stays, quit the other copy or wait, then «Try again». |
| «This copy cannot open your data» | A copy that is not the signed app in Applications. «Quit PocketHook», then open the one in Applications, or install it again. |
| «This Mac does not have PocketHook's key» | After Migration Assistant or a keychain reset. Type the backups' recovery key in «Open with the recovery key». |
| «A newer version of PocketHook protects this data» | Install the latest PocketHook; this copy opens and changes nothing. |
| «A newer PocketHook was converting this data» | If you never installed a newer PocketHook, move the conversion file the message names out of that folder and open PocketHook again. |
| «This copy of PocketHook is incomplete. Install it again.» | Install PocketHook again; the data is kept. |

None of these deletes, empties or sets aside anything unless you choose «Set aside and start empty…», which keeps the folder whole with a date in its name. More in [Encryption, backups and recovery](encryption-backups-and-recovery.md#another-mac-or-a-reset-keychain).

### Data protection shows a problem

The state is the first row of Maintenance › Backups › «Data protection» ([its states](encryption-backups-and-recovery.md#the-states)).

| State | What to do |
|---|---|
| «Protecting your data…» or «Removing the protection…» after a power cut or a crash | Open PocketHook again; it carries on where it was. With «Start at login», it does so at login; with «Reopen if it closes unexpectedly» off, open it yourself. |
| «Data protection: needs repair» | Quit PocketHook and open it again; its window says which file to put back and how. |
| «Data protection: from a newer version» | Install the latest PocketHook. |
| «Data protection: record damaged» | Restore the server from a backup (Maintenance › Backups › «Restore…»). |
| «Protect…» greyed out | The reason is written under it: room on the disk, a verified backup, the recovery key, something running. |

### Notices in Home › To review

| Notice | What to do |
|---|---|
| «Port … is already used by another copy of PocketHook (or another program).» | Close the other copy or program, or choose another «Loopback port» in Network › Server and press «Start». |
| «Another program listens on [::1]…» | PocketHook also listens on [::1] at its ports, so «localhost» reaches it. Quit the program that took it; PocketHook tries again by itself. |
| «The device …, paired before there were people, no longer receives replies» | That device checked for replies at an old address that answered without a credential, which is gone. If you still use it, pair it again from its person's page («Link a device») and revoke the old one; if not, revoke it. |
| «Confirm the recovery key so this Mac's key can be recovered» | Type the backups' recovery key back in Maintenance › Backups › «Recovery key…». |

## Messages in the chat that explain a failure

With Network › Server › «Messages that are never lost» (on by default), the server keeps each message from the app before answering, so a reply waits until the app collects it and nothing is answered twice. See [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md).

| What you see | What happened | What to do |
|---|---|---|
| «Reply stopped.» | Someone tapped Stop. The turn, model and tool stopped; a question it had asked is withdrawn. If a tool already changed something, the note names it; it is not undone. | Nothing, or send again. |
| The reply could not be finished, and it was not repeated | The Mac restarted mid-reply; effects unknown. | Ask again if needed. |
| «Late» on a reply | The reply came after the Mac slept. Sleep is not counted against a message from the app, Siri, Shortcuts, Share or a web page. | Nothing. |
| «Shall I do it now?» | A message cut by sleep, which changed nothing, could not run again within the margin. | Yes or No. |
| «Shall I run it again now?» | A task or message cut by sleep or a restart may already have changed something. | Yes or No. |
| «Repeat it now?» | A command was running when the server stopped; outcome unknown. The question waits 24 hours, across restarts. | Yes or No. |
| «outcome unknown» | A message from the app, Share or a web page was running when the server stopped. It never runs twice. | Ask again if needed. |
| «While the server was off» | Reminders due while off, together. | Nothing. |
| A restart note after you answer a waiting question | The question predates the restart. | Ask again. |

After a sleep, a cut message that changed nothing runs again by itself up to two more times, within the task margin (2 hours by default). Nothing that may have had effects runs twice, even after a power cut. Tasks due while the server is off are covered in [Tasks, routines and the web](tasks-routines-and-web.md).

## Server status on the iPhone

The app shows whether the server is running, needs attention or is in safe mode, and how it last stopped. Administrators see everything in How it has gone (also in the panel under Server → How it runs). Other people see only safe mode, the server not receiving connections, and a failing route one of their own devices uses. See [Capabilities and health](../protocol/capabilities-and-health.md).

## Diagnostics without exposing secrets

### Export diagnostics

Maintenance › History and records › Diagnostics › «Export…» builds a .zip, shows each file first, and saves where you choose. Nothing is sent.

| File | Contents |
|---|---|
| README.txt | What the archive holds and leaves out. |
| about.json | PocketHook and macOS versions, Mac model, server mode including safe mode. |
| operation.json | Starts, stops, gaps and sleeps of the last 30 days. |
| settings.json | Settings from the configuration history, without secrets. |
| routes.json | Each route's last check and last access, without its address. |
| household.json | Assistants and people by name, with a few counts. |
| log.txt | PocketHook's macOS log of the last 24 hours, this server only. |

Tokens, keys, passwords, mail addresses, host names, IP addresses and what people write are left out; home folders appear as `~`. It still names your assistants and people; read it first.

### The macOS log

Activity page lines (names, counts, errors, never what people write) also go to the macOS log. To share them, use [Export diagnostics](#export-diagnostics): its `log.txt` holds the last 24 hours of this server's log.

Retention of logs and records is set in Maintenance › History and records › Log retention; conversations and memories are never affected. See [Logs and diagnostics](maintenance-usage-and-costs.md#logs-and-diagnostics).

### What not to share

Do not paste device tokens, pairing QR codes, API keys or your server's address. The export leaves these out; screenshots and copied log lines may not.

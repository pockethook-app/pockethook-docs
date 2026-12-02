---
title: Guided setup and pairing iPhones
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x; iPhone app 2.0
status: stable
---

# Guided setup and pairing iPhones

Two guided flows live under **Home › Guided setup**: «Set up your Mac» (once, for the owner) and «Create your assistant» (for every assistant). iPhones pair with a single-use QR code. The wire format is in [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md).

## The flows

| Row | Button |
|---|---|
| Set up your Mac | «Start…», «Continue…» (paused) or «Review…» (with a «Done» badge) |
| Create your assistant | «Start…» or «Continue…» («Finish creating *name*», «You stopped at step *n* of *total*») |

«Create your assistant» also opens from «New assistant» in **Home › Assistants**, from «Create their assistant» in the last step of «Add user», and from «Create their assistant» › «Create…» on the page of a person with no assistant.

«?» opens the guide; «Save and continue» saves; «Continue later» keeps your place. Nothing goes to a model without asking.

## Set up your Mac

| # | Step | What you do |
|---|---|---|
| 1 | Welcome | Choose the interface language; «Begin». |
| 2 | You | Name (1 to 60 characters) and picture (PNG, JPEG or HEIC; cropped to a square, metadata removed). |
| 3 | Intelligence | Add model connections: Apple Intelligence, a ChatGPT account, an API key or a local server, through «Add a connection». See [model-connections.md](model-connections.md). |
| 4 | Connection | Connect Tailscale on the Mac and the iPhone. See [networking-and-remote-access.md](networking-and-remote-access.md). |
| 5 | Security | Encryption and backups (below). |
| 6 | Running | «Start at login» and «Keep the Mac awake» (below). |
| 7 | Ready | Summary with «Change» per item and «Still to do: …»; «Create your assistant» finishes. Encryption shows «Active» once the data is protected; the encrypted volume is listed as still to do only when FileVault is on. |

**Security.** «Encrypt PocketHook's data» (on by default) turns on data protection, with or without FileVault: «Encrypt and continue» asks you to type the backups' recovery key back, then PocketHook restarts and the server is protected. With FileVault, the step opens again after that restart for the encrypted volume, which has its own recovery code; without FileVault the step says «The encrypted volume needs FileVault; the rest of the protection is put in place.» and offers «Open FileVault settings». «Choose folder…» sets a daily encrypted backup folder and shows the backups' own recovery key once. Details: [encryption-backups-and-recovery.md](encryption-backups-and-recovery.md).

**Running.** «Start at login» opens PocketHook at login and reopens it if it quits unexpectedly. The choice applies when you finish with «Create your assistant», or with «Continue later» once you have saved this step. «Keep the Mac awake»:

| Option | Effect |
|---|---|
| Never | The Mac sleeps per its own settings. |
| While it works | No sleep while work is under way or a task is due soon. |
| Whenever it is plugged in | No sleep on power; on battery, only while it works. |

PocketHook never changes the Mac's energy settings; a closed lid still sleeps unless power, a display, a keyboard and a mouse are connected.

## Create your assistant

| # | Step | What you do |
|---|---|---|
| 1 | Name | Name (1 to 60 characters) and optional picture. |
| 2 | For whom | «Personal» or «Shared» (at least two people, with a category). The assistant is created here. «More options» › «Start with this Mac's models» can be set only now. |
| 3 | Personality | Tone, form of address, language and "What for", then «Draft with the model» (names the model and whether it may cost money); at most 8 KB. Or skip it and set it up from the iPhone chat. |
| 4 | Model | Choose the main model. If it cannot answer, «Choose an available model» and «Connect a model…». |
| 5 | What it can do | «Remember useful information», «Reminders and tasks», «Shortcuts on your iPhone», «Talk to *name* on this Mac». |
| 6 | iPhone | Checklist, then «Scan the QR with your iPhone»; «Change» picks another person, assistant or address. «iPhone paired» when scanned. |

Access to this Mac, a mailbox and MCP start off. «Finish» opens the assistant's page (Home, with a «Next step» card, for your first). More in [people-assistants-and-profiles.md](people-assistants-and-profiles.md).

**Re-running.** «Review…» keeps existing data. Starting a new assistant while one was left after step 2 asks «You left *name* half set up»: «Finish it» or «Start another one». After a restart a step asked for, the flow reopens.

## Link an iPhone with a QR code

On the Mac: **Users › the person › Devices** › «Show QR code», or «Link a device» › «QR code…» (a menu to pick the assistant when there are several). On the iPhone: **Settings → Servers → Manage servers → Add server → Scan QR** ([ios/servers-and-settings.md](../ios/servers-and-settings.md)).

Options above the QR: **Device name** (default "iPhone", at most 60 characters), **Valid 24 h (to send it)**, **Address for this device** (verified HTTPS addresses; public ones marked), **New QR**. «Save QR image…» saves a PNG.

| QR | Lifetime |
|---|---|
| Shown on the Mac | 5 minutes |
| «Valid 24 h (to send it)» | 24 hours; on a public address only with «QR codes valid 24 h through a public route» on (Network › Routes › Public routes…) |
| Moving a device to a new address | 10 minutes, one device |

Every QR is single use, never outlasts a person's temporary access, and is cancelled by a newer QR for the same person and assistant, by closing the sheet, or by «Invalidate». Cancelling never revokes paired devices. Whoever scans it first gets that person's access.

| Message instead of a QR | What to do |
|---|---|
| Start the server before generating a QR. | Start the server. |
| No HTTPS address found. Publish this server with Tailscale Serve first, or add a route. | Set up an address ([networking-and-remote-access.md](networking-and-remote-access.md)). |
| The route *name* has not passed its check yet: check it in Network › Routes. | Check it there. |
| QR codes valid 24 h are off for public routes (Network › Routes › Public routes…). | Turn 24 h off, pick a private address, or allow it there. |
| A warning about local models | The profile allows only this Mac's models; pick an address that does not decrypt traffic outside this Mac. |

If pairing fails, check Tailscale on the iPhone too; see [troubleshooting.md](troubleshooting.md).

**Other ways to pair.** An administrator can ask their assistant for a QR ([managing-by-chat.md](managing-by-chat.md)). A paired device can request a 5-minute QR for another device of the same person and assistant with `POST /app-pairing/code`. A person already using an assistant here on a recent app gets a new one without a QR after saying yes (offer lasts a week); see [protocol/first-party-features.md](../protocol/first-party-features.md#new-connections-without-a-qr). A device added by an administrator triggers a «New device» message and shows "added by *name*".

**People without an assistant** get «Show QR code» too; choosing «Later» in «Add user» notes «Until they have an assistant, their iPhone can be linked for messages and the feed only.» That iPhone has messages and the Feed only and is listed as "Messages and feed". An assistant given later appears on it without a new QR.

## Revoke a device

Each device has its own credential. In **Users › the person › Devices**, «Revoke» › «Revoke *name*» cuts that device at once; other devices keep access. People can revoke their own from their dashboard ([dashboards.md](dashboards.md)).

## Encryption fingerprint

New QRs carry the server's identity; the app then refuses a server with a different one. A device paired without it (before the server had its end-to-end identity) keeps plain HTTPS until it scans a new QR, to pair again or to follow a move; the server does not move it by itself. Compare it with «Server fingerprint» in the menu bar's «Encryption and recovery». See [protocol/first-party-features.md](../protocol/first-party-features.md#end-to-end-encrypted-connection).

The identity stays the same with data protection on or off: protecting, turning it off, restoring a backup or making a new key never changes the fingerprint, so iPhones stay paired. If the identity is ever missing while iPhones are paired, PocketHook does not make a new one silently: a repair screen asks for Touch ID or the Mac's password and says that no backup holds it and that every iPhone must scan a new QR.

## Moving devices to a new address

1. In **Users › the person › Devices**, press «Move to another address…» (shown only when another verified address exists).
2. Choose the «New address». A one-use QR for that device lasts 10 minutes.
3. Scan it on that device. It confirms through its current address, then switches; credential, chats and settings stay.

A confirmed move waits up to 7 days for the device. The request is `POST /pairing/relocate`, capability `relocate-v1`: [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md#moving-to-a-new-address-relocate-v1).

Related: [protocol/pairing-and-setup.md](../protocol/pairing-and-setup.md) (QR payloads, `POST /app-pairing/redeem`, refusals), [reference/glossary.md](../reference/glossary.md).

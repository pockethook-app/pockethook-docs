---
title: "Installing and updating"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Installing and updating

The PocketHook Mac Server is a signed, notarized disk image published on the [releases page](https://github.com/pockethook-app/pockethook-mac-server/releases) of the `pockethook-app/pockethook-mac-server` repository on GitHub. After you install it, it updates itself from the same releases.

## Requirements

- A Mac with Apple silicon running macOS 27.0 or later.
- An internet connection to GitHub, for the download and for update checks.

## Download

Only ready-to-run downloads are published, not the source code. Each version is a disk image (`.dmg`) signed with an Apple Developer ID certificate and notarized by Apple. To get it, open the [releases page](https://github.com/pockethook-app/pockethook-mac-server/releases) and download the disk image of the latest release. Each release has its own page with its notes; «What's new» in the Updates settings opens the page of the version you run.

## Install

1. Open the downloaded disk image.
2. Drag PocketHook to the Applications folder.
3. Eject the disk image.
4. Open PocketHook from Applications.

On the first open, macOS may ask you to confirm that you want to open an app downloaded from the internet. Guided setup follows: see [Setup and pairing](setup-and-pairing.md).

If you move the Mac Server to another Mac with Migration Assistant, quit PocketHook on the old Mac first; with data protection on, the new Mac asks for the backups' recovery key. Backups and restoring: [Encryption, backups and recovery](encryption-backups-and-recovery.md).

Only one copy of PocketHook runs a server's data at a time: a second copy that finds another one running says why it did not start, in its own window ([Troubleshooting](troubleshooting.md#pockethook-does-not-start-or-says-another-copy-is-running)). An older version that finds data a newer one already protected refuses to start and changes nothing: install the latest.

## Updates settings

Maintenance › Keep running › Updates:

| Item | What it does |
| --- | --- |
| «Version» | The version this Mac runs (for example 0.1.187), with «What's new», which opens that version's release page. |
| «Acknowledgements» | Under the version: the open-source software and data PocketHook is built with, among them SQLCipher (its databases), Sparkle (its updates) and the model prices from models.dev. «Show…» opens each licence in full. |
| «Check for updates» | On by default. Looks for a new version about every 4 hours. With it off, nothing is looked for until you press «Check now». |
| «Install updates automatically» | On by default. Downloads a new version, checks its signature, and installs it when nothing is under way. It only works while «Check for updates» is on. |
| «Check now» | Looks at once and says what it found: «You have the latest version.», the new version, or why it could not check (for example «Couldn't check: …»). Below it, the section shows when it last checked. |
| «Install now» | Shown when a version is ready. If something is under way, it lists it and asks you to confirm, because installing stops it; PocketHook then installs and reopens. |
| «Download and install…» | Shown when a new version is available and «Install updates automatically» is off. It opens the update window, where you install the version yourself. |

Both switches can always be turned off. With «Install updates automatically» off, a new version is only announced (here and as a line in «To review» on Home, no window opens), and a downloaded version waits for «Install now» or for PocketHook to quit. Turning it on again lets a downloaded version install at the next [free moment](#when-an-update-installs).

In the panel, administrators find the same in Server → How it runs › «Updates» (the version, «What's new», both switches and «Check now»); installing right away is done on the Mac.

You can also ask an assistant on your Mac Server to change either switch, check, or install a ready version. Turning a switch on, checking and installing wait for your Yes; an install it asked for also waits for the current reply or call to end. See [Managing by chat](managing-by-chat.md).

## When an update installs

Installing ends the running server for a moment, so a downloaded update waits until nothing is under way. The Updates section says why, for example «Will install when the call ends.» or «Will install when nothing is under way: 2 tasks.».

It waits while any of these is running:

- a voice call;
- a reply being written, in the chat or by mail;
- a task, or a task due to start within the next minute;
- a command or a coding task;
- a backup or a restore;
- a file arriving (an upload);
- a Linux image being prepared, or a change to a Linux machine;
- a move of the container data;
- a maintenance operation started from the chat;
- a memory rebuild;
- results waiting for an iPhone that asked for them a moment ago.

| How it installs | When |
| --- | --- |
| By itself | Nothing on the list running, no new requests for about 2 minutes, and the server open for at least 2 minutes («Will install after a couple of quiet minutes.»). |
| From the update window, or asked of an assistant | As soon as nothing on the list is running. |
| «Install now» | At once, after you confirm what it would stop. |
| Quitting PocketHook | On quit; it opens as the new version. |

PocketHook then reopens by itself; connected iPhones see a short gap.

If an update has waited 24 hours without a free moment, it is not forced: a line in «To review» on Home and a note in the Updates section say since when it has waited, and you decide with «Install now».

If an install fails (for example, an authorization was cancelled), the server keeps serving, the Updates section says why, and the next check finds the version again.

## Verification of updates

A version installs only if it passes both checks:

- The list of versions and each version's disk image carry a valid signature made with the PocketHook release key, whose public half is built into the app.
- The app inside the disk image is signed with PocketHook's Apple Developer ID certificate.

Updates come only from the official repository's releases. If the list of versions is not found there, «Check now» says «The list of versions was not found on GitHub.».

## Moving the copy out of Downloads or a disk image

A copy opened from the disk image or the Downloads folder runs from a read-only or temporary location and cannot update. The Updates section then shows «Move PocketHook to the Applications folder to receive updates.» instead of the settings. Quit PocketHook, drag it into Applications, and open it from there; checks start again. Until then it registers nothing to open at login or to reopen by itself either: Home › «To review» says so, and «Start at login» chosen meanwhile is applied when you open the copy in Applications.

Only the copy from the public download updates itself; any other copy says so in the Updates section.

## Related pages

- [Mac Server overview](README.md)
- [Setup and pairing](setup-and-pairing.md)
- [Maintenance, usage and costs](maintenance-usage-and-costs.md)
- [Troubleshooting](troubleshooting.md)
- [Conventions and versioning](../reference/conventions-and-versioning.md)

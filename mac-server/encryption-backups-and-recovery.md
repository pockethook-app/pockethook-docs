---
title: "Encryption, backups and recovery"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.187 and later
status: stable
---

# Encryption, backups and recovery

Data protection comes with beta 0.1.187. A server that existed before converts nothing by itself: Maintenance › Backups › «Data protection» shows its state, with a notice you can close («Protect my data» or «Complete the protection»).

| | Data protection | Encrypted volume (optional) | Backups |
| --- | --- | --- | --- |
| Protects | What PocketHook keeps for you on this Mac | The same data, inside a disk image | Copies of the server in another folder |
| Turn it on | Guided setup, «Security and backups» › «Encrypt PocketHook's data» (on by default); later, Maintenance › Backups › «Data protection» | The same switch, when FileVault is on; later, «Encryption and recovery» in PocketHook's menu bar menu | Guided setup, «Security and backups»; later, Maintenance › Backups |
| Secret you keep | The backups' recovery key | Recovery code (64 lowercase hexadecimal characters) | Backups' recovery key (26 characters) |
| Requires | Nothing more; with or without FileVault | FileVault | A folder, ideally off this Mac |

Data protection and backups share one recovery key; the encrypted volume's recovery code is a different secret. Keep both outside this Mac.

## Data protection

PocketHook encrypts what it keeps for you with a key that macOS gives only to the signed PocketHook app. Another program you run, even as your macOS user, finds what is encrypted unreadable, and macOS does not give it the key.

### What it says publicly

> On your Mac, PocketHook keeps encrypted what it stores for you: your chat history, memory, mail and attachments, the files that reach it, the output of commands and routines, the text it indexes from your documents, and its own keys and settings. The key is one that macOS gives only to the signed PocketHook app, with or without FileVault. Its backups are encrypted too, also on iCloud Drive, and its connection to your iPhone is end-to-end encrypted. Your own folders stay as they are: the folders you let an assistant use, iCloud Drive, external disks and network drives, and any file an assistant saves there. Also outside this protection: the files your assistants, coding tools and commands work on and the records those tools keep for themselves, what you send to a cloud model, copies made before you turned this on (such as Time Machine), and any program you allow to control or record your screen or that has administrator control of your Mac.

This is true only:

- with the protection on («Data protection: on» or «Data protection: on, with encrypted volume»);
- on a server that had data before it was protected, once «Finish…» has removed the unencrypted copies from before (see [Finish](#finish)). On a new server protected in the guided setup, PocketHook removes its own copies by itself when the protection completes;
- with an iPhone app that refuses an unencrypted answer from a server it paired with by QR code (PocketHook 2.0 for iPhone).

With the protection off, none of it applies: see [With the protection off](#with-the-protection-off).

### What is encrypted

- Its databases: conversations, memory, mail, people, tasks, the feed.
- The files that reach it: uploads, mail attachments, what the iPhone sends.
- The output of commands and routines, and their temporary files.
- The text it indexes from your documents. The original in your folder is not touched.
- Its own keys and settings.

Its backups are encrypted as always, also on iCloud Drive, with a key Apple does not have. The connection with the iPhone is end-to-end encrypted with the protection on or off.

### What stays readable

PocketHook does not encrypt your own folders: the folders you let an assistant use, iCloud Drive, external disks and network drives, and any file an assistant saves there. Inside PocketHook's data folder, these also stay readable, because other programs use them where they are:

| What | Why it stays readable |
| --- | --- |
| The assistants' workspaces (dashboards, projects, notes) | Commands, coding tasks, Linux machines, the dashboard's own server and you in the Finder use them. A dashboard page changed outside PocketHook gets none of your data until you allow it. |
| The working folders of coding tasks, and what Codex, Claude Code and OpenCode keep for themselves (their transcripts) | They belong to those programs. |
| The folders of your commands, and the records of tasks run in the Linux machines | Commands run there; the machines read them. |
| The sign-ins of the Linux machines and their SSH keys | The machine and `ssh` use them where they are. If you do not want that, sign in on the Mac instead. |
| The working folders of MCP servers | They may keep their own tokens there. |
| The browsing data of an assistant with «Keep cookies between visits», and the folders of Chrome and Playwright | They belong to the browser; the first one holds that assistant's sessions on the sites it visits. |
| The secrets a command gets while it runs | They are in its environment, which another program of the same macOS user can read while it runs. |
| A few copies some tools need for seconds: the system voice's audio, a shortcut's input, browser downloads until PocketHook takes them, a diagnostic archive (already redacted), the rules of an approved page read, and large web answers in the temporary folder | The tool needs a file with a name. |
| Copies made before you protected it: Time Machine, the Mac's local snapshots, older PocketHook backups | PocketHook cannot change them; «Finish…» explains how to remove them. |

Also outside this protection:

- What you send to a model in the cloud leaves this Mac as that model needs it ([People, assistants and profiles](people-assistants-and-profiles.md) has «What may leave this Mac»).
- A coding agent at «Full access» runs without a sandbox ([Programming agents and Linux machines](programming-agents-and-linux-machines.md)).
- With «Shortcuts can use my memory and messages» on, shortcuts you made answer with your memory and messages, whatever program runs them.
- A dashboard page that puts into its HTML data any program can write (a JSON file in the workspace) can run what another program wrote there.
- Your iPhone's own backups and iCloud follow Apple's settings for them.
- Any program you allow to control or record your screen, or that has administrator control of your Mac.

### Spotlight and Time Machine

With the protection on, Spotlight finds nothing of what is encrypted, only what stays readable. Time Machine copies the encrypted files as they are; its copies from before you protected stay unencrypted. «Leave what can be made again out of Time Machine» (see [Time Machine](#time-machine)) is unchanged.

### The states

The first row of Maintenance › Backups › «Data protection» says which one this Mac is in.

| State | Meaning |
| --- | --- |
| «Data protection: off» | Nothing is encrypted by PocketHook. «Protect my data» encrypts it. |
| «Data protection: to complete» | The same, with this Mac's key made and not used yet. |
| «Protecting your data…», «Removing the protection…» | A change under way. Do not turn off the Mac; if it is cut off, open PocketHook again and it carries on where it was. |
| «Data protection: on» | Protected. With FileVault off it may add «The encrypted volume needs FileVault; the rest of the protection is in place.» |
| «Data protection: on, with encrypted volume» | Protected, and inside the encrypted volume. |
| «Data protection: partial» | The data is in the encrypted volume, but its databases are not yet encrypted with this Mac's key. «Complete the protection» does it. Nothing converts by itself. |
| «Data protection: needs repair», «from a newer version», «record damaged» | Nothing can be changed there; see [Troubleshooting](troubleshooting.md). |

### Turning it on

On a new server: keep «Encrypt PocketHook's data» on in the guided setup and type the backups' recovery key back when asked. PocketHook quits and opens again, and the server is protected. Turned off there, nothing is written and the data stays unencrypted. If you leave it on but do not finish (for example «Not now» on the recovery key), Maintenance › Backups › «Data protection» offers «Protect my data» until you do it or hide it with «Not now».

On a server with data: Maintenance › Backups › «Data protection» › «Protect my data» (or «Complete the protection») offers «Protect…» once these are met, and lists any that is not:

- room on the data's disk for the databases and 5 GB more (in the encrypted volume, the room of the volume and of the disk that holds it);
- a backup made since PocketHook last opened, checked with «Verify now»;
- the recovery key made and typed back;
- with the encrypted volume, its saved recovery code checked;
- nothing running.

The sheet asks you to type the backups' recovery key. With «Protect and restart», PocketHook makes one more backup and verifies it (if that fails, nothing changes), then quits and opens again. At that start it encrypts its databases, keys and settings before serving anything; then it serves as usual while it encrypts its files one at a time. The section shows how many are done, and pauses when the disk would have less than 5 GB free. Encrypting makes PocketHook a little slower; in normal use you will hardly notice.

### Turning it off

With the protection on, «Turn the protection off» offers «Turn off…», only in the Mac's window. PocketHook asks for Touch ID or your Mac's password at that moment, makes a backup and verifies it when a backup folder is chosen (without one, the confirmation says no backup is made), then quits and opens again to decrypt its databases, files and settings and put its keys back in the login keychain. With the encrypted volume, the data first leaves it: PocketHook needs room for a full copy and 5 GB more, and the volume stays, unused, until you remove it.

Your iPhones stay paired with the same fingerprint. The iPhones of administrators with notifications on get one notice; Home › To review says it on the Mac.

### With the protection off

- Databases and files are on this Mac unencrypted: other programs you run can read them, and Spotlight indexes the text of uploads, attachments and documents.
- Saved secrets and the server's identity are in your login keychain. If another program asks for them, macOS shows «Allow»: do not accept it.
- PocketHook's settings can be changed from outside, for example with `defaults write`.
- Its backups are still encrypted, and the iPhone connection is still end-to-end encrypted.

### A readable copy

With the protection on, «Export a readable copy» offers «Export…»: choose the databases and a folder, pass Touch ID or your Mac's password, and PocketHook writes them decrypted into a new folder named «PocketHook readable copy» with the date. That copy is not protected: delete it when you are done. A folder inside PocketHook's data or its backups' folder is refused.

Single files have their own export while the protection is on: «Export a copy…» on a document (in place of «Show in Finder»), «Export the function…» on a learned function, and «Export the output…» on a command run. Moving an assistant's folder out of PocketHook's data says first that it will no longer be encrypted.

### Unencrypted files found

A file PocketHook keeps encrypted that turns up unencrypted (another program changed it or put it there) is not used. It is listed under «Unencrypted files found» with «Encrypt and use», «Encrypt and use all» when there are several, and «Leave it out», which moves it aside without deleting it. A database found unprotected at launch is asked about in the Mac's window instead, with «Restore from a backup…» or «Use this file (another program changed it)…».

### Finish

Once the first backup after protecting has passed «Verify now», «Finish the protection» offers «Finish…» while something from before is left. Its line says «Unencrypted copies from before are still on this Mac. Finish removes them.» while such copies remain.

The sheet lists each item with what it is, where, its size and date:

- unencrypted copies of the databases, kept until now in case the conversion had to be undone;
- the old keychain items and identity, and the old sealed copies of the secrets;
- the coding agents' old sign-in folders, and old web rules;
- damaged files set aside and files left out (not selected by default);
- the key that opened backups made before (offered only when none of those backups is left in the backup folder; not selected by default).

«Delete selected…» asks once (it cannot be undone), makes a backup and verifies it when a backup folder is chosen (if that fails, nothing is deleted), and removes only what is still exactly what was listed. No Touch ID: removing exposes nothing.

What PocketHook cannot remove, the sheet explains without a button:

- backups made before protecting, in the backup folder: delete them in the Finder;
- Time Machine and the Mac's local snapshots, which keep the unencrypted databases from before. List them with `tmutil listbackups` and `tmutil listlocalsnapshots /`, remove local snapshots with `tmutil deletelocalsnapshots`, or accept them;
- what Spotlight indexed before, which goes as those files change or are removed;
- what was exposed before protecting: the iPhone notifications of a device that kept its old registration (turn them off and on in that iPhone), and mail passwords and provider keys (change them if you want). The server's signing identity is not changed, since that would mean pairing every iPhone again.

A new server protected in the guided setup removes its own copies by itself, with a line in Activity.

### If the power goes while it converts

Nothing is lost. Open PocketHook again and it carries on where it was, in either direction. If protecting the databases cannot finish at that start, PocketHook puts them back as they were and serves as before. «Data protection: needs repair» says when a file has to be put back by hand, and the window says which file and what to do.

### Another Mac, or a reset keychain

With the protection on, this Mac's key stays in this Mac's keychain, locked with the recovery key too. This Mac's keys are kept for this device only, so Migration Assistant does not move them. Opening the data after Migration Assistant or a keychain reset asks for the recovery key («Open with the recovery key», in «Encryption and recovery»), and so does restoring a backup on another Mac. With the encrypted volume, keep its recovery code at hand as well.

### What an assistant can do

Explain this page and say where each thing is. Protecting, turning off, exporting and «Finish…» happen only in the Mac's window, never from the chat, a call, the web settings panel, the iPhone or Shortcuts. A «Yes» in the chat does not count for them.

## Encrypted volume

An optional extra layer: databases, files, preferences, managed account homes and temporary files live in an encrypted disk image, opened at launch by this Mac's hardware-protected keys or the recovery code. Until then the server shows «The server is locked». With data protection on, the databases and files inside the volume are encrypted with this Mac's key as well.

New pairing QR codes include the server's identity («Server fingerprint»). A connection that has used end-to-end encryption keeps requiring it; devices paired without it keep HTTPS with a bearer token. See [Setup and pairing](setup-and-pairing.md), [Transport and auth](../protocol/transport-and-auth.md) and [First-party features](../protocol/first-party-features.md#end-to-end-encrypted-connection).

**Requires** FileVault with the home volume encrypted (setup offers «Open FileVault settings»), an up-to-date iPhone app, and no running tasks (preparation restarts the server). Without FileVault, the rest of data protection is still put in place.

**Turning it on** (setup «Encrypt PocketHook's data» with FileVault on, or «Encryption and recovery»):

1. «Prepare encryption…». The original profile is kept until recovery is verified.
2. «Copy recovery code» and store it outside this Mac.
3. Confirm «I saved recovery outside this Mac».
4. Enter the code and choose «Verify recovery and activate».
5. At «Encrypted profile active», pair each iPhone again with a new QR code.

Without FileVault, «Prepare encryption…» says «Enable FileVault and encrypt the Mac user’s home volume before activation, then retry.» and changes nothing; the server keeps running. Before activation, «Cancel preparation and keep the original» goes back and the server starts again as it was; a resumed preparation asks for the saved code or offers a new one. External folders and earlier backups are not changed.

## Recovery code

The encrypted volume's code. PocketHook never stores it readably or gives it to an assistant. Lost, with the Mac unable to open the profile, only a backup brings the server back.

- **«Check the saved recovery code»** says whether a code still opens this profile. Nothing changes.
- **«Generate a new recovery code…»**, then «Generate a new code». The old code stops working, but earlier copies (such as Time Machine's) still need it. Type the new one back and confirm «I have saved the new code». If the Mac cannot confirm it is saved, keep both until a check after a restart accepts the new one.

## If it cannot be unlocked

PocketHook keeps trying and never opens an empty or unencrypted replacement. Unlock this Mac, or use «Unlock and verify» with the code. After more attempts, «If you cannot unlock it» offers:

- **«Start with an empty server on this Mac…»**: no people, assistants or conversations; pair every iPhone again.
- **«Restore from an encrypted backup…»**: starts empty and opens Maintenance › Backups; «Restore from a backup» asks for the file and the backups' key.

Both move the profile, unchanged, to a dated folder beside it with a note on putting it back.

**«Put a profile back…»** («Put this profile back…» when locked) lists them; on confirm, the current server is set aside the same way. Moving folders by hand is not enough.

A server without the encrypted volume keeps settings and saved keys outside its folder; they are removed when an encrypted profile opens, so back it up first.

## Backups

Made while the server works and checked after writing, backups always hold people, profiles, assistants, conversations, memories, mail, tasks, programming tasks' records, webs and projects with versions, functions and settings.

### Setting them up

1. Maintenance › Backups › «Choose folder…»: an external disk, NAS or iCloud Drive, not this Mac's disk.
2. Store the recovery key (26 characters, shown once) outside this Mac.
3. Type it back in «Recovery key…». Until then, Home › To review and the menu bar ask for it.

PocketHook never keeps the key. It is needed on another Mac or when credentials are included. Its lock is hybrid post-quantum (ML-KEM-768 together with X25519; [what encrypts what](../reference/cryptography.md)), so a backup someone keeps today stays closed to a future quantum computer too. «New recovery key…» applies once typed back; older backups keep the old key, and opening a backup also tries the earlier keys this Mac knows.

**This Mac's key.** Each server also has a key of its own in this Mac's keychain, which only the signed PocketHook app can ask for; data protection encrypts with it. Once you confirm the backups' recovery key, PocketHook locks this key with it too, so a move to another Mac or a keychain reset can recover it; until then Home › To review shows «Confirm the recovery key so this Mac's key can be recovered». If the key is lost while nothing is encrypted with it, PocketHook makes a new one by itself and says so in Activity.

### Schedule and retention

In «Settings…» («Hour, waiting and copies kept»); «Reset» restores the defaults.

| Setting | Default | Options |
| --- | --- | --- |
| How often | Every day | Every day, Only by hand («Back up now») |
| Daily backup after | 03:00 | Any hour |
| Idle before it starts | 10 min | No wait, 5, 10, 30, 60 min |
| Daily backups kept | 7 | 1, 3, 7, 14, 30 |
| Weekly backups kept | 4 | 0, 2, 4, 8, 12 |
| Monthly backups kept | 6 | 0, 3, 6, 12, 24 |
| Warn without a backup after | 3 days | 1, 2, 3, 7, 14 days, Never |
| Data before a restore kept (Advanced) | 7 days | 1, 3, 7, 14, 30 days |

Idle means no requests. The Mac stays awake during a backup; a missing disk makes it wait. Retention removes only this server's backups. «Verify now» («Verify the last backup») decrypts the newest backup to a temporary folder and checks every database (with data protection on, also a sample of its encrypted files); it never restores.

With data protection on, the backup's databases stay encrypted with this Mac's key, and the backup carries that key locked with the backup's own key. Whoever has the recovery key and a backup can read the protected data, so keep the recovery key as safe as the backups. Just before protecting starts, and just before turning it off, PocketHook makes one backup and verifies it when a backup folder is chosen; if it fails, nothing changes. While PocketHook is converting the data, no restore is prepared and no daily backup runs; if that lasts more than a day, Home › To review says so.

### What goes in

| Setting | Default | Notes |
| --- | --- | --- |
| Include decisions.db | Off | Each message's decisions and costs. |
| Include chat attachments | Off | Attachments are kept 30 days, up to 1 GB per person. |
| Include the folders of coding tasks | Off | Up to 1 GB per task. |
| Include credentials (Advanced) | Off | Account keys and sign-ins. Needs a confirmed recovery key; such backups open only with it. |
| Allow cloud folders (Advanced) | On | Encrypted with a key Apple does not have. Off, cloud folders cannot be used. |
| Back up even when a disk is nearly full (Advanced) | Off | Off, no backup starts if it would leave less than 512 MB free on this Mac's disk or the backup folder's disk. |

Never included: local models, Codex and Claude Code sign-ins, command output, and outside folders (listed in the restore preview; copy them separately).

Deleted data stays in earlier backups, Time Machine and the pre-restore folder until rotated out; restoring an older backup brings it back.

### Restore

On the Mac only. Nothing changes until the last confirmation.

1. Maintenance › Backups › «Restore…», then «Choose a backup…».
2. If it was made on another Mac or carries credentials, type the recovery key and choose «Open». A backup made by a newer PocketHook than this one is not opened and says so: update first.
3. The preview shows date, version, people, assistants, devices and what is missing.
4. «Prepare the restore» unpacks and checks it.
5. «Restore…», then «Restore and open again». The server is replaced, never merged, and PocketHook reopens.

Previous data is kept in a folder named in the confirmation for the «Data before a restore kept» period. Keys and sign-ins this Mac still has stay. A restore writes every database and encrypted file again for the server it goes to (with that server's key, or plain when its data is not protected) and checks each one before it is ready, so ids and links already given stay the same. A file that cannot be read is named instead of failing the whole restore. A prepared restore that waits for a missing key can be discarded with «Discard» in Maintenance › Backups (it is moved aside, not deleted), and preparing a newer restore moves an older one aside too.

In the web settings panel, administrators get Server › Backups (status, «Back up now», settings); each person's panel says where their data is backed up.

## Moving to another Mac

1. On the old Mac, confirm the recovery key and choose «Back up now» (turn on «Include credentials» first to bring account keys and sign-ins).
2. On the new Mac, install PocketHook ([Install and updates](install-and-updates.md)), choose «Restore from a backup…» and type the key.
3. Home › To review shows «This server comes from another Mac» until «Done, I have reviewed it». Check:
   - The address: give the new Mac the old one's Tailscale name and retire the old one, or pair the iPhones again ([Networking and remote access](networking-and-remote-access.md)).
   - Grant privacy permissions again.
   - Folders, calendars and lists the assistants use.
   - Download Ollama or LM Studio models.
   - Sign in to Codex and Claude Code; enter keys accounts ask for ([Model connections](model-connections.md)).

If you use Apple's Migration Assistant instead, quit PocketHook first.

## Time Machine

In Maintenance › Backups › «Settings…» › Advanced:

- **«Leave what can be made again out of Time Machine»** (on): excludes local models, coding agents' sign-ins, coding folders and snapshots, command output and backup temporary folders. Databases stay in.
- **«Leave the encrypted image out of Time Machine»** (with the encrypted volume): otherwise the whole image is copied hourly when it changes.

Copies of the encrypted volume open only with the recovery code current when made. With data protection on, Time Machine copies the encrypted files as they are; with it off, Time Machine keeps the server's saved keys, protected by your Mac's password, and its databases unencrypted.

## Related pages

- [Maintenance, usage and costs](maintenance-usage-and-costs.md)
- [Troubleshooting](troubleshooting.md)
- [Security for servers](../protocol/security-for-servers.md)
- [Cryptography: what encrypts what](../reference/cryptography.md)
- [Glossary](../reference/glossary.md)

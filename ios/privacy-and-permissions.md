---
title: "Privacy and permissions"
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Privacy and permissions

PocketHook is the iPhone app for the server you run: no PocketHook account, no advertising, no third-party analytics SDK, no tracking. Your messages, answers and attachments go only to the servers you add. Only two optional features involve anyone else: iCloud sync and the push relay.

## Where your data goes

### The servers you add

The app connects to your servers over [HTTPS](../quickstart/https-for-your-server.md). Messages, conversation identifiers, answers and attachments you send go to that server; its operator decides how they are processed, kept and shared. Nothing passes through a server operated by PocketHook.

- Each server's token is kept in the device Keychain, shared only with the app's own extensions.
- The setup QR code holds a temporary, single-use code, not the permanent token ([pairing](../protocol/pairing-and-setup.md)).
- Removing a server deletes only its local credentials, not data the server holds.

On a PocketHook Mac Server you added by scanning its QR code the connection is end-to-end encrypted ([what encrypts what](../reference/cryptography.md)), each person has their own account, and the administrator cannot read others' conversations through PocketHook. The Mac may send your messages, attachments and voice to the model, speech and voice providers its administrator connected. You can [limit what leaves the Mac](../mac-server/people-assistants-and-profiles.md).

### iCloud, if you turn sync on

Optional, per server. Settings, conversation identifiers, delivered messages and saved links go to your private iCloud database; address and token only through iCloud Keychain. Drafts, pending sends and delivery receipts stay on the device. PocketHook has no access. See [iCloud sync and «Remove from iCloud»](watch-icloud-and-appearance.md).

### The push relay, for Mac Server push

Off by default; needs a compatible Mac Server added by scanning its QR code (an end-to-end encrypted connection), the administrator's permission and your consent. Delivery goes through Apple Push Notification service and a relay operated by PocketHook, hosted in the European Union ([privacy policy](https://pockethook.app/privacy/)).

- The relay only sends a generic alert. Message text, names, attachments, voice, your Mac's addresses and other conversation content never pass through it.
- Sender names and previews, if shown, are fetched directly from your Mac over the encrypted connection.
- Turning push off revokes its permission at once, also with the relay when your Mac is unreachable.

See [settings](notifications-siri-and-shortcuts.md) and [how push and calls work](../protocol/first-party-features.md).

### What stays on the device

- The Apple Watch app never contacts your servers; it syncs with your iPhone.
- Widgets, complications and Live Activities stay on your own devices.
- «Find Threads in Spotlight» (on by default) indexes Feed threads on this device only; turned off, they leave the index at once.
- Incoming calls use CallKit and are kept out of the Phone app's call history.
- Dictation uses Apple's speech recognition.

Links, in-app web pages, Shortcuts, Siri and Safari actions pass the data they need to their destination, under its own privacy practices.

## Permissions the app asks for and why

Each permission is asked when you first use its feature; refusing stops only that feature. Change them in Settings › PocketHook.

| Permission | When it is asked | Purpose shown by iOS |
|------------|------------------|----------------------|
| Camera | When you scan a server QR code or take a photo to attach | "PocketHook uses the camera to scan server connection QR codes and take photos you attach to your messages. A web page opened inside the app may also request it." |
| Microphone | When you dictate, start a voice call, or turn on push with incoming calls | "PocketHook uses the microphone for dictation and for voice calls with your server. During a call, your voice is sent to the server you connect." |
| Speech recognition | When you first dictate in the message field | "PocketHook needs access to speech recognition to convert your voice to text messages." |
| Photo library (full access) | When you tap a photo link in a message | "PocketHook shows photos from your library when you tap a photo link in a message. You can mark them as favorites or share them; nothing is sent unless you choose to." |
| Photo library (add only) | When you save an image from a message | "PocketHook needs permission to save images from chat messages to your photo library." |
| Notifications | When you turn on «Background Tasks» for a server, or turn on push notifications for a Mac Server | Standard iOS notification prompt (alerts, sounds, badges). |
| Siri | When you tap «Allow Siri to Start Calls» in the call settings | "Siri can start voice calls with your servers when you ask, for example in CarPlay." |

Strings appear in your language. The microphone is used for calls only during a call.

Background modes: audio, voice over IP (calls), background fetch («Background Tasks») and remote notifications (push).

## No tracking

The privacy manifest declares no tracking, no tracking domains and no collected data types, and only ordinary uses of system APIs (user defaults, file timestamps, boot time, disk space).

- Diagnostics reach the developer only if you share analytics with developers in iOS settings.
- «Send Diagnostics» on the recovery screen drafts an email you send yourself, without messages, servers or addresses.
- Apple processes [purchases](pro-and-tabs.md); PocketHook never sees card details.
- The PocketHook SDK runs on your own server and sends nothing to PocketHook.

## The published privacy policy

The full policy is at [pockethook.app/privacy](https://pockethook.app/privacy/) (updated 30 November 2026). It covers PocketHook 2.0 for iPhone, iPad and Apple Watch, the Mac Server, servers built with the SDK, the push relay and its retention periods, your rights (including a complaint to a supervisory authority in the European Union) and contacts. In short:

- The push relay is hosted by Contabo GmbH on servers in the European Union, and no personal data leaves the European Economic Area through it.
- The app is rated 17+ and is not meant for anyone younger.
- Model providers are chosen by your server's operator; what they do with data is in their own policies.

For data a server holds, contact its operator (on a Mac Server, your household administrator). For services PocketHook operates, including the relay, write to info@pockethook.app.

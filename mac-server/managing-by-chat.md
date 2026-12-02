---
title: "Changing settings by chat or call"
audience: Mac Server owner, AI agent
applies_to: Mac Server beta 0.1.x
status: stable
---

# Changing settings by chat or call

Most settings on the Mac or in the web settings panel can also be changed by asking an assistant, in the chat or a voice call. The server shows a card naming what will be saved and, unless the trust level allows otherwise, waits for your Yes.

## How it works

1. **You ask in your own words**, such as "turn on automatic updates".
2. **The assistant reads the built-in guide.** If something cannot be changed from the chat, it says where to do it.
3. **It sees only what your profile lets you change**, and acts as you, never as an administrator.
4. **The server checks first.** A change you may not make is refused before any card, with the next step and who can take it.
5. **It shows a card** written by the server, naming each value to be saved.
6. **After your Yes it checks again.** If an option has gone or a list changed, nothing is saved and the assistant offers the current options.
7. **The change is recorded as yours** in Maintenance › History and records › Change history, and can be restored from there.

### When a Yes is needed

The trust level is in Assistants › the assistant › Access › Confirmations. A configuration change waits for your Yes at **Always asks** and **Only important actions** (the default), and applies without a card at **Never**. These always wait for your Yes, at any level:

- creating or changing assistants, adding people or changing their profiles;
- MCP connections and the optional modules (programming, commands);
- this Mac's native settings;
- stopping, restarting or quitting the server, changing its ports or routes, restoring, changing the backup destination, exporting diagnostics;
- turning on update checks or automatic installs, checking for or installing an update now;
- downloads, such as preparing a Linux image or updating model prices (now or automatically);
- any value matched by resemblance or not checked against its list (see [Values are resolved before saving](#values-are-resolved-before-saving)).

Even at Never, a change asks when the turn read outside content (a web page, a mail) or started from a button the model wrote. Scheduled tasks, background work and mail rules cannot change the configuration: that needs a person's own request in a chat.

## What always needs you

The assistant never does these, even with your Yes:

- **Credentials.** Never paste passwords, API keys or tokens into the chat; enter keys on the Mac or in the panel ([Model connections](model-connections.md)).
- **macOS permissions** (Calendar, Contacts, Accessibility and others) are granted in System Settings. Allowing a capability in PocketHook does not grant them.
- **Folder consent and account authorization** are done by the person. Signing in to a coding agent inside a Linux image starts a sign-in on the Mac for you to complete.
- **Access to the Mac itself.** Apple apps, control of apps, «See this Mac's screen», learned functions, commands, the coding agent, native host settings and container maintenance belong to the Mac's owner, on the Mac. The owner can turn on «Allow screen captures» for the whole Mac from the chat.
- **Data protection.** Protecting, turning it off, exporting a readable copy and «Finish…» happen only in the Mac's window ([Encryption, backups and recovery](encryption-backups-and-recovery.md#data-protection)). No chat setting reaches it, and a Yes in the chat or a call does not count for it.

### Only your own words count

| Where the words came from | Can answer a card? |
|---|---|
| Typed or dictated | Yes |
| A tap on an option the server showed (the card's Yes or No) | Answers that card |
| A link, a shortcut or a share | Never, even if the words are exactly "Yes" |
| A button the model wrote | Counts as your turn, but the change still asks |
| No origin (older app) | Compared with what the server showed |
| An unknown origin value | Treated like a link |

For servers you write yourself, this is the `origin` field of the chat request, announced with the `origin-v1` capability. See [Siri, shortcuts, share and origin](../protocol/siri-shortcuts-share-and-origin.md) and [Questions](../protocol/questions.md).

## Values are resolved before saving

A value you name ("the newest Claude model", "English", "the mail tool") is turned into one of the setting's real options before the card, which shows the option's name and identifier. This covers models and reasoning, capabilities, language, voices and call settings, another assistant by name, and a new user's profile.

- **One clear match** is shown on the card.
- **A match by resemblance** always waits for your Yes.
- **Several matches or none**: you are asked with the options; no identifier is invented.
- **A model name not in the list** is saved as typed only when the card says so. A list that cannot be read is marked "not checked".
- **An engine voice** (OpenAI or Gemini) that resembles a listed voice becomes that voice; otherwise it is kept as typed and the card says it is not in the list.
- **Call settings** the call engine would refuse are refused before the card, with the reason.
- **Capabilities change one at a time.** Replacing an assistant's whole disabled list, or a profile's whole allowed list, is refused from the chat.
- **Other fields** are checked against what the setting accepts.

A coding task never runs on a model that only resembles the name you said: the assistant asks first.

Asking "what can this assistant use?" gives one line per capability: its state, whether you may turn it on, and the next step if not. On a shared assistant, another member's allowances are saved for that member.

## Assistants, people and permissions

- **A new assistant.** The chat shows a short form; nothing is created until your Yes on a card naming every choice and the real model. Defaults and who may create one: [People, assistants and profiles](people-assistants-and-profiles.md). A person already using this server on an iPhone with a recent app sees it in the Chat tab without a new QR code.
- **A new person.** An administrator can add someone with their own assistant (the default) or only messages and the feed; the pairing QR code arrives in the administrator's chat. See [Setup and pairing](setup-and-pairing.md).
- **Permissions.** Profiles, what an assistant may use and who uses a shared assistant change within the asker's profile, one capability at a time. Managers of a shared assistant change only their areas.

## Updates, containers, dashboards and tasks

- **Updates.** "Check for updates" and "Install updates automatically": turning on waits for your Yes, turning off follows the trust level. An install the assistant asked for waits until the current reply or call ends and nothing else is under way. See [Installing and updating](install-and-updates.md).
- **Containers and Linux machines.** Ask which images exist and whether a coding agent is signed in inside them. Preparing an image always asks first. See [Programming agents and Linux machines](programming-agents-and-linux-machines.md).
- **Dashboards** are changed only by asking their assistant in the chat; whether that needs an administrator's approval is an assistant setting. See [Dashboards](dashboards.md).
- **Tasks.** Asking to run an existing task now starts it without a Yes; if the turn read outside content and your own words did not ask for it, it asks first. See [Tasks, routines and web](tasks-routines-and-web.md).
- **Feed subscriptions.** Creating, changing and removing one wait for your Yes; pausing, resuming, reading now and sending the latest do not. See [Feed subscriptions](feed-subscriptions.md).
- **Assistants asking each other.** «let *name* ask *other*» changes «Other assistants that can ask it» after your Yes; bringing your memories from another assistant asks Yes first, every time. See [People, assistants and profiles](people-assistants-and-profiles.md#bringing-what-another-assistant-knows).
- **Capacity.** An administrator can ask to change «Replies at once» or «Calls at once»; a number that is not one of the choices is not saved, and the assistant offers the choices instead. See [Capacity](maintenance-usage-and-costs.md#capacity).
- **Other settings by name.** «Show the work plan», the two documents options («Use documents in replies», «Passages in replies automatically») and «Largest file saved from the web» can be changed by asking, like any setting.

## In a call

Everything above also works in a voice call (see [Voice, mail and threads](voice-mail-and-threads.md)):

- The card is read in the server's words, then "Say yes or no". Answer by voice or tap in the chat.
- A card too long to read out, and any form, is left in the call's chat; a spoken No still works.
- In a call kept only as a summarized memory, changes cannot be approved by voice: ask in a call that writes to the chat, or type it.

## Related pages

- [Glossary](../reference/glossary.md)
- [Maintenance, usage and costs](maintenance-usage-and-costs.md)
- [Security for servers](../protocol/security-for-servers.md)

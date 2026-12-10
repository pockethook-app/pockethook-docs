---
title: "Tools, commands, skills, MCP and access to this Mac"
audience: Mac Server owner, AI agent
applies_to: Mac Server beta 0.1.x
status: stable
---

# Tools, commands, skills, MCP and access to this Mac

Each capability on this page is set at two levels: a server-wide catalog or permission under Configuration, and a subset per assistant. Both must allow an action, and macOS privacy permissions are a third gate. None of this is part of the public protocol; the iPhone app only sees the resulting replies, cards and attachments ([protocol/overview.md](../protocol/overview.md)). For managing things by chat in general, see [managing-by-chat.md](managing-by-chat.md).

## Skills

A skill is text instructions only: no permission, no install, no script.

- Create and edit in **Connections › Skills** (new skills start unassigned); assign in **Assistants › the assistant › Skills**.
- Per assistant: 8 skills, 3,000 characters each, 2 loaded per message. **Preload every message** reserves one slot. A skill over the limits is turned off on its own.
- With «Search tools» on, the model finds skills with `search_tools` and reads them with `read_skill`; with it off, it sees a short catalog.
- From the chat (`manage_skills`, owner or administrator; **Assistants can create and change skills**, on by default, also in the panel's Server → Models and connections › «Tools»): name 60 characters, when to use 240, instructions 3,000. Nothing is saved before your yes on a card showing the whole text. A batch has at most 10 changes and 24,000 characters, made all or none. Skills never hold secrets.

## MCP connections

Add in **Connections › MCP connections**: **Add a service…** (directory: **Sign in**, **No account**, **Needs a token**, **Needs your address**), **Your servers** (your own HTTPS address), **Add MCP…** (by hand), **Try a local demo**.

| Transport | Notes |
|---|---|
| Streamable HTTP | Remote HTTPS, or HTTP on localhost. |
| Local program (stdio) | An installed executable with literal arguments; no shell, no installs, no programs that start other processes. |
| OAuth | Sign in from the catalog connection. |

Tokens and secret variables are in the Keychain; environment variables are **Secret** by default. Connecting discovers tools without calling them, but starts a local program.

Give tools in **Assistants › the assistant › MCP**. New assistants start with MCP off; new tools start unassigned and require confirmation, including read-only ones until **Trust its read-only label** is on. **What the model is told** shows the schema. Changing a connection's endpoint, authentication or tools requires review again.

| Limit | Value |
|---|---|
| Connections per assistant | 8 |
| Enabled tools, «Search tools» off | 24 tools and 24 KB of definitions |
| Enabled tools, «Search tools» on | «MCP tools per assistant», 64 by default (24 to 128), no total size |
| One tool's schema | 8 KB |
| One operation | 30 seconds |
| One response | 1 MB, at most 16,000 characters to the model |

Uncertain actions are not retried; cancelling or turning off does not undo what the service already did.

## Search tools

**Connections › Model behavior › Search tools** (on by default): each message carries a small fixed set (`search_tools`, date and time, the guide, the task plan, `read_skill`, cards and forms, the spoken reply, the web search and the page reader when the assistant has them, tools the message clearly needs, what is offered always, what the conversation loaded recently), and the model finds the rest. Only what is switched on for the assistant and allowed to the person can be found; loading grants nothing. Search is by words (not meaning) in English, Spanish and German. Apple's on-device model does not search: its context is small, so each message gets the date and at most three other tools, the ones the message clearly needs (see [Model connections](model-connections.md#apples-model-on-this-mac)). Searches are counted in **Configuration › Usage › Search tools**, without the words.

| Setting | Default | Range |
|---|---|---|
| Tools loaded at once | 12 | 1 to 32 |
| Searches per reply | 4 (not counted as tool calls) | 1 to 10 |
| Results per search | 5 | 1 to 10 |
| Preload from the message | On, 3 tools | 1 to 8 |
| Remember in the conversation | 30 minutes | 0, 10, 30, 60, 120 or 240 minutes |
| MCP tools per assistant | 64 | 24 to 128 |

It cannot be turned off while an assistant has more than 24 tools or 24 KB on.

## Code calculations and learned functions

`execute_code` runs JavaScript with no files, network, accounts, other tools or saved state. Turn on in **Assistants › the assistant › Functions › Allow functions and code calculations**.

| Limit | Value |
|---|---|
| Run time | 3 seconds |
| Code | 32 KiB |
| Input | 64 KiB |
| Result | 64 KiB |

Learned functions are only proposals until reviewed in **Connections › Functions**. The model runs them with `run_function`. Sharing shares code only. They are also listed in **Configuration › This Mac › Learned functions**.

**Assistants › the assistant › General › What it may use** lists each tool as **Always** or **Can be searched for**; **Offer always** sends one with every message (on shared assistants, administrators only). Availability also depends on the person's profile: [people-assistants-and-profiles.md](people-assistants-and-profiles.md).

## Commands on this Mac

Defined in **Configuration › Commands** (off by default) and run without a model.

- A program with full path and arguments, or a short zsh script. `{field}` as a whole argument passes one value, never shell text.
- Text values at most 500 characters; values starting with `-` refused unless allowed; fields can require a pattern.
- At most 12 fields, 64 arguments and 16 secret variables (Keychain, shown as `•••`, entered only on the Mac).
- **Test** runs once for real; **Check permissions** measures reach without running.
- Categories (Read, Create, Modify, Delete, Run programs, Network, Install, Processes, System) are a guide; the sandbox is the protection.

| Reach | What it can do |
|---|---|
| Only the folder (default) | Reads its folder, the system and PATH folders; writes only its folder. |
| Read my user | Also reads ordinary files in your account. |
| Full access | Ordinary Mac files and the network. |

The first two have no network unless allowed, no shared temporary folder and no Keychain.

| Weight | When it asks |
|---|---|
| Only reads | Never. |
| Changes things | Only at «Always». |
| Important | Unless the trust level is «Never». |

Background work and scheduled tasks run only read-only commands. Per command, in **Limits and confirmation** (both off): **Without asking when you ask for it** (once per command and reply, only in your own chat) and **Its output is the reply**.

| Limit | Default |
|---|---|
| A command's time limit | 2 minutes |
| Longest any command may run | 30 minutes |
| How long the chat waits for a result | 20 seconds |
| Shortest interval of a scheduled command | 5 minutes |

A longer run continues and reports later; cancelling sends SIGTERM, then SIGKILL 5 seconds later. Options: **Stop commands when quitting**, **Can be repeated safely**, **Explain the result after a yes** (on). A finished command is always collected, so none is left behind as a stuck process. With [data protection](encryption-backups-and-recovery.md#data-protection) on, each run's output is kept encrypted; **Export the output…** on a run writes a readable copy where you choose.

- Give commands in **Assistants › the assistant › Commands › Run the commands assigned to this assistant**; every person must be in **Who uses them** and have the profile option **Commands on this Mac** (on in Administrator, off in User).
- **Schedule a command…** in **Scheduled commands**: confirmed once; Notify is **Always**, **If it fails**, **If it changes** or **Never**. A changed command pauses the task.
- From the chat (`manage_commands`, owner; **Assistants can create and change commands**, on): scripts at most 4,000 characters, batches as for skills. Secret values never go through the chat.
- In the panel: Assistant → Tools and permissions → «Commands» shows what it may run, and an administrator gives or takes each command with a switch; **Run the commands assigned to this assistant** is given on the Mac and only given up in the panel. For the whole server, the owner changes the module, **Assistants can create and change commands**, the free commands' and Linux machines' switches, **Explain the result after a yes**, **Keep this Mac awake while they run**, **Stop commands when quitting** and the limits in Server → Programming and commands; others read them there. **Where they run** is changed on the Mac.

### Free commands

Off by default: **Configuration › Commands › Free commands**, then **Let it write its own commands** per assistant. Each program in the line gets a category; only **Read** is on by default. Unreadable lines, or programs known only at run time, are refused. The **allowed list** matches word for word from the start; the **blocked list** always wins (recursive deletes of disk or home, `find ~ -delete`, `sudo`, `mkfs`, `newfs`, `dd`, `shutdown`, `reboot`, `halt`, `diskutil` erase, `chmod -R 777 /`, fork bombs, piping `curl` or `wget` into `sh` or `bash`); **Reset** restores it. **Try a command** shows the verdict without running. They run at **Only the folder**, no network, 2 minutes, with no secret variables. They always ask unless **Free commands always ask** is off, and never run in background work. In the panel: Server → Programming and commands › «Free commands» (the owner's); categories and lists stay on the Mac. Linux machines: [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md).

## Access to this Mac

1. **Configuration › This Mac**: tabs **Talk and shortcuts**, **Apps**, **Control of apps** (with **Screen captures**), **Learned functions**.
2. **Assistants › the assistant › Access**: calendars, reminder lists and folders, with read, create, edit, delete. In the panel, Assistant → Tools and permissions → «Apple apps» lists its authorized calendars and reminder lists and only takes access away.

New assistants start without access; adding a person clears grants for review. macOS permissions are granted separately in **System Settings › Privacy & Security**.

- **Apps**: Calendar, Reminders, Contacts, Music, Files (with Pages, Numbers, Keynote) and Maps, action by action. Contacts covers the whole address book. **Delete without asking** is off by default and still counts toward the limit below.
- **Control of apps** (off by default) needs Accessibility and an unlocked Mac. Never controlled: terminals, System Settings, the Keychain and password managers, script editors, Shortcuts, Xcode and PocketHook; password fields are never typed into. **Learned positions** has **Forget**. Sending, buying, deleting or publishing waits for a yes.
- Control of apps and screen captures act in the owner's macOS session: every person of the assistant must have them in their profile ([People, assistants and profiles](people-assistants-and-profiles.md#profiles)). Programming tasks: [Programming agents and Linux machines](programming-agents-and-linux-machines.md#who-can-use-it).
- **Where you are.** With an app that offers it, each person can share their device's location with this server, off until they turn it on in that app; PocketHook 2.0 for iPhone does not offer it yet. The server keeps only the last location each device sent, never a history, with the person's other data and never shown to other people or to administrators. An assistant reads it only when a request needs it (the weather here, places nearby, a route from where you are): it is the location of the device the person writes from. A request with no device of its own (mail, a scheduled task, voice on this Mac) uses the most recent one the person's devices shared, and the assistant says so, and how old it is when it is a few hours old. Turning sharing off on a device removes its location, and so does unpairing it. It needs neither «Apple apps» nor «Read current location» (Location & Maps), which only lets an assistant with «Apple apps» say where the server Mac itself is: this Mac's location is never used as a person's.
- **Places near you.** An assistant that may use «Search places» (Location & Maps) looks in Apple Maps within a radius of that location, gives the places nearest first with each one's distance, and shows them on a map with its list. Apple Maps gives no photos or ratings.
- The web is read only through the server's own private browser; Safari and other browsers are not offered (another browser needs an external MCP server or a command). See [tasks-routines-and-web.md](tasks-routines-and-web.md).

### Screen captures

An assistant can capture this Mac's screen (every display), one display or one app's window, and see it: a model that sees images gets the capture as an image, and when you ask («send me the screenshot») it puts it in your chat as an attachment. It works in the chat, threads and calls; in a call or a thread others read, the capture is left in your own chat.

Two switches, both off by default:

1. **This Mac › Control of apps › Screen captures › «Allow screen captures»**, for the whole Mac. The owner can also turn it on by asking an assistant in the chat.
2. **«See this Mac's screen»** in each assistant's Access, given only by the owner, on the Mac; every person of the assistant must have **Screen of this Mac** in their profile. The panel can only take it away.

macOS must also allow it: **System Settings › Privacy & Security › Screen & System Audio Recording** → PocketHook Mac Server; the «Screen Recording» row shows Granted or Needed, and «Grant…» opens that pane. Reopen PocketHook after granting. macOS may ask again from time to time on the Mac's screen, and may show its recording indicator while a capture is taken.

- The Mac must be unlocked; a sleeping display is woken first. A Mac with no display connected has nothing to capture.
- **«Leave out password windows»** (on) leaves password managers, the Keychain, sign-in prompts and PocketHook itself out: a capture of the screen says what was left out, and a capture of one of those windows is refused.
- Captures are not kept: the image is held in memory for half an hour, and only a capture sent to your chat stays, like any attachment (30 days). A model that does not see images does not get the picture; the assistant can read a window's text with app control or send you the capture.

## Confirmations

In **Assistants › the assistant › Access › Confirmations**. The stricter of the assistant's level and the person's profile applies.

| Level | What asks |
|---|---|
| Always | Every action that has a confirmation. |
| Only important actions (default) | Deleting or overwriting, writing to people outside this server, sensitive clicks, starting a coding-agent task. |
| Never (no questions) | Only «What always asks». |

**Without asking, at most**: 10 important actions per reply without a yes, or 25, 50 or **No limit**.

What always asks:

- Payments, deletions, account or security changes and accepting terms, in the browser, routines and control of apps, at every level.
- Background work (**Background work, as in the chat**, on): hard lines become a Yes/No question in the originating chat.
- After reading mail, web pages or files, hard lines ask even at «Never», unless **After reading external content** is **Automatic**; at **Manual** (the default) important actions ask too.
- Secrets never go through the chat. Free commands ask unless turned off. Only your own yes counts.

Reading web pages never asks by default; **Before opening a web page after reading external content** is off by default.

## Images and video

Results arrive as attachments ([protocol/attachments.md](../protocol/attachments.md)). Services in **Connections › Models**: Draw Things (enable its HTTP API), ComfyUI, OpenAI, Google, OpenRouter, and **+ › Image and video service** (Runway, fal.ai, FLUX, Stability AI, Ideogram, Luma, Kling, Replicate, or another compatible service). Midjourney (no official API) and Apple Image Playground (not on macOS 27) are not available. See [model-connections.md](model-connections.md).

- **Connections › For the whole server**: **Make images with**, **Make videos with** (None by default).
- **Assistants › the assistant › Images and video**: **Create images** (on), **Create videos** (off), quality, size, longest video 5 seconds (default) or 10, **Ask before making something that costs money** (on).
- Tasks, mail rules and routines have **Images with** and **Videos with**; profile option **Can generate videos** is on in Administrator, off in User.
- One image at a time on this Mac; a video over 20 minutes is cancelled. Costs and monthly limits: [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md).

`send_image` sends an existing image without a service: the assistant's picture, a dashboard or project image, or one from the last 30 days. For the whole server, the same services are in the panel's Server → Models and connections › «Images and video».

From the chat or a call, the assistant can also open anything the person sent it in the last 30 days when they refer to it («the photo from this morning», «the second PDF»): images are seen (or their text read on this Mac, for a model that does not see images), documents are read and audio or video transcribed. A PDF, Word, Excel or text file sent in the chat is read for that message only; say «learn this» to keep it in [Documents](people-assistants-and-profiles.md#documents-an-assistant-learns).

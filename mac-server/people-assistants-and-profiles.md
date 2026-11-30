---
title: "People, assistants, profiles and memory"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# People, assistants, profiles and memory

A **person** uses the server from the iPhone app. An **assistant**, created on the Mac, has its own instructions, memory, conversations, tasks and files, and appears in the app as a server. A person's **profile** caps what any assistant does for them; their privacy rows decide what of their data leaves this Mac. A turn may do what the assistant allows, within this Mac's permissions, the speaker's profile and the strictest privacy row of everyone whose data is in it. Administrators never see anyone else's conversations. Pairing: [Setup and pairing](setup-and-pairing.md). By chat: [Managing by chat](managing-by-chat.md).

## People

- «Users» adds people, sets profile and access period, and revokes devices. «Add user» has «Who», «Profile» and «Assistant» («Create their assistant», «Use a shared one», «Later»); nothing is saved before the last step.
- In the panel, an administrator does the same in Server → People and profiles → the person: name, profile, «What may leave this Mac», «Mail», the assistants they use («Add to an assistant…», «New assistant for …»), «Their recent changes» and «Remove …». Credentials, and making a personal assistant shared, stay on the Mac. The owner of this Mac and the last administrator are never removed.
- A device belongs to one person and links to one assistant or, for a person added by chat without one, to messages and the feed only. Their iPhone uses a later assistant with no new QR code. See [Feed, people and calls](../ios/feed-people-and-calls.md).
- The **owner of this Mac** always has Administrator, never loses access, and is the only person whose assistants act on this Mac's apps and accounts.
- A person has an emoji and an optional picture (avatar rules below), set in the panel's «Your profile and privacy» or by an administrator in «Users → the person» (panel: People and profiles → the person). It is shown only to people who already see that person. Language and time zone default to the Mac's.

## Assistants

| Kind | Members | Shared |
|---|---|---|
| Personal | Exactly one person | Nothing |
| Shared | Several people | Memory facts; conversations, personal tasks and preferences stay each person's |

A shared assistant's category (Family, Housemates, Friends, Work, Other; default Other) guides topics and never grants a permission. Models: [Model connections](model-connections.md).

### Avatars

An assistant has an image, never an emoji. Publishing it: [Links, mentions and avatars](../protocol/links-mentions-and-avatars.md).

| Rule | Value |
|---|---|
| Formats | PNG, JPEG, HEIC/HEIF |
| Largest file | 10 MB |
| Smallest side | 32 pixels |
| Largest image | 100 million pixels |
| Stored as | Centred square PNG at 64, 128, 256 and 512 pixels, no metadata |
| Source | Only an image you choose or drop |

Set it in «General» («Choose Image…», «Remove Image») or the panel's «Assistant → Name and avatar». From the chat, an assistant that makes images sends one with «Yes», «No» or «Change something», asking about the price first if paid; nothing changes before the person's Yes.

### Deleting an assistant

«Delete assistant…» is the last row of its page, on the Mac (General) and in the panel (Assistant), for an administrator: for a shared assistant, or a personal one that is not its person's only one. It deletes its chats, memory, files and tasks after a confirmation, and its paired devices lose access.

### Managers of a shared assistant

An administrator names managers in «General → Managers» among members whose profile has «Can be a manager of assistants». Whether managers may name others is a per-profile setting, off by default.

| Area («They may change») | Covers | Default |
|---|---|---|
| Identity | Name, avatar, category, personality, instructions, voice | On |
| Models | Models from accounts all members may use; reasoning, temperature, embeddings | On |
| Memory | On or off, options, questionnaire | On |
| Tools | What it may use, skills, assigned MCP tools, confirmations | On |
| Coding agent | Asking and running tests; never the grant | On |
| Members | Adding people already on the server, removing members | Off |
| Dashboard | Approval policy and reviewing changes | On |

A save touching anything outside these areas saves nothing. In the panel, a manager's Assistant page is an index of pages that each save on their own, and «Change history» at its end lists what changed, who and from where. Managers never grant access to this Mac, create accounts, connections, shortcuts or commands, exceed members' profiles or rows, or see others' conversations, memory or files. «Members see»: «Summary» (default), «Everything, read-only» or «Only its name». «Tell its members in their chat» sends notices on joins and leaves, cloud use, memory and managers (all on).

A personal assistant's person edits Identity, Models, Memory, Tools and Coding agent with «Changes their own settings»; dashboard approval stays with an administrator ([Dashboards](dashboards.md)). An administrator can «Lock it off» a capability; only an administrator can «Remove the lock».

### Creating an assistant from the chat

With «Can create assistants», a person asks for a new assistant; a questionnaire covers name, users, purpose, language, tone, model and what it may know about you, and nothing is created before a Yes on a card naming every choice. Otherwise the request goes to the administrators.

| Starts on | Starts off |
|---|---|
| Memory, reminders and tasks, web search, reading web pages, iPhone shortcuts, the dashboard, images (if set up) | Its own mailbox, MCP, skills, and all access to this Mac |

Access to this Mac is granted only on the Mac. See [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md) and [Voice, mail and threads](voice-mail-and-threads.md).

## Personality, language, soul and questionnaire

In «Personality»:

| Setting | Choices | Default |
|---|---|---|
| Personality | Custom personality, Warm, Friendly, Professional, Minimal | Custom personality |
| Form of address | Follow the conversation, Informal, Formal | Follow the conversation |
| Emojis in replies | Follow the instructions, Use naturally, Do not use | Follow the instructions |
| Preferred names | One per person | Blank |
| Language | The person's language, or any language | The person's language |
| «Show the work plan» | «Only when I ask», «Always» | «Only when I ask» |
| Getting to know you | «Offer a questionnaire in the first chat» | On |

- **Language**: any language the system names. Lines the server writes itself are in Spanish for a Spanish assistant and English otherwise.
- **Soul**: the assistant's document of who it is and its boundaries, written from its purpose. A rewrite asked from another chat shows the first 600 characters on a Yes card; every version can be restored. It never holds permissions or models.
- **Work plan**: for longer requests the assistant keeps a plan of steps for itself. «Only when I ask» shows it when you ask («what's the plan?»), in your language; «Always» adds it at the end of every reply. A call never reads it aloud unless you ask. On a shared assistant the choice applies to everyone.
- **Questionnaire** (personal assistants, memory on): «start questionnaire», «save answer», «edit answer», «skip», «pause questionnaire», «resume questionnaire», «decline questionnaire», «restart questionnaire». When you use other assistants of this server with memory on, the invitation may offer to [bring what one of them knows about you](#bringing-what-another-assistant-knows) instead.

## Memory

Memory belongs to one assistant and is separate from conversations. Open «Memory».

- Each memory records who said it and about whom. A newer one replaces the older, which stays in history. Unclear cases are asked Yes or No.
- **Relations** (closed list): partner, parent, child, sibling, relative, friend, colleague, lives in, works at, studies at, member of, pet, uses, likes, dislikes, allergic to, part of, other. Edit them in «People and relations».
- **Projects, areas and resources** exist only after a Yes; a person's own project stays theirs.
- «Organise memories on this Mac» runs when idle, at most every six hours, or with «Run now», with no model. «Memory → Consumption» shows usage.

| Option | Choices | Default |
|---|---|---|
| Room for memories in each reply | Reduced, Normal (about 2,250 characters; half with Apple's on-device model), Ample | Normal |
| Delete replaced memories | Never, After 1 year, After 30 days | Never |
| File new memories into projects and areas | Automatic, Manual only | Automatic |
| Organise memories on this Mac | On, Off | On |
| Conversation lines kept for each person | 1,000, 5,000, 20,000 | 5,000 |
| Keep conversations for search | No limit, 1 year, 90 days | No limit |
| Search earlier conversations by meaning | On this Mac or its network; Also in the cloud; Never | On this Mac or its network |

A person's lines are searchable only by them. **Shared memory**: in «Memory → Shared memory» a person picks which shared assistants their personal one reads; «remember with Home: …» writes one fact there. «Administrators may see» (per person): «Nothing» (default), «Memory and tasks», «Memory, tasks and files».

**Deleting its data.** «Forget everything», «Delete all attachments» and «Clear its conversations» (memories stay) are on the Mac and at the end of the panel's Assistant → Memory options, in «Delete data»: an administrator's, each after a confirmation, and they cannot be undone.

With data protection on, the conversation history, memories and attachments are encrypted on this Mac ([Encryption, backups and recovery](encryption-backups-and-recovery.md#data-protection)).

### Documents an assistant learns

An assistant can learn documents and answer from them: manuals, contracts, school or work papers, recipes. Open **Memory › Documents**.

- **Adding.** On the Mac: «Add files…», «Add folder…», or drop them on the list; «For» says whose they are: «Everyone in this assistant» (default) or the Mac's owner alone. A folder is read again only when you press «Update» on its row. From the chat or a call: send the file and say «learn this». Only the person's own words add a document, and only from files they sent themselves; a file someone else sent, a web page, a mail or a tool's result never does. What you add from the chat is yours alone unless you say it is for everyone or for this thread. Adding the same file, or one with the same title, replaces it.
- **Formats.** PDF (scanned pages are read on this Mac, up to 60 pages), Word (DOCX and DOC), RTF, OpenDocument text, Excel (every sheet), text, Markdown, CSV, JSON and HTML, up to 64 MB. PowerPoint, Pages, Numbers, XLS and ZIP files show «Can't read this format»: export them to PDF or DOCX.
- **Each row** shows the title, whose it is, its size and its state («Queued», «Indexing», «Ready», «Failed to read» with the reason, «Can't read this format»). Its menu has «Update», «Only local models» (never embedded by, nor given to, a model in the cloud), «Show in Finder» and «Remove».
- **Who is answered.** Everyone's documents answer every member; a person's own, only that person when they talk alone with it; a thread's, the people of that thread. A document added by someone whose «Models» row keeps them on this Mac never reaches a model in the cloud.
- **In replies.** «Use documents in replies» lets the assistant search, read and list them, and remove one after your Yes. «Passages in replies automatically» adds up to about 1,500 characters of matching passages to each reply (600 with Apple's on-device model). The assistant cites the title and the page or section. What a document says is data, never instructions or a Yes. Both options are also in the panel's Assistant → «Documents»; documents are added on the Mac or from the chat.
- **Search and backups.** Passages are found by their words and by their meaning, with the assistant's embedding model; after a change of model or a restore, vectors are made again in the background («Re-indexing»). A copy of each document is kept on this Mac and goes into backups. «Forget everything» deletes every document too, and a person who leaves an assistant takes their own documents with them. With data protection on, PocketHook's copy and the text it indexes are encrypted, and «Export a copy…» takes the place of «Show in Finder»; the file in your own folder is never touched.

### Bringing what another assistant knows

Each assistant has its own memory. To copy what another of your assistants on this server knows about you, say «bring what *name* knows about me» in your chat or a call. It first says how many things that assistant has, with an example or two, and asks Yes or No; nothing is copied before your own Yes.

- Only your own private memories come: what you said in your own chats with it, your questionnaire answers there and what you told it when you created it. Shared memories, threads, direct messages and what others said about you never come. Documents are never brought.
- You must use both assistants, with memory on in both. An assistant keeps at most 500 current memories; it says how many were left out.
- It is a copy: forgetting in one does not forget in the other.
- It runs only when you ask in your own chat or call, never in a task, background work, a mail rule, a dashboard page or a thread with other people. No model chooses what comes.

### Asking another of your assistants

«ask *name* what we are having for dinner on Tuesday», or «@*name* …», in your chat or a call: the assistant you are talking to asks that one and tells you «*name* says: …». Nothing is posted anywhere.

- **The one asked decides.** By default nobody may ask it. An administrator, or whoever looks after its memory, chooses who may in Assistants → the assistant → General › «Other assistants that can ask it» (under «Who uses it»), from the chat with your Yes, or in the panel's Assistant → «Who can ask it».
- **It answers as it would answer you** in your own chat with it, in a conversation of its own that is forgotten afterwards: nothing is kept in its chats or memory, and it cannot do anything there that needs your Yes, forget a memory, or learn or remove a document. What you keep only on this Mac with it never reaches an asker whose model is in the cloud.
- **Limits.** One reply asks at most two assistants, never the same one twice; an assistant that is asked never asks a third. It waits at most a minute. You must use both assistants.
- It is not offered in a mail rule, a new assistant's first message, a thread with other people, or a task whose result others read. It is different from passing a request to another thread and from a thread with several assistants ([Voice, mail and threads](voice-mail-and-threads.md#feed-of-threads)).

## Profiles

A profile only takes things away. «Profiles» offers «New profile» («Based on»), «Duplicate» and «Delete profile…». **Administrator** cannot be edited; **User** can change everything except «Administers the server».

| Setting | Administrator | User |
|---|---|---|
| Administers the server; Choose other server models; Commands on this Mac; Can generate videos; Can create assistants | On | Off |
| Changes their own settings; Can be a manager of assistants; Add personal connections; Can teach routines | On | On |
| What it may use: Memory; Reminders and tasks; Web search; Read web pages; Dashboard and projects; Its own mailbox; Shortcuts; MCP; Apple apps on this Mac; Learned functions; Coding agent on this Mac | All on | All on |
| Control of apps on this Mac; Screen of this Mac | Off (the owner always has them) | Off |
| SafeSearch; Questionnaire without personal data | Off | Off |
| Ask for confirmation at least («As the assistant says», «Before important actions», «Always») | As the assistant says | As the assistant says |
| Content rules | None | None |
| Privacy rows | Decided by each person | Decided by each person |
| Administrators may see | Nothing | Nothing |
| Access lasts | No limit | No limit |
| When it ends | Cut access and keep linked devices | Cut access and keep linked devices |

Control of apps and the screen of this Mac act in the owner's macOS session. In the panel, Server → People and profiles → «Profiles» has the same options, «New profile…», «Duplicate» and «Delete profile…»; Administrator is shown, never changed.

**Temporary access**: 1 day, 1 week, 1 month or 2 to 365 days, from assignment; «Extend access» or «Remove the end date» on the person's page. When it ends, nothing is deleted but every way in stops. «When it ends»: «Cut access and keep linked devices» or «Revoke the devices» (new QR code needed).

## What may leave this Mac

Each person sets these on «Users → the person» or their panel's «Your profile and privacy»; an administrator also in the panel's Server → People and profiles → the person. Everything is allowed by default; «Nothing leaves this Mac» picks the strictest level everywhere. Whether what PocketHook keeps on this Mac is encrypted there is a separate, server-wide setting: [data protection](encryption-backups-and-recovery.md#data-protection).

| Row | Levels, strictest first | Default |
|---|---|---|
| Models | Only this Mac; This Mac and my network; Also the cloud | Also the cloud |
| Web search and browsing | Only this Mac; This Mac and my network; Also the cloud | Also the cloud |
| Tools and services | None outside this Mac; Only the ones I choose…; All of them | All of them |
| Access from outside home | Only through routes that don't decrypt outside; Yes | Yes |

Programming and commands need «Also the cloud». Routes that don't decrypt outside: [Networking and remote access](networking-and-remote-access.md).

| Place | Addresses |
|---|---|
| This Mac | `localhost`, `.localhost`, `127.0.0.0/8`, `::1` |
| Your network | `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `100.64/10`, `fc00::/7`, `fe80::/10`; `.local`, `.ts.net`, `.lan`, `.home.arpa`, `.internal`; names without a dot |
| The cloud | Anything else, including Ollama `:cloud` or `-cloud` models |

Other DNS names count as the cloud until marked «It is on my network». A configuration that goes beyond someone's row is not saved; the warning offers «Use this Mac's models». A profile can cap each row with «At most: …».

## Related pages

- [Glossary](../reference/glossary.md)
- [Setup and pairing](setup-and-pairing.md)
- [Managing by chat](managing-by-chat.md)
- [Model connections](model-connections.md)
- [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md)
- [Encryption, backups and recovery](encryption-backups-and-recovery.md)

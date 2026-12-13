---
title: Tasks, routines and the web
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Tasks, routines and the web

An assistant can work on a schedule, in the background and on the web. None of this changes the public protocol; results reach the iPhone as in [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md), and Yes/No questions work as in [Questions](../protocol/questions.md).

## Tasks and reminders

- A **reminder** sends its saved text when due. No model runs.
- A **task** runs the assistant at that time, or carries a long request on in the background.

Create both by asking in the chat; review, pause or remove them in **Assistants → the assistant → Tasks** (also the panel's Assistant › «Tasks»). Pausing or deleting a task stops its current run; what it already did is not undone. To follow an RSS or Atom feed, a [feed subscription](feed-subscriptions.md) is simpler and costs nothing when nothing is new.

Background work starts only when you ask for it («do it in the background», «create a task to…», «let me know when you're done»), when the assistant says it will, or when the work takes longer than «Becomes a task after» ([Work limits](#work-limits-and-continue)). Talking about a task never starts one.

**Fixing a task.** Ask in the chat («the Weekly summary task brings nothing, fix it»): the assistant reads the task whole (its instructions, where its results go, its last result and runs) and changes its instructions in place, without creating another. The next run uses them; a run under way keeps the ones it started with. If it read outside content in that turn, it shows you the new instructions and asks first. A task that runs a shortcut, a command or a coding agent has no instructions to change.

### Schedules

| Kind | Form | Example |
| --- | --- | --- |
| Once | A date and time | tomorrow at 9:00 |
| Interval | Number and unit: `s`, `m`, `h`, `d`, `w` | `2h`, `1d` |
| Cron | Minute, hour, day of month, month, weekday | `30 8 * * MON-FRI` |

Weekday names work in English (`MON`), Spanish (`LUN`) and German (`MO`). If both day fields are restricted, either matching is enough. Schedules use the Mac's time zone.

### The task menu

- Stop a run; run it now, or again after a failure.
- **«Edit instructions…»** changes a model task's instructions in place, as asking in the chat does.
- **Notify**: «Always», «If it fails» (first failure of a streak, and once when it works again), «If it changes» (scheduled shortcuts and commands) or «Never».
- With the feed on, **«Post results to»**: the chat, the task's thread, or a new thread each time (one thread per run, not per item).

Asking in the chat to run an existing task starts that task without a Yes and keeps its schedule; a task already running is not started twice. If the turn read outside content and your own words did not ask for the run, the assistant asks first.

### Tasks that post each new item

A task can publish what it finds one by one: ask, for example, «read this page every 3 hours and post each new item in its own thread». Each new item (news, a post, a listing) gets its own thread in your feed, visible only to you (in an assistant several people share, visible to everyone who shares it when the item arrives). The same item is never posted twice, also after a restart, a pause, or if you cancel the task and create it again.

- On the first run what is already there is marked as seen; ask «and post the latest 5» to see some at once.
- Its Notify is «Only if there is something new»: nothing reaches the chat when nothing is new, and a failure is told once per streak.
- Before waking the model on a scheduled run, the server checks whether the source changed; if not, the run costs nothing («Run now» always reads it).
- At most «Items published per task run» (20) and «Items published per day» (100); the rest comes later.
- Each item looks like an item of a [feed subscription](feed-subscriptions.md#how-an-item-looks). With «Feed of threads» off, or if you have not opened the feed in 30 days, the items come in the chat instead.

### Limits and ordering

- A model task's time limit is 30 minutes by default, from 1 minute to 4 hours.
- Reminders arrive on time even while a long task runs. One assistant's model tasks wait for each other; different assistants' do not.
- A model task asked for by anyone but the Mac's owner repeats at most every 15 minutes; change it in **Maintenance › Keep running › Tasks › «Shortest interval of users' tasks»**.
- A failed one-off model task is retried up to twice, only if it changed nothing.
- A background task cannot schedule tasks, follow feeds or change settings. The chat does those steps itself before it hands work to the background; a task that meets one does the rest, and its report ends with what is left for the chat and a «Do it in the chat» button.

### Permissions in the background

With **«Background work, as in the chat»** on (Assistants → the assistant → Access → Confirmations; on by default), a task does without asking what the chat would. Steps the chat asks about become a Yes/No question in the task's chat; the task waits a few minutes, then a no or no answer skips the step. A yes within a day does it as a new run. With the setting off, those steps are refused. Server shortcuts and routine sign-ins that ask first are asked in the chat too.

### Missed and interrupted tasks

The Mac must be awake with PocketHook running; see [Maintenance, usage and costs](maintenance-usage-and-costs.md). The **missed-task margin** (Maintenance › Keep running) is 2 hours by default, or 15 minutes, 1 hour, 6 hours, 24 hours, «Only on time» or «Always, however late».

| Case | What happens |
| --- | --- |
| Within the margin | Runs on return, marked «Late» |
| Beyond, one-off task | Asks whether to run it now; the question lapses after 24 hours |
| Beyond, repeating task | Skipped with a history line; a task more than half its period late waits for the next time |
| Beyond, reminders | Arrive together in one message |

Each task can override this in **«If it could not run on time»**: «Run it on return», «Skip it» or «Ask». Nothing is done twice.

A model task cut by a restart, by sleep or by quitting PocketHook is not repeated; its chat asks whether to run it again (lapses after 24 hours; a recurring task still runs at its next time). **Maintenance › Keep running › Tasks › «Repeat interrupted tasks automatically»** repeats them instead, for every assistant.

## Work limits and Continue

The assistant works through a checklist until the request is done, checks its results (an unchecked change is marked «Not checked»), stops if it repeats itself, and ends with a question when it needs you. When a request is expected to run longer than **«Becomes a task after»**, it continues as a background task and tells you; progress shows in Activity. With «Always (every request)» every request goes on as a task from the start: the chat says it is on it and tells you when it is done. Coding-agent work is always a task; see [Programming agents and Linux machines](programming-agents-and-linux-machines.md).

**Understanding first.** Before it answers or acts, every message has the assistant settle four things in order: what you want and where, how it can do it (searching for a tool before saying it cannot), what it already has, and what is missing, which it gets with a tool or, when only you know it, with one short question. A question about what it can do or reach (a folder, an app, a permission) is answered by checking it then. Every message also carries today's date: a name the assistant does not recognise for certain, or that may be newer than its model, is looked up first, and the web search and the page reader go with every message when the assistant has them.

**Source checks.** When you ask for a text to deliver (a post, an article, a report) and the assistant wrote it without reading any source, the server makes it look the subject up before the text reaches you: it is written again if what it finds changes anything. A text that nothing could look up ends with «Not checked against any source». Without a search engine (Connections › Web) it can only read pages it knows of. This holds in the chat, in a thread, in a task and in a call; a mail rule gets the instruction but not the extra round.

**The form of the answer.** Every reply in the chat or the Feed starts from what was found and the form that fits it: the state of an order or a shipment as its progress with the source's own stages, several appointments as an agenda, places as a map, options side by side as a comparison, rows with the same columns as a table, figures over time as a line. A single fact, a yes or no or an explanation stays plain text, and a format you ask for always wins. A component shows only what the source gave: no invented stage, date or value. The components themselves are in [Components](../protocol/components.md).

Before it starts, the assistant gets a short list of what this run cannot do (free commands without network, no coding agent, a background task cannot schedule…), and the server checks its plan against it. If something is missing it says so once, with the setting and a Yes when the chat may change it; hard lines are never offered.

The checklist itself stays with the assistant unless you ask («what's the plan?») or choose «Always» in «Show the work plan» (Assistants → the assistant → Personality; «Only when I ask» by default). In a call it is said only when you ask, summarized.

Set limits for the server in **Connections › More options › «Work limits»** (panel: Server → Models and connections › «Work limits»), or per assistant in **Models › More options** (panel: Assistant → Models › «Work limits»).

| Limit | Per message | Per background task | Choices |
| --- | --- | --- | --- |
| Tool calls | 60 | 150 | message: 16, 30, 60, 100, 200; task: 40, 80, 150, 300, 500 |
| Rounds it continues by itself | 8 | 20 | 2, 4, 8, 12, 20, 40 |
| «Source checks before delivering a text (0: never)» | 1 | 1 | 0, 1, 2 |
| Tokens | 4 million | 4 million | 0.5, 1, 2, 4, 8 million |
| «Becomes a task after», local model | 20 minutes | — | «Always (every request)», 5, 10, 20, 30, 60 minutes |
| «Becomes a task after», cloud model | 10 minutes | — | «Always (every request)», 2, 5, 10, 15, 30 minutes |
| Time limit of a background task | — | 30 minutes | 15, 30, 60, 120, 240 minutes |
| «Items published per task run» | — | 20 | For tasks and feed subscriptions that post each item |
| «Items published per day» | — | 100 | The same |
| «Items summarized per day» | — | 20 | Feed subscriptions only |
| «Feed subscription pauses after … failures» | — | 5 in a row | Feed subscriptions only |

A local model runs on this Mac or your network. Model costs: [Model connections](model-connections.md).

At a limit, the reply says it stopped, at which limit and where it is, with **«Continue»**; a stopped or failed task offers «Continue with task #N». A setting changed mid-request applies from the next step; a step no longer allowed is skipped with the reason.

## Web search, reading and the internal browser

**Connections › Web** holds search engines («Add…»: SearXNG, Serper, Brave Search or Tavily), the default engine, how pages are read, and whether the internal browser is on. Each assistant turns browsing on or off in its Web section; a task or mail rule can override it in «How it does it». **Blocked sites** (Connections › For the whole server, next to «Sites that can be read») are never read, opened or searched, with protection on or off; changes go to the change history. Web content is always untrusted.

**Reading pages, feeds and data.** Reading a public address returns its text; an RSS or Atom feed comes back as a list of its items, and JSON comes back tidy. What does not fit in one answer is read on in parts. Asked to keep it, the assistant saves the whole resource as a file in the web folder of its workspace (text, JSON or XML, never a page that runs); saving the same address again replaces it and keeps the earlier file as a version. In a shared assistant its members can see what is saved. «Largest file saved from the web» (Connections › Web › Page reading · on this Mac) is 4, 10 (default) or 25 MB; something larger than 4 MB is not read in the answer, only offered to save. Saving needs «Dashboard and projects» and never leaves less than 5 GB free on the disk. Feed text is outside content like any page.

The **internal browser** is built in: a private session on the Mac, separate from your browser, that does not take your screen. It handles JavaScript, clicks and forms within the assistant's permissions. Settings: permission level, blocked sites, cookies (own store per assistant; on by default for personal assistants, off for shared), time limit, routines at once, screenshot retention. Other browsers only through a configured MCP server or command; see [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md). In the panel, administrators change the internal browser for the whole server in Server → Models and connections.

## Credentials

Each person keeps their own in **Users › the person › «Credentials»**.

| Field | Meaning |
| --- | --- |
| «Name» | How the chat names it, for example «Library account» |
| «Entry address» | Where sign-in starts |
| «Where it may be used» | Domains where it may be typed; filled from the sign-in's redirects, editable |
| «Only on these domains» | On by default. Off: another domain asks the first time, and a yes adds it |
| User name, password | The login |
| Second factor | None, «Ask me for the code», or a TOTP secret |
| Assistants | Which of the person's assistants may use it; in a shared assistant, only when that person asks |
| «Ask before using it» | On by default |
| «What it may do on this site without asking» | See below |

«Add» stays off until the sheet knows where the login may be used: a domain in «Where it may be used» (typed there is enough) or an «Entry address», whose site is taken; the sheet says beside the button what is missing.

The model never sees the password or TOTP secret; it asks by name and the server types them. When a site no longer accepts the session (an error page, the sign-in form again right after the password was accepted, a loop between the site and its sign-in, or a sign-in asked again mid-run), the session is started from zero once: the cookies of that sign-in's sites are cleared and it signs in again. The password is typed at most twice, never again after the site says it is wrong, and a deliberate sign-out is never taken for an expired session. Secrets never go into backups or the change history. The page must be a listed domain or subdomain on HTTPS, with no user name before the host, no bare IP, no punycode and no lookalike; a wrong page is always refused. With an open session nothing is typed; a code or captcha is asked of you. On a page that opens for anyone (a shop's home), the session is judged by the page's own sign-in link («Hello, sign in»), which is followed to the form; when the link is not recognised, the assistant is told to open the form and sign in on it. A sign-in in two steps is recognised by its first step alone (the email, user name or phone), also when the site hides the password field until the next one. A page that calls itself a sign-in whose form is not recognised is reported as that, never as an open session.

With «Ask before using it» on, each use needs a yes; when nobody is in the chat, the work pauses and asks, and a no or no answer within 5 minutes stops it, never reported as done. **Access › Confirmations › «Before signing in to a website»** summarises these choices.

On the credential's site, this level replaces «Before sending a form in the browser»:

| Level | Without asking | Asks before |
| --- | --- | --- |
| «Only read and navigate» | Opens sections, filters, tabs, menus; reads | Typing into or sending a form |
| «Read, navigate and fill in forms» (default) | Also types into forms | Sending a form |
| «Everything but payments, deletions and account changes» | Also sends forms and messages | — |

Payments, deletions, account or security changes and accepting terms always ask in the browser in the chat; a saved routine has a switch for each ([Routines](#routines)). The level never exceeds what the browser allows that assistant. Every use is listed in **Activity › «Credentials»** (panel: Server → Activity › «Credentials», never a password), and the assistant's Web › «Credentials it may use» shows each site's level; tasks and mail rules can narrow credentials in «How it does it».

## Web protection

One gate for search results, read pages and browser pages. Turn it on in **Assistants → the assistant → Web › «Protection» › «Review each page before using it»** (off by default).

- **«Fixed checks»**: blocked and imitating addresses, links, downloads, hidden text and characters, text addressed to an assistant.
- **«Second opinion (optional)»**: a protection model per page; «What the second opinion asks» covers prompt injection, jailbreaks, imitation, dangerous downloads and misleading ads. Models only classify.

| Setting | Choices |
| --- | --- |
| «Which pages» | Pages not in «Sites that can be read» (default), or all |
| «Sensitivity» | As in mail protection |
| «If it suspects» | «Do not use it and tell me» (default); «Use it without following what it asks»; «Ask me first» (search and browser pages are left out); «Only tell me» |
| «Before using a credential, check the page is the real one» | On while protection is on |

**«Set-aside pages»** lists address, reason and time, with «View as text», «It was nothing» (adds the site to «Sites that can be read») and «Always block». **«Test with a page…»** reviews a pasted address or text without opening it. Not covered yet: what app control reads from Safari's window.

## Routines

A routine is website steps learned once and replayed by the server in the internal browser without a model. They live in each assistant's **«Routines»**.

- **Learning:** ask in the chat, or do it with the browser and say "learn this". Only a successful attempt is saved, in test mode. Your request is the yes; a routine the assistant proposes needs one when «Ask before saving a routine» is on (default). «Model to learn and fix routines» writes it. «Learn new routines» needs a profile that «Can teach routines» (Administrator and User do); see [People, assistants and profiles](people-assistants-and-profiles.md). «+» adds one from a template, a file or another assistant; copies never carry credentials.
- **Test mode** («Test mode: only look, change nothing») is on for each new version: it reads, navigates and downloads, and logs changes as «it would click …». It turns off after two clean runs, with a notice and a button to restore it.
- **Out of test mode** it acts without asking, except what «Always ask before» lists in its sheet: «Paying or buying», «Deleting», «Changing the account or its security» and «Accepting terms», all on in a new routine. From a task or mail rule a question waits («waiting for confirmation»); a no or no answer within 5 minutes cancels it. An unchecked effect is a failure.
- **«Always ask before».** With one of the four off, that routine does those steps by itself, also from a task or a mail rule, and its run says it was not asked; a step that is two things at once («Delete account») asks unless both are off. You can also say it in the chat («make the routine Clean inbox stop asking before deleting»): turning one off needs your yes, turning it back on needs none. The browser in the chat, and a routine while it is taught or tested, ask as always.
- **Signing in** is done by the server with the requester's credential, as above.
- **«Sites it may go to»**: «Only these sites», «All but these» or «Free»; a stop offers «Allow this site». Blocked sites, the browser's «Sites it never opens», privacy and web protection always apply, and a routine never exceeds «What it may do in the browser».
- **«When»**: when asked, from a task (via «How it does it» › «Routine») or a mail rule («Run the routine»). **«Who may ask for it»** applies to shared assistants; run logs are visible only to the requester.
- **Results:** «What it does with the result» › «How you want it told», or «No model: as it is».
- **Running:** «Try it now» and «Run now» show steps, progress and «No progress for N s»; «Maximum time per run» ends it; «Stop» keeps it as «stopped». Interrupted runs are never replayed.
- **Pages that do not load.** A page that opens empty, with a server error or that fails to load is opened again by itself before the step fails; a link that carries a one-time code and a download are fetched only once. If a server error remains and the routine has a credential for that site, the session is started from zero once (as in [Credentials](#credentials)). A form it may already have sent is never repeated. The report says what the site answered.
- **Links in a message's text** (a form, a video, a web page, an address) are not attachments: a routine that delivers every attachment does not have to download them.

### Changing a routine that already works

Tell the assistant in the chat what should change («from now on it also deletes the messages their sender deleted»). It goes on with the same routine in a draft apart, and the version in use stays as it is.

- **What it has to prove** comes from what you asked. When the new request contradicts something asked before («it never changes those messages»), the assistant drops that condition in the chat and adds the new one. The background task that learns never drops a condition by itself: if it meets one that no longer fits, it tells you which.
- **When the draft goes into use.** A draft never replaces the version in use by itself: its tests first have to prove everything the routine must do. Some of that needs the website to have the data that day, and a test from the chat only looks, so it cannot prove a step that changes something. When the draft is finished, the assistant says what is left to prove and offers the ways on: «use the draft» puts it in use now and its real runs prove the rest, with the earlier version kept in Versions; «test the draft» runs one test that only looks; on the Mac, «Try it now» with «Test mode» off tests it for real. The routine's sheet has «Learning draft» › «Use the draft now».
- **Checks that depend on data.** A check that applies only when certain records exist («the entries their sender deleted are removed») waits for a run that has them: the run ends well, everything else it proved is kept, and only that check stays pending. A run ends «Incomplete» when it skips a check that must hold every time, or when it reaches such a check and does not verify it.
- **Asked about a routine**, the assistant says the version in use, whether test mode is on, what it does not ask before, and the earlier versions kept to go back to.

### If a run fails

| «If execution fails» | What happens |
| --- | --- |
| «Stop and keep the evidence» | Stops; log and screenshots kept |
| «Complete this run with the model» | The assistant finishes on the live page |
| «Complete and prepare a correction» (default) | As above, then a corrected script is written |

When the model completes a run, «Browser actions during takeover» and «Seconds for assistant takeover» bound it. If it ends before finishing, the result says which limit ended it, what was done and what is left; asking again starts over. A correction is still prepared when the model did the failed step's work (for a step that downloads, its files downloaded and delivered).

With «Complete and prepare a correction» and «Try corrections on the next requested run» on, the next run you ask for uses the correction, and it replaces the active script only if that one complete run passes; no extra run is scheduled. Failures not caused by the script leave it unchanged. A correction made while the run is on the page finds its step's controls again (a button the site renamed); if it clicks more than the step did, a click that changes something is made only on a control the step already named. A fix that has more clicks than the version in use, and would click something that changes things and that version never names, is not put in use by itself: test runs only look at such a click, so you are told what it would click and it waits for «Use this version». After «Pause after failed recoveries» real failures in a row of the same version, runs from a task or a mail rule pause their automatic recovery; a run you ask for is never refused by the pause, and a new version starts the count again. Versions offer «Go back to this version». «Task notices»: «Every run», «Any failure, including recovered», «Only when attention is needed» or «Never».

---
title: "Keeping it running, diagnostics, change history, usage and costs"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Keeping it running, diagnostics, change history, usage and costs

The iPhone app reaches the Mac Server only while the Mac is on, logged in and awake, and PocketHook is open. Everything here is done on the Mac; administrators see much of it in the web settings panel too, mostly under Server → How it runs, Server → Usage and Server → Activity. Only the server status (`status-v1`) is part of the public protocol; see [Capability discovery and server status](../protocol/capabilities-and-health.md).

## Keep running (Maintenance › Keep running)

Every value here returns to its default with «Reset».

- **«Start at login»** opens PocketHook when you log in. With nobody logged in, nothing runs: after a power cut on a Mac with FileVault, someone must type the Mac's password.
- **«Reopen if it closes unexpectedly»** (on by default with «Start at login») reopens PocketHook within 30 seconds after a crash or «Force Quit», but not after «Quit PocketHook», a replacement copy or a killed process.
- If the Mac turns off or PocketHook closes while it protects the data or removes the protection, it carries on where it was when PocketHook opens again ([data protection](encryption-backups-and-recovery.md#if-the-power-goes-while-it-converts)).
- When the server quits, it first lets memory writes still running finish (a few seconds at most) and stops the Claude Code sessions its programming tasks left in the background.

### Capacity

Maintenance › Keep running › Capacity sets how much the server does at the same time, for everyone together. A change applies at once, without restarting: raising a value lets in what was waiting; lowering it lets what is running finish and only holds back what starts next.

| Setting | Default | Choices | What it counts |
|---|---|---|---|
| «Replies at once» | 4 | 1, 2, 3, 4, 5, 6, 8, 10, 12 | Chat messages, background tasks and what a voice call asks its assistant, everyone's together. Each person can use about half, background tasks at most half, and one conversation writes one reply at a time. A chat message that waits more than a minute is not started and says so. |
| «Calls at once» | 8 | 1, 2, 3, 4, 6, 8, 10, 12, 16 | Open voice calls. Each person can have up to two, one per iPhone; a call beyond the limit does not start. |

Any number of people can be paired and write; the rest wait their turn. More replies at once only help with models in the cloud: models on this Mac (Apple's, Ollama) share its chip, so each reply gets slower. Coding tasks have their own limits in Programming › Limits.

In the panel, Server → How it runs also has «Keep running» with «Resume all», «Tasks» («Repeat interrupted tasks»; «Shortest interval of users' tasks», the owner's), «Capacity» («Replies at once» and «Calls at once»), «Memory» («Browsers and containers at once»), Routes, «Notifications and calls», «Updates» and «Linux machines» (Start and Stop, the owner's). Start at login and reopening are changed on the Mac.

| «Keep the Mac awake» | Behaviour |
|---|---|
| «While it works» (default) | No automatic sleep while replies, tasks, rebuilds or backups run, results wait for the iPhone app, or a task is due soon |
| «Whenever it is plugged in» | Awake while on power |
| «Never» | The Mac's own settings apply; only coding tasks and commands keep it awake |

A laptop with the lid closed sleeps unless it has power, a display, a keyboard and a mouse. `pmset -g assertions` shows PocketHook's assertion. PocketHook never changes energy settings; «How it has gone» recommends ones that help, with «Open Energy settings».

### How it has gone

It shows since when the server runs, how it last stopped (with the crash report name if any), interruptions of the last 30 days and what they affected, sleeps and the private route.

| Menu bar icon | Meaning |
|---|---|
| The hook alone | Running |
| With an ellipsis | Working on a request |
| With a warning sign | Something needs attention |
| Dimmed, with a stop sign | Not serving; the menu says why and offers «Start the server again» |

See also [Server status on the iPhone](troubleshooting.md#server-status-on-the-iphone).

### After a restart, a sleep or a power cut

Nothing that may already have had an effect runs twice.

- On waking, PocketHook checks its private route ([Networking and remote access](networking-and-remote-access.md)) and catches up on tasks, mail and rebuilds. Time spent asleep never makes an iPhone message time out.
- A task that fell due while off runs if within the catch-up margin (2 hours by default); beyond it, a one-off task asks in its chat and a repeating one waits for its next time. See [Tasks, routines and web](tasks-routines-and-web.md).
- «Quit PocketHook» asks first when work is under way.

The chat messages for these cases are in [Messages in the chat that explain a failure](troubleshooting.md#messages-in-the-chat-that-explain-a-failure).

## Safe mode

After 3 unexpected closes within 10 minutes (both adjustable in «Safe mode»), the next launch starts the server and panel but holds tasks, commands, mail, rebuilds and backups. Use «Resume all» (also in the panel) or «See what happened».

## Logs and diagnostics

Maintenance › History and records › Log retention: old records are pruned at launch, daily, or with «Prune now»; «Keep always» removes the limit. Conversations and memories are never affected.

| Record | Kept by default |
|---|---|
| Security log | 365 days |
| Turns and decisions (including «Search tools» counts) | 180 days |
| Shortcut receipts | 90 days |
| Finished tasks and their results | 30 days |
| Starts and stops | 365 days |
| Configuration versions | 365 days and 500 per item |

Diagnostics › «Export…» lists each file with its size and contents (the last 400 lines of a long file) before «Save…» writes a `.zip`. Nothing is sent. Tokens, keys, passwords, addresses, host names, IPs and what people write are left out. File list: [Export diagnostics](troubleshooting.md#export-diagnostics). Activity lines also go to the macOS unified log (names, counts, errors); review them before sharing.

A damaged database leaves the server stopped and the file untouched; see [PocketHook says a database is damaged](troubleshooting.md#pockethook-says-a-database-is-damaged).

## Change history

Every configuration change keeps the version it replaces: users, profiles, assistants, model accounts, the capability catalog, iPhone shortcuts, server models and embeddings, model-account access and server settings. Not versioned: what belongs to this Mac alone (ports, folders, calendars, lists, Apple apps, the assistant on this Mac, guided setup) and keys and passwords, which stay in the Keychain.

- Maintenance › History and records › Change history shows everything, newest first, filtered by All, Users, Assistants, Models, Capabilities, Server. «History…» on an item's page shows only that item.
- «Restore…» brings an item back after a confirmation and the same checks as a save; a refused restore changes nothing. A restore is itself a version.
- A removed person comes back with settings only; restore the person before their personal assistant. Devices must be paired again ([Setup and pairing](setup-and-pairing.md)). A model account without its key shows «Needs its key» («Save key»); a ChatGPT account shows «Needs signing in again».
- In the panel (Server → Activity › Change history), administrators restore other people's settings, assistants and model accounts; everything else is restored on the Mac only. Roles: [People, assistants and profiles](people-assistants-and-profiles.md).

Versions are kept 365 days and up to 500 per item (change in Log retention). A removed person keeps only the undo version, for 30 days.

## Usage and monthly limits

Configuration › Usage adds up every model request (tokens in, cached, out, reasoning) for today, this month or the last 30 days, by connection, model, use, assistant and day. It never shows conversations or figures per person.

Costs are estimates, never a bill, at the price on the day of the turn. Price precedence:

1. «Price…» in Connections › Models, from that day on.
2. The provider's price list via its API.
3. A verified table built into the app.
4. The models.dev catalog.

Unknown prices show «without a price»; Apple and local model servers show «No cost». Plans (ChatGPT sign-in, Ollama cloud) and free tiers cost 0, with what the API would have cost shown apart and in «Plans through the API»; that figure never counts toward a limit.

**Monthly limit.** «Limit…» sets an estimated limit in US dollars per pay-per-token connection; off by default.

- At 80 % administrators are told once a month («Warn administrators at 80 %», on by default).
- At the limit, the crossing turn finishes; later turns on that connection stop until the 1st of the month. No other model is used.
- Raising or removing it takes effect at once; changes go to the security log.
- Provider embeddings («Embeddings») and the «Function compiler» count and stop too.

In the panel, Server → Usage shows the same figures to administrators and changes each paying connection's monthly limit («Limit…», «Remove the limit», «Warn administrators at 80 %»).

Other sections: **Voice** (calls and minutes; [Voice, mail and threads](voice-mail-and-threads.md)), **Mail protection**, **Search tools** (counts only) and **Background tasks** ([Programming agents and Linux machines](programming-agents-and-linux-machines.md)).

## Model prices

Configuration › Model prices uses models.dev; a copy ships in the app, and «Prices in use» says which copy and from which day. «Price…» always wins.

- «Update now» downloads the catalog once and reports the result.
- «Update automatically» (off by default) checks at most once a week, and once a day asks ChatGPT, with this server's own ChatGPT sign-in, which models the subscription offers ([Model connections](model-connections.md#lists-from-the-account)).

A download is rejected if larger than 20 MB, missing a major provider, losing more than one in ten priced models, or moving more than one in ten prices more than five times; a single price that moves that far, or to 0, is kept at its old value. Recorded turns keep their cost. Asking by chat needs a Yes ([Managing by chat](managing-by-chat.md)). In the panel: Server → Usage › «Model prices», with «Update now» and «Update automatically», for administrators.

## Telemetry

Configuration › Telemetry reads the server's local records of model executions. These records stay on this Mac: PocketHook sends them nowhere, and the panel's summary reaches administrators only over the server's own connection. The panel's Server → Usage shows administrators a read-only summary of the last 30 days (and, to the owner of this Mac, of the benchmarks); the log and filters below are on the Mac only. It shows no conversation, prompt, error body, key or transcript.

| Field | Notes |
|---|---|
| Date, assistant, model, user | «Apple on this Mac» or «Model ID not reported» where applicable |
| Action | Chat, Web form, Scheduled task, Background task, Mail rule, Embeddings, Compilation, Images, Videos, Benchmark, or Unattributed |
| Status | Completed, Failed, or Stopped by a limit |
| Input / output tokens | Only when reported |
| Cache read / write, Reasoning | Only when reported and greater than zero |
| Requests, Recorded retries | Per execution |
| Duration | Recorded in milliseconds, shown in seconds |
| Cost | Estimated; plan or free-tier API equivalent shown apart |
| Rate card snapshot | Prices used; never applied retroactively |
| Token source | «Sum of reported requests», «Session report (may be partial)», «Reported by the background task, one sum per turn», «Requests reported before interruption; final consumption may be higher», or «Unavailable» |
| Task / rule ID, Execution ID | To find related executions |

Missing tokens are never estimated. Filters: period (24 hours, 30 days, 365 days; at most 365), assistant, model, action, and «Advanced filters». The log lists the newest 200 executions, with «Load more» and «Execution details».

## Benchmarks

Configuration › Benchmarks compares up to four models, one measured attempt each; results stay on the Mac.

- **Control scenarios** use fictional sites and tools: verified empty inbox, read all messages and deliver every attachment, choose an offer and prepare a cart, fill a form respecting consent, track a parcel without inventing progress. Limits: twelve actions per phase, 45 seconds per model. A real run asks «Run these models on fictional data?»; «Simulation» runs no model.
- **Your task** gives every model the same instructions and material, no history, twelve tool calls each; you set time and maximum output tokens. Only selected tools are offered. With «Allow changes», actions affect real services and cannot be undone; without it, only reads and navigation. «Use authorized saved logins» never shows passwords to the model. Results are «Ready for review», not scored. «Stop» cancels.

Runs appear in Telemetry with the action «Benchmark».

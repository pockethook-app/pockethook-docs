---
title: "PocketHook Mac Server"
audience: Mac Server owner, AI agent
applies_to: Mac Server beta 0.1.x
status: stable
---

# PocketHook Mac Server

The PocketHook Mac Server is a native macOS menu-bar app (no Dock icon) that turns your Mac into a server for PocketHook, the iPhone app for the server you run. It answers with Apple's on-device model, a provider account or a local model server you connect. It speaks the public PocketHook protocol plus the [first-party features](../protocol/first-party-features.md); what it implements is in [protocol-support.md](protocol-support.md). One Mac Server can serve a household.

## Terms

- **Assistant**: what you, the owner, create on the Mac Server, with a name, personality, models, tools and permissions. It answers when someone writes from the iPhone app. The iPhone app itself is not an assistant.
- **User** (or person): someone who uses the server from their own iPhone, with a page on the Mac and their own paired devices.
- **Profile**: a set of permissions given to users. Administrator and User are built in; you can create your own.

More in [reference/glossary.md](../reference/glossary.md).

## Requirements

| Item | Value |
|---|---|
| macOS | macOS 27.0 or later |
| Mac | Apple silicon |
| Version | Beta, numbered 0.1.x, where the last number is the build, for example 0.1.187; the higher number is newer. Data protection comes from 0.1.187. |
| iPhone app | PocketHook 2.0 |
| Reaching the Mac | HTTPS with a trusted certificate only. See [networking-and-remote-access.md](networking-and-remote-access.md). |

Downloads are signed and notarized, with built-in updates, on the [releases page](https://github.com/pockethook-app/pockethook-mac-server/releases). See [install-and-updates.md](install-and-updates.md).

## Menu-bar icon

| Icon | Meaning |
|---|---|
| The hook alone | The server is running. |
| The hook with an ellipsis | It is working on a request. |
| The hook with a warning sign | Something needs your attention, for example a port being retried or a damaged file that was replaced. |
| The hook dimmed, with a stop sign | The server is not serving. The menu says why and offers «Start the server again». |

The menu shows local configuration, not a live test: a paired device is authorized but not necessarily online. See [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) and [troubleshooting.md](troubleshooting.md).

## Settings window

A sidebar, top to bottom: Home, Assistants, Users, Profiles, Configuration. Rarely needed settings are under «More options…» at the end of their section; the search field at the top of the sidebar finds any setting by name. Most settings can also be changed by writing to an assistant from the iPhone app ([managing-by-chat.md](managing-by-chat.md)).

### Home

Server status, the next step, what is waiting for review, guided setup («Set up your Mac» once, «Create your assistant» for each new one), the household, and Preferences. See [setup-and-pairing.md](setup-and-pairing.md).

### Assistants

One row per assistant, and «New assistant». An assistant's page is split into sections, chosen from the «Section» pop-up in this order. Programming and Commands are hidden when not all of the assistant's users may use them.

| Group | Sections | Covered in |
|---|---|---|
| Who it is | General, Personality, Models, Voice | [people-assistants-and-profiles.md](people-assistants-and-profiles.md), [model-connections.md](model-connections.md), [voice-mail-and-threads.md](voice-mail-and-threads.md) |
| What it keeps and where it talks | Memory, Tasks, Subscriptions, Chats and threads, Mail, Dashboard, Web, Images and video | [people-assistants-and-profiles.md](people-assistants-and-profiles.md#memory), [tasks-routines-and-web.md](tasks-routines-and-web.md), [feed-subscriptions.md](feed-subscriptions.md), [voice-mail-and-threads.md](voice-mail-and-threads.md), [dashboards.md](dashboards.md) |
| Its tools | Routines, Skills, MCP, Functions, Shortcuts, Commands, Programming | [tools-commands-skills-and-mcp.md](tools-commands-skills-and-mcp.md), [tasks-routines-and-web.md](tasks-routines-and-web.md), [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md) |
| Its access | Access (what it may use on this Mac, such as Calendar) | [people-assistants-and-profiles.md](people-assistants-and-profiles.md) |

### Users

One row per person (the Mac's owner first, then in the order added), and «Add user». A user's page holds their devices, including «Link a device» to pair an iPhone. See [people-assistants-and-profiles.md](people-assistants-and-profiles.md) and [setup-and-pairing.md](setup-and-pairing.md).

### Profiles

One row per profile, and «New profile». Any profile can be duplicated. Administrator and User cannot be deleted; Administrator cannot be edited. See [people-assistants-and-profiles.md](people-assistants-and-profiles.md).

### Configuration

Server-wide pages, listed alphabetically in the interface language (so the order differs between English and Spanish), with Guide always last.

| Page | What it is for | Covered in |
|---|---|---|
| Activity | The latest that happened on the server. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) |
| Benchmarks | Results, time and usage of several models given the same task. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) |
| Commands | Programs on this Mac that the assistants run. | [tools-commands-skills-and-mcp.md](tools-commands-skills-and-mcp.md) |
| Connections | Accounts, models and tools: added once, then chosen in each assistant. | [model-connections.md](model-connections.md), [tools-commands-skills-and-mcp.md](tools-commands-skills-and-mcp.md) |
| Herdr | Terminals and agents of herdr and Herdr desktop, used from the chat. | [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md) |
| Maintenance | Tabs: Keep running, Backups (with Data protection), Containers, History and records. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md), [encryption-backups-and-recovery.md](encryption-backups-and-recovery.md) |
| Model prices | Where the prices shown in Usage come from, and keeping them up to date. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) |
| Network | How the iPhone, the watch and the panel reach this Mac. | [networking-and-remote-access.md](networking-and-remote-access.md) |
| Programming | Coding agents, for the assistants allowed to use them. | [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md) |
| Telemetry | How the assistants' runs went: time, tokens and estimated cost. Only metadata is kept. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) |
| This Mac | What this Mac lets the assistants do. Tabs: Talk and shortcuts, Apps, Control of apps (with Screen captures), Learned functions. | [tools-commands-skills-and-mcp.md](tools-commands-skills-and-mcp.md) |
| Threads and messages | The feed, mentions, messages between people, and the panel. | [voice-mail-and-threads.md](voice-mail-and-threads.md) |
| Usage | What each connection, model and assistant used, and monthly limits. | [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) |
| Guide | The built-in help. See [The built-in guide](#the-built-in-guide). | This page |

## Server name

Home › Preferences › «Server name» gives this server a name of your own: one line of up to 60 characters, saved when you press Return or leave the field. Left empty, the server is called as this Mac is in System Settings › General › Sharing.

- The name shows at the top of Settings and of Home, goes in the file names of the backups made from then on (earlier backups keep their names and are still recognised), and is what a device paired with no assistant calls this server.
- The administrator can also change it from the chat: «call this server Casa».

## Interface language

Home › Preferences › Interface language: English (default) or Spanish.

- First launch picks Spanish on a Mac set to Spanish, English otherwise, and saves that as your choice; the app never follows the Mac's language after that.
- A new choice applies after a restart. «Restart now» restarts the app and reopens Settings; it waits if work or a call is in progress, and says so.
- It changes only the app's own words, not the conversation language (set per assistant). The built-in guide follows it.

## The built-in guide

Configuration › Guide is offline help in English and Spanish about the settings window and where things are in the iPhone app; articles link straight to their setting. Assistants read the same guide through a read-only tool, so they can answer "where do I change this?" with the same text.

## Other pages

| Page | Topic |
|---|---|
| [install-and-updates.md](install-and-updates.md) | Downloading, installing and updating. |
| [setup-and-pairing.md](setup-and-pairing.md) | Guided setup, first assistant, pairing an iPhone. |
| [networking-and-remote-access.md](networking-and-remote-access.md) | Reaching the Mac over HTTPS, at home and away. |
| [people-assistants-and-profiles.md](people-assistants-and-profiles.md) | Users, assistants, profiles, permissions, memory and documents. |
| [model-connections.md](model-connections.md) | On-device model, provider accounts, local model servers. |
| [tools-commands-skills-and-mcp.md](tools-commands-skills-and-mcp.md) | Mac access, commands, skills, MCP, functions, shortcuts. |
| [tasks-routines-and-web.md](tasks-routines-and-web.md) | Tasks, routines, web search and web pages. |
| [feed-subscriptions.md](feed-subscriptions.md) | Following RSS and Atom feeds, item by item. |
| [voice-mail-and-threads.md](voice-mail-and-threads.md) | Voice and calls, mail, feed, threads, messages between people. |
| [dashboards.md](dashboards.md) | Each assistant's dashboard page in the iPhone app. |
| [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md) | Coding agents, Herdr, Linux machines. |
| [encryption-backups-and-recovery.md](encryption-backups-and-recovery.md) | Encryption, backups and recovery. |
| [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) | Keeping it running, records, usage, prices, telemetry, benchmarks. |
| [managing-by-chat.md](managing-by-chat.md) | Changing settings by writing to an assistant. |
| [protocol-support.md](protocol-support.md) | Which parts of the public protocol it implements. |
| [troubleshooting.md](troubleshooting.md) | Common problems and what to check. |

See also the [protocol](../protocol/overview.md), the [iPhone app](../ios/README.md) and the [SDK](../sdk/README.md).

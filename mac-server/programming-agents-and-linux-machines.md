---
title: "Programming agents and Linux machines"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Programming agents and Linux machines

An assistant can hand a programming job to a coding agent you installed and signed in to on your Mac. Tasks run in the background, sandboxed, with a snapshot before every round. Each agent is used under its own terms and your plan with its provider.

## Who can use it

Turn on **Programming on this server** (off by default) and add people to **Who uses it** (also in the panel's Server → Programming and commands, for the owner of this Mac). A person needs **Coding agent on this Mac** in their profile and **Also the cloud** for **Models** in **What may leave this Mac**. See [People, assistants and profiles](people-assistants-and-profiles.md).

## Agents

**Configuration › Programming › Agents** shows each agent's state; **Check again** looks again. PocketHook never installs or signs in an agent.

| Agent | Sign-in command (Terminal) | Notes |
|---|---|---|
| Codex | `codex login` | e.g. `npm install -g @openai/codex` |
| Claude Code | `claude auth login` | Native installer or Homebrew only, not npm |
| OpenCode | `opencode auth login --standalone` | OpenCode 2 or later |
| OpenClaw | `openclaw onboard` | e.g. `npm install -g openclaw@latest` |
| pi | `pi` | |
| Hermes | `hermes setup` | |

- **Models**: for Codex and Claude Code, the sheet sets model and effort per difficulty; **Automatic** uses your default, **Other…** takes a name.
- **OpenCode** keeps a separate sign-in for PocketHook; **Use my own OpenCode sign-in and data** (off by default) uses yours.
- **Add a custom agent…**: a program you trust, with arguments using `{prompt}`, `{folder}`, `{session}` and `{model}`, speaking ACP, JSON lines or plain text. **Test…** runs it once; **Remove…** deletes it.
- **Assistants › the assistant › Programming**: a switch per agent and a **Default agent** (also in the panel's Assistant → Programming, for an administrator or a manager who looks after its Coding agent area).

## Sandbox and confirmations

| Level | The agent can |
|---|---|
| **Only the project** | Read and write the project folder and use system tools |
| **Codex default** | Read all your user files; write the project and `/tmp` |
| **Full access** | Anything (no sandbox) |

`/tmp` stays writable at every level. **Network** is a separate switch. **Check permissions** shows what your choice allows.

**Assistants › the assistant › Access › Confirmations**: **Don't allow it** (default) or **Ask me in the chat**, with **Yes**/**No**. Unanswered within **Time to answer the agent**, a request is declined. At trust level **Never**, at most 10 requests per turn are allowed without asking. Tasks for people other than the owner run without your MCP servers, plugins or memories.

## Limits

**Programming › Limits** applies to every agent; **Reset** restores the defaults. A request over a limit is refused, never queued. The owner of this Mac changes them in the panel too (Server → Programming and commands › «Limits of coding tasks»); others read them there.

| Limit | Default |
|---|---|
| **Tasks at once per assistant** | 1 |
| **Tasks at once on this Mac** | 2 |
| **New tasks per assistant in 24 hours** | 6 |
| **Turns per task** (the first included) | 5 |
| **Time per turn** | 20 minutes |
| **Time without activity** | 5 minutes |
| **Total time per run** (never shorter than the time per turn) | 2 hours |
| **Time to answer the agent** | 10 minutes |
| **Work folder size** (measured every 30 seconds) | 1 GB |
| **Largest file to publish** | 2 MB |

## Task options

**Programming › Task options**, all off or empty by default:

- **Leave running what a task starts**: **Recent coding tasks** shows it with **Stop**.
- **Agents at Full access can change startup files** (also in the panel, for the owner).
- **Folders added to PATH**.
- **Variables for every task**: kept in the Keychain. Refused: `HOME`, `TMPDIR`, `PWD`, `PATH` and names starting with `DYLD_`, `LD_`, `XPC_` or `POCKETHOOK_`. `OPENAI_API_KEY` never reaches Codex and `ANTHROPIC_API_KEY` never reaches Claude Code.

## Where tasks run and results

Programming and each assistant choose:

- **Isolated on this Mac**: the macOS sandbox above.
- **Apple container**: a Linux virtual machine running Codex, Claude Code or OpenCode, reaching the internet over HTTPS through the server's proxy. Sign in in **Maintenance › Containers › Linux agent sessions**; **Limit websites in Linux** sets allowed hosts. **Maintenance › Containers** says what is missing (Apple's runtime from github.com/apple/container).

New work becomes a workspace folder named after the task. A site in `dist/` or `build/` with an `index.html` is served in the iPhone's Dashboard tab; use relative paths (Vite `base: './'`). See [Dashboards](dashboards.md).

**Run the project's tests at the end of each round** is off by default. After a restart, a coding task that was cut off is closed and you are told once, before its old process is stopped, so the old run never overwrites the result. **Recent coding tasks** (per assistant) and **Configuration › Programming › Recent tasks** list tasks; a task offers **Continue in Terminal**, and **Open in Codex** or **Open in Claude** when that app is installed.

## Snapshots

Before each round PocketHook keeps an APFS clone of the task's folder. Go back from **Recent coding tasks › Rounds…** (**Go back to before this round**), by asking in the chat, or on the iPhone in the Dashboard tab page's **Settings › Tasks › Coding tasks**. The task must be stopped. `.git` is left as it is.

**Programming › Snapshots** is on by default: 10 newest per task, 5 GB per assistant, oldest removed first. No snapshots on a disk that is not APFS or with less than 5 GB free. The owner changes these in the panel too (Server → Programming and commands › «Snapshots»).

## Linux machines per project

**Maintenance › Containers › Linux machines** keeps one persistent machine per project, with the creator's Linux sign-ins. **Prepare the image** asks first. **New machine**: an assistant, a project, agents (Codex, Claude Code, OpenCode, pi; pi needs Node.js 22.19 or later) and memory.

| Action | What it does |
|---|---|
| **Start** / **Stop** | Runs or shuts down the machine; its home is kept |
| **Open in Terminal** | SSH as `ph`, in `/work` |
| **Herdr…** | Opens Configuration › Herdr |
| **Agents and tools…** | Changes agents, tools and packages |
| **Update machine…** | Moves to a newer image; asks first |
| **Delete** | Erases the machine; cannot be undone; never touches the project |

- `/work` is the project's own folder, not a copy; changes there keep no earlier version.
- Network: HTTPS only, through PocketHook's proxy (`HTTP_PROXY`, `HTTPS_PROXY`), to allowed sites; a change of sites applies within a minute.
- **Maintenance › Containers › Agents and tools**: **Check for updates** (once a day by default), **Update…**/**Update all…** (asks first), **Update images automatically** (off), **Use this release's version**, **Let several Linux tasks and machines use one OpenCode sign-in** (off).
- Tools come from Alpine Linux 3.22 (Java 21 among them); **More packages** takes other Alpine names.
- **Allow commands in Linux machines** (Configuration › Commands › Linux machines, off by default), plus a per-assistant permission. See [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md).
- **Manage Linux machines from the chat** (on by default): the owner manages machines from any assistant. See [Managing by chat](managing-by-chat.md). The owner also starts and stops them in the panel's Server → How it runs › «Linux machines».
- A container's variables reach it through a private file removed when it starts, never on the command line.

## Herdr

herdr is a third-party terminal tool; PocketHook does not install it.

- **Engine** in an agent's sheet: **Direct** (default) or **In a terminal (herdr)** (`brew install herdr`).
- **Configuration › Herdr**: **Status**, each machine's **In herdr** and **In Herdr desktop**, and a level per assistant in **Who uses it**: **Off** (default), **View**, **Delegate** or **Everything**. **Always ask before closing, removing or stopping** is on by default.
- A machine's **Details…** shows how to add it to your own herdr by hand.
- What you ask the assistant to tell an agent is typed in your own words and in first person; the assistant adds no instructions you did not give. When the agent's turn ends, the assistant tells you as briefly as the result deserves, and **Show output** holds only that turn.
- In Herdr desktop the assistant can also give a task to a coding agent started from a shell: it reads the program in front and its status, and never types into a plain shell or a busy agent.
- In the panel: Server → Programming and commands (the owner's) has «Who uses Herdr», «Herdr confirmations» and «Engine of the tasks». Remote sessions are paired on the Mac.

## Where container data lives

**Maintenance › Containers › Destination** shows where images and machine disks are (by default on the startup disk). **Change location…** (owner only) moves them after **Move**; it needs an APFS volume with the data plus 2 GB free. **Delete previous copy…** asks first.

## Related pages

- [People, assistants and profiles](people-assistants-and-profiles.md)
- [Tools, commands, skills and MCP](tools-commands-skills-and-mcp.md)
- [Dashboards](dashboards.md)
- [Managing by chat](managing-by-chat.md)
- [Maintenance, usage and costs](maintenance-usage-and-costs.md)
- [Glossary](../reference/glossary.md)

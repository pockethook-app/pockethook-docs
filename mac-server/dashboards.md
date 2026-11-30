---
title: "Dashboards and the web settings panel"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x, iPhone app 2.0
status: stable
---

# Dashboards and the web settings panel

Every assistant has a dashboard, a web page changed only by asking the assistant in the chat. Each person also has a web settings panel in the browser. iPhone side: [ios/dashboard-and-links.md](../ios/dashboard-and-links.md); tab contract: [protocol/dashboard-tab-page.md](../protocol/dashboard-tab-page.md).

## Each assistant's dashboard

- One per assistant; a shared assistant's dashboard is the same for all members, who all change it.
- It starts from a template for the category (Personal, Family, Housemates, Friends, Work, Other) with editable lists. Changing the category never replaces a personalised dashboard.
- **Dashboard and projects** (Assistants → the assistant → Dashboard) allows the assistant to change its dashboard and projects. Other pages go in their own folder, with a link.
- **Open dashboard** (same place) opens it with a one-use code, only if you are a member of that assistant. It opens in a PocketHook window: the sign-in stays in that window, in memory, and leaves nothing in a browser's cookies or history. The window works as a browser does (pictures, videos, PDF pages, downloads to Downloads, file pickers, Back and Forward); links to other sites open in your default browser. It keeps nothing once it closes, so a page's own browser storage starts empty each time; what a page must remember belongs in the dashboard's saved values, which the assistant uses. **Open in Browser** (in the window, and beside «Open dashboard») opens it in your browser, which then keeps the sign-in for up to 12 hours. **Open dashboards in a PocketHook window** (on by default) off: it always opens in the browser.
- On the iPhone it is the Dashboard tab (PocketHook Pro); the address comes at pairing and must be HTTPS ([networking-and-remote-access.md](networking-and-remote-access.md)).

## Changing it from the chat

Ask the assistant ("add a list of chores for the week"); the page and the panel have no editor. Ticking a task or adding a list item is saving data, not a change; reload to see other devices' additions. See [managing-by-chat.md](managing-by-chat.md).

## Private web, internet and workspace

**Pages changed outside PocketHook.** From beta 0.1.187, with data protection on or off, the server checks every page and script of each assistant's dashboard and projects against what PocketHook itself wrote (the chat, approved proposals, versions brought back, restored backups, its coding tasks and commands that work in the assistant's workspace). A page another program changed (an editor, a script, a coding session you run yourself in that folder) still shows, but neither it nor any other page of that dashboard reaches your data, and the page says «This page changed outside PocketHook. Ask your assistant in the chat to review it.» Ask the assistant: it lists what changed and asks Yes or No, and only your own Yes approves exactly what it showed. Or turn on **Pages changed outside PocketHook can use my data** (Dashboard → Changes; off by default, one setting for every assistant). A command that writes into a dashboard by its full path from another working folder counts as a change from outside: give it the dashboard's folder as its working folder. Pages in `node_modules` folders are not served while this check is on. Dashboards that existed at the first launch with the check were taken as PocketHook's own, with a line in Activity.

**Private web** (Assistants → the assistant → Dashboard → Changes): while on, the assistant's pages read their person's tasks, mail and files and can send requests to the assistant; while off, they run isolated. Only for a personal assistant with one member, and only on the Mac. Turning it on asks for confirmation (trust every page first); turning it off asks nothing; each change is in the security log. Shared dashboards never get a member's private data, only the assistant's common memory, mail and values.

**Internet** (panel → Dashboard → Access): lets the person's dashboard load from other sites. Off by default; not full isolation, since a page could still open another site. Who may change it depends on the profile.

**Workspace** (Assistants → the assistant → General): space for the dashboard, projects, pages, versions, saved values and pending changes (coding agents: [programming-agents-and-linux-machines.md](programming-agents-and-linux-machines.md)). Default 100 MB; 50 MB to 50 GB, or **No limit**, which still leaves 5 GB free. Lowering it deletes nothing, but new files are refused while over.

## Approvals

In Dashboard → Changes choose **Apply changes automatically** or **Require administrator approval** (non-approvers' requests become proposals). Approvers are members who administer the server or manage its dashboard ([people-assistants-and-profiles.md](people-assistants-and-profiles.md)); their requests apply directly. Turning approval on with no approver, or removing the last approver, is refused; if the last one loses the role, Home › To review shows "Nobody can approve changes to the dashboard of…" and nothing is approved on its own.

A reviewer sees an offline preview without personal data, each file's current and proposed source, and **Reject** / **Approve and apply**; if the published files changed meanwhile, approving discards it. Review in Dashboard → Changes ("To review → Dashboard changes" in the menu) or the panel's Dashboard page, where «Dashboard changes» (apply or require approval) also is, beside the versions. Approvers get "Dashboard change to review" in their chat.

Server-wide rules: Threads and messages › **Dashboard proposals** (also on the panel's Dashboard page for administrators, except the menu-bar setting).

| Setting | Choices | Default |
|---|---|---|
| Tell whoever approves | "When it is sent" (at most one notice an hour per approver and assistant; the rest go together in the next), "Once a day, at 9:00" (approver's time zone), "Do not tell them" | When it is sent |
| Remind them | Once, after 1, 2, 3, 5 or 7 days; Never | 3 days |
| Proposals expire | After 7, 14 or 30 days; Never | 14 days |
| Unsent drafts are discarded | After 1, 3, 7, 14 or 30 days since the draft's last change; Never | 7 days |
| Mark the menu bar icon while you have changes to review | On, Off | Off |
| Allow approving from the chat | On, Off | Off |

**Allow approving from the chat** adds Yes and No to each notice ([protocol/questions.md](../protocol/questions.md)), without the preview; unavailable with "Do not tell them". Approving never grants extra Mac, account or tool permissions.

## Appearance

Shared by all users of the dashboard: **Appearance…** (Mac, Dashboard → Changes), **Appearance** (panel), or the chat.

| Setting | Choices |
|---|---|
| Light or dark | Automatic (follows the device), Always light, Always dark |
| Light colours and dark colours | Accent, Background, Text for each scheme in use |
| Typeface | System, Rounded, Serif, Monospaced (work without the internet) |
| Text size | Small, Medium, Large |
| Corners | Square, Slightly round, Round, Very round |
| Spacing | Compact, Comfortable, Spacious |

**Default appearance** restores the defaults. Contrast rule, in Threads and messages › **Dashboard appearance and versions** › Contrast an appearance needs:

| Rule | Text | Accent | Below the minimum |
|---|---|---|---|
| Readable (WCAG AA), the default | 4.5:1 | 3:1 | Not saved; the form says by how much |
| More contrast (WCAG AAA) | 7:1 | 4.5:1 | Not saved |
| Only warn | 4.5:1 | 3:1 | Measured and shown, saved anyway |

With approval on, a non-approver's save is a proposal.

## Versions

One request is one version. **Versions…** (Mac) or **Dashboard versions** (panel) lists them; **Go back to this version** restores the files as a new version, keeping saved data. The panel also has **Go back one version** and **Restore the default dashboard**. **Versions kept**: 10, 20 (default), 50 or 100, per dashboard and per workspace file (same settings section); lowering it removes extras at the next change.

## The web settings panel

One person, one assistant, no password: signed in from the iPhone app (pairing; in the chat, «…» › «Settings on the server») or the Mac (one-use code); a shared address does not open it. Opened from the Mac, it uses the same PocketHook window as the dashboard, with «Open in Browser» at hand. Sessions end on expiry or when the device is revoked or the person removed; a server restart does not sign out.

Its home starts with the assistant's row, then «Now» (running and next tasks, «All tasks»), then:

| Group | Pages |
|---|---|
| Talk | Conversations, Threads, Messages, Mail, Files |
| You | Your profile and privacy, Devices |
| Server (administrators) | People and profiles, Threads and messages, Models and connections, Programming and commands, Usage, How it runs, Backups, Activity |

The assistant's row opens an index of its pages, each saving on its own: Name and avatar, Personality and instructions, Voice and calls, Models, Memory, Documents, Who can ask it, Tools and permissions, Tasks, Subscriptions, Mail, Dashboard, Programming, Managers (shared assistants), Change history and «Delete assistant». Which pages a person sees, and which they can change, follow their profile and their role in that assistant ([people-assistants-and-profiles.md](people-assistants-and-profiles.md)). Most options that were only on the Mac are here too; anything that needs a key, a password, a macOS permission or access to this Mac stays on the Mac.

Mail appears only with a mailbox ([voice-mail-and-threads.md](voice-mail-and-threads.md)); see also [maintenance-usage-and-costs.md](maintenance-usage-and-costs.md) and [encryption-backups-and-recovery.md](encryption-backups-and-recovery.md). Through a public route, administration is off unless allowed ([networking-and-remote-access.md](networking-and-remote-access.md)).

Security: HttpOnly, SameSite=Strict session cookie (only hashes stored); strict Content-Security-Policy, no framing or caching; changes need a same-origin request with the panel's header; separate origin from dashboard pages; administrators never see a person's conversations.

## Related pages

- [ios/dashboard-and-links.md](../ios/dashboard-and-links.md)
- [protocol/dashboard-tab-page.md](../protocol/dashboard-tab-page.md)
- [people-assistants-and-profiles.md](people-assistants-and-profiles.md)
- [reference/glossary.md](../reference/glossary.md)

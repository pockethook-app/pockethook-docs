---
title: Troubleshooting the iPhone app
audience: iPhone user
applies_to: iPhone app 2.0
status: stable
---

# Troubleshooting the iPhone app

Problems on the Mac itself are on [Mac Server troubleshooting](../mac-server/troubleshooting.md).

## Before you start

- **Version:** Settings › About › «App Version» and «Build». If a label here does not match, update the app.
- **Test the connection:** Settings › Servers › Manage servers › the server › «Server Configuration» › «Test Connection» («Save and Test Connection» after an edit). With «Health Check» on, it asks your «Health check URL» instead of sending a chat message, so a pass means only that URL answers. See [Per-server settings](servers-and-settings.md#per-server-settings).

## A tab is missing

Feed, Phone, Dashboard and Links need PocketHook Pro and are hidden without it; each tab's condition is in [Tabs and PocketHook Pro](pro-and-tabs.md#the-tabs).

| What you see | Cause and fix |
|--------------|---------------|
| No Chat tab | Feed mode is «Feed» (chats are under «Chats» in the Feed). Choose «Chat and Feed» or «Chat» in Settings › PocketHook Pro › Feed. |
| «Messages and the feed» and no chat | The server offers you no chat yet; it appears when it does. |
| No Feed, Phone, Dashboard or Links tab | Pro is not active, or no server meets the tab's condition. |
| No Dashboard tab although a page is set | The address is not `https://`, or «Show in Dashboard» is off. See [Dashboard and Links tabs](dashboard-and-links.md#setting-the-page-address). |

Server authors: [capabilities each feature needs](README.md#what-your-server-must-support-for-each-feature).

## The server cannot be reached

Under the message the app shows a code such as `Code: NSURLErrorDomain -1001`. Tailscale variants appear for names ending in `.ts.net` and addresses in `100.64.0.0/10` or `fd7a:115c:a1e0::/48`.

| Message | Cause and fix |
|---------|---------------|
| "This iPhone is not connected to the internet. Connect it, then try again." | No network, mobile data or roaming off, or a call blocking data. |
| "The connection to the server was lost. Try again." | Dropped on the way, often a network change. |
| "The server did not answer in time. Check that it is running, then try again." | Time-out. Check the server is awake, or raise the time-outs ([settings](servers-and-settings.md#per-server-settings)). |
| "The server did not answer. Tailscale on this iPhone may not be passing traffic: switch it off and on in the Tailscale app, then try again." | Time-out on a Tailscale address. |
| "The server cannot be reached. Check the address and that the server is running, then try again." | Name not found or connection refused. |
| "The server cannot be reached. Check that Tailscale is connected on this iPhone and the server is running, then try again." | Same, on a Tailscale address. |
| "Authentication failed. Please check your token." | HTTP `401`. Fix the token or scan a new QR ([token refused](../protocol/transport-and-auth.md#when-the-token-is-refused)). |
| "Your access to this server has expired." | HTTP `403` when answering a question; not a wrong token ([Questions](../protocol/questions.md)). |
| "Only HTTPS URLs are allowed for security" | The address is `http://`. Use `https://` with a trusted certificate ([HTTPS for your server](../quickstart/https-for-your-server.md)). |
| "The server redirected to …" | Only `301`, `302` or `303` staying on HTTPS is followed, without token or message. Save the final address ([Redirects](../protocol/transport-and-auth.md#redirects)). |
| "Server error (…)" or "Client error (…)" | A `5xx` or `4xx`, with the server's message if any ([Errors](../protocol/errors.md#how-the-app-treats-each-status)). |
| "The server identity differs from the saved QR. …" | Do not reconnect until you know why ([Encrypted connections](servers-and-settings.md#encrypted-connections)). |
| "The encrypted connection expired. Check the date and time and try again." | Turn on automatic date and time on both machines. |

Unsent messages: [Message states](chat-and-attachments.md#message-states-and-offline-sending).

## Pairing errors

| Message | Cause and fix |
|---------|---------------|
| "This is not a valid PocketHook server QR." | Not a pairing QR, or it fails [the checks](../protocol/pairing-and-setup.md#checks-the-app-makes-on-the-configuration) (for example not `https://`, has a path). |
| "This QR has expired or has already been used. Generate another one on the server." | Each QR works once, for a time the server sets. |
| "Approve this QR on one of your paired devices …, then tap Connect to this server again." | Approve, then tap again with the same QR. |
| "No paired device remains active. Ask the Mac owner to create a recovery QR in the Mac app." | Ask for a recovery QR. |
| "Could not connect to this server. Check that it is reachable from this device." | Check [the connection](#the-server-cannot-be-reached), then scan again. |
| "Discard this connection?" | Leaving before the server is saved; a new QR is then needed. |

Codes and bodies: [Refusals](../protocol/pairing-and-setup.md#refusals). Without a QR: [Add a server](servers-and-settings.md#add-a-server).

## No notifications

- **Background tasks** (servers with a polling URL): turn on «Background Tasks» in the server's settings and allow notifications. iOS sets the timing.
- **Push notifications** (servers that support them, such as the Mac Server): Settings › «Push notifications» says what is missing ([First-party features](../protocol/first-party-features.md)).

Also check iOS Settings › PocketHook › Notifications, Focus, and that the server is reachable. More: [Notifications, Siri and Shortcuts](notifications-siri-and-shortcuts.md).

## Store recovery

While saved conversations open slowly the app shows «Preparing your data…» and retries for about a minute. Then it shows «Your conversations can't be opened right now» with one of these, plus "Nothing has been deleted. Your conversations and servers stay on this device.":

- "PocketHook tried several times to read its saved data, and couldn't. Try again in a moment."
- "PocketHook closed several times while opening its saved data. Try again: this time it waits longer."

| Control | What it does |
|---------|--------------|
| «Try Again» | Opens the saved data again. |
| «Send Diagnostics» | Drafts an email to support with the report (share sheet without Mail); nothing goes unless you send it. |
| «Details» › «Copy» | Shows and copies the report. |

The report has versions, device, the failure, attempt counts, iCloud sync state and file sizes; never messages, server names, addresses or tokens. If «Try Again» keeps failing, restart the iPhone, free storage and try again. Reinstalling deletes what is saved only on this iPhone, so report the problem first.

## Reporting a problem safely

Include the app and iOS versions, the exact message and code, what you did, whether «Test Connection» passes, and any «Copy» report.

- **Never share a token, polling URL or pairing QR, or a screenshot of one.** Each is a [credential](../protocol/transport-and-auth.md#the-polling-url-is-a-credential); if one leaks, replace it on the server.
- Write `https://server.example.com` for your address, and leave out conversations unless needed.

## Mac Server

The Mac must be on and awake; with Tailscale, both the Mac and the iPhone must be connected. See [Networking and remote access](../mac-server/networking-and-remote-access.md).

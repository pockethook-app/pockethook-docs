---
title: "Networking, remote access and push"
audience: Mac Server owner
applies_to: Mac Server beta 0.1.x
status: stable
---

# Networking, remote access and push

The Mac Server serves plain HTTP on a loopback port, on both 127.0.0.1 and [::1]. The iPhone app needs HTTPS with a trusted certificate, which a **route** provides: Tailscale Serve (private, the default), or Tailscale Funnel and custom routes (optional, off by default). All settings are under Network in the Mac app.

## Ports

| What | Default | Set in |
|---|---|---|
| Loopback port (the server, on 127.0.0.1) | 4310 | Network › Server › «Loopback port» |
| Webs and dashboards, loopback | loopback + 10 (4320) | follows |
| Public listener, target of public routes | loopback + 1 (4311) | follows |
| Public listener for webs | webs + 1 (4321) | follows |
| Tailscale HTTPS port (private route) | 20443 | Network › Tailscale › «HTTPS port» |
| Tailscale HTTPS port for webs | HTTPS + 1 (20444) | follows |
| Funnel port / Funnel port for webs | 8443 / 10000 | fixed in this version |

Public routes reach only the public listeners. A new «Loopback port» applies when you press Return or «Start»: the server starts again on it, and this server's Tailscale private route (and Funnel, if it is on) moves with it, so paired iPhones keep reaching the Mac; a port that cannot be used is refused with the reason. After changing the HTTPS port, update paired devices if needed.

If the port is taken, Network › Server says «Port … is already used by another copy of PocketHook (or another program).» Close that copy or program, or choose another «Loopback port» and press «Start».

## Private address with Tailscale Serve

Needs: Tailscale connected on this Mac and each iPhone, same tailnet (or shared); MagicDNS on (else «Enable private connection» is greyed out); tailnet HTTPS certificates on; the server running (Network › Server: «Running · port …», Start, Stop, Restart). Without Tailscale, Network › Tailscale offers «Install Tailscale on your Mac».

«Enable private connection» (Network › Tailscale) gives an address like `https://mac.example.ts.net:20443/` (no port when it is 443) by running:

```sh
tailscale serve --bg --https=20443 http://127.0.0.1:4310
tailscale serve --bg --https=20444 http://127.0.0.1:4320
```

«Remove Tailscale Serve for port …» runs `tailscale serve --https=<port> off` for this server's ports only. Where conversation data goes depends on each assistant's models: [model-connections.md](model-connections.md).

An entry you made by hand that reaches PocketHook through «localhost», [::1] or only a port number is flagged in Network › Tailscale with «Fix», which points it at 127.0.0.1: another program could listen on [::1] and receive it.

PocketHook never takes a Tailscale port that forwards elsewhere, or an address that mounts something else on `/health`, `/jobs`, `/dashboard`, `/panel`, `/app-pairing/redeem` or `/pairing/relocate`; pick another «HTTPS port».

**Route checks.** The server reaches itself through each route when it changes, at app start, every 30 minutes, and on «Check» (Network › Routes) or «Check again» (Network › Tailscale). Failures show in Network › Routes, Home › To review and the menu bar icon. Each route shows «Last access».

## Access without Tailscale

Set in Network › Routes; routes are added and removed on the Mac only. In the panel, administrators see them in Server → How it runs › Routes, with «Check routes» (the owner's) and «Lift pauses».

A request without a credential (a health check, a pairing code) addressed to a name that is none of this server's routes is refused with `421`, and Activity names that name once an hour. If it is your own tunnel or proxy, add it with «Add custom route…».

### Tailscale Funnel

«Access without Tailscale on the iPhone (Tailscale Funnel)»: off by default, turned on by an administrator on the Mac after a confirmation. It opens the `*.ts.net` name to the internet (`https://mac.example.ts.net:8443/`), decrypted on this Mac; only paired devices get in:

```sh
tailscale funnel --bg --https=8443 http://127.0.0.1:4311
```

- Funnel accepts only ports 443, 8443 and 10000. With «Webs and previews through a public route» on, it also opens the webs port; the two must be different ports among those three.
- A Funnel port cannot be a private-route port or a Tailscale port already in use.
- Your tailnet policy may need to allow Funnel for this Mac (the "funnel" attribute); the Mac app links to the page.

Off runs `tailscale funnel --https=<port> off` for this server's ports only. If Tailscale stops matching the setting, «Apply again». Never open Funnel by hand: only this setting uses the protected public listener. A check from this Mac stays inside the tailnet; the real test is an iPhone on mobile data («Last access»).

### Custom routes

«Add custom route…» adds a tunnel you run, such as Cloudflare Tunnel or ngrok.

| Field | Meaning |
|---|---|
| Name | How the route is shown. |
| HTTPS address | Root of the tunnel, `https://…/`. |
| HTTPS address of the webs | Optional second tunnel for the webs. |
| Open to | «The internet (public route)» or «Only my private network». |
| Does whoever runs it decrypt the traffic? | «Yes, it ends the TLS (Cloudflare, ngrok…)», «No, the TLS ends on this Mac» or «I don't know» (counts as yes). |
| Who runs it | Used in the warnings. |

Point a public route at `http://127.0.0.1:4311`, a private one at `http://127.0.0.1:4310`. «Check and add» keeps it only if PocketHook reaches itself through it over trusted HTTPS.

## Who may use outside routes

Each person's «Access from outside home» row (What may leave this Mac) is «Yes» (any route) or «Only through routes that don't decrypt outside» (Tailscale, Funnel included, or a custom route whose TLS ends on this Mac); a profile can cap it at the latter. For a limited person such a route is never used: no pairing or moving onto it («This configuration must be changed»), requests refused, threads with them hidden there. Devices already paired that way: pair again and revoke, or «Keep them refused». See [people-assistants-and-profiles.md](people-assistants-and-profiles.md).

## Public route protection

Network › Routes › «Public routes…»:

| Setting | Default | Effect |
|---|---|---|
| Administration through a public route | Off | Panel administration only on this Mac or a private route; people still see their own dashboard. |
| Webs and previews through a public route | Off | On: webs and previews are served, and Funnel opens its webs port. |
| QR codes valid 24 h through a public route | On | Only through a route that passed its check. |
| Pause an address after wrong credentials | On | The address waits, with HTTP 429. |

It also sets requests per minute per address and the largest attachment (public routes), request arrival time and concurrency (all routes), with «Restore defaults» and «Lift pauses». For your own server, see [protocol/security-for-servers.md](../protocol/security-for-servers.md).

## Which address goes into the QR

With several routes the QR sheet asks «Address for this device»; otherwise it uses «Default for QR codes» (the private route unless you choose «Use for QR codes»; if unavailable, the first working route). See [setup-and-pairing.md](setup-and-pairing.md).

«Move to another address…» (Users › the person › Devices, or the person's page in the panel) moves one device without pairing again; its key and chats stay, and each move is in the security log. Steps, the 10-minute QR and `relocate-v1`: [setup-and-pairing.md](setup-and-pairing.md#moving-devices-to-a-new-address).

## Live updates

Network › Server › «Live updates», on by default, advertises `events-v1` and `identity-events-v1` in `/health` and serves the content-free event stream. Off: neither is advertised, the stream answers 404, the iPhone app checks periodically; nothing is lost. See [protocol/live-events-and-activity.md](../protocol/live-events-and-activity.md). «Messages that are never lost» is in [protocol/deliveries-and-durable-requests.md](../protocol/deliveries-and-durable-requests.md).

## Push notifications

Off by default: the owner turns on Network › Push notifications › «Allow native push notifications» (also in the panel's Server → How it runs › «Notifications and calls», with the two tests), then each person per server in the iPhone app. Authorization is automatic («Automatically authorized devices»). Push needs the end-to-end encrypted connection, which the server has with data protection on or off, and is first-party only: [protocol/first-party-features.md](../protocol/first-party-features.md#native-push-notifications).

Delivery goes through Apple's push service and PocketHook's relay, which handles only delivery identifiers and connection metadata and sends a generic alert, never message text, names, attachments or voice; for an incoming call it sends a VoIP push with no alert at all. The iPhone app fetches any preview from this Mac. The app's [privacy policy](https://pockethook.app/privacy/) is the authoritative statement on the relay.

- «Send test notification» (while push is on) sends a sample notice to this Mac's assistant's devices, without running a model or adding a message.
- «Test incoming call» appears when «Devices ready for incoming calls» is at least one.

iPhones need app 2.0 over the protected connection with «Native push notifications» on; calls also need «Allow voice invitations» and PocketHook Pro ([ios/pro-and-tabs.md](../ios/pro-and-tabs.md)). Steps: [ios/notifications-siri-and-shortcuts.md](../ios/notifications-siri-and-shortcuts.md).

## Related pages

- [troubleshooting.md](troubleshooting.md)
- [quickstart/https-for-your-server.md](../quickstart/https-for-your-server.md)
- [protocol/transport-and-auth.md](../protocol/transport-and-auth.md)
- [encryption-backups-and-recovery.md](encryption-backups-and-recovery.md)
- [reference/glossary.md](../reference/glossary.md)

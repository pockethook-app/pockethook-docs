---
title: "A web page for the Dashboard tab"
audience: server implementer
applies_to: iPhone app 2.0; any HTTPS server; Mac Server beta 0.1.x; SDK 0.5.0 for `personalUIURL` in pairing
status: stable
---

# A web page for the Dashboard tab

A server can offer one web page that the iPhone app shows in its Dashboard tab: a control panel, a status page, anything you can serve over HTTPS. The page is your own website, not part of the chat protocol: the app adds no token, no special headers and no JavaScript API to it. The Dashboard tab needs PocketHook Pro; the rest of the app is free ([Pro and tabs](../ios/pro-and-tabs.md)). Dashboard *components* inside chat messages are a different feature ([components-dashboard.md](components-dashboard.md)).

## How the app learns the address

Both sources write the same two settings for that server connection: "Show in Dashboard" (on or off) and "Page address".

1. **Pairing.** The redeem response of [pairing](pairing-and-setup.md) may carry `personalUIURL`. When it is present, the app stores it as the page address and turns "Show in Dashboard" on. When it is absent, the app stores an empty address and turns it off. Pairing again with the same server applies the new configuration the same way, so leaving out `personalUIURL` there turns the page off. With the SDK, `personalUIURL` is an optional field of the pairing configuration from SDK 0.5.0.
2. **Typed by the person.** In the app's settings (PocketHook Pro, then Dashboard), each configured server has a "Show in Dashboard" switch and a "Page address" field. That field saves only `https` addresses with a host. Manual setup never derives a page address from the server URL ([pairing and setup](pairing-and-setup.md)). The person-facing side of these settings is in [Dashboard and Links](../ios/dashboard-and-links.md).

The address may be on a different host from the chat server, for example a separate status site. If the server later moves to a new root with `relocate-v1`, a page address that was on the old root is moved to the new one, and the page's website data is emptied; an address on another host stays as it is ([pairing and setup](pairing-and-setup.md)).

The two settings are part of the server connection's settings, so they follow the connection when the person syncs servers through iCloud ([iCloud and appearance](../ios/watch-icloud-and-appearance.md)).

## Rules for the address

- **`https` only.** `personalUIURL` must be an `https` URL with a non-empty host. A configuration with any other value is refused as a whole: the app reports that the QR is not valid and pairs nothing.
- **No credentials in the URL.** A `personalUIURL` with a user name or password (`https://user:pass@example.com/`) is refused the same way.
- **No secrets in the query either.** The app does not check the query, but the address is stored in the connection's settings and synced with them. Do not put a token or session id in it. Authenticate the page yourself (see [Endpoint: the page address](#endpoint-the-page-address)).
- **The tab lists only `https` entries.** A plain `http` address stored earlier (the server's own settings sheet still accepts one, with a warning under the field) is kept and synced, but the Dashboard tab does not show it.
- **One page per server connection.** A connection made only for people and the feed, with no chat, has no Dashboard entry.

## When the tab appears

The Dashboard tab is shown when all of these hold:

- PocketHook Pro is active on the device.
- At least one configured server connection with a chat (not one made only for people and the feed) has "Show in Dashboard" on and an `https` page address with a host.

With several such servers, a chooser in the tab picks which server's page is shown. Choosing a dashboard never changes the server of the chat or a call in progress. The first time the tab gets entries, it selects the chat's current server if that server has a page, and otherwise the first one. After that the person's choice is kept. If the chosen server's page goes away, the app does not open another server's page in its place.

## How the app loads the page

The page is a top-level document in a `WKWebView` that fills the tab.

- **Request.** On an ordinary connection the app makes a plain `GET` of the address. It adds no `Authorization` header, no token, no query parameter and no custom header. The user agent is the web view's default.
- **Cookies and storage.** Each server connection has its own persistent website data store: cookies, local storage and cache set by your page stay between launches, and are separate from every other server's page and from Safari. The app empties that store when the connection's server address or token changes, when the connection's server identity is reset, and when the page address changes in a move to a new root; it removes the store when the server connection is removed from the device.
- **Navigation.** Links and redirects inside the same window are followed, to any `https` host. Swiping from the edge goes back and forward. The app sets no UI delegate on the web view, so links that ask for a new window (`target="_blank"`, `window.open`) are not followed, and JavaScript `alert`, `confirm` and `prompt` show nothing. Use same-window links and in-page dialogs.
- **Downloads.** A successful (2xx) response with `Content-Disposition: attachment`, or one whose type the web view cannot show, is handled as a download instead of replacing the page.
- **Pull to refresh.** The app adds pull to refresh and, after every load, sets `overscroll-behavior: auto` on `html` and `body` so that pulling works even when your CSS turns it off.
- **Status bar colour.** After each load the app reads the computed `background-color` of `body` and paints the area under the status bar with it. Give `body` a solid background.
- **Preloading.** With Pro active, the app loads the page of the chat's current server before the tab is opened, so your server can receive the `GET` without the person looking at the tab.

### Endpoint: the page address

**Method and path:** `GET <personalUIURL>`, the exact address the app stored. It is your choice of path.

**Auth:** none from the app. The request carries only what the web view itself sends: cookies your page set earlier in this connection's store, and the usual browser headers. The chat bearer token is never sent to the page. If the page is private, authenticate it yourself, for example with a sign-in form that sets a cookie.

**Capability:** none. The page does not depend on anything in `GET /health` ([capabilities and health](capabilities-and-health.md)).

**Request:**

| Part | Value |
|---|---|
| Method | `GET` (later requests are whatever your page makes) |
| URL | The stored page address |
| Headers | Web view defaults; `Cookie` only if your page set cookies before |
| Body | none |

**Response:**

| Part | Requirement |
|---|---|
| Status | `200` with an HTML document. Redirects are followed |
| Certificate | Trusted by iOS, meeting App Transport Security (below) |
| `Content-Type` | `text/html` for the page; any type the web view can show for other resources |
| `body` background | A solid colour, used for the status bar area |

**Errors:** any status your page returns is shown as your page. A `401` or `403` page of your own is displayed as it is: the app does not retry it or treat it as a lost page. A load that fails before anything is shown (no network, DNS or TLS failure) leaves the page empty, and the app recovers it as described in [Reload and recovery](#reload-and-recovery).

**Example:**

```sh
# What the app's first load looks like from your server's side
curl -i https://status.example.com/home
```

## App Transport Security limits

The app does not relax App Transport Security for web content (its only exceptions are `localhost` and `127.0.0.1`). So:

- The page and every resource it loads (scripts, styles, images, `fetch`, WebSocket) must use `https` or `wss`. A plain `http` resource is blocked.
- The server's certificate must be trusted by iOS and meet Apple's App Transport Security requirements, which rules out a self-signed certificate that is not installed on the device. [HTTPS for your server](../quickstart/https-for-your-server.md) shows ways to get such a certificate; the same applies to the page.

## Reload and recovery

The person can reload at any time:

- **Re-tapping the Dashboard tab** or **pulling down** on the page reloads the page on screen, bypassing the local cache.
- If the page on screen is empty or was never loaded, both open the stored page address again instead of reloading the empty page. A reload the person asks for is never limited.

The app also recovers a lost page by itself. A page is lost when iOS ends the web view's content process (memory pressure, a long time in the background), or when a load fails while nothing is shown yet. The app then opens the stored page address again, never the last inner page. These automatic reopenings are limited:

- at most **3** within **10 minutes**,
- at least **20 seconds** apart.

After that the app leaves the page alone until the person reloads it. A page lost while nobody was looking is reopened when the tab is shown again, within the same limits.

The app keeps pages loaded so that switching back is instant. A page shown in the tab always stays loaded. Of the other servers' pages, at most **2** are kept loaded, the most recently used ones. The others are released and loaded again from the stored address when they are next shown. Turning "Show in Dashboard" off, or a server leaving the device, releases that server's page.

For your page this means: make the stored address a working entry point that rebuilds the whole view on its own, and keep state you need across a reopening on the server or in cookies and local storage.

## What is first-party

On connections that use end-to-end encryption, the app opens the Mac Server's dashboard through a protected path of its own, so the page stays encrypted end to end and private dashboards work without a separate sign-in. This is not available to other servers; it is described in [first-party features](first-party-features.md), and the Mac Server's side in [Mac Server dashboards](../mac-server/dashboards.md).

## Example configuration

A redeem response that offers a page on a separate host:

```json
{
  "version": 1,
  "name": "Home",
  "serverURL": "https://chat.example.com",
  "authToken": "<token for this device>",
  "healthCheckURL": "https://chat.example.com/health",
  "pollingURL": "https://chat.example.com/poll",
  "fetchMessage": "Check for new messages",
  "personalUIURL": "https://status.example.com/home"
}
```

The full list of fields and their checks is in [pairing and setup](pairing-and-setup.md).

A minimal page that works well in the tab:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>Home</title>
  <style>
    body { margin: 0; padding: 16px; background: #101418; color: #e8eaed;
           font: 17px -apple-system, system-ui, sans-serif; }
  </style>
</head>
<body>
  <h1>Home</h1>
  <p id="status">Loading…</p>
  <script>
    fetch("/api/status", { credentials: "same-origin" })
      .then(r => r.json())
      .then(s => { document.getElementById("status").textContent = s.summary; });
  </script>
</body>
</html>
```

## Related pages

- [Pairing and setup](pairing-and-setup.md)
- [Dashboard and Links in the app](../ios/dashboard-and-links.md)
- [Pro and tabs](../ios/pro-and-tabs.md)
- [Dashboard components in messages](components-dashboard.md)
- [First-party features](first-party-features.md)
- [Security for servers](security-for-servers.md)
- [Glossary](../reference/glossary.md)

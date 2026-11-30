---
title: Giving your server an HTTPS address the iPhone trusts
audience: server implementer, Mac Server owner
applies_to: iPhone app 2.0, any server; SDK notes refer to SDK 0.5.0
status: stable
---

# Giving your server an HTTPS address the iPhone trusts

PocketHook, the iPhone app for the server you run, talks to your server only over HTTPS, with a certificate that iOS trusts on its own. A server on plain HTTP, or with a self-signed certificate, cannot be added. Mac Server networking is in [Networking and remote access](../mac-server/networking-and-remote-access.md).

## What the app checks

The app refuses an address that is not `https://` before sending anything:

| Address | Where it comes from | What the app requires |
|---------|---------------------|-----------------------|
| Server URL | Entered by hand | `https://` |
| Health check URL | Entered by hand | `https://` |
| Polling URL | Entered by hand | `https://` |
| Server, health check and polling URLs | From pairing | `https://`, a host, no user name or password; the health check and polling URLs also no query and no fragment |
| Pairing address in a QR | Scanned | `https://`, a host, no user name or password, no query, no fragment, and a path that is empty or `/` |
| Live updates (`GET <server URL>/events`) | Built from the server URL | `https://`, no user name or password, no query, no fragment |

- **No plain HTTP.** No setting allows `http://`. Always use a host name: the certificate must match it.
- **No self-signed certificates.** The app accepts what iOS accepts: a certificate that chains to a certificate authority iOS trusts, is valid for the host name in the address, and is not expired.
- **Addresses from pairing must agree.** The server URL in the pairing answer must equal the address in the QR, and the health check and polling URLs must use the same host and port. See [Pairing and setup](../protocol/pairing-and-setup.md).
- **No redirects.** The app follows no redirect while pairing or on the live updates stream. On a chat request it follows only a `301`, `302` or `303`, and only as a plain `GET` over HTTPS without the token or the message; a `307` or `308` is refused. A proxy redirect (for example `/pockethook` to `/pockethook/`) loses the request, so answer at the exact address you give the app.

Token, header and body rules are in [Transport and authentication](../protocol/transport-and-auth.md).

## Option A: reverse proxy with a public certificate

Run a reverse proxy on a machine with a public host name, get a certificate for that name from a public certificate authority through ACME, and forward to your server over a local connection. You need:

- A domain name you control, with a DNS record pointing at the proxy (for example `pockethook.example.com`).
- Port 80 or 443 reachable from the internet for the ACME check, or a DNS challenge.
- Automatic renewal: an expired certificate stops every connection from the app.

Keep the server itself listening only on loopback (`127.0.0.1`) or a private interface. The address is on the internet, so your server's authentication is all that protects it: see [Security for servers](../protocol/security-for-servers.md).

## Option B: a tunnel service

A small program next to your server opens an outgoing connection to the tunnel service, which gives you a public HTTPS address with a trusted certificate. No open ports, no certificates to manage.

The tunnel operator ends TLS on its own machines and can read every request and response, including the bearer token, messages and files. Use only an operator you trust with that, and check its logging and retention terms. Also check that the tunnel neither cuts idle connections early nor buffers responses (see [Proxy settings that matter](#proxy-settings-that-matter)).

## Option C: HTTPS inside a private network

A private network overlay can give the server an HTTPS address with a trusted certificate that only devices on that network reach. Nothing is exposed to the internet; the iPhone must have the network's app installed and be signed in to the same network.

Example: Tailscale Serve. With MagicDNS on, the machine has a name such as `server.example.ts.net`, and one command publishes a local HTTP port as HTTPS on the tailnet:

```sh
tailscale serve --bg --https=443 http://127.0.0.1:8080
```

TLS ends on your machine, so the network operator does not see the traffic. Tailscale Funnel, which publishes to the internet, is a different feature and behaves like Option B. The Mac Server sets this method up from its own settings: see [Networking and remote access](../mac-server/networking-and-remote-access.md).

## Proxy settings that matter

These apply to whatever sits in front of your server: proxy, tunnel or private-network service.

### Idle timeout above the longest wait

| Request | How long it stays open | What the proxy must allow |
|---------|------------------------|---------------------------|
| Chat request that asks to wait (`x-pockethook-wait: 1`, servers with `chat-requests-v1`) | The server holds it up to 25 s before answering | Read timeout longer than 25 s |
| Chat request to a server without `chat-requests-v1` | Open until the server answers, up to the request timeout set for the server in the app (60 s by default, at most 600 s) | Read timeout at least as long as the slowest turn you expect |
| Feed post that asks to wait (`x-pockethook-wait: 1`) | Held up to 25 s for its turn | Read timeout longer than 25 s |
| Live updates, `GET <server URL>/events` | Open for a long time; quiet between heartbeats (every 15 s by default in the SDK) | Read timeout well above the heartbeat interval; the app itself cuts a stream that sends nothing for 45 s |

A read timeout of 60 s or more covers the held requests and the stream. The HTTP server in your own process needs the same: with Bun, set `idleTimeout` on `Bun.serve` (for example `idleTimeout: 60`), because its default is shorter. See [Deliveries and durable requests](../protocol/deliveries-and-durable-requests.md) and [Live events and activity](../protocol/live-events-and-activity.md).

### No buffering for `/events`

The `text/event-stream` response must reach the iPhone as it is written; the app expects the first `ready` event within 8 s. Turn response buffering off for this path. The Mac Server and the SDK 0.5.0 event stream send `X-Accel-Buffering: no`, which nginx honours; other proxies need buffering turned off in their settings. The stream carries `Cache-Control: no-store`: do not cache it or add compression that waits for more data.

### Keep the path prefix, and route uploads at the origin

The app adds each endpoint's path to the server URL's path, without query or fragment. For `https://example.com/pockethook`, it asks `https://example.com/pockethook/health`, `https://example.com/pockethook/events`, `https://example.com/pockethook/mentions` and so on, and fetches avatars under the same prefix. If your proxy strips the prefix, configure your server to match; if it keeps it, your server must answer under it. Two exceptions:

- **Uploads go to the bare origin**, whatever the path: `POST https://example.com/uploads` and `GET https://example.com/uploads/<file>`. Forward `/uploads` at the origin too. See [Attachments](../protocol/attachments.md).
- **Pairing needs the origin root.** A pairing QR address has an empty path or `/`, so a server paired by QR must answer at the root of its host. A prefix works only for a server entered by hand.

### Also pass through

- The `Authorization` header and every `x-pockethook-*` request header.
- The `X-PocketHook-Capabilities` response header on `/health`; without it the app sees no capabilities. See [Capabilities and health](../protocol/capabilities-and-health.md).
- Request bodies as large as the upload limits in the `uploads` object of `/health` (`maxBytes`, and `maxVideoBytes` for video), or as large as the files you accept when those fields are absent. Proxy default body limits are often small.

### Example: nginx

```nginx
server {
    listen 443 ssl;
    server_name pockethook.example.com;
    ssl_certificate     /etc/ssl/pockethook.example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/pockethook.example.com/privkey.pem;

    client_max_body_size 100m;      # at least the upload limits you advertise

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_read_timeout 120s;    # above the 25 s wait and your slowest held chat turn
        proxy_send_timeout 120s;
    }

    location = /events {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_buffering off;        # also implied by X-Accel-Buffering: no
        proxy_cache off;
        proxy_read_timeout 1h;
    }
}
```

## Testing with curl

Run these from a device other than the server, ideally on the network the iPhone will use. Never pass `-k` or `--insecure`.

1. **The certificate is trusted.**

   ```sh
   curl -sS https://pockethook.example.com/health
   ```

   An SSL error means the app will refuse the server too. A server built with SDK 0.5.0 answers `true` as plain text.

2. **No redirect, capabilities come through.**

   ```sh
   curl -sS -D - -o /dev/null \
     -H "Authorization: Bearer $TOKEN" \
     -H "Accept: application/json" \
     https://pockethook.example.com/health
   ```

   Expect `200` (not `301`, `302`, `307` or `308`) and an `X-PocketHook-Capabilities` header.

3. **Live updates are not buffered** (servers that advertise `events-v1`).

   ```sh
   curl -sS -N \
     -H "Authorization: Bearer $TOKEN" \
     -H "Accept: text/event-stream" \
     https://pockethook.example.com/events
   ```

   `-N` turns off curl's own buffering. The `ready` event should appear at once, then a heartbeat comment line (`: ping` with SDK 0.5.0) at the server's interval. Everything arriving together after a pause means buffering; a drop within a minute or two means an idle timeout is too short.

4. **Held requests survive.** Send a chat request that asks to wait (see [Chat request](../protocol/chat-request.md)) on a turn longer than 25 s (longer than the proxy's read timeout, for a server without `chat-requests-v1`). A `504` or a dropped connection before the answer means the proxy's read timeout is too short.

When all four pass, add the server in the app. If it still cannot connect, see [Troubleshooting](../ios/troubleshooting.md).

## Related pages

[A minimal server](minimal-server.md), [Conformance checklist](conformance-checklist.md), [SDK operations and known deviations](../sdk/operations-and-known-deviations.md), and the protocol pages linked above.

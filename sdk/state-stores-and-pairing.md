---
title: State, stores, access and pairing (SDK 0.5.0)
audience: server implementer
applies_to: SDK 0.5.0; iPhone app 2.0
status: stable
---

# State, stores, access and pairing

The SDK's stateful helpers (deliveries, durable requests, questions, uploads, activity, feed, direct messages, pairing codes, tokens, poll keys) write to one key-value `Store` you provide, plus a `BlobStore` for uploaded bytes. The SDK has no router: you wire the routes and decide who is asking. The wire contract of pairing is in [Pairing, manual setup and moving to a new address](../protocol/pairing-and-setup.md).

> This page is SDK 0.5.0; `Store`, access and pairing helpers are new in it. See [conventions and versioning](../reference/conventions-and-versioning.md).

## Store and BlobStore

```ts
interface StoreEntry { key: string; value: string; version: string }
type WriteCondition = { ifAbsent: true } | { ifVersion: string };

interface Store {
  get(key: string): Promise<StoreEntry | null>;
  set(key: string, value: string, condition?: WriteCondition): Promise<string | null>;
  delete(key: string, condition?: { ifVersion: string }): Promise<boolean>;
  list(prefix: string, options?: { after?: string; limit?: number }): Promise<StoreEntry[]>;
}
```

| Method | Behaviour |
|---|---|
| `get(key)` | The entry, or `null`. |
| `set(key, value)` | Unconditional write; returns the new version. |
| `set(…, { ifAbsent: true })` / `set(…, { ifVersion })` | Writes only if the key is absent / exists at exactly that version. Returns the new version, or `null` and writes nothing. |
| `delete(key, cond?)` | Deletes (with `ifVersion`, only at that version). Returns whether an entry was deleted. |
| `list(prefix, { after, limit })` | Keys starting with `prefix`, ascending; `after` is exclusive; `limit` defaults to all. |

An adapter must keep this contract:

- **Keys:** 1 to 512 characters of visible ASCII, all starting with `ph1/`, case-sensitive. Values are JSON text of any length, returned exactly as written.
- **Versions:** opaque, non-empty, changed on every write and never reused for a key, also after a delete and rewrite. A per-key counter that restarts after a delete breaks this; a store-wide counter or a random value does not.
- **Atomic conditions:** of several conditional `set`/`delete` calls at once on the same state, exactly one goes through. The helpers change records by compare-and-set.
- **Ordering:** plain string order (UTF-16 code unit, byte order for ASCII), never storage order: `Z` before `a`, `10` before `2`.
- **Literal prefixes:** `_` and `%` are not wildcards.

```ts
interface BlobStore {
  put(name: string, bytes: Uint8Array): Promise<void>;   // replaces; rejecting means no room
  get(name: string): Promise<Uint8Array | null>;
  delete(name: string): Promise<void>;                   // deleting a missing name is not an error
}
interface RangeBlobStore extends BlobStore {
  sizeOf(name: string): Promise<number | null>;
  read(name: string, start: number, endInclusive: number): Promise<Uint8Array | null>;
}
interface AppendBlobStore extends RangeBlobStore {
  append(name: string, bytes: Uint8Array): Promise<number>; // returns the new size
}
```

Blob names are `<uuid>.<ext>`, lowercase ASCII, no path. A `RangeBlobStore` serves part of a blob without reading it whole (a plain one is read with `get`); resumable video uploads need an `AppendBlobStore`. Which routes use which: [uploads, activity, links and mentions](uploads-activity-links-and-mentions.md).

| Function | Returns | Extras |
|---|---|---|
| `memoryStore()` | `Store` | `size` (entries), `clear()` |
| `memoryBlobStore()` | `BlobStore` | `size`, `bytes` (total), `clear()` |
| `memoryAppendBlobStore()` | `AppendBlobStore` | `size`, `bytes`, `clear()` |

Memory stores lose everything, issued tokens included, when the process ends; use them for tests. `memoryStore()` uses a store-wide version counter; the blob stores copy bytes in and out.

## Conformance

```ts
checkStore(store: Store, prefix = "ph1/selftest/"): Promise<string[]>
```

Tests an adapter against every contract rule (conditional writes, version reuse after delete, ordering, literal `_` and `%`, a 512-character key, case sensitivity, non-ASCII and long values, twelve concurrent conditional writes and deletes on one key). It writes under a random sub-prefix of `prefix` (1 to 256 characters), cleans up, and returns one sentence per broken rule; `[]` means it conforms. Run it in the adapter's tests against the real backend.

**`StoreConflictError`** is thrown after 16 lost conditional writes in a row on a record (random waits up to 50 ms, doubling), or 64 on an owner's job id counter (up to 250 ms). The call can be retried. Without many concurrent writers, suspect the adapter and run `checkStore`. A value under an SDK key that is not valid JSON makes the read throw.

## Owners and key layout

Every stateful function takes an `owner`: your name for the person behind a token, 1 to 128 characters of `A-Z a-z 0-9 . _ : @ -` (anything else throws `TypeError`). One owner never sees another's state, and "not yours" answers like "does not exist". The feed and direct messages key state by person id (`m…`, see [feed, direct messages and calls](feed-direct-and-calls.md)); mapping tokens to people is yours. Job ids are per owner, up to 999,999,999,999,999 (15 digits).

Keys written by SDK 0.5.0 (all JSON values; for sizing, backups and inspection, not for your own reads). `<seq12>`, `<seq15>`, `<row15>`, `<inv15>` are zero-padded numbers; `<inv15>` and `<invId>` are inverted so newer sorts first.

| Key | Holds |
|---|---|
| `ph1/n/<owner>/job` | Job id counter |
| `ph1/d/<owner>/r/<deliveryId>`, `ph1/d/<owner>/p/<jobId15>` | A delivery; a waiting delivery's marker in job order (value: delivery id) |
| `ph1/r/<sha256(requestId)>` | A kept chat request (ids unique store-wide) |
| `ph1/s/<actionId>` | A shortcut action, granted at most once |
| `ph1/q/<owner>/<questionId>` | A question |
| `ph1/u/<owner>/f/<uuid>`, `ph1/u/<owner>/i/<uploadId>` | An upload record by stored name; the file an upload id stands for |
| `ph1/w/<owner>/<sha256(uploadId)>` | A half-way resumable upload |
| `ph1/vi/<owner>/<uuid>` | Video details and poster |
| `ph1/v/<id>` | Picture set of a server or person |
| `ph1/p/<sha256(code)>`, `ph1/t/<sha256(token)>`, `ph1/k/<sha256(pollKey)>` | Pairing code, token, poll key |
| `ph1/e/activity`, `ph1/n/<owner>/activity` | Activity epoch (UUID, once per store); owner's activity snapshot counter |
| `ph1/a/<owner>/<session>/<sha256(itemId)>` | An activity item of a chat |
| `ph1/n/<owner>/progress/<session>`, `ph1/g/<owner>/<session>/<row15>` | Progress line counter; a progress line |
| `ph1/f/t/<id>`, `ph1/f/t/<id>/p/<seq12>`, `ph1/f/t/<id>/e/<postId>`, `ph1/f/s/<id>` | Feed thread, its posts, each post's `seq` by id, its `seq` counter |
| `ph1/f/m/<person>/<id>`, `ph1/f/i/<person>/<inv15>/<invId>`, `ph1/f/pub/<inv15>/<invId>` | A person's marks on a thread; a person's threads; public threads |
| `ph1/f/r/<sha256(requestId)>`, `ph1/f/x/<fileId>`, `ph1/f/prefs/<person>` | Feed request id; a post's file; feed mode, notifications and last use |
| `ph1/f/tomb/<id>` | Thread deleted for everyone, kept 30 days |
| `ph1/f/q/<questionId>`, `ph1/f/qf/<person>/<questionId>` | A thread's question; a person's questions |
| `ph1/f/n/job` | Feed turn job ids when the writer's owner is unknown |
| `ph1/f/c/<scope>/<seq15>`, `ph1/n/<scope>/feed` | Feed changes of a person (or public threads) and their counter |
| `ph1/c/v/<id>`, `ph1/c/v/<id>/m/<seq12>`, `ph1/c/v/<id>/e/<messageId>`, `ph1/c/s/<id>` | Direct conversation, its messages, each message's `seq` by id, its `seq` counter |
| `ph1/c/pair/<sha256>` | Conversation of a pair of people, written once |
| `ph1/c/k/<person>/<id>`, `ph1/c/i/<person>/<inv15>/<invId>` | A person's marks on a conversation; their conversations |
| `ph1/c/r/<person>/<sha256(requestId)>`, `ph1/c/p/<person>`, `ph1/c/b/<person>/<other>`, `ph1/c/x/<fileId>` | Direct request id; messaging choices and last read; a block; a message's file |
| `ph1/c/l/<person>/<seq15>`, `ph1/n/<person>/direct` | Direct message changes and their counter |
| `ph1/n/<scope>/<name>.floor` | Highest change number already pruned, per change log |

Pairing codes, tokens and poll keys are 32 random bytes as 43 base64url characters (`A-Z a-z 0-9 - _`), stored only as lowercase-hex SHA-256 (also the token-to-poll-key reference). Each secret is returned once by the function that creates it; a store copy yields no working secret, and a lost token cannot be shown again (use `revokeAllAccess`).

## Pruning

Expired entries read as absent, but nothing is deleted until you run these (for example from a timer). Each returns how many entries it removed, except as noted.

| Function | Scope | Removes |
|---|---|---|
| `pruneDeliveries(store, owner, { acknowledgedBefore })` | owner | Confirmed deliveries before the time, never waiting ones. Prune days back: a pruned request id is new again. |
| `pruneQuestions(store, owner, { settledBefore })` | owner | Questions settled before the time |
| `pruneUploads(store, blobs, owner, { policy?, now? })` | owner | Files past the upload policy, with bytes and upload ids (frees blob space) |
| `prunePartialUploads(store, blobs, { now?, maxIdleMs? })` | all | Half-way uploads a day (or `maxIdleMs`) after their last piece |
| `pruneVideoDetails(store, blobs, owner, { policy?, now? })` | owner | Video details and posters whose upload is gone; run after `pruneUploads` |
| `prunePairingCodes(store, { now? })` | all | Expired, unredeemed codes |
| `pruneShortcutActions(store, { createdBefore })` | all | Shortcut actions created before the time |
| `pruneActivity(store, { now?, keepTerminalMs?, maxRunningMs?, keepProgressMs? })` | all | Finished items (after 10 s by default), progress lines (after a day), running items idle for `maxRunningMs` when given |
| `pruneFeed(store, { people?, now?, retentionMs?, requestRetentionMs?, turnTimeoutMs?, onChange? })` | listed people and public threads | Feed changes and finished request ids (7 days default), threads deleted over 30 days ago, questions of gone threads; fails turns over `turnTimeoutMs` (1 hour default, `null` for never). Returns `{ changes, requests, tombstones, questions, turns }`. |
| `pruneMessaging(store, person, { now?, retentionMs?, requestRetentionMs? })` | person | Direct changes and request ids (7 days default). Returns `{ changes, requests }`. |

A change token older than the retention window gets `410 CHANGES_EXPIRED` and the app rereads the first page.

## SQLite adapter

The package ships no durable adapter. The SDK repository's [`examples/sqlite-store.ts`](https://github.com/pockethook-app/pockethook-sdk/blob/v0.5.0/examples/sqlite-store.ts) (Bun, `bun:sqlite`) passes `checkStore`:

- Table `ph_kv (key TEXT PRIMARY KEY, value TEXT NOT NULL, version TEXT NOT NULL) WITHOUT ROWID`, WAL journaling; versions are random UUIDs.
- One SQL statement per call: `ifAbsent` is `INSERT OR IGNORE` checking one changed row; `ifVersion` and conditional delete use `WHERE key = ? AND version = ?`.
- `list` uses `substr(key, 1, length) = prefix` (not `LIKE`), `ORDER BY key`, and `-1` for no limit.
- Table `ph_blobs (name TEXT PRIMARY KEY, bytes BLOB NOT NULL)` implements `BlobStore`.

## Access: tokens and poll keys

A paired device holds a Bearer token and a poll key for its tokenless polling URL `<root>jobs/<pollKey>` ([deliveries](../protocol/deliveries-and-durable-requests.md)). The helpers say whose a secret is; what each route answers is yours ([transport and authentication](../protocol/transport-and-auth.md)).

| Function | Returns | Notes |
|---|---|---|
| `issueAccess(store, owner, { label?, now? })` | `{ token, pollKey }` | One pair per device, each revoked on its own. `label` at most 200 characters. The poll key counts only while its token exists. `TypeError` for a bad owner or label. |
| `ownerOf(store, source)` | owner or `null` | Reads the Bearer token from `Authorization` (`source`: `Request`, `Headers` or a header record). `null` for a token never issued, revoked, empty or missing. |
| `resolveToken(store, token \| null)` | owner or `null` | Same, for an extracted token. Only the 43-character shape `issueAccess` writes can resolve. |
| `resolvePollKey(store, pollKey)` | owner or `null` | Answer an unknown key exactly like an empty queue, never `404`. |
| `revokeAccess(store, token)` | whether it existed | Removes one token and its poll key. |
| `revokeAllAccess(store, owner)` | tokens removed | Every token and poll key of the owner; reads every token in the store. |

Answer `401` to `null` only when the token is really wrong; the app keeps the server and token, the message fails and the person is told. Revocation removes the token first, so its poll key stops resolving at once; open event streams stay open until you call the event hub's `close(owner)` ([uploads, activity, links and mentions](uploads-activity-links-and-mentions.md)).

## Pairing

The SDK builds plain-HTTPS pairing only (no end-to-end encryption): the QR carries the server root and a one-time code, the app redeems it, and the answer is the connection configuration.

| Function | Purpose |
|---|---|
| `createPairingCode(store, owner, { ttlMs?, data?, now? })` | Returns `{ code, expiresAt }`. Redeemable once within `ttlMs`: 10 minutes default, 1 ms to 30 days. Code is 43 base64url characters (`PAIRING_CODE_LENGTH`). `data` is JSON returned on redemption. Written with `ifAbsent`. |
| `pairingRootUrl(url)` | Normalises to `https://host/` or `https://host:port/`, host lowercase, trailing `/` optional on input, port kept as written (`:443` included). Host: ASCII DNS name (`xn--` form) or IPv4; port 1 to 65,535, no leading zeros. A user, path beyond `/`, query or fragment throws `TypeError`. |
| `pairingQR(serverURL, code)` | QR text `{"code":"…","serverURL":"https://host/","type":"pockethook-pairing","version":1}`, keys sorted, at most 4,096 bytes. `TypeError` for a refused address or a code not 43 base64url characters. Never writes `e2eFingerprint`. |
| `parsePairingQR(text)` | Reads QR text as the app does; `null` for what it refuses. |
| `parseRedeem(body)` | Reads `{"code":"…"}` from at most `MAX_REDEEM_BODY_BYTES` (4,096). `InvalidRequestError` (400) for a body too large, not a JSON object, or without a `code` string. A wrong-shaped code is returned as is, to get the same `410`. |
| `redeemPairingCode(store, code, { now? })` | `{ owner, data }` or `null` (unknown, expired, used, malformed). Spent by a conditional delete: of concurrent redemptions exactly one wins. |
| `pairedServerSettings({ name, serverURL, authToken, pollKey \| pollingURL, healthCheckURL?, fetchMessage?, personalUIURL? })` | Builds the configuration with every app check, `TypeError` for what the app would discard. Exactly one of `pollKey` (1 to 256 of `A-Z a-z 0-9 - _`) or `pollingURL`. |
| `redeemResponse(configuration)` | `200`, `Content-Type: application/json`, `Cache-Control: no-store`, only the fields the app reads. `TypeError` if `serverURL` is not as `pairingRootUrl` writes it, if it carries `e2eFingerprint`, or if over 16,384 bytes. |
| `redeemRefusal(reason, message?)` | `{"error":"<text for the person>"}`, `Cache-Control: no-store`. `"expired"` 410, `"throttled"` 429, `"bad_request"` 400. `message` replaces the default English text. |

The app compares the redeem answer's `serverURL` with the QR's as text; both helpers pass it through `pairingRootUrl`. The code is spent once `redeemPairingCode` returns, so issue access and answer in the same request.

#### POST /app-pairing/redeem

Full rules: [Pairing, manual setup and moving to a new address](../protocol/pairing-and-setup.md#post-app-pairingredeem).

- **Method and path:** `POST <serverURL>app-pairing/redeem`
- **Auth:** none; the code is the credential. The app never follows a redirect with it.
- **Capability:** none.

**Request** (read by `parseRedeem`, body at most 4,096 bytes)

| Field | Type | Notes |
|---|---|---|
| `code` | string | The code from the QR |

**Response** (`200`, built by `pairedServerSettings` and sent by `redeemResponse`)

| Field | SDK default | SDK check |
|---|---|---|
| `version` | `1` | Always `1` |
| `name` | none, required | 1 to 80 characters, not blank |
| `serverURL` | none, required | Passed through `pairingRootUrl`, so it matches the QR |
| `authToken` | none, required | 8 to 1,000 visible ASCII characters; the token from `issueAccess` fits |
| `healthCheckURL` | `<root>health` | HTTPS on the same host and port as `serverURL`, written the same way, no user, query or fragment, at most 2,048 bytes |
| `pollingURL` | `<root>jobs/<pollKey>` | As `healthCheckURL` |
| `fetchMessage` | `"fetchPendingTasks"` | 1 to 10,000 characters, not blank, never `"ping"` |
| `personalUIURL` | absent | HTTPS with a host, no user or password, visible ASCII, at most 2,048 characters |

**Errors** (built by `redeemRefusal`)

| Status | `reason` argument | When |
|---|---|---|
| 400 | `"bad_request"` | `parseRedeem` threw: the body is too large, not a JSON object, or has no `code` string |
| 410 | `"expired"` | `redeemPairingCode` returned `null`: unknown, expired, already used or malformed code |
| 429 | `"throttled"` | Too many attempts; counting them is the server's job |

The SDK builds no `409` approval or recovery answer; other statuses: [refusals](../protocol/pairing-and-setup.md#refusals).

**Example**

```ts
if (request.method === "POST" && path === "/app-pairing/redeem") {
  let code: string;
  try {
    code = parseRedeem(await readBodyBytes(request, MAX_REDEEM_BODY_BYTES));
  } catch {
    return redeemRefusal("bad_request");
  }
  const redeemed = await redeemPairingCode(store, code);
  if (redeemed === null) return redeemRefusal("expired");
  const { token, pollKey } = await issueAccess(store, redeemed.owner, { label: "phone" });
  return redeemResponse(pairedServerSettings({ name: "Home", serverURL: "https://example.com/", authToken: token, pollKey }));
}
```

## Security notes

- Never log what `issueAccess` or `createPairingCode` return, or the QR text.
- The SDK does not count redeem attempts: count failures per client and answer `redeemRefusal("throttled")`. The server picks the numbers; as an example, the Mac Server answers `429` after 20 failures from one origin within 60 seconds ([security for servers](../protocol/security-for-servers.md)).
- Keep the ten-minute code lifetime unless there is a reason; a longer `ttlMs` widens the window for a leaked QR.
- Derive owners only from a resolved token, never from other client input.
- In production use a durable store that passes `checkStore`; after a memory store restarts, every paired device gets `401` until paired again.
- The app requires a trusted certificate: [HTTPS for your server](../quickstart/https-for-your-server.md).

## Related pages

- [Deliveries, questions and shortcuts in the SDK](deliveries-questions-and-shortcuts.md)
- [SDK overview](README.md)
- [Glossary](../reference/glossary.md)

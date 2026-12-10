---
title: "Cryptography: what encrypts what"
audience: all readers, AI agents
applies_to: iPhone app 2.0; Mac Server beta 0.1.213 and later
status: stable
---

# Cryptography: what encrypts what

The algorithms PocketHook uses, by name, and what none of them covers. This page names algorithms and key sizes; it gives no wire formats, because these mechanisms are PocketHook's own and work only between the iPhone app and the Mac Server ([first-party features](../protocol/first-party-features.md)).

## Summary

| What | Algorithms | Post-quantum |
| --- | --- | --- |
| iPhone app ↔ Mac Server, paired by QR | HPKE with X-Wing (ML-KEM-768 together with X25519), HKDF-SHA256, AES-256-GCM | Hybrid |
| What the Mac Server stores, with data protection on | AES-256-GCM for files; SQLCipher 4 with a 256-bit key for databases | Symmetric: not the kind of key a quantum computer threatens |
| Backups | AES-256-GCM; locked to the recovery key with HPKE and X-Wing, as above | Hybrid |
| The optional encrypted volume | macOS's own APFS encryption; its secret is held by Secure Enclave keys, P-256 together with ML-KEM-768 | Hybrid |
| The Mac Server's identity | ECDSA with P-256 | No: classical signature |
| Mac Server updates | EdDSA (Ed25519), and Apple's Developer ID signature and notarization | No: classical signatures |
| Any other server, and a connection set up by hand | HTTPS only, as the server provides it | Depends on that server |

All of it uses Apple's CryptoKit and the Secure Enclave, except the databases, which use SQLCipher. PocketHook implements no cipher of its own.

## What «hybrid» means here

Two key exchanges run together and both feed the key: ML-KEM-768, the lattice-based mechanism NIST standardised as FIPS 203, and X25519, the elliptic-curve exchange in wide use today. The result holds as long as either of the two holds.

- If a large quantum computer one day breaks X25519, ML-KEM-768 still stands. This is what protects traffic someone records today to decrypt years later.
- If ML-KEM-768, which is newer, turns out to have a flaw, X25519 still stands.

It is not a claim that nothing can break it. It is the arrangement cryptographers recommend for the years in which both kinds of algorithm are in use.

## Between the iPhone app and the Mac Server

When a person pairs by scanning the Mac Server's QR code:

- The QR carries a fingerprint of the Mac's identity. The app pins it and refuses a server that answers with another ([end-to-end encrypted connection](../protocol/first-party-features.md#end-to-end-encrypted-connection)).
- The Mac signs its encryption key with its identity (ECDSA, P-256), and the app checks the signature before using the key.
- Every request and every answer is sealed with HPKE: X-Wing for the key exchange, HKDF-SHA256 to derive keys, AES-256-GCM for the content. This is on top of HTTPS, so a proxy, a tunnel or a certificate in between can neither read nor change it.
- Each request has a key of its own, and its answer a key derived from that exact request.
- A request is accepted once, and only within five minutes of when it was made.

Names and previews in push notifications never pass through Apple or PocketHook's relay: the app fetches them from the Mac over this connection ([native push](../protocol/first-party-features.md#native-push-notifications)).

## On the Mac

With data protection on ([Encryption, backups and recovery](../mac-server/encryption-backups-and-recovery.md)):

- The Mac makes a random 256-bit key and keeps it in the macOS keychain, where macOS gives it only to the signed PocketHook app, on this Mac only.
- Files are encrypted with AES-256-GCM, each with a key derived for that file (HKDF-SHA256).
- Databases are opened through SQLCipher 4 with a 256-bit key derived from the same key, given to SQLCipher as a key and never as a password.
- Once you confirm the recovery key, that key is also kept locked to it, with the same HPKE and X-Wing as the connection, so another Mac can recover it.

The optional encrypted volume is a disk image that macOS encrypts (APFS). Its secret is held by two keys made inside the Secure Enclave, P-256 and ML-KEM-768 together, and by a recovery code of 256 random bits.

## Backups and the recovery key

- A backup's content is encrypted with AES-256-GCM, in parts that are each checked, with their order, when it is read.
- A backup is locked to the recovery key with HPKE and X-Wing. The Mac keeps only the public half of that key, so it can lock a backup to it and cannot open one with it.
- A backup without credentials also carries a lock for the Mac that made it, so that Mac can check and restore its own backups. One that includes credentials opens only with the recovery key.
- The recovery key is 128 random bits made by the Mac, shown once as 26 characters. It is never a password you choose. Its strength is that of a 128-bit key, and that is the strength of a backup's lock.

## What is not post-quantum

Signatures are classical: the Mac Server's identity (ECDSA, P-256), its updates (Ed25519) and Apple's code signing. A signature cannot be broken backwards: forging one needs a quantum computer at the moment of the attack, not a recording made today. That is why the key exchange came first.

## What none of this covers

- **Any other server.** A server you write with the SDK, and a connection typed by hand, use HTTPS with a bearer token and nothing more ([transport and authentication](../protocol/transport-and-auth.md)). Its encryption is that of its certificate and its host.
- **The web panel and dashboards opened in a browser.** They use the HTTPS of the route, such as Tailscale's. Inside the iPhone app, the Mac Server's dashboards go through the encrypted connection.
- **Model, speech and voice providers.** What the Mac Server sends them is read by them, under their terms.
- **iCloud sync in the iPhone app.** When you turn it on for a server, what it syncs is kept by iCloud under Apple's encryption, not PocketHook's ([iCloud sync](../ios/watch-icloud-and-appearance.md#icloud-sync)).
- **What data protection leaves readable.** Your own folders, the files your assistants and tools work on, and copies made before you turned it on ([what stays readable](../mac-server/encryption-backups-and-recovery.md#what-stays-readable)).
- **Whoever controls the Mac while the server runs.** Encryption protects what is stored and what travels, not a running program from the administrator of its own machine.

PocketHook's use of these algorithms has not had an independent audit.

## Related pages

- [First-party features](../protocol/first-party-features.md)
- [Encryption, backups and recovery](../mac-server/encryption-backups-and-recovery.md)
- [Privacy and permissions on the iPhone](../ios/privacy-and-permissions.md)
- [Security for servers](../protocol/security-for-servers.md)

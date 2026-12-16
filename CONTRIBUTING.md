---
title: Contributing
audience: all readers
applies_to: this documentation repository
status: stable
---

# Contributing

Issues are welcome. Pull requests are not accepted. If a page is wrong, unclear or missing something, [open an issue](https://github.com/pockethook-app/pockethook-docs/issues) and the maintainers will change the page.

## Questions and ideas

This repository is for the documentation. Ask a question about using PocketHook, suggest an idea or show your setup in the [PocketHook forum](https://github.com/pockethook-app/pockethook-mac-server/discussions), which covers the iPhone app, the Mac Server and the SDK.

## What to report

In an issue on this repository:

- A page that says something the iPhone app, the Mac Server or the SDK does not do.
- A broken link, a contradiction between two pages, or a missing limit or field.
- A question a page should answer and does not.

Say which page and heading (for example `protocol/attachments.md`, "POST /uploads"), which versions you used (iPhone app, Mac Server beta 0.1.x, or the SDK version from your `package.json`), what the page says and what you saw instead. For a protocol problem, include the request and answer with every secret removed.

## Never put these in an issue

The tracker is public, and so is the forum. In either, remove these from any request, log or screenshot:

- bearer tokens and `Authorization` headers;
- the polling URL or its key, and pairing QR codes or their codes;
- your server's private addresses, and anything about people who use your server.

Why these are secrets: [protocol/security-for-servers.md](protocol/security-for-servers.md#the-polling-url-and-pairing-qr-are-secrets). Reporting an iPhone app problem safely: [ios/troubleshooting.md](ios/troubleshooting.md).

## Security problems

Do not open a public issue for a security problem in the iPhone app, the Mac Server or the SDK. Report it privately instead:

- through GitHub's private vulnerability reporting on this repository ([Security › Report a vulnerability](https://github.com/pockethook-app/pockethook-docs/security/advisories/new)), or
- by email to info@pockethook.app.

Include what is affected, the versions, and the steps to reproduce it.

## Licence

The documentation is licensed under [CC BY 4.0](LICENSE). The SDK has its own MIT licence in its repository.

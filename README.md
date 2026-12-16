---
title: PocketHook documentation
audience: iPhone user, Mac Server owner, server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# PocketHook documentation

PocketHook is the iPhone app for the server you run. The app decides nothing about content: it sends what you write, tap, dictate or share to a server you add over HTTPS, and draws what that server answers. The server can be the PocketHook Mac Server, one built with the PocketHook SDK, or any HTTPS endpoint that speaks the public protocol.

This repository documents the three products and the whole public protocol. Every page starts with front matter (`title`, `audience`, `applies_to`, `status`), and machine-readable lists of capabilities, endpoints, error codes and limits are in [reference/](reference/glossary.md).

## Start here

**iPhone user.** [ios/README.md](ios/README.md) (what the app needs and shows), [ios/servers-and-settings.md](ios/servers-and-settings.md) (adding a server), [ios/pro-and-tabs.md](ios/pro-and-tabs.md) (what PocketHook Pro adds), [ios/troubleshooting.md](ios/troubleshooting.md).

**Mac Server owner.** [mac-server/README.md](mac-server/README.md), [mac-server/install-and-updates.md](mac-server/install-and-updates.md), [mac-server/setup-and-pairing.md](mac-server/setup-and-pairing.md), [mac-server/networking-and-remote-access.md](mac-server/networking-and-remote-access.md), [mac-server/troubleshooting.md](mac-server/troubleshooting.md).

**Server implementer.** In order:

1. [protocol/overview.md](protocol/overview.md): the base contract, capabilities and the reliability model.
2. [quickstart/minimal-server.md](quickstart/minimal-server.md): the smallest server the app works with.
3. [quickstart/https-for-your-server.md](quickstart/https-for-your-server.md): an HTTPS address the iPhone trusts.
4. [quickstart/walkthrough.md](quickstart/walkthrough.md): one session, request by request.
5. [quickstart/conformance-checklist.md](quickstart/conformance-checklist.md): what to test before you advertise a capability.
6. [protocol/security-for-servers.md](protocol/security-for-servers.md): what a server must check and never trust.
7. [sdk/README.md](sdk/README.md): the optional TypeScript SDK.

**AI agent.** [AGENTS.md](AGENTS.md) (a recipe and the hard rules), [llms.txt](llms.txt) (every page in one line), and the YAML lists [capabilities](reference/capabilities.yaml), [endpoints](reference/endpoints.yaml), [error codes](reference/error-codes.yaml) and [limits](reference/limits.yaml). The pages remain the source of truth; each YAML entry names its page.

## Products and status

| Product | Version documented | State | Pages |
|---------|--------------------|-------|-------|
| PocketHook for iPhone | 2.0 | Chat and Settings are free; Phone, Feed, Dashboard and Links come with PocketHook Pro | [ios/](ios/README.md) |
| PocketHook Mac Server | beta 0.1.x | Beta. Signed, notarized downloads with built-in updates on the [releases page](https://github.com/pockethook-app/pockethook-mac-server/releases); the source code is not published. See [install and updates](mac-server/install-and-updates.md). | [mac-server/](mac-server/README.md) |
| PocketHook SDK (`pockethook-sdk`, TypeScript) | 0.5.0 | Published on npm and on GitHub ([pockethook-app/pockethook-sdk](https://github.com/pockethook-app/pockethook-sdk)); MIT licence | [sdk/](sdk/README.md) |

The protocol has no version number of its own. It grows by capability names such as `uploads-v1`, which a server lists in the `X-PocketHook-Capabilities` header of `GET /health`. See [reference/conventions-and-versioning.md](reference/conventions-and-versioning.md).

## Repository layout

| Folder | What it holds |
|--------|---------------|
| [quickstart/](quickstart/minimal-server.md) | A minimal server, HTTPS, a walkthrough and the conformance checklist. |
| [protocol/](protocol/overview.md) | The public contract between the iPhone app and any server, one area per page. |
| [ios/](ios/README.md) | The iPhone app, for the person using it. |
| [mac-server/](mac-server/README.md) | The Mac Server, for its owner. |
| [sdk/](sdk/README.md) | The TypeScript SDK, function by function. |
| [reference/](reference/glossary.md) | Glossary, conventions, [what encrypts what](reference/cryptography.md) and the YAML lists. |

Features that work only between the iPhone app and the Mac Server (the end-to-end encrypted connection, native push, incoming calls, connection offers) are described by what they do in [protocol/first-party-features.md](protocol/first-party-features.md). Their wire formats are not part of the public contract.

## Questions and community

Questions, ideas and setups to show go to the [PocketHook forum](https://github.com/pockethook-app/pockethook-mac-server/discussions), on GitHub Discussions. It covers the iPhone app, the Mac Server and the SDK. Anyone can read it; writing needs a GitHub account. The forum is public: leave out tokens, pairing codes and private addresses.

## Contributing

Issues about this documentation are welcome; pull requests are not accepted. Security problems are reported privately. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

The documentation is licensed under [CC BY 4.0](LICENSE).

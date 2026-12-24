# Gallery

Gallery presents image albums in a Nuxt application: public and members-only albums, an accessible viewer, a photograph of the week, an ordered-image editor field and optional member contributions. Publisher keeps the albums and Media keeps the images; Gallery copies neither.

This repository contains the public contract and declarations only, without implementation or release.

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative in which AI does the principal architecture, development, testing, security assessment and documentation, under human direction. The project owner decides requirements, governance, acceptance and releases. Every contribution meets the same standards, whatever its origin; the method is the *Development protocol* entry in [Resources](RESOURCES.md).

## What the contract provides

- Publisher type declarations for `album`, `members-album` and `featured-photo`, usable without any screens.
- A framework-independent service for listing, viewing, downloading originals, contributing and reporting.
- An optional Nuxt layer with screens, a viewer, a widget and an editor field.

It has no database or API of its own, and it grants no access.

## Using it

A host extends the layer, supplies the caller context and provider ports, and composes Gallery once. It needs Publisher, Media and, for screens, Theme Manager; editing also needs Content Editor, and contributions need Workflow behind Publisher. Some modes wait for provider contracts: see [Open reconciliation](CONTRACT.md#15-open-reconciliation). Consumers and test doubles need only the [public contract](CONTRACT.md); start with [Install and compose](CONTRACT.md#2-install-and-compose).

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md), [agent instructions](AGENTS.md), [changelog](CHANGELOG.md) and [resources](RESOURCES.md)
- [Licence](LICENSE)

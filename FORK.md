# Personal fork

This repository is a personal fork of [OrderG-X/dsh-video-preview](https://github.com/OrderG-X/dsh-video-preview), based on upstream v0.7.0. The upstream MIT license and author attribution are retained.

## Fork changes

- Package identity: `@troman29/dsh-video-preview`.
- Russian player controls, messages, plugin metadata and detail page. English and Chinese remain available.
- Locale lookup uses the `locale.bind()` API available in DSH 0.2.3. The upstream legacy lookup remains as a fallback.
- Sidebar and floating-window actions use the card's source Session, as required by the built-in file viewer.
- The streaming routes and persisted media identities retain their upstream names.

## Installation

This fork is installed from GitHub or a local checkout, rather than from the upstream npm package. In the homelab deployment, the shared `dsh-host` role links the local checkout on homelab and ships a Git tree archive to agentek-vm.

## Upstream documentation

[README.en.md](README.en.md) and the original README describe the upstream project. Their npm installation and release links refer to OrderG-X, not to this fork. Use [README.ru.md](README.ru.md) for the localized user guide.

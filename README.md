<p align="center">
  <img src="./docs/assets/aglio-logo.svg" width="128" height="128" alt="Aglio logo: hand-drawn garlic bulb drawn like an engineering part, with dimensions and annotations" />
</p>

# Aglio

AI-first project board. Plan a card with an agent, approve the spec, hand it to an
agent. The agent works in an isolated container, asks typed questions, opens PRs
with verification evidence, and responds to review feedback. Humans merge.

Site: <https://aglio.xyz>

This repository holds the published desktop builds of
Aglio. The source code is developed in a private repository, so this repository
only carries release artifacts, their notes and the license.

## Downloads

Every release is attached to the [releases page](../../releases/latest). Pick the
file for your platform:

| Platform | File |
| --- | --- |
| macOS, Apple silicon | `Aglio-<version>-arm64.dmg` |
| macOS, Intel | `Aglio-<version>-x64.dmg` |
| Windows, x64 | `Aglio-Setup-<version>-x64.exe` |
| Linux, x64 | `Aglio-<version>-x86_64.AppImage` or `Aglio-<version>-amd64.deb` |
| Linux, arm64 | `Aglio-<version>-arm64.AppImage` or `Aglio-<version>-arm64.deb` |

The desktop app is self-contained: it bundles the standalone web build, the
database migrations and an in-process PGlite store, so no server is needed to
start a board.

Each asset is published with a `sha256` digest, shown on the release page.

## Containers

Public images are on GitHub Container Registry. Pin a release tag, `latest`
only follows published tags:

```sh
docker pull ghcr.io/aglio-xyz/aglio-worker:0.119.0
docker pull ghcr.io/aglio-xyz/aglio-migrate:0.119.0
docker pull ghcr.io/aglio-xyz/aglio-runner:0.119.0
```

## Releases are built from tags

A tag named `v*` on the private source repository builds the desktop packages and
publishes them here under the same tag. Upgrades are done by installing the next
release; the app has no in-place updater.

## License

Aglio is licensed under the [PolyForm Shield License 1.0.0](./LICENSE). You may
use and distribute the software, including modified builds, but not to build a
product that competes with Aglio. See [LICENSE](./LICENSE) for the full terms.

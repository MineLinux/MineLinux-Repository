# MineLinux Package Repository

This repository hosts the **published pacman repository** for MineLinux. It is separate from the source repository ([Mine-Linux](https://github.com/MineLinux/Mine-Linux)). Build recipes, desktop source code, tests, and CI workflows remain in the source repository; this repository receives generated package-repository metadata and signed package artifacts.

## GitHub Pages

The repository's GitHub Pages site is:

- [MineLinux Package Repository](https://minelinux.github.io/MineLinux-Repository/)

The package endpoints are organized by channel and architecture:

- Stable (x86_64): `https://minelinux.github.io/MineLinux-Repository/stable/x86_64`
- Development (x86_64): `https://minelinux.github.io/MineLinux-Repository/development/x86_64`

The current publication workflow targets `x86_64`. The repository now reserves an `aarch64` build profile for future work, but ARM64 publication is disabled and must not be advertised until native build, installation, graphical-session and update qualification pass.

## Source repository layout

Canonical package recipes are under `packages/recipes/<package>/`. Shared build logic belongs under `build/common/`; architecture-specific build profiles belong under `build/<arch>/`. The `aarch64` profile is a reserved planning area only. Generated packages, signed repository databases and checksum manifests are published to the GitHub Pages branch, not committed as build outputs to this source branch. See [the multi-architecture layout policy](docs/MULTIARCH_REPOSITORY_LAYOUT.md).

## Channels and layout

The publishing pipeline maintains two independent channels:

- `stable/x86_64/` — reviewed release packages.
- `development/x86_64/` — preview packages for testing.

Each channel contains Arch Linux package files, pacman repository databases, detached GPG signatures, and SHA-256 checksum manifests. Publishing one channel must never erase the other channel or unrelated files in this repository.

## Client configuration

Do not add either repository to a production system until the MineLinux public signing key has been distributed and its fingerprint independently verified through an official channel, and a signed package publication has passed installation/update testing.

After that trust bootstrap is complete, the stable repository entry will use:

```ini
[mine-linux]
SigLevel = Required DatabaseOptional
Server = https://minelinux.github.io/MineLinux-Repository/stable/$arch
```

The development channel is separate and intended only for users who deliberately opt into preview testing:

```ini
[mine-linux-development]
SigLevel = Required DatabaseOptional
Server = https://minelinux.github.io/MineLinux-Repository/development/$arch
```

Do not enable both channels unless intentionally testing development packages.

## Trust and security

- Packages and repository databases must be signed with the official MineLinux repository signing key.
- SHA-256 checksums are generated and verified in CI using `sha256sum`.
- The public signing key and its full fingerprint must be distributed through an independently verified official channel before users configure pacman to trust packages.
- Never configure pacman with `SigLevel = Never` or `TrustAll`.
- No package is considered released merely because it was uploaded. CI and installation/update tests must pass first.
- Private signing keys and publishing tokens must never be committed to this repository.

## Publication status

The repository and GitHub Pages project site are configured. **No packages have been published yet.** The stable and development endpoints are therefore not yet installable package repositories. The first development publication, signature verification, and disposable Arch VM installation/update test must succeed before the repository is announced as ready for use.

# MineLinux Package Repository

This repository hosts the **published pacman repository** for MineLinux.

It is separate from the source repository ([Mine-Linux](https://github.com/MineLinux/Mine-Linux)). Build recipes, desktop source code, tests, and CI workflows remain in the source repository; this repository receives only generated package-repository metadata and signed package artifacts.

## Channels

The publishing pipeline will maintain two independent channels:

- `stable/` — reviewed release packages.
- `development/` — preview packages for testing.

Each channel will contain Arch Linux package files, pacman repository databases, detached GPG signatures, and SHA-256 checksum manifests. Both channels must be preserved on every publication; publishing one channel must never erase the other.

## Trust and security

- Packages and repository databases must be signed with the official MineLinux repository signing key.
- SHA-256 checksums are generated and verified in CI.
- The public signing key and its full fingerprint must be distributed through an independently verified official channel before users configure pacman to trust packages.
- Never configure pacman with `SigLevel = Never` or `TrustAll`.
- No package is considered released merely because it was uploaded. CI and installation/update tests must pass first.

## Publication status

Repository initialized. No packages have been published yet. Stable and development endpoints must not be advertised as installable until the first verified publication and client-side pacman test are complete.

# MineLinux Repository (MLR): multi-architecture layout

**Status:** Proposed repository layout; x86_64 remains the only active target. aarch64 is reserved for later enablement.

## 1. Separation of concerns

- `packages/recipes/`: canonical PKGBUILDs and package build metadata.
- `build/`: shared and architecture-specific build profiles and helper scripts.
- `ci/`: validation and workflow policy.
- `docs/`: architecture, signing, release and client configuration documentation.
- GitHub Pages publishing branch: generated package files, repository databases, detached signatures and SHA-256 manifests. Build outputs are not committed to the source branch.

## 2. Logical package repository matrix

| Channel | x86_64 | aarch64 |
|---|---|---|
| stable | Active target; publish only after release gates | Reserved; disabled |
| development | Existing workflow target; publication remains gated | Reserved; disabled |

Published Pages paths, when enabled, are `stable/<arch>/` and `development/<arch>/`. Each architecture has independent package artifacts and repository databases. A publication job must update only its own channel/architecture directory and preserve all others.

## 3. Recipe layout

Each package has a directory: `packages/recipes/<pkgname>/PKGBUILD`, optional `install`, patches and package-specific build notes. Common helpers live under `build/common/`; architecture-specific overrides live under `build/<arch>/`. Prefer one PKGBUILD with an explicit supported `arch` array when sources and dependencies genuinely support both architectures. Use separate architecture recipes only where build inputs, patches or dependency graphs materially differ, and document the reason.

The existing `packages/minelinux-shell/PKGBUILD` path is retained temporarily for workflow compatibility. The canonical recipe is introduced at `packages/recipes/minelinux-shell/PKGBUILD`; CI migration must validate the new path before the compatibility copy is removed. The two copies must remain byte-identical during transition.

## 4. aarch64 enablement gates

Do not change a package's `arch` field to include aarch64 merely because the directory exists. Before enabling the architecture:
1. Confirm every runtime and build dependency exists in the intended Arch ARM-compatible environment and version policy.
2. Build on a native aarch64 runner or a documented, validated emulation setup; cross-compilation alone is insufficient evidence for runtime compatibility.
3. Run package metadata and file-manifest checks.
4. Install and upgrade the package in a disposable aarch64 Arch environment.
5. Test service startup, graphical session, Wayland, Qt Quick rendering and fallback rendering on representative ARM hardware.
6. Verify package signatures, signed repository database and SHA-256 manifests.
7. Test channel isolation and ensure x86_64 publication is unaffected.
8. Enable the architecture in workflow matrices only after approval and recorded evidence.

## 5. Signing and publication

- Use the established MineLinux repository signing key; never commit private key material.
- Sign packages and repository databases; verify signatures before publishing.
- Generate and verify SHA-256 manifests using `sha256sum`.
- Use `SigLevel = Required` for client configuration after public-key bootstrap and fingerprint verification.
- Never use `TrustAll` or `SigLevel = Never`.
- Stable promotion is separate from development publication and requires explicit release qualification.

## 6. Workflow migration plan

1. Add canonical recipe path and retain legacy path.
2. Update build and development-publish workflows to consume the canonical path.
3. Validate package output, package file list and SHA-256.
4. Run development publication only after signing secrets are available and explicit workflow input is supplied.
5. Confirm published database and signatures through HTTP and a disposable VM installation/update test.
6. Remove legacy recipe only after both workflows no longer reference it and a successful run proves migration.
7. Add aarch64 as a separate workflow matrix entry only after all gates above pass.

## 7. Current status

- x86_64 recipe and package build pipeline: existing.
- Signed development publication: configured but must be verified independently after changes.
- Stable publication: not approved by this document.
- aarch64: planned only; no package or support claim is made.

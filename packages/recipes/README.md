# Package recipes

Canonical package recipes live in one directory per package under `packages/recipes/<pkgname>/`. Architecture support must be declared only after successful builds and tests for that architecture. Keep package build outputs out of Git; CI publishes signed repository artifacts to the Pages branch.

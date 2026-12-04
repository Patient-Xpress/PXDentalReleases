# PXDentalReleases

Private release distribution channel for **PXDental** containing release metadata (`manifest.json`) and GitHub Release binary assets (`PXDentalSetup.exe` and versioned `PXDental_Package_*.zip` archives).

> **Important:** This repository stores **zero source code**. Binary installers and `.zip` packages are attached to **GitHub Releases** (not committed into Git branches).

## Repository Contents

- `manifest.json` — Active build catalog with exact `dbSchemaVersion`, `packageSizeBytes`, `sha256`, and `supportedModes`.
- **GitHub Releases (`v26.1`, `v26.2`, ...)** — Compiled binary payloads:
  - `PXDentalSetup.exe` (~2 MB bootstrapper)
  - `PXDental_Package_<major>_<minor>.zip` (compiled app + `PluginConvergedComm.dll` + fresh seed SQL; zero `.pdb`, zero `FreeDentalConfig.xml`)

## Publishing a New Release

1. Strip `.pdb` files and `FreeDentalConfig.xml` from the build package ZIP.
2. Compute exact byte size and uppercase `SHA-256`:
   ```powershell
   (Get-Item PXDental_Package_26_1.zip).Length
   (Get-FileHash PXDental_Package_26_1.zip -Algorithm SHA256).Hash
   ```
3. Create a GitHub Release tag (e.g., `v26.1`) and upload `PXDentalSetup.exe` + `PXDental_Package_26_1.zip`.
4. Update `manifest.json` via Pull Request on `main`.

## Security Notice

- Keep this repository **Private**.
- Server/portal proxies must use a read-only **Fine-grained Personal Access Token** scoped strictly to `PXDentalReleases`.
- Never commit `.zip`, `.exe`, or `.msi` payloads into git commits.

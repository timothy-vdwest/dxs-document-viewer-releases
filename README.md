# DXS Document Viewer - Releases

This repository exists **only** to host the installer for the **DXS Document Viewer**
native messaging helper, so the browser extension can check for and download updates.

GitHub is used purely as a public, anonymous download host, because Azure DevOps does
not provide anonymous release-asset downloads. **It is not the source of truth.**

## What lives here
- `DXS Document Viewer Setup.exe` - the native helper installer (attached to each Release)
- `version.json` - small metadata file the extension reads to find the latest version
  (attached to each Release)

## What does NOT live here
- **No source code.** All source (the Chrome/Edge extension, the C# native helper, and the
  Inno Setup installer script) lives in the DXS **Azure DevOps** `Infrastructure` repository
  and continues to be maintained there. Only the compiled installer is mirrored here.

## How releases are produced
Releases are built and published from the Azure DevOps source using `publish-release.ps1`,
which builds the helper, compiles the installer, generates `version.json`, and runs
`gh release create`. See the project README in Azure DevOps for full details.
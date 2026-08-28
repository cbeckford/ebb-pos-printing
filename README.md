# EBB POS LAN Printing

Public download repository for the EBB POS LAN Printing deployment packages.

The system consists of:

- **EBB Print Gateway** - installs on the Windows PC connected to the physical receipt printer.
- **EBB POS Printer for Windows** - installs a virtual Windows printer that forwards jobs to the Gateway.
- **EBB POS Printer for Android** - installs an Android print service that forwards jobs to the Gateway.

Download installers from the repository's [Releases](../../releases) page. Do not download individual source-repository files as installers.

## Installation order

1. Install the Gateway on the Windows PC hosting the physical printer.
2. Configure the Gateway's target printer and API key.
3. Install either the Windows virtual printer or Android print service on each client device.
4. Configure each client with the Gateway PC's LAN address and API key.
5. Send a test receipt before using the system for live POS transactions.

Use x64 packages on normal modern Windows PCs. Use x86 only on 32-bit Windows.

## Current release status

The current packages are **beta/test builds**:

- The Android APK is signed with an Android debug certificate.
- Windows packages may be signed with an EBB development certificate rather than a publicly trusted commercial code-signing certificate.
- Windows SmartScreen and Android may therefore display installation warnings.

Do not redistribute these builds as a production-trusted commercial release until release signing and production acceptance testing are complete.

## Integrity verification

Each release includes `SHA256SUMS.txt`. On Windows, verify a download with:

```powershell
Get-FileHash .\DownloadedFile.exe -Algorithm SHA256
```

Compare the displayed hash with the matching line in `SHA256SUMS.txt`.

## Network requirement

Clients must be able to reach the Gateway over the local network on TCP port `9275`. Do not expose the Gateway directly to the public internet.


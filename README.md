# BillKitab ERP — v1.0.0

GST Billing • Accounting • Inventory • POS • Auto-Update ready

## What's New
- Improved GST reporting (GSTR-9 added to the GST dropdown with CSV / Excel / PDF / WhatsApp / Print export).
- New passcode / PIN lock screen for returning users (Vyapar-style), with lockout after repeated wrong attempts.
- Subscription plans reworked: 1-Year (+1 month free first time), 3-Year (+1 year free first time), and Lifetime.
- Various stability and UI fixes.

## How to Install / Update
- **New users:** download `BillKitab-Setup-v1.0.0.exe` (or run the portable build) and follow the installer.
- **Existing users:** open BillKitab → Settings → Auto Update, and click **Check for Updates**. The update downloads and installs automatically, then prompts you to restart.

## Auto-Update Notes (for the build)
This release ships a `version.json` and an update package ZIP so the in-app updater works:
- `version.json` declares version `1.0.0`, channel `stable`, and points `download_url` at the release asset `BillKitab-Update-v1.0.0.zip`.
- The update ZIP follows the required layout: `manifest.json` (app_name "BillKitab ERP"), a `files/` tree of changed files, optional `deletions.txt`, and a `version.json`.
- SHA-256 of the update ZIP is published below for integrity verification.

## Checksums
- `BillKitab-Update-v1.0.0.zip` → `{{SHA256_OF_ZIP}}`
- `BillKitab-Setup-v1.0.0.exe` → `{{SHA256_OF_EXE}}`

## System Requirements
- Windows 10/11 (64-bit)
- Python 3.11+ (for source/portable builds)
- Internet connection for activation, updates, and Razorpay payments

## Support
Open an issue on this repository or use the in-app Help section.

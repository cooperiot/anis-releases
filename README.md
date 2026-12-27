# Anis Android Releases

Official release repository for the **Anis (أنيس)** Android application.

This repository hosts public signed APK releases (via GitHub Releases) and public update metadata (`latest.json`).

## Application
- **Name:** Anis (أنيس)
- **Package Name:** `site.cooperiot.anees`
- **GitHub Owner:** `cooperiot`
- **Android Repository:** https://github.com/cooperiot/anis-android
- **Public Metadata URL:** https://raw.githubusercontent.com/cooperiot/anis-releases/main/latest.json

## Repository Structure
```text
anis-releases/
├── .gitignore          # Blocks keystores, secrets, and raw APK commits
├── README.md           # Release & metadata publishing guide
├── latest.json         # Public update metadata for the Android app
└── releases/
    └── README.md       # Release asset naming & checksum conventions
```

## `latest.json` Schema
| Field | Type | Description |
|---|---|---|
| `package_name` | `string` | Android application ID (`site.cooperiot.anees`) |
| `version_code` | `integer` | Monotonically increasing Android `versionCode` |
| `version_name` | `string` | Human-readable version name (e.g. `1.0.0`) |
| `apk_name` | `string` | Signed APK filename attached to the GitHub Release |
| `download_url` | `string` | Direct GitHub Releases asset URL |
| `sha256` | `string` | Lowercase SHA-256 checksum of the signed APK |
| `release_notes` | `string` | Summary of changes for this release |

Direct download URL format for GitHub Releases:
```text
https://github.com/cooperiot/anis-releases/releases/download/v<version_name>/<apk_name>
```

## How to Publish a New Release

1. **Build and sign** the release APK locally using your release keystore (never commit keystores or passwords).
2. **Compute the SHA-256 checksum** of the signed APK:
   - PowerShell: `Get-FileHash .\app-release.apk -Algorithm SHA256`
   - Linux/macOS: `sha256sum app-release.apk`
3. **Create a GitHub Release** in `cooperiot/anis-releases`:
   - Tag: `v<version_name>` (for example, `v1.0.0`)
   - Attach the signed APK asset (for example, `anis-v1.0.0.apk`)
4. **Update `latest.json`** on `main` with the matching `version_code`, `version_name`, `apk_name`, `download_url`, `sha256`, and `release_notes`, then commit and push.
5. **Verify public access** by fetching `https://raw.githubusercontent.com/cooperiot/anis-releases/main/latest.json` without authentication.

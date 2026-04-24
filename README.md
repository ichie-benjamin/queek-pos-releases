# Queek POS — Release Artifacts

Signed installers for the Queek POS cross-platform app (Tauri 2.x).
This repository hosts only binaries — the source code lives in the private `queek-pos-web` repo.

## Latest downloads

See the [Releases page](https://github.com/ichie-benjamin/queek-pos-releases/releases).

Available artifacts per release:

| Platform | File |
|---|---|
| Windows (MSI installer) | `Queek POS_<version>_x64_en-US.msi` |
| Windows (NSIS installer) | `Queek POS_<version>_x64-setup.exe` |
| macOS (Apple Silicon) | `Queek POS_<version>_aarch64.dmg` |
| Android (APK) | `app-universal-release.apk` |
| Android (AAB — Play Store) | `app-universal-release.aab` |

## Always-latest URLs

You can link to the most recent release's asset via:

```
https://github.com/ichie-benjamin/queek-pos-releases/releases/latest/download/<filename>
```

## Verification

Once signed, artifacts will ship with Tauri updater `.sig` files alongside. For now, assets are unsigned (SmartScreen / Gatekeeper warnings expected on first run).

# Fry PoW MultiMiner — Public Binary Releases

`Fry-Networks/Fry-PoW-MultiMiner` is the **public binary releases-only repository** for **Fry PoW MultiMiner** (Android AOSP and Huawei direct-download APK releases).

> **Releases-Only Notice:** This repository contains no application source code (`SOURCE_FILES_COUNT=0`). Signed Android APK binaries, SHA-256 checksum sidecars, and release notes are distributed exclusively through [GitHub Releases](https://github.com/Fry-Networks/Fry-PoW-MultiMiner/releases).

## Pure-AOSP Direct Distribution

- **Zero proprietary runtime dependencies:** Built strictly for AOSP with **zero Google Mobile Services (GMS)**, **zero Firebase**, **zero Huawei HMS Core**, and **zero AGConnect** SDKs.
- **Supported ABIs:** `arm64-v8a` and `armeabi-v7a` (Android phones, tablets, Huawei EMUI / HarmonyOS 2–4, and AOSP Android TV boxes; minimum Android 7.0 / API 24).
- **Direct APK installation:** Download the signed `.apk` and matching `.apk.sha256` directly from GitHub Releases and verify before installing.

## SHA-256 Checksum Verification

Every published APK includes a `.apk.sha256` sidecar file. Before installing or sideloading, verify download integrity:

```bash
sha256sum -c <release-artifact>.apk.sha256
```

The command must report `OK`. Do not install any APK whose computed SHA-256 digest does not match the published `.sha256` sidecar.

## Signing Certificate Continuity

All official Fry PoW MultiMiner Android release APKs from **`v1.0.5`** onward are signed with the canonical Fry Networks RSA-4096 release signing certificate (`CN=Fry Networks, O=Fry Networks, C=US`, persisted in Fry Networks key management) so future releases upgrade cleanly in place (`adb install -r` or on-device installer) without losing wallet or pool settings.

- **Canonical Signing Certificate SHA-256 (`v1.0.5+`):**
  `86b42d028405dc9ab33244b8067586b6e621d102eb2b8118cf7228df68a715d8`

> **One-Time Signing Key Rotation Notice (`v1.0.5`):** Releases prior to `v1.0.5` (including `v1.0.3`, signed with superseded certificate `daea6df8b90ba385d67f6981fbe2e57d26a759297982c9e9fb4cdb6485318ce0`) cannot be upgraded in place due to Android's package signature check. Uninstall the older build first, then install `FryPoW-v1.0.5-aosp.apk`. All subsequent releases (`v1.0.6+`) will upgrade in place cleanly using this canonical certificate.

Verify the APK signature before installing or upgrading:

```bash
apksigner verify --print-certs <release-artifact>.apk
```

Confirm that the reported `Signer #1 certificate SHA-256 digest` matches `86b42d028405dc9ab33244b8067586b6e621d102eb2b8118cf7228df68a715d8`.

## Mirror Parity (`Fry-Networks/fry-releases`)

Signed Fry PoW MultiMiner APK releases published here maintain binary and SHA-256 checksum parity with the multi-app public releases mirror repository [`Fry-Networks/fry-releases`](https://github.com/Fry-Networks/fry-releases) (tagged as `fry-pow-v*-aosp`).

The in-app updater queries `Fry-Networks/Fry-PoW-MultiMiner` first and transparently falls back to `Fry-Networks/fry-releases` if the primary endpoint is unreachable or returns no matching release, enforcing strict HTTPS allowlist and SHA-256 sidecar verification on every download.

## License

This repository and its release distribution are governed by the `MIT + NO CLAUDE License`. See [LICENSE](./LICENSE) for full terms.

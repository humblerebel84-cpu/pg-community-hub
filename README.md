# Persona Guardian Community Hub

Persona Guardian is a local-first privacy suite for Android, the Windows desktop daemon, and Chrome/Firefox MV3 browser extensions, built on a shared Rust engine. This repository is the public release, checksum, documentation, and issue-tracking hub; the core source code is maintained privately during pre-1.0 development.

## What This Repository Contains

- GitHub Releases with the four verified v0.4.0-dogfood artifacts.
- `checksums/` with the release SHA-256 manifest.
- `docs/` with installation, privacy and egress, verification, and FAQ guidance.
- `.github/ISSUE_TEMPLATE/` with structured bug, broken app/site, and missed tracker forms.
- `CHANGELOG.md`, `SECURITY.md`, and `LICENSE` for release history, disclosure, and evaluation terms.
- GitHub Issues and Discussions for public feedback.

This repository does not contain application source code or a remote VPN service.

## Downloads (v0.4.0-dogfood)

| Platform | Artifact | Version | Size |
|---|---|---|---|
| Android 8.0+ | [PersonaGuardian-v0.4.0-dogfood.apk](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.4.0-dogfood/PersonaGuardian-v0.4.0-dogfood.apk) | 0.4.0 | 23,348,913 bytes |
| Windows 10/11 (x64) | [PersonaGuardian-v0.4.0-Setup.exe](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.4.0-dogfood/PersonaGuardian-v0.4.0-Setup.exe) | 0.4.0 | 6,371,612 bytes |
| Chrome / Edge (MV3) | [persona-guardian-chrome-0.4.0.zip](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.4.0-dogfood/persona-guardian-chrome-0.4.0.zip) | 0.4.0 | 126,453 bytes |
| Firefox (MV3) | [persona-guardian-firefox-0.4.0.zip](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.4.0-dogfood/persona-guardian-firefox-0.4.0.zip) | 0.4.0 | 126,475 bytes |

- SHA-256 checksums: [checksums/v0.4.0-dogfood.SHA256SUMS](checksums/v0.4.0-dogfood.SHA256SUMS)
- Verification steps: [docs/VERIFICATION.md](docs/VERIFICATION.md)
- Release page: [v0.4.0-dogfood](https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.4.0-dogfood)

Download artifacts only from the release links above and verify their checksums before installing.

## Release Highlights (v0.4.0-dogfood)

- Windows local IPC hardening with an authenticated loopback WebSocket and token-bound `/health` probe.
- Windows ledger export sanitization and real `VerifyLedgerIntegrity` checks.
- Android consent-gated background workers and real local ledger verification.
- Android runtime Full Tunnel TUN rebuild and crash-safe proof reconciliation.
- Extension content-script bridge hardening and expanded frame coverage.
- Extension paused-worker tracking across `about:blank`, `srcdoc`, `data:`, and `blob:` frames.
- Windows core DNS/WinTUN protection aligned with Android at trial sunset.
- Soft 60-day dogfood window banner across Android, Windows, and the extension.
- Zero-telemetry Copy Diagnostic Summary action in Settings on every platform.

## Quick Install

- **Android:** Install the APK, complete onboarding and consent, then grant the VPN permission when turning on protection; see [docs/INSTALL.md](docs/INSTALL.md) for upgrade notes.
- **Windows:** Run the NSIS installer and accept the one-time UAC prompt for service registration. The installer registers Native Messaging hosts automatically.
- **Chrome / Edge:** Extract the Chrome zip, open `chrome://extensions` or `edge://extensions`, enable Developer mode, and load the extracted folder.
- **Firefox:** Extract the Firefox zip, open `about:debugging#/runtime/this-firefox`, and load `manifest.json` as a temporary add-on.
- **Verify first:** Compare each download against [checksums/v0.4.0-dogfood.SHA256SUMS](checksums/v0.4.0-dogfood.SHA256SUMS) using [docs/VERIFICATION.md](docs/VERIFICATION.md).

## Dogfood Window and Licensing Policy

Builds carry a soft 60-day testing window (built 2026-12-24).

- After 60 days, a non-blocking banner reminds you to check for a newer release.
- Core local DNS, VPN, and WinTUN protection keeps running and never halts your network connection.
- The banner can be dismissed for the current session.
- No automatic update check is performed.

Commercial billing is not active. Core local protection stays available without a license on both Android and Windows.

- Trial-gated secondary modules lock cleanly at trial expiry without interrupting core filtering.
- Examples of secondary modules include Tarpit, Noise, Voice Shield, and Camera Guard.
- The Android app and Windows daemon keep core local filtering available after trial expiry.

## Current Limitations (Upfront)

- Windows installer is currently unsigned, so a Windows SmartScreen prompt is expected.
- Android defaults to Smart DNS; Full Tunnel (`smoltcp`) is opt-in under Settings.
- Firefox empty `about:blank` frame coverage is still under manual Firefox 128+ QA; `data:` and sandboxed opaque-origin frames receive the default shield mask only.
- Local SHA-256 / Merkle ledger checkpoints are unsigned, in-database records with no external transparency anchor.
- Windows Voice Shield captures the default microphone endpoint and routes shifted output to VB-Cable (or the default render endpoint); it does not intercept other applications' audio streams directly.

## Documentation and Feedback

- [Installation guide](docs/INSTALL.md) covers Android, Windows, Chrome/Edge, and Firefox setup.
- [Privacy and network egress](docs/PRIVACY_AND_EGRESS.md) lists local processing and every outbound connection.
- [Checksum and behavior verification](docs/VERIFICATION.md) covers SHA-256 commands and independent checks.
- [Frequently asked questions](docs/FAQ.md) covers source access, SmartScreen, source archives, banking apps, and the dogfood window.
- [Changelog](CHANGELOG.md) records current and historical dogfood releases.
- [Security policy](SECURITY.md) explains private vulnerability reporting and scope.
- [License](LICENSE) describes the pre-release evaluation terms.
- [GitHub Issues](https://github.com/humblerebel84-cpu/pg-community-hub/issues) uses structured templates for bugs, broken apps or sites, and missed trackers.
- [GitHub Discussions](https://github.com/humblerebel84-cpu/pg-community-hub/discussions) is available for general questions and community feedback.

The in-app Copy Diagnostic Summary button in Settings prepares a zero-telemetry report for issue reports; nothing is transmitted automatically.

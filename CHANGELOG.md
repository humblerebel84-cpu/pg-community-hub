# Changelog

## v0.4.0-dogfood (2026-12-24)

- Hardened local Windows IPC with an authenticated loopback WebSocket, a token-bound `/health` liveness probe, sanitized ledger export, and real `VerifyLedgerIntegrity` checks.
- Android: consent-gated background workers, real local ledger verification, runtime Full Tunnel TUN rebuild support, and crash-safe proof reconciliation.
- Extension: hardened content-script bridge, expanded frame coverage for `about:blank`, `srcdoc`, `data:`, and `blob:` frames, and paused-worker tracking.
- Windows: aligned core local DNS/WinTUN protection with Android so protection remains available at trial sunset while secondary shields stay trial-gated.
- Added a soft 60-day dogfood build window with a non-blocking warning banner on Android, Windows, and the extension.
- Added zero-telemetry `Copy Diagnostic Summary` actions in Settings across Android, Windows, and the extension.

## v0.3.0-dogfood

- Unified the Android, Windows, and browser extension dogfood builds with aligned version metadata and update packaging.
- Refined the Android, Windows, and extension interfaces, measured counters, and local ledger export reporting.

## v0.2.0-dogfood

- Expanded the local-first Android and Windows dogfood builds with shared Rust engine filtering, Smart DNS defaults, and local audit storage.
- Established checksummed release artifacts and public verification documentation for testers.

## v0.1.0-dogfood

- Initial Android dogfood APK with local Smart DNS filtering and early community testing foundations.

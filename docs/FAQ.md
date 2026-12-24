# Frequently Asked Questions

## Why is the core repository private during pre-1.0 development?

The project is still in pre-1.0 dogfooding, so the core implementation remains private while the public release, checksums, documentation, and issue tracker live here. The stack is a shared Rust core engine, Kotlin and Jetpack Compose for Android, Tauri v2 with a Rust Windows service for the desktop app, and Chrome/Firefox Manifest V3 browser extensions.

## Why does Windows show a SmartScreen warning today?

The Windows installer is an unsigned dogfood build. Windows SmartScreen warns about new unsigned installers until the project completes OV or Azure code signing. Choose **More info**, then **Run anyway** only after verifying the installer SHA-256 checksum from the official release.

## Why does GitHub Releases show Source code (zip) and Source code (tar.gz)?

GitHub automatically generates those two archive assets for every release from the repository's default branch. Because this public repository is the documentation and release hub, they contain only these documentation files and checksums, not application source code or binaries.

## How are banking, UPI, and everyday apps handled?

Android defaults to Smart DNS, which keeps local network compatibility broad, and the project maintains a curated protected allowlist for sensitive payment, banking, carrier, and authentication infrastructure. If a legitimate app or site is affected, report it with the Broken App or Website issue template so the allowlist and filtering rules can be reviewed.

## What happens when the 60-day dogfood window ends?

A non-blocking banner appears on the Shield screen and reminds you to check for a newer release or share feedback. It does not pause, stop, or degrade protection, and core local DNS/VPN/WinTUN protection continues running. The banner can be dismissed for the current session.

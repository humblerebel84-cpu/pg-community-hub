# Verification

Use these commands to verify downloaded artifacts before installation. Compare every computed SHA-256 value with [checksums/v0.4.0-dogfood.SHA256SUMS](../checksums/v0.4.0-dogfood.SHA256SUMS).

## SHA-256 Commands

### PowerShell

```powershell
Get-FileHash .\PersonaGuardian-v0.4.0-dogfood.apk -Algorithm SHA256
Get-FileHash .\PersonaGuardian-v0.4.0-Setup.exe -Algorithm SHA256
Get-FileHash .\persona-guardian-chrome-0.4.0.zip -Algorithm SHA256
Get-FileHash .\persona-guardian-firefox-0.4.0.zip -Algorithm SHA256
```

### Windows certutil

```powershell
certutil -hashfile PersonaGuardian-v0.4.0-dogfood.apk SHA256
certutil -hashfile PersonaGuardian-v0.4.0-Setup.exe SHA256
certutil -hashfile persona-guardian-chrome-0.4.0.zip SHA256
certutil -hashfile persona-guardian-firefox-0.4.0.zip SHA256
```

### macOS and Linux

Place the four downloaded artifacts in one directory with `v0.4.0-dogfood.SHA256SUMS` and run:

```bash
shasum -a 256 PersonaGuardian-v0.4.0-dogfood.apk
shasum -a 256 PersonaGuardian-v0.4.0-Setup.exe
shasum -a 256 persona-guardian-chrome-0.4.0.zip
shasum -a 256 persona-guardian-firefox-0.4.0.zip

# Or verify the full checksum manifest at once:
sha256sum -c v0.4.0-dogfood.SHA256SUMS
```

## Android APK Signing Certificate

With Android SDK build-tools installed, run:

```powershell
apksigner verify --print-certs PersonaGuardian-v0.4.0-dogfood.apk
```

Confirm the signer is `CN=Persona Guardian` and the certificate SHA-256 fingerprint begins with `5d595283...1635` (full value: `5d5952832e1d88378c95a405df866ea107dd97864d2776996635b685eb401635`). The installer and extension bundles are currently unsigned dogfood artifacts, so checksum verification is the primary integrity check for those files.

## Independent Behavior Checks

Testers can audit behavior without source access:

- Inspect the public [pg-blocklists](https://github.com/humblerebel84-cpu/pg-blocklists) repository and compare its published domain list and checksums with the blocklist version reported in the app.
- Extract the extension `.zip` and read the bundled content scripts, service worker, and manifest in a text editor to review local filtering and fingerprint defenses.
- Export a local CSV ledger from the app and run local SHA-256 or Merkle verification to check that retained records have not changed.
- Capture network traffic on first launch before completing onboarding/consent to confirm no pre-consent egress, then repeat after enabling blocklist sync to observe only the documented connections in [PRIVACY_AND_EGRESS.md](PRIVACY_AND_EGRESS.md).

# Persona Guardian — Community Hub 🛡️

Official hub for the **Persona Guardian Community Dogfooding Program** (`v0.2.0-dogfood`) — an on-device privacy engine that eliminates cross-app tracking, ad-broker correlation, and hardware fingerprinting without a remote proxy.

---

## 📥 Downloads (Official Sources)

- **GitHub Releases (`v0.2.0-dogfood`, Android + Windows):** https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.2.0-dogfood
- **Canonical Android Beta Portal:** https://pg-api-111313389599.asia-south1.run.app/download

| Platform | File & Version | Size | SHA-256 | Signing / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Android 8.0+ (API 26)** | [`PersonaGuardian-v0.2.0-dogfood.apk`](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.2.0-dogfood/PersonaGuardian-v0.2.0-dogfood.apk) (`0.2.0`, `versionCode 2`) | 23,411,224 bytes (22.33 MB) | `6d5bfe8fa791837b6e05421d02cf524281b8bd42e4bc63812328e111bed3b4f3` | Release keystore `CN=Persona Guardian` (`5d595283...`) |
| **Windows 10/11 (x64)** | [`PersonaGuardian-v3.0.0-Setup.exe`](https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.2.0-dogfood/PersonaGuardian-v3.0.0-Setup.exe) (Desktop `v3.0.0`, `v0.2.0-dogfood` release) | 6,231,095 bytes (5.94 MB) | `3cec0bbc791b697b45757b25053c8a9395d5e4da1ee1844471ac070a3c0861a7` | **Unsigned beta** (SmartScreen: *More info* ➔ *Run anyway*) |

> [!IMPORTANT]
> - **Upgrading from Android `v0.1.0`?** `v0.2.0` uses a newly rotated permanent release keystore (`5d595283...`). Export your CSV audit ledger if desired, **uninstall `v0.1.0` first**, and then install `v0.2.0`.
> - **Beta Reality Check:**
>   1. **Windows Installer is currently unsigned** while awaiting an Authenticode cert — Windows SmartScreen will display *"Windows protected your PC"*. Click **More info** ➔ **Run anyway**. Always stop protection & disable the persistent kill switch before uninstalling on Windows.
>   2. **Android defaults to lightweight Smart DNS**, with **Full-Tunnel Mode** opt-in under *Settings* for IP/SNI/UDP/QUIC inspection.
>   3. **What's new in `v0.2.0-dogfood`:** 16-column forensic CSV export with **Detection Source** (`BLOCKLIST`, `MLP_BRAIN`, `ADAPTIVE_LEARNER`, `GOLDEN_ANCHOR`), **QUIC_FALLBACK** separated from tracker block metrics, **`Unresolved IP`** for raw/shared CDN IPs (never guessed from the calling app), **`UPSTREAM_ERROR`** separation, carrier **VoWiFi** protection (`*.pub.3gppnetwork.org`), domain-first corporate entity attribution, decoy noise excluded from forensic ledgers/ML, and **tag-manager fast-fail** on Windows/desktop to eliminate blank page stalls.

**Verify before installing:**
- **Windows (PowerShell):**
  - APK: `(Get-FileHash .\PersonaGuardian-v0.2.0-dogfood.apk -Algorithm SHA256).Hash`
  - Installer: `(Get-FileHash .\PersonaGuardian-v3.0.0-Setup.exe -Algorithm SHA256).Hash`
- **Windows (`certutil`):** `certutil -hashfile PersonaGuardian-v0.2.0-dogfood.apk SHA256`
- **macOS / Linux:** `shasum -a 256 PersonaGuardian-v0.2.0-dogfood.apk`

Full checksum record: [checksums.txt](checksums.txt)

---

## 🧪 Real-World Dogfooding (30+ Days on Developer's Phone)

Before opening this public beta, I ran Persona Guardian 24/7 on my personal daily-driver Android device (a physical Xiaomi/Redmi phone) for over a month — from **mid-September through mid-October 2026**, followed by continuous desktop & Android `v0.2.0` hardening through **December 2026**.

Nobody should install a privacy tool or network filter unless the developer lives with it first. Here is the verified reality of what happened:

* **Real Usage:** Over **500,000+ live network queries** inspected across 30+ continuous days.
* **On-Device Audit Trail:** Generated over **250 MB of raw, cryptographic SQLite ledgers** directly on the phone.
* **Everyday Apps Tested (Nothing Broke):**
  * *Messaging & Social:* WhatsApp, WhatsApp Business, Telegram, Instagram, Messenger.
  * *Food Delivery:* Zomato, Swiggy, Blinkit.
  * *Shopping & Commerce:* Meesho, Myntra, Flipkart.
  * *Financial & Trading:* HDFC SKY, PhonePe, banking & UPI apps.
  * *Utilities:* Truecaller, NoBroker.
  Legitimate traffic was never broken, and connections switched smoothly between Wi-Fi and 4G/5G with zero drops.
* **Trackers Intercepted & Stalled in Background:**
  * *CleverTap & MoEngage:* Relentless telemetry pings fired by delivery and utility apps.
  * *AppsFlyer:* Cross-app attribution trackers attempting to profile installs and clicks.
  * *InMobi & Moloco:* Background ad-exchange profiling beacons.
  * *Google Play Services:* Non-stop telemetry calls to `app-measurement.com`.
  * *OEM Telemetry:* Xiaomi system ad servers (`api.ad.intl.xiaomi.com`).
* **Performance:** Packet inspection took <1ms with zero cloud relay and negligible battery impact once OEM background settings were configured.

---

## 📖 Dogfooding Guide

Everything you need — Android & Windows install steps, battery-optimization setup per OEM (Xiaomi / Samsung / OnePlus), persona vault usage, and the feedback process — is in **[COMMUNITY_DOGFOODING_GUIDE.md](COMMUNITY_DOGFOODING_GUIDE.md)**.

---

## 🔐 Privacy Model (What Leaves Your Device)

- **Your traffic is inspected on-device** in a local virtual network stack (`smoltcp` on Android, `WinTUN`/`WFP` on Windows) and released directly to your Wi-Fi or mobile/Ethernet network. It **never traverses our infrastructure** — there is no remote proxy and no VPN exit server.
- **No browsing data, ledger contents, or CSV exports are ever uploaded.** The CSV export exists strictly for you to audit on your own device — we explicitly do not want it.
- **The one deliberate exception:** the opt-in honeytoken tripwire. If a planted canary credential is used on the web, a canary-event alert (never your browsing activity) reaches our alert feed so the app can warn you instantly.
- **Tracker blocklist:** versioned, public, and independently auditable at [pg-blocklists](https://github.com/humblerebel84-cpu/pg-blocklists) (currently **v8 — 1,197 domains**). Devices sync it directly over HTTPS with cryptographic SHA-256 verification.

---

## 🤝 How to Help & Give Feedback

We welcome all community observations:
1. **Broken apps or websites?** Tell us the app/site name and what happened.
2. **Tracker slipping through?** Share the domain name.
3. **Battery, SmartScreen, UAC & stability** observations over 24h of continuous protection.
4. **General feedback & UX friction:**

* **Bug Reports & Issues:** [Open a GitHub Issue](https://github.com/humblerebel84-cpu/pg-community-hub/issues)
* **Community Discussions:** [Join GitHub Discussions](https://github.com/humblerebel84-cpu/pg-community-hub/discussions)
* **Confidential Email:** `humblerebel84@gmail.com` — Subject: `[Dogfood Feedback] <Android Model or Windows 10/11>`

---

## ⚖️ Beta Software License & Disclaimer

By downloading and participating in the Persona Guardian Community Dogfooding program, you acknowledge and agree to the following:

1. **Pre-Release Software ("AS-IS"):** Persona Guardian beta builds are provided strictly on an "AS-IS" and "AS-AVAILABLE" basis for evaluation, testing, and feedback purposes. The developer makes no warranties, express or implied, regarding performance, stability, or uninterrupted operation.
2. **Limitation of Liability:** The developer shall not be held liable for any temporary connection interruptions, third-party app incompatibilities, or data loss arising from the use of this pre-release software.
3. **Privacy & Data Ownership:** Persona Guardian inspects network traffic entirely on your device — your browsing data never traverses our infrastructure. The sole exception is the opt-in honeytoken tripwire: if a planted canary credential is used on the web, a canary-event alert (never your browsing activity) reaches our alert feed so the app can warn you. Exported CSV ledgers generated on your device belong exclusively to you.
4. **Official Sources Only:** Download installers only from the official beta portal or this repository's verified GitHub Releases and verify the published SHA-256 checksum before installing. Binaries obtained from any other source may have been tampered with.
5. **Proprietary Rights:** Persona Guardian and its underlying core engine are proprietary software protected by applicable copyright laws. You are granted a personal, revocable, non-exclusive license to test the beta application. Decompiling, reverse-engineering, or redistributing the binaries for commercial resale is strictly prohibited.

© 2026 Persona Guardian. All rights reserved.

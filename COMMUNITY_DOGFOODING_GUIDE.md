# Persona Guardian — Community Dogfooding Guide 🛡️

Welcome to the **Persona Guardian Beta Dogfooding Program (`v0.3.0-dogfood`)**! This guide covers installation, checksum verification, identity sandboxing, and testing workflows for **Android (`v0.3.0`)**, **Windows Desktop (`v0.3.0`)**, and the **Chrome/Firefox Browser Extension (`0.3.0`)**.

---

## 🎯 Program Objective
Persona Guardian eliminates cross-app tracking, ad-broker correlation, and hardware fingerprinting using an on-device Rust privacy engine and virtual network stack (`smoltcp` on Android, `WinTUN`/`WFP` on Windows).

As a dogfood tester, your role is simply to use your everyday apps and websites (social media, streaming, banking/UPI, browsing, delivery) to help verify:
1. Zero connection drops or freezes during network switches (Wi-Fi ↔ 4G/5G or Ethernet ↔ Wi-Fi).
2. Zero false positives on legitimate banking, VoWiFi (`*.pub.3gppnetwork.org`), or media services.
3. Genuine blocking/tarpitting of background telemetry and ad-exchange trackers without stalling web page loads.

---

## 📥 Android Installation & Setup (`v0.3.0`, Android 8.0+)

### 1. Download, Verify & Install
- **GitHub Release (`v0.3.0-dogfood`):** https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.3.0-dogfood  
  *(Direct APK: `https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.3.0-dogfood/PersonaGuardian-v0.3.0-dogfood.apk`)*
- **Live Beta Portal:** https://pg-api-111313389599.asia-south1.run.app/download  
  *(Direct binary: `https://pg-api-111313389599.asia-south1.run.app/download/PersonaGuardian-v0.3.0-dogfood.apk`)*
- **File Size:** `23,307,107 bytes` (22.23 MB)
- **SHA-256 Checksum Proof:** `7681f5aa96ef868ad9257adea3cd4086f3b7b499829932773542bcd77e31ac02`
- **Signing:** Official Release Keystore (`CN=Persona Guardian`, cert SHA-256 `5d5952832e1d88378c95a405df866ea107dd97864d2776996635b685eb401635`).

> [!WARNING]
> **Upgrading?** `v0.2.0+` is signed with the permanent release keystore (`5d595283...`), so upgrading from `v0.2.0` works in place. If `v0.1.0` or an older debug build is installed, Android will block the overwrite: export any CSV audit ledger you wish to keep, **uninstall it first**, and then install `v0.3.0`.

- If prompted, allow your browser or file manager to **"Install unknown apps"**.
- If Google Play Protect displays *"Unrecognized developer"*, tap **More details** ➔ **Install anyway** (standard for sideloaded beta builds).
- Tap **Install**.

### 2. First Launch & System Permissions
1. **Onboarding:** Swipe through the initial Persona introduction.
2. **VPN Permission:** When you tap **"Turn On Protection"**, Android will show a system dialogue:
   > *"Persona Guardian wants to set up a VPN connection..."*  
   > ➔ Tap **OK / Allow**.
3. **Notification Permission:** Allow notifications so the app can maintain its persistent status indicator and alert you if a decoy credential tripwire is triggered.
4. **Network Mode:** Android defaults to lightweight **Smart DNS**. You can opt into **Full-Tunnel Mode** under *Settings* to inspect raw IP/SNI/QUIC flows (`QUIC_FALLBACK` and `Detection Source` appear in the 16-column CSV export).

---

## 💻 Windows Desktop Installation & Setup (`v0.3.0`, Windows 10/11 x64)

### 1. Download & Verify Hash
- **GitHub Release (`v0.3.0-dogfood`):** https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.3.0-dogfood  
  *(Direct Installer: `https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.3.0-dogfood/PersonaGuardian-v0.3.0-Setup.exe`)*
- **File Size:** `6,225,101 bytes` (5.94 MB)
- **SHA-256 Checksum Proof:** `98172e14a10c7927a4b78ab3409530542450841cd6cc275dbbff304c22fc956b`
- **Verify in PowerShell before running:**
  ```powershell
  (Get-FileHash .\PersonaGuardian-v0.3.0-Setup.exe -Algorithm SHA256).Hash
  ```

### 2. Unsigned Beta & Service Notes
1. **Windows SmartScreen:** Because the desktop installer is currently **unsigned** (awaiting Authenticode certification), Windows will display *"Windows protected your PC"*. Click **More info** ➔ **Run anyway**.
2. **Service Elevation (UAC):** On first launch from the Start Menu, accept the Windows UAC prompt so `guardian-daemon` can manage `WinTUN` virtual networking and `WFP` packet filters cleanly.
3. **Tag-Manager Fast-Fail:** Synchronous web tag/consent managers (e.g., `googletagmanager.com`, `tags.tiqcdn.com`, `assets.adobedtm.com`) fast-fail immediately rather than stalling in the tarpit so enterprise and banking websites render without blank-screen delays.
4. **Clean Uninstall Rule:** Always disable the **Persistent Kill Switch** and stop protection inside Persona Guardian **before** running the uninstaller so adapter DNS and WFP filters revert cleanly.

---

## 🌐 Browser Extension Installation & Setup (Chrome / Firefox, `0.3.0`)

The extension ships the same on-device filtering in a compact **4-tab popup** — **Shield · Profile · Activity · Settings** (the former split Intel/Paper/Persona tabs are unified) — and syncs with the Windows desktop app: the footer shows **“Synced with Windows: <Profile>”** when the desktop app is connected and **“Standalone Mode”** otherwise. Tracker filtering uses the public **`pg-blocklists` v8 (1,197 domains)**.

### Chrome / Chromium (Manifest V3)
1. Download `persona-guardian-chrome-0.3.0.zip` and verify: `(Get-FileHash .\persona-guardian-chrome-0.3.0.zip -Algorithm SHA256).Hash` → `489216e268b7400ba798f567a3c5ef0399bc5d1484b43c76bd1e4e192782009c` (119,868 bytes / 0.11 MB).
2. Extract the zip to a folder, open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the extracted folder.
3. Per-site allowlisting lives on the **Shield** tab (**Allowlist Site**); Canvas / WebGL / Audio / Timezone / URL-Cleaner defenses are real toggles under the same tab.

### Firefox (Manifest V3)
1. Download `persona-guardian-firefox-0.3.0.zip` and verify: `(Get-FileHash .\persona-guardian-firefox-0.3.0.zip -Algorithm SHA256).Hash` → `be3c23e28b52d98e4c078201870e1107d1fbad4d824d152770fa94e88a592f31` (601,290 bytes / 0.57 MB).
2. Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and pick `manifest.json` from the extracted folder. Note: Firefox removes temporarily loaded add-ons on restart — reload after each browser restart.

---

## ⚙️ Crucial Android Device Setup (Prevent Background Killing)

Android manufacturers aggressively terminate background VPN services to conserve battery. To ensure 24/7 continuous protection:

### For Xiaomi / Redmi / POCO (MIUI / HyperOS):
1. When you first tap **"Turn On Protection"**, the app will deep-link directly to **Background settings**.
2. Select **"No restrictions"** (Battery saver doesn't restrict app's activity).
3. In **Settings ➔ Apps ➔ Manage Apps ➔ Persona Guardian**:
   - Enable **Autostart**.
4. Open your App Switcher (Recents), tap and hold Persona Guardian, and tap the **Lock 🔒 icon**.

### For Samsung (OneUI):
1. Go to **Settings ➔ Apps ➔ Persona Guardian ➔ Battery**.
2. Select **"Unrestricted"**.

### For OnePlus / Oppo / Realme (OxygenOS / ColorOS):
1. Go to **Settings ➔ Apps ➔ App management ➔ Persona Guardian ➔ Battery usage**.
2. Enable **"Allow background activity"** and **"Allow auto-launch"**.

---

## 🎭 How to Use the Identity Vault & Sandboxes

The Identity Vault lets you partition apps into isolated digital personas with distinct DNS resolvers, timezones, and blocking profiles.

### 1. Creating a Custom Persona
1. Tap the **Vault** tab in the bottom navigation bar.
2. Tap the **"+ New"** button in the top right.
3. Configure your new persona:
   - **Name & Emoji**: e.g. `🏦 Banking Vault`, `🛍️ Shopping & Social`, `💼 Work Sandbox`.
   - **DNS Resolver**: Select an upstream provider (Cloudflare `1.1.1.1`, Quad9 `9.9.9.9`, AdGuard `94.140.14.14`, Google `8.8.8.8`).
   - **Spoofed Locale / Timezone**: Choose virtual geographic labels for decoy requests.
4. Tap **Save Persona**.

### 2. Assigning Apps to Personas (App Sandboxing)
1. In the **Vault** tab, scroll down to **APP SANDBOXING** (or tap **"App Assignments"**).
2. You will see a list of installed applications on your phone.
3. Tap on any app (e.g. *Amazon, Instagram, Chrome, Swiggy*).
4. Choose the Persona container you want to bind the app to.
5. Once assigned, all traffic originating from that app is tagged with that Persona's profile in the Data Ledger, using its dedicated DNS upstream and privacy rules.

### 3. Switching Active System Personas
- On the **Shield** tab, tap **"Switch"** on the *Operating As* card.
- Select any persona to make it the active default for unassigned apps and system traffic.

---

## 🧪 Exploring Advanced Capabilities & `v0.3.0` Forensic CSV

| Feature | Where to Find | What It Does |
| :--- | :--- | :--- |
| **1-Tap Grace Valve** | Shield Tab ➔ **"Relax 15 min"** | If a web page or checkout breaks due to an aggressive ad link, tap *Relax 15 min*. Blocking pauses temporarily and automatically re-arms fail-closed. |
| **16-Col Forensic CSV** | Audit / Paper Trail ➔ **Export** | Includes `Detection Source` (`BLOCKLIST`, `MLP_BRAIN`, `ADAPTIVE_LEARNER`, `GOLDEN_ANCHOR`), `QUIC_FALLBACK` separation, `UPSTREAM_ERROR`, `Unresolved IP` accuracy, and honest **`Measured Delay (ms)`** timings (synthetic latency fallbacks removed in `v0.3.0`; decoy noise is excluded by default). |
| **Aggressive Tarpitting** | Settings ➔ **Aggressive Tarpitting** | Actively stalls background tracker beacons before dropping them, slowing down data exfiltration pipelines without stalling foreground tag managers. |
| **Full-Tunnel Mode** | Settings ➔ **Full-Tunnel Mode** | Routes all system IP packets (`0.0.0.0/0`) through our hand-rolled TUN packet engine for TLS SNI / QUIC inspection (Android defaults to lightweight Smart DNS). |
| **Honeytoken Canaries** | Audit ➔ **Honeytokens** | View decoy credentials generated on-device. If a shady app steals a planted token and uses it on the web, a high-priority alarm notification fires immediately. |

---

## 📊 Feedback & Reporting (Zero Data Required)

### 🛑 Our Privacy Pledge: We DO NOT Want Your CSV Report or Device Data
* The app features an on-device CSV export feature under the **Audit** (Android) or **Paper Trail** (Windows) tab. **This export exists strictly for YOU** to inspect on your own device.
* **Please DO NOT send us your CSV report or device logs.** We do not want your personal browsing data, logs, or device history. Your data belongs to you alone.

### 🤝 How You Can Assist Us (Simple & 100% Voluntary):
1. **Broken App / Site Reports:** Did any everyday app (banking, UPI, food delivery, shopping, streaming) or site fail to load? Tell us the **name of the app/site** and what happened.
2. **Blocklist Suggestions:** Notice an ad or tracking network slipping through `pg-blocklists` (`v8 — 1,197 domains`)? Share the **domain name** (e.g., `ads.example.com`).
3. **UI / UX & Onboarding Friction:** Did Windows SmartScreen, UAC elevation, tray behavior, or any mobile screen feel confusing? Let us know!
4. **Battery & Stability:** How did your device handle battery consumption over 24 hours of continuous protection?

### 📬 How to Contact Us:
- **Email:** **`humblerebel84@gmail.com`**
  - **Subject:** `[Dogfood Feedback] <Your Phone Model or Windows 10/11>`
  - **Body:** Mention your device/OS (e.g. *Xiaomi Redmi Note 10, Samsung Galaxy S23, Windows 11 x64*) and your observations.

---

## ❓ Encountering Installation or Sideloading Issues?

1. **"App not installed" / Signature Conflict (Android):**
   - If `v0.1.0` or an older debug build is installed, uninstall it first: *Settings ➔ Apps ➔ Persona Guardian ➔ Uninstall*, then install `PersonaGuardian-v0.3.0-dogfood.apk`.
2. **Private DNS Conflict (Android):**
   - If your phone has Android Private DNS enabled (*Settings ➔ Network & Internet ➔ Private DNS* set to a custom provider like `dns.adguard.com`), set it to **"Automatic"** or **"Off"** so Android delegates DNS to Persona Guardian's virtual stack.
3. **Windows SmartScreen Blocked Launch:**
   - Because `PersonaGuardian-v0.3.0-Setup.exe` is an unsigned beta binary, click **More info** ➔ **Run anyway**.

---

*Thank you for helping pioneer an un-trackable mobile & desktop ecosystem with Persona Guardian!* 🛡️

---

## ⚖️ Beta Software License & Disclaimer

By downloading and participating in the Persona Guardian Community Dogfooding program, you acknowledge and agree to the following:

1. **Pre-Release Software ("AS-IS"):** Persona Guardian beta builds are provided strictly on an "AS-IS" and "AS-AVAILABLE" basis for evaluation, testing, and feedback purposes. The developer makes no warranties, express or implied, regarding performance, stability, or uninterrupted operation.
2. **Limitation of Liability:** The developer shall not be held liable for any temporary connection interruptions, third-party app incompatibilities, or data loss arising from the use of this pre-release software.
3. **Privacy & Data Ownership:** Persona Guardian inspects network traffic entirely on your device — your browsing data never traverses our infrastructure. The sole exception is the opt-in honeytoken tripwire: if a planted canary credential is used on the web, a canary-event alert (never your browsing activity) reaches our alert feed so the app can warn you. Exported CSV ledgers generated on your device belong exclusively to you.
4. **Official Sources Only:** Download binaries only from the official beta portal or this program's verified release page and verify the published SHA-256 checksum before installing. Binaries obtained from any other source may have been tampered with.
5. **Proprietary Rights:** Persona Guardian and its underlying core engine are proprietary software protected by applicable copyright laws. You are granted a personal, revocable, non-exclusive license to test the beta application. Decompiling, reverse-engineering, or redistributing the binaries for commercial resale is strictly prohibited.

© 2026 Persona Guardian. All rights reserved.

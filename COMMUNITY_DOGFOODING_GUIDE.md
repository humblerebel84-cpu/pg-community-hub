# Persona Guardian — Community Dogfooding Guide 🛡️

Welcome to the **Persona Guardian Beta Dogfooding Program (`v0.2.0-dogfood`)**! This guide covers installation, checksum verification, identity sandboxing, and testing workflows for both **Android (`v0.2.0`)** and **Windows Desktop (`v3.0.0`)**.

---

## 🎯 Program Objective
Persona Guardian eliminates cross-app tracking, ad-broker correlation, and hardware fingerprinting using an on-device Rust privacy engine and virtual network stack (`smoltcp` on Android, `WinTUN`/`WFP` on Windows).

As a dogfood tester, your role is simply to use your everyday apps and websites (social media, streaming, banking/UPI, browsing, delivery) to help verify:
1. Zero connection drops or freezes during network switches (Wi-Fi ↔ 4G/5G or Ethernet ↔ Wi-Fi).
2. Zero false positives on legitimate banking, VoWiFi (`*.pub.3gppnetwork.org`), or media services.
3. Genuine blocking/tarpitting of background telemetry and ad-exchange trackers without stalling web page loads.

---

## 📥 Android Installation & Setup (`v0.2.0`, Android 8.0+)

### 1. Download, Verify & Install
- **GitHub Release (`v0.2.0-dogfood`):** https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.2.0-dogfood  
  *(Direct APK: `https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.2.0-dogfood/PersonaGuardian-v0.2.0-dogfood.apk`)*
- **Live Beta Portal:** https://pg-api-111313389599.asia-south1.run.app/download  
  *(Direct binary: `https://pg-api-111313389599.asia-south1.run.app/download/PersonaGuardian-v0.2.0-dogfood.apk`)*
- **File Size:** `23,411,224 bytes` (22.33 MB)
- **SHA-256 Checksum Proof:** `6d5bfe8fa791837b6e05421d02cf524281b8bd42e4bc63812328e111bed3b4f3`
- **Signing:** Official Release Keystore (`CN=Persona Guardian`, cert SHA-256 `5d5952832e1d88378c95a405df866ea107dd97864d2776996635b685eb401635`).

> [!WARNING]
> **Upgrading from `v0.1.0`?** Because the `v0.2.0` APK is signed with a rotated permanent release keystore (`5d595283...`), Android will block an in-place overwrite. Export any CSV audit ledger you wish to keep, **uninstall `v0.1.0` first**, and then install `v0.2.0`.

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

## 💻 Windows Desktop Installation & Setup (`v3.0.0`, Windows 10/11 x64)

### 1. Download & Verify Hash
- **GitHub Release (`v0.2.0-dogfood`):** https://github.com/humblerebel84-cpu/pg-community-hub/releases/tag/v0.2.0-dogfood  
  *(Direct Installer: `https://github.com/humblerebel84-cpu/pg-community-hub/releases/download/v0.2.0-dogfood/PersonaGuardian-v3.0.0-Setup.exe`)*
- **File Size:** `6,231,095 bytes` (5.94 MB)
- **SHA-256 Checksum Proof:** `3cec0bbc791b697b45757b25053c8a9395d5e4da1ee1844471ac070a3c0861a7`
- **Verify in PowerShell before running:**
  ```powershell
  (Get-FileHash .\PersonaGuardian-v3.0.0-Setup.exe -Algorithm SHA256).Hash
  ```

### 2. Unsigned Beta & Service Notes
1. **Windows SmartScreen:** Because the desktop installer is currently **unsigned** (awaiting Authenticode certification), Windows will display *"Windows protected your PC"*. Click **More info** ➔ **Run anyway**.
2. **Service Elevation (UAC):** On first launch from the Start Menu, accept the Windows UAC prompt so `guardian-daemon` can manage `WinTUN` virtual networking and `WFP` packet filters cleanly.
3. **Tag-Manager Fast-Fail:** Synchronous web tag/consent managers (e.g., `googletagmanager.com`, `tags.tiqcdn.com`, `assets.adobedtm.com`) fast-fail immediately rather than stalling in the tarpit so enterprise and banking websites render without blank-screen delays.
4. **Clean Uninstall Rule:** Always disable the **Persistent Kill Switch** and stop protection inside Persona Guardian **before** running the uninstaller so adapter DNS and WFP filters revert cleanly.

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

## 🧪 Exploring Advanced Capabilities & `v0.2.0` Forensic CSV

| Feature | Where to Find | What It Does |
| :--- | :--- | :--- |
| **1-Tap Grace Valve** | Shield Tab ➔ **"Relax 15 min"** | If a web page or checkout breaks due to an aggressive ad link, tap *Relax 15 min*. Blocking pauses temporarily and automatically re-arms fail-closed. |
| **16-Col Forensic CSV** | Audit / Paper Trail ➔ **Export** | Includes `Detection Source` (`BLOCKLIST`, `MLP_BRAIN`, `ADAPTIVE_LEARNER`, `GOLDEN_ANCHOR`), `QUIC_FALLBACK` separation, `UPSTREAM_ERROR`, and `Unresolved IP` accuracy (decoy noise is excluded by default). |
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
   - If `v0.1.0` or an older debug build is installed, uninstall it first: *Settings ➔ Apps ➔ Persona Guardian ➔ Uninstall*, then install `PersonaGuardian-v0.2.0-dogfood.apk`.
2. **Private DNS Conflict (Android):**
   - If your phone has Android Private DNS enabled (*Settings ➔ Network & Internet ➔ Private DNS* set to a custom provider like `dns.adguard.com`), set it to **"Automatic"** or **"Off"** so Android delegates DNS to Persona Guardian's virtual stack.
3. **Windows SmartScreen Blocked Launch:**
   - Because `PersonaGuardian-v3.0.0-Setup.exe` is an unsigned beta binary, click **More info** ➔ **Run anyway**.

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

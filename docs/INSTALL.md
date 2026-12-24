# Install and Upgrade

## Permissions Requested and Why

| Component | Requested capability | Why it is needed | When it is used |
|---|---|---|---|
| Android APK | `VpnService` | Creates the local on-device VPN/DNS path used for filtering. | When you turn on protection. |
| Android APK | Foreground service notification | Keeps the local protection service visible and running while active. | While protection is enabled. |
| Android APK | Optional battery-optimization exemption | Helps prevent Android from stopping background protection on aggressive OEM firmware. | Only after you grant the exemption. |
| Android APK | On-demand camera and microphone | Runs Secure Camera preview/sanitization and Voice Sandbox local preview. | Only when you open those tools and grant permission. |
| Android APK | Internet access after consent | Downloads optional blocklist updates; never runs before onboarding consent completes. | During explicit or scheduled blocklist sync. |
| Windows NSIS installer | One-time UAC elevation | Registers and starts the `PersonaGuardian` Windows service. | During installation. |
| Windows NSIS installer | WinTUN, DNS, and WFP control | Provides local full-tunnel, DNS filtering, and Windows Filtering Platform rules. | While protection is enabled and during clean teardown. |
| Windows NSIS installer | HKLM Native Messaging registration | Automatically pairs Chrome, Edge, and Firefox extensions with the local desktop bridge. | During installation; removed by uninstall. |
| Browser extension | `<all_urls>` at `document_start` | Applies the page shield and frame coverage consistently on visited pages and frames. | On page and frame load. |
| Browser extension | `declarativeNetRequest`, `webRequest`, and `storage` | Applies local network rules, Firefox interception, and extension settings/receipts. | During normal extension operation. |
| Browser extension | Optional `nativeMessaging` | Connects the popup to the local desktop daemon when the host is installed. | When syncing with the Windows desktop app. |

The browser extension does not request the `scripting` permission.

## Android Installation and Upgrade

1. Download `PersonaGuardian-v0.4.0-dogfood.apk` and verify its SHA-256 checksum using [VERIFICATION.md](VERIFICATION.md).
2. If prompted, allow your browser or file manager to install unknown apps.
3. If Google Play Protect shows an unrecognized developer warning, choose **More details**, then **Install anyway**.
4. Tap **Install**, open the app, complete onboarding and consent, then grant the VPN permission when prompted.

Upgrading from `v0.2.0` or `v0.3.0` works in place because those builds use the same release keystore (`5d595283...1635`). Upgrading from `v0.1.0` requires exporting any local CSV ledger you want to keep and uninstalling `v0.1.0` first because it used a different signing key. Onboarding and consent must complete before background blocklist sync runs.

OEM background guidance:

- **Xiaomi / MIUI / HyperOS:** Set battery saver to **No restrictions**, enable **Autostart**, and lock the app in Recents.
- **Samsung (One UI):** Open **Settings -> Apps -> Persona Guardian -> Battery** and select **Unrestricted**.
- **OnePlus / OxygenOS / ColorOS:** Open **Settings -> Apps -> App management -> Persona Guardian -> Battery usage** and enable **Allow background activity** and **Allow auto-launch**.

## Windows Installation and Upgrade

1. Download `PersonaGuardian-v0.4.0-Setup.exe` and verify its SHA-256 checksum.
2. Run the installer. The current installer is unsigned, so Windows SmartScreen may show **Windows protected your PC**; choose **More info**, then **Run anyway**.
3. Accept the one-time UAC prompt so the installer can register the `PersonaGuardian` service.
4. Installation automatically registers the local service and Native Messaging hosts for Chrome, Edge, and Firefox, so no extension-pairing script is required.
5. On uninstall, the installer performs fail-safe teardown: adapter DNS is reverted, HKLM Native Messaging keys are removed, and local WFP filters are cleaned up.

## Chrome, Edge, and Firefox Installation

### Chrome / Edge

1. Download `persona-guardian-chrome-0.4.0.zip` and verify its SHA-256 checksum.
2. Extract the zip to a local folder.
3. Open `chrome://extensions` or `edge://extensions`, enable **Developer mode**, choose **Load unpacked**, and select the extracted folder.
4. Open the popup and confirm the footer shows **Synced with Windows: <Profile>** when the desktop app is running, or **Standalone Mode** when it is not.

### Firefox

1. Download `persona-guardian-firefox-0.4.0.zip` and verify its SHA-256 checksum.
2. Extract the zip to a local folder.
3. Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `manifest.json` from the extracted folder.
4. Open the popup and confirm the same **Synced with Windows** or **Standalone Mode** status. Firefox removes temporary add-ons when the browser restarts, so reload the temporary add-on after a restart.

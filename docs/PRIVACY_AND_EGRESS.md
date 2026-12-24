# Privacy and Network Egress

## On-Device Processing

Persona Guardian inspects network traffic locally on the device. Android uses the local DNS path and a userspace `smoltcp` relay when Full Tunnel is enabled; Windows uses local DNS handling, WinTUN, and Windows Filtering Platform rules. There is no remote VPN exit server and no cloud relay for inspected traffic.

Audit data stays local: Android stores its ledger in SQLCipher-backed storage, Windows stores its ledger in a local SQLite database, and the browser extension stores receipts in local extension storage. Exported CSV ledgers remain on the tester's device.

## Outbound Network Egress

| Connection | Destination | Purpose | When it can run |
|---|---|---|---|
| Upstream DNS-over-HTTPS | Cloudflare / Quad9 resolvers | Resolve non-blocked DNS queries. | When a query needs upstream resolution. |
| Tracker Blocklist Sync | Public `pg-blocklists` repository / release source | Optional HTTPS sync of versioned tracker definitions with SHA-256 verification. Currently v8 with 1,197 domains. | When blocklist sync is enabled or requested. On Android it never runs before onboarding consent completes. |
| Windows Honeytoken Alert Polling | Configured honeytoken alert backend | Fetch canary-event alerts for a locally planted canary. | Disabled by default. Runs only when the user explicitly configures `HONEYTOKEN_POLL_SECRET`. Android has no honeytoken poller and no canary UI. |
| Release and issue links | GitHub repository pages | Opens release notes, releases, or issue pages in the system browser. | Only when the user clicks a release, feedback, or report link. No automatic update check is performed. |

The Copy Diagnostic Summary action and its generation perform no network I/O.

## Zero-Telemetry Feedback

The in-app Copy Diagnostic Summary button in Settings prepares text on the local device for you to review and paste into a GitHub issue. It includes only:

- Product name and platform/version label
- Build date and dogfood window state
- OS / platform label
- Protection mode
- Blocklist version and domain count when available locally
- Ledger verification status
- Native Messaging connection state on Windows and the extension

It excludes visited domains, IP addresses, DNS query logs, installed app lists and package names, allowlist entries, authentication tokens, and CSV ledger rows. Nothing is transmitted automatically; you decide whether to paste the text into an issue.

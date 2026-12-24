# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately through GitHub Private Vulnerability Reporting on `humblerebel84-cpu/pg-community-hub`:

1. Open the repository Security tab.
2. Select **Report a vulnerability**.
3. Provide a clear description, affected artifact or component, reproduction steps, and impact.

Direct link: [Private Security Advisories](https://github.com/humblerebel84-cpu/pg-community-hub/security/advisories/new).

Do not open public issues for vulnerabilities that could expose users before a fix is available.

## Scope

Security reports should cover:

- Distributed binaries: the Android APK and Windows NSIS installer.
- Browser extension bundles for Chrome/Edge and Firefox.
- Local IPC boundaries, including the loopback WebSocket, token handling, native-messaging bridge, and local daemon endpoints.
- Blocklist integrity, release checksum integrity, and update/verification paths.

General bugs, false positives, broken apps or websites, and feature requests should use the public issue templates.

## Response Expectations

We aim to acknowledge reports within three business days, provide an initial assessment within seven business days, and coordinate disclosure after a fix or mitigation is available. Response times may vary during pre-1.0 dogfooding. We welcome good-faith security research and will not pursue action against researchers who follow this policy and avoid privacy violations, service disruption, or data destruction.

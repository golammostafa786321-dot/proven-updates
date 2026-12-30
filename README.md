# PROVEN Portable: update channel

PROVEN Portable copies download their updates from this repository each time they are opened.

- `latest.json`: version, SHA-256 and ECDSA P-256 signature of the current release.
- `PROVEN-Portable.html`: the current release. You can also download it here and open it in any browser.

A copy runs a new release only when the SHA-256 matches and the signature verifies against the public key built into it. A file changed here without the private signing key is refused.

This repository holds no customer data, results or passwords. **Never add the signing key (`*.pem`) here.**


Current version: **2.0.4** (internal exposure with EDR/XDR/email connectors, audit module for any framework, organisation profile entered once, resume after restart).

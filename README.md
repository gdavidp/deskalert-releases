# Desk Alert releases

Signed Windows builds of Desk Alert, the EGW-NG 911 notification client. This repository holds binaries only — no source.

Each release carries `DeskAlert.exe`, its `.sha256`, and `manifest.json` with an Ed25519 signature (`manifest.json.sig`). Desk Alert checks the latest release, verifies the signature against the key built into the client, and offers the update from its tray menu ("Check for updates").

Builds are Authenticode-signed by Greg Patterson. Windows SmartScreen may still warn about a new release (More info → check the publisher → Run anyway).

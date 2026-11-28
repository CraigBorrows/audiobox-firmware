# AudioBox firmware releases

Public release channel for AudioBox OTA updates. Source code lives in a separate private repo.

- **Binaries:** attached to [GitHub Releases](../../releases), one `.bin` per board (`audiobox-<board>-<version>.bin`).
- **Manifests:** `channels/<channel>/<board>.json`, read by the device over HTTPS via
  `https://raw.githubusercontent.com/CraigBorrows/audiobox-firmware/main/channels/<channel>/<board>.json`

Channels: `stable`, `beta`. Boards: `dev`, `wrover`, `pcb`.

Manifest format:

```json
{ "version": "1.3.0", "channel": "stable", "board": "pcb",
  "url": "https://github.com/CraigBorrows/audiobox-firmware/releases/download/v1.3.0/audiobox-pcb-1.3.0.bin",
  "sha256": "…", "size": 1534976, "notes": "…", "min_version": "1.0.0" }
```

Files here are published by CI on each tagged firmware release. Don't edit them by hand.

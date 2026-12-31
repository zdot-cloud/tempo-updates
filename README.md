# Tempo updates

Update feed for the Tempo Windows app by ZDOTS.

Tempo checks `update.json` in this repo once a day:

    https://raw.githubusercontent.com/zdot-cloud/tempo-updates/main/update.json

Format:

```json
{
  "version": "1.9.1",
  "url": "https://github.com/zdot-cloud/tempo/releases/download/v1.9.1/Tempo-update-1.9.1.zip",
  "sha256": "<sha256 of the patch zip>",
  "notes": "What changed",
  "patch": true
}
```

The patch zip itself is published as a release asset in
https://github.com/zdot-cloud/tempo/releases — Tempo downloads it,
verifies the SHA-256, installs it and restarts, keeping all data.

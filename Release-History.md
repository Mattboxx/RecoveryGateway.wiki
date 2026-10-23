# Release History

The complete history is in the
[changelog](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/CHANGELOG.md)
and on the [releases page](https://github.com/Mattboxx/esp32-tailnet-gateway/releases).

| Version | Highlights |
|---|---|
| **2.0.2** (current) | GitHub firmware update fixed (panic while beginning the update; hang under low memory); more internal memory for the VPN. From 2.0.0/2.0.1, update once by hand. |
| 2.0.1 (archived) | First-boot pairing fixed on real boards; per-board `esp32-tailnet-xxxx.local` name and address shown after setup; setup survives restarts. |
| 2.0.0 (archived) | New product line: physically paired first-boot wizard, selective Service Gateway with destination tests and Service watch, Smart Recovery, layered health checks, responsive Simple/Advanced UI, browser installer and Easy Install. |
| 0.1.38-Mattboxx-1.100 | OTA bridge from the 1.x numbering to the 2.x line. |
| 0.1.38-Mattboxx-1.13 | Last 1.x stable release (*ESP32 Tailscale Gateway & NAS Recovery*). |

Archived releases are kept as drafts with their tags; use the
[latest release](https://github.com/Mattboxx/esp32-tailnet-gateway/releases/latest).

## Version numbers

Since 2.0.0 the firmware has its own
[semantic version](https://semver.org/): `2.0.2`, then `2.1.0` and so on;
release candidates look like `2.1.0-rc.1`. Earlier builds carried the upstream
version plus an edition number (`0.1.38-Mattboxx-1.13`). The version is the
product's own, not a Tailscale version.

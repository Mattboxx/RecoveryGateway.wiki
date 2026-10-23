# Contributing and Credits

## Get involved

- **Questions and ideas:** [Discussions](https://github.com/Mattboxx/esp32-tailnet-gateway/discussions).
- **Bugs, hardware reports, guide feedback:** [open an issue](https://github.com/Mattboxx/esp32-tailnet-gateway/issues/new/choose)
  with the firmware version and a sanitized export (Devices & Recovery).
- **Code and docs:** read
  [CONTRIBUTING.md](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/CONTRIBUTING.md)
  and the [code of conduct](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/CODE_OF_CONDUCT.md).
  Build with PlatformIO, ESP-IDF 5.5.3, environment `esp32-s3`;
  `python tools/validate_all.py` runs the offline test campaign.
- **Security issues:** report privately, see [[Security Model]].

Never post or commit passwords, auth keys, configuration backups, NVS dumps,
real addresses or tailnet names.

## Credits

This edition is built on the work of others; their copyright, licenses and
notices are preserved in the source and in every download package.

- [esp32-tailscale-subnet-router](https://github.com/Csontikka/esp32-tailscale-subnet-router)
  by **Csontikka** (upstream base v0.1.38): Tailscale stack integration, AP
  router, subnet routing, firewall and Web UI foundation.
- [MicroLink](https://github.com/Csontikka/microlink) by **Csontikka**,
  originally based on **CamM2325**'s work: the embedded Tailscale/WireGuard client.
- Tailscale, WireGuard, DERP and Headscale are the work of their respective
  projects; ESP-IDF and lwIP (including the mDNS responder) come from Espressif
  and the lwIP project.

Tailscale is a trademark of Tailscale Inc. This project is not affiliated with
Tailscale Inc., the Headscale project or Espressif.

License: [MIT](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/LICENSE) ·
[NOTICE](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/NOTICE.md) ·
[Cite this project](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/CITATION.cff)

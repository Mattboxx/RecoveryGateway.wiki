# Updating

An update keeps your settings; a fresh install erases them. Back up first
(**System → Backup**, see [[Backup and Restore]]).

## From the Web UI (recommended)

- **Upload** `firmware.bin` from the
  [latest release](https://github.com/Mattboxx/esp32-tailnet-gateway/releases/latest)
  in **System → Firmware**, or
- **Install latest update** from GitHub (explicit check, verified download,
  install and restart), optionally with periodic checks and scheduled
  installation. The beta channel also offers pre-releases.

The gateway writes the free slot, restarts into it and keeps the previous
image; if the new image does not start correctly it returns to the previous
one. The W5500 build updates only from `firmware-eth.bin`.

## From v2.0.0 or v2.0.1: update once by hand

The built-in GitHub updater of v2.0.0 and v2.0.1 restarts the gateway while
beginning the update and installs nothing (with automatic installation on, it
may do so at its install hour). Upload `firmware.bin` in **System → Firmware**
once, or use USB keeping settings. From v2.0.2 the GitHub update works again.

## By USB, keeping settings

Use the [browser installer](https://mattboxx.github.io/esp32-tailnet-gateway/install-firmware/)
with **Erase device** unticked, or `UPDATE-KEEP-SETTINGS.bat` /
`install.sh update` from Easy Install ([[Installation]]).

## From 1.13 and earlier

The v2 series uses its own version numbers. Devices that installed the
**1.100 bridge** find v2 updates by themselves. Devices still on 1.13 or older
after the repository rename need one manual update (Web UI upload or USB
keeping settings); settings, tailnet identity and saved Wi-Fi carry over.

Full guides: [UPDATES.md](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/docs/UPDATES.md) ·
[MIGRATION-RENAME.md](https://github.com/Mattboxx/esp32-tailnet-gateway/blob/Main/docs/MIGRATION-RENAME.md).

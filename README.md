# TELIX Emulator — downloads

Official downloads for **TELIX Emulator** (formerly NetZene Emulator), a desktop app for building network labs with
real device images (Cisco, Huawei, FortiGate, MikroTik), fiber/FTTH, GPON, radio and CCTV.

**Latest version: 1.3.3** (24 December 2026) · [Release notes](https://github.com/NetZene/NetZene-Downloads/releases/tag/v1.3.3) · [Older versions](../../releases)

| System | Download | Size |
|---|---|---|
| Windows 10/11, 64-bit | [TELIX-Emulator-Setup-1.3.3.exe](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.3/TELIX-Emulator-Setup-1.3.3.exe) | 261 MB |
| Debian, Kali, Ubuntu | [telix_1.3.3_amd64.deb](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.3/telix_1.3.3_amd64.deb) | 186 MB |
| TELIX OS (virtual machine or PC) | [TELIX-OS-1.3.3-public.iso](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.3/TELIX-OS-1.3.3-public.iso) | 1.6 GB |

Check your download with [SHA256SUMS.txt](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.3/SHA256SUMS.txt).

## Install

- **Windows:** run the installer. If Windows shows "Windows protected your PC", click **More info › Run anyway**.
- **Linux:** `sudo apt install ./telix_1.3.3_amd64.deb`
- **Already on an older version?** *Help › Check for updates › Update*. Your projects and images are kept.

## New in 1.3.3

A Dahua NVR that runs its real firmware (Linux and TELIX OS; you download the firmware from Dahua and import it), and a
web page on the real camera with live video. Version 1.3.2 brought the TV with its remote control, SADP and iVMS-4200
discovery, managed PoE switches, eight free courses and the MikroTik L2 / L3 switch.

## Images

The Firefox browser appliance is a premium image: get it in *Tools › Image store* with a TELIX account. MikroTik images
are downloaded from the maker. Cisco, Fortinet and Huawei images are licensed by their vendors and are not hosted here.

`store-catalog.json` is the list the app reads (Tools › Image store).

---
TELIX Emulator is proprietary: © 2026 NetZene, all rights reserved. Free to install and use. The source code is
not public.

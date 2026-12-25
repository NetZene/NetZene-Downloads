# TELIX Emulator — downloads

Official downloads for **TELIX Emulator** (formerly NetZene Emulator), a desktop app for building network labs with
real device images (Cisco, Huawei, FortiGate, MikroTik), fiber/FTTH, GPON, radio and CCTV.

**Latest version: 1.3.6** (25 December 2026) · [Release notes](https://github.com/NetZene/NetZene-Downloads/releases/tag/v1.3.6) · [Older versions](../../releases)

| System | Download | Size |
|---|---|---|
| Windows 10/11, 64-bit | [TELIX-Emulator-Setup-1.3.6.exe](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.6/TELIX-Emulator-Setup-1.3.6.exe) | 261 MB |
| Debian, Kali, Ubuntu | [telix_1.3.6_amd64.deb](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.6/telix_1.3.6_amd64.deb) | 187 MB |
| TELIX OS (virtual machine or PC) | [TELIX-OS-1.3.6-public.iso](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.6/TELIX-OS-1.3.6-public.iso) | 1.6 GB |

Check your download with [SHA256SUMS.txt](https://github.com/NetZene/NetZene-Downloads/releases/download/v1.3.6/SHA256SUMS.txt).

## Install

- **Windows:** run the installer. If Windows shows "Windows protected your PC", click **More info › Run anyway**.
- **Linux:** `sudo apt install ./telix_1.3.6_amd64.deb`
- **Already on an older version?** *Help › Check for updates › Update*. Your projects and images are kept.

## New in 1.3.6

TELIX OS opens without a login page: only the TELIX Store needs an account. The VMware and VirtualBox VMs of the computer are in
the device list by themselves. The BNG is part of the app, free. TELIX OS started from the ISO with little memory no longer
freezes. Nokia SR Linux, FRRouting, RADIUS, Asterisk and Zabbix are bought in the Image store.

**TELIX OS already installed?** No need for the ISO: click **Update** in the web page (from 1.3.4), or see the release notes
(1.3.3 or before).

## Images

The Firefox browser appliance is a premium image: get it in *Tools › Image store* with a TELIX account. MikroTik images
are downloaded from the maker. Cisco, Fortinet and Huawei images are licensed by their vendors and are not hosted here.

`store-catalog.json` is the list the app reads (Tools › Image store).

---
TELIX Emulator is proprietary: © 2026 NetZene, all rights reserved. Free to install and use. The source code is
not public.

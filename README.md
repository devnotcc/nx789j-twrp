# TWRP 3.7.1 for the REDMAGIC 10 Pro / 10S Pro (NX789J)

Unofficial [TWRP](https://twrp.me) 3.7.1 recovery for the nubia REDMAGIC 10 Pro and 10S Pro
(model **NX789J**).

<p>
  <img src="screenshots/twrp-home.png" width="30%" alt="TWRP main menu">
  <img src="screenshots/twrp-reboot.png" width="30%" alt="TWRP reboot menu with slot A and B">
  <img src="screenshots/twrp-advanced.png" width="30%" alt="TWRP advanced menu">
</p>

> [!WARNING]
> **Flash at your own risk** — bricks, data loss, dead eFuse, all on you. Read the whole page first.
> Needs an **unlocked bootloader**. Unofficial — not made or supported by Team Win, nubia or ZTE.

**Download:** [Releases](../../releases) (latest: **2026-09-25**).

## What works

- Starts and works with Evolution X installed (the setup it's tested with)
- **Decrypts the data partition** (internal storage and app data readable)
- Backup and restore, wipe, file manager, terminal, ADB and ADB sideload
- Both slots (A/B): shows the current slot and switches it
- Screenshots (Power + Volume Down) are saved to internal storage

## What doesn't / not checked

- Not checked yet: MTP (file transfer over USB from Windows), fastbootd, flashing zips made for
  other devices (don't).

## Install

You need an **unlocked bootloader** first: the **ZTE Family Toolbox** (中兴家族工具箱)
**1.2.8-beta4**, from
[this XDA thread](https://xdaforums.com/t/red-magic-11-pro-guide-bootloader-unlock-free-also-support-rm10-pad3pro-z70u-z80u-unlock-zte-family-toolbox.4780930/).

The phone's fastboot can't flash (it only answers `getvar`), so TWRP is written over EDL.

### Recommended: the installer app

The [NX789J Installer](https://github.com/devnotcc/nx789j-installer) writes TWRP to the active
slot over EDL, after checking the phone and backing up the recovery it replaces. It also offers
TWRP as an option when installing Evolution X or LineageOS.

1. Set up the installer: see its [Getting started](https://github.com/devnotcc/nx789j-installer#getting-started).
2. Pick **TWRP recovery only** and follow the steps.

### Manual: EDL with the toolbox's tools

Step by step with `fh_loader`: **[MANUAL.md](MANUAL.md)**.

## Starting TWRP

From Android: `adb reboot recovery`, or the installer app's **Device tools → Recovery and
restart**. From TWRP, **Reboot → System** goes back to Android.

## Source

The device tree is in [android_device_nubia_nx789j](https://github.com/devnotcc/android_device_nubia_nx789j)
under `twrp/` (based on reminon's NX789J tree, with our fixes for the audio HAL and the ADSP).

## Credits

[Team Win](https://github.com/TeamWin), reminon for the original NX789J recovery tree, and
@SYXZ (某贼) for the ZTE Family Toolbox and the bootloader unlock.

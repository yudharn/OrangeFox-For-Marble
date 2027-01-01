<p align="center">
  <img src="assets/social-preview.png" alt="OrangeFox Recovery for POCO F5 / Redmi Note 12 Turbo (marble)">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OrangeFox-Recovery-FF6E1E?style=for-the-badge&logo=android&logoColor=white" alt="OrangeFox Recovery">
  <img src="https://img.shields.io/badge/Device-marble-blue?style=for-the-badge" alt="Device marble">
  <img src="https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge" alt="Apache License 2.0">
</p>

# OrangeFox Recovery for POCO F5 / Redmi Note 12 Turbo (marble)

This repo builds OrangeFox Recovery (OFRP) for the POCO F5 / Redmi Note 12 Turbo, codename **marble**. The `fox_16.0` track bundles a complete device tree at `device/xiaomi/marble/` (from [nekoshirro/android_device_xiaomi_marble-orangefox](https://github.com/nekoshirro/android_device_xiaomi_marble-orangefox)) with **dual GKI 5.10 and GKI 6.6 kernel support**. GitHub Actions syncs the OrangeFox source, stages the device tree, applies the patches in `patches/`, builds the recovery, and publishes the zip to Releases.

There are two build tracks:

| Workflow | OrangeFox source | Default device tree | Notes |
| --- | --- | --- | --- |
| `OrengeFox.yml` | `fox_12.1` | `Ctapchuk/android_device_xiaomi_marble-OFRP` (`fox_12.1`) | Classic build |
| `OrangeFox16.yml` | `fox_16.0` | Bundled `device/xiaomi/marble/` (`fox-16`) | Android 16 source, R12 interface, dual GKI 5.10 & 6.6 |

To try a different tree on `fox_16.0`, uncheck `USE_LOCAL_DEVICE_TREE` and change `DEVICE_TREE_URL` and `DEVICE_TREE_BRANCH` when you run the workflow.

## What's in the repo

- `.github/workflows/OrengeFox.yml` - fox_12.1 build workflow
- `.github/workflows/OrangeFox16.yml` - fox_16.0 (Android 16) build workflow
- `.github/workflows/dump-fox-source.yml` - dumps fox_12.1 recovery source, used to keep the haptic patch in sync
- `.github/dependabot.yml` - weekly GitHub Actions updates
- `device/xiaomi/marble/` - bundled `fox_16.0` device tree with dual GKI 5.10 & 6.6 support (prebuilt blobs, init scripts, firmware, `recovery.fstab`, `BoardConfig.mk`, `fox_marble.mk`)
- `patches/apply-ci-patches.py` - dual-kernel CI patches (`of_vab_skip_snapshot`, universal 5.10/6.6 module & touch discovery, `update_engine` snapshot control, Android 17 SyntheticPassword V4 decryption, Dark theme, Soong memory env)
- `patches/bootable_recovery/` - haptic feedback patch for fox_12.1
- `patches/bootable_recovery16/` - haptic feedback patch for fox_16.0 (different from the fox_12.1 patch)
- `patches/device_tree/` - qcom vibrator HAL patch for the device tree
- `patches/vendor_qcom_vibrator/effect.cpp` - effect-stream support for the qcom vibrator HAL
- `assets/` - repo banner and maintainer avatar
- `LICENSE` - Apache License 2.0

## Features

- OrangeFox theme with dark mode
- Flash zip, img, and OTA files
- File manager, terminal, and aFTP
- Backup and restore partitions
- Data decryption, safe to use with format data
- MTP, ADB sideload, and ADB shell
- Optional haptic feedback menu (`Settings > Haptic feedback`): Click, Double click, Tick, Thud, Pop, Heavy click for button, keyboard and action. Scroll haptics have their own menu (`Settings > Scroll haptic`) with selectable effect and strength (default Thud, Light). It uses the open-source qcom vibrator HAL and is enabled by default through `HAPTIC_FEEDBACK`. If the patches do not match the current source, the build continues without the menu.

## Building

1. Open the **Actions** tab and choose a workflow:
   - **Recovery OFOX Build (fox_12.1) — marble** for the classic build.
   - **Recovery OFOX Build (fox_16.0) — marble** for the Android 16 build.
2. Click **Run workflow**, then keep the defaults or change the inputs:
   - `DEVICE_TREE_URL`, `DEVICE_TREE_BRANCH` - device tree and branch.
   - `OF_MAINTAINER`, `FOX_MAINTAINER_PATCH_VERSION` - maintainer name and patch version shown in the release.
   - `HAPTIC_FEEDBACK` - uncheck to build without the haptic patches.
   - fox_16.0 only: `RELEASE_CONFIG` (default `bp2a`).
3. Wait roughly 1 hour for fox_12.1 or 70–95 minutes for fox_16.0. The job timeout is 4 hours.

Only the repo owner can start a build. If a build fails, `build.log` (plus `sync.log`, and `resource-monitor.log` on fox_16.0) is uploaded as an artifact and kept for 7 days.

## Releases and installing

Each release contains a single zip, for example `OrangeFox-R12.0_5.10-6.6_Unofficial-marble.zip`. Releases are tagged with the Actions run ID, the release notes explain the dual GKI 5.10 and 6.6 kernel support, and the title notes `(fox_16.0)` or `(Haptic)` when applicable.

1. Download the zip from **Releases**.
2. Boot into a working custom recovery (an older OrangeFox or TWRP build for marble will do).
3. Flash the zip.
4. Reboot into recovery to confirm it works.

Notes:

- There is no `.img` in the release, so the zip has to be flashed from an existing custom recovery.
- Your bootloader needs to be unlocked.
- No kernel is included; recovery uses the kernel from your current ROM (HyperOS or GKI custom ROMs).
- Back up your data before flashing.

## Credits

- [OrangeFox Recovery Project](https://orangefox.tech)
- [nekoshirro/android_device_xiaomi_marble-orangefox](https://github.com/nekoshirro/android_device_xiaomi_marble-orangefox) - `fox_16.0` device tree (dual GKI 5.10 & 6.6) and CI patches
- [Ctapchuk/android_device_xiaomi_marble-OFRP](https://github.com/Ctapchuk/android_device_xiaomi_marble-OFRP) - `fox_12.1` device tree
- Everyone in the TWRP/OFRP community who helped with marble

## Disclaimer

Flashing a custom recovery can void your warranty, cause a bootloop, or brick the phone if something goes wrong. You do it at your own risk. I'm not responsible for any damage to your device.

## License

This project is licensed under the Apache License 2.0, same as the upstream OrangeFox/TWRP/AOSP licensing. See the [LICENSE](LICENSE) file for the full text.

Copyright 2026 Yudharn.

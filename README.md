<div align="center">

# 📱 LineageOS 23.2 for OnePlus 8T (`kebab`)
![LineageOS](https://img.shields.io/badge/LineageOS-23.2-167C80?style=for-the-badge&logo=lineageos&logoColor=white)
![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Device](https://img.shields.io/badge/Device-OnePlus%208T%20(kebab)-EB0028?style=for-the-badge&logo=oneplus&logoColor=white)
![Build Date](https://img.shields.io/badge/Build-2026--10--09-blue?style=for-the-badge)

**Archive of the latest LineageOS 23.2 (Android 16) nightly build, recovery images, partition tools, and MindTheGapps**

</div>

---

## 📥 Download

All ROM packages, partition images, and tools are hosted under [**GitHub Releases**](https://github.com/azagramac/lineageos-oneplus8t/releases/latest).

Download the required files from the latest release into a single working directory before starting the installation.

---

## 📦 Release Assets & Checksums (SHA-1)

Verify the integrity of your downloaded release assets before flashing by comparing their SHA-1 checksums:

| File | Size | Description | SHA-1 Checksum |
| :---- | :---- | :---- | :---- |
| `lineage-23.2-20261009-nightly-kebab-signed.zip` | 1.24 GiB | LineageOS 23.2 ROM (Android 16) | `7929d9393247d02c05cfd19b957f36acbc232298` |
| `MindTheGapps-16.0.0-arm64-20261023_034858.zip` | 500 MiB | Google Apps package (Optional) | `9e709366423223cf24b34c238897cb63cd95dbc4` |
| `recovery.img` | 96 MiB | Lineage Recovery image | `0bb4578afb8339f77f7a8e5c614627f068dc8695` |
| `boot.img` | 96 MiB | Kernel / Boot image | `f87d3bc5232a04c94546f8b321f0155ed58d99dd` |
| `dtbo.img` | 24 MiB | Device Tree Blob Overlay | `864c20cf22e081ffa8b990f11b583eca535f1587` |
| `build-manifest.xml` | 279 KiB | Repo build manifest | `b427ebded43dfaaf6ecd6bea748ccd05dc401cc8` |
| `vbmeta.img` | 8 KiB | Android Verified Boot metadata | `b0cb9a38dd51e15b9c0cca6b85c395fc6630c4cf` |
| `super_empty.img` | 5 KiB | Empty super partition image | `8682bc99e69b78f6208f11df2751136886b7a723` |
| `copy-partitions-20261011-signed.zip` | 4 KiB | A/B slot partition synchronizer | `1c01d024f21978873bba9410869d2d7524589223` |

### 🔍 Quick Verification (Linux / macOS)

From the folder containing the downloaded release assets:

```bash
shasum *
```

---

## ⚠️ Prerequisites

Before starting, make sure you have:

* **Unlocked Bootloader** on your OnePlus 8T (`kebab`).
* **Latest Stock Firmware** installed (OxygenOS 14 / Android 14 base) before migrating to LineageOS.
* **ADB & Fastboot** (`platform-tools`) installed on your PC.
* **Full Backup** of your personal data — this process will wipe the device.
* **USB Debugging** enabled in *Settings > Developer options*.

> **Disclaimer:** Flashing custom ROMs carries inherent risks. Proceed carefully and ensure your device model is **OnePlus 8T (`kebab`)** (KB2000, KB2001, KB2003, KB2005).

---

## 🛠️ Installation Guide

### 1. Reboot into Bootloader (Fastboot Mode)

Connect your phone to your PC via USB and run:

```bash
adb reboot bootloader
```

Verify the device is detected:

```bash
fastboot devices
```

### 2. Flash Additional Partitions & Lineage Recovery

From the directory where you downloaded the release files, flash the required partition images and Lineage Recovery:

```bash
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash recovery recovery.img
```

> **Note:** If you are coming from a non-standard partition layout or encounter super partition errors, you can optionally run `fastboot wipe-super super_empty.img` before booting into recovery.

### 3. Boot into Lineage Recovery

Use the **Volume** keys on your device to select **Recovery Mode**, then press the **Power** button to confirm.

### 4. Synchronize A/B Partitions (`copy-partitions`)

To prevent bootloops caused by mismatched firmware between slots A and B:

1. In Lineage Recovery, tap **Apply Update** > **Apply from ADB**.
2. On your PC, run:
```bash
adb sideload copy-partitions-20261011-signed.zip
```

3. Once finished, go back to the main menu and tap **Advanced** > **Reboot to recovery**.

### 5. Format Data

1. In Lineage Recovery, tap **Factory reset** > **Format data/factory reset**.
2. Confirm to wipe all user data and encryption keys.
3. Return to the main menu.

### 6. Sideload LineageOS 23.2

1. Tap **Apply Update** > **Apply from ADB**.
2. On your PC, sideload the ROM:
```bash
adb sideload lineage-23.2-20261009-nightly-kebab-signed.zip
```

*(Note: The terminal progress may stop at `47%` and report `Total xfer: 1.00x`. This is normal.)*

### 7. Install MindTheGapps *(Optional)*

If you want Google Play Services and the Play Store:

1. **Important:** From the recovery main menu, tap **Advanced** > **Reboot to recovery** so the newly flashed slot becomes active.
2. Tap **Apply Update** > **Apply from ADB**.
3. On your PC, run:
```bash
adb sideload MindTheGapps-16.0.0-arm64-20261023_034858.zip
```

4. If prompted about signature verification, tap **Yes** to continue.

### 8. Reboot into System

Return to the main menu and tap **Reboot system now**. The first boot may take a few minutes.

---

## 🔗 Useful Links

* [LineageOS Official Wiki – OnePlus 8T (`kebab`)](https://wiki.lineageos.org/devices/kebab/install/variant1/)
* [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
* [MindTheGapps](https://wiki.lineageos.org/gapps/)

<div align="center">

# 📱 LineageOS 23.2 for OnePlus 8T (`kebab`)

![LineageOS](https://img.shields.io/badge/LineageOS-23.2-167C80?style=for-the-badge&logo=lineageos&logoColor=white)
![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Device](https://img.shields.io/badge/Device-OnePlus%208T%20(kebab)-EB0028?style=for-the-badge&logo=oneplus&logoColor=white)
![Build Date](https://img.shields.io/badge/Build-2026--10--09-blue?style=for-the-badge)

**Archive of the latest LineageOS 23.2 (Android 16) nightly build, recovery images, partition tools, and MindTheGapps.**

</div>

---

## 📥 Download

All ROM packages, partition images, and tools are hosted under [**GitHub Releases**](https://github.com/azagramac/lineageos-oneplus8t/releases/latest).

Download the required files from the latest release into a single working directory before starting the installation.

---

## 📦 Release Assets & Checksums (SHA-256)

Verify the integrity of your downloaded release assets before flashing by comparing their SHA-256 checksums:

| File | Size | Description | SHA-256 Checksum |
| :--- | :---: | :--- | :--- |
| `lineage-23.2-20261009-nightly-kebab-signed.zip` | 1.24 GiB | LineageOS 23.2 ROM (Android 16) | `1c0f65c327e7588e5a3dce78a852e83bfa275d1abdd96faee634b1c9f46025a5` |
| `MindTheGapps-16.0.0-arm64-20261023_034858.zip` | 500 MiB | Google Apps package (Optional) | `6929593937cd85541228e4e5db9cbb5455338bf33c75eabf610de632ac155810` |
| `recovery.img` | 96 MiB | Lineage Recovery image | `75ece04421a74de39e1fdc11b4ee4d2c3cfe0a655417e0db598710890add8c12` |
| `boot.img` | 96 MiB | Kernel / Boot image | `112e039e59d1b7d79aab9b9d071c9519801abaada31e6db306ced0a9f9d750f8` |
| `dtbo.img` | 24 MiB | Device Tree Blob Overlay | `736ecb4afbb76d1082385655ee708efc07c60fa70d92cd27f3f0e4c677e7da91` |
| `build-manifest.xml` | 279 KiB | Repo build manifest | `953757bac3cfc86c391312fbe85bcb582bce77985bd0af4ee18261e2fdadc1d7` |
| `vbmeta.img` | 8 KiB | Android Verified Boot metadata | `152473458158e5e8f1c7701c239713f16e6d5e392de44aaebf263460d3915df0` |
| `super_empty.img` | 5 KiB | Empty super partition image | `f1707a8b69c43e270fe829070c24f0f6691acd44e221a474ac19d1f6b66ff4e6` |
| `copy-partitions-20261011-signed.zip` | 4 KiB | A/B slot partition synchronizer | `98634a47553f4424642e269fd0e47713358266cd23e5797b4b27b8325be91103` |

### 🔍 Quick Verification (Linux / macOS)

From the folder containing the downloaded release assets:

```bash
sha256sum *
```
Output:
```bash
112e039e59d1b7d79aab9b9d071c9519801abaada31e6db306ced0a9f9d750f8  boot.img
953757bac3cfc86c391312fbe85bcb582bce77985bd0af4ee18261e2fdadc1d7  build-manifest.xml
98634a47553f4424642e269fd0e47713358266cd23e5797b4b27b8325be91103  copy-partitions-20261011-signed.zip
736ecb4afbb76d1082385655ee708efc07c60fa70d92cd27f3f0e4c677e7da91  dtbo.img
1c0f65c327e7588e5a3dce78a852e83bfa275d1abdd96faee634b1c9f46025a5  lineage-23.2-20261009-nightly-kebab-signed.zip
6929593937cd85541228e4e5db9cbb5455338bf33c75eabf610de632ac155810  MindTheGapps-16.0.0-arm64-20261023_034858.zip
75ece04421a74de39e1fdc11b4ee4d2c3cfe0a655417e0db598710890add8c12  recovery.img
f1707a8b69c43e270fe829070c24f0f6691acd44e221a474ac19d1f6b66ff4e6  super_empty.img
152473458158e5e8f1c7701c239713f16e6d5e392de44aaebf263460d3915df0  vbmeta.img
```

*(On macOS, use `shasum -a 256 *`)*

---

## 🔐 OTA Signature Verification
You can independently verify the cryptographic signature of the official LineageOS OTA package using the [LineageOS Online Verifier](https://download.lineageos.org/verify).

Upload `lineage-23.2-20261009-nightly-kebab-signed.zip` to confirm it is an unmodified, officially signed LineageOS build:
| File | Value |
| :--- | :---: |
|Status|✅ Signature check passed|
|File Name|`lineage-23.2-20261009-nightly-kebab-signed.zip`|
|Common Name / Org|"LineageOS (Seattle, Washington, US)"|
|Public Key Fingerprint|`72:96:32:27:d6:6c:4c:4d:5f:a0:91:6a:c2:2c:79:3c:d4:5f:43:5c`|
|Serial Number|`00e10413c773c3c54f`|
|Validity|2017-01-07 to 2044-05-25|

---

## ⚠️ Prerequisites

Before starting, make sure you have:

* **Latest Stock Firmware** installed (OxygenOS 14 / Android 14 base) before migrating to LineageOS.
* **ADB & Fastboot** (`platform-tools`) installed on your PC.
* **Full Backup** of your personal data — unlocking the bootloader and flashing will wipe the device.
* **Developer Options** enabled (*Settings > About device > Version > tap Build number 7 times*).

> **Disclaimer:** Flashing custom ROMs carries inherent risks. Proceed carefully and ensure your device model is **OnePlus 8T (`kebab`)** (KB2000, KB2001, KB2003, KB2005).

---

## 🔓 Unlocking the Bootloader

Skip this section if your bootloader is already unlocked.

1. In *Settings > System settings > Developer options*, enable **OEM unlocking** and **USB debugging**.
2. Connect your phone to your PC via USB and reboot into bootloader mode:
```bash
adb reboot bootloader
```

3. Verify the device is detected:
```bash
fastboot devices
```

4. Unlock the bootloader:
```bash
fastboot oem unlock
```

5. On the phone screen, use the **Volume** keys to select **UNLOCK THE BOOTLOADER** and press the **Power** button to confirm.
6. The device will wipe all user data and reboot automatically. Once booted, complete minimal setup and re-enable **USB debugging** in *Developer options*.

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
* [LineageOS Kernel 4.19](https://github.com/LineageOS/android_kernel_oneplus_sm8250/tree/lineage-23.2)

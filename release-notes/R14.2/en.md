# 📱 One UI 9.0 R14.2 Update

**TB371FC · Android 17 · R14.2 · OTA App 143**

This update improves wake-up after extended sleep, Storage Share, and kernel update compatibility. It also fixes issues in Gallery, Pen Companion, and charging limits.

## 📢 Notes

- This update **includes the V10 kernel**.
- Please complete the kernel update in the OTA app after updating to R14.2.
- Some patches require one additional restart to apply. Follow the instructions shown in the OTA app.
- **You must install the V10 kernel for 32-bit apps to work properly.**
- V7, V8, and V9 kernels supported on R9.3 or later bases can update directly to V10 without installing intermediate versions.
- Downgrading from a V9 or later kernel to a V8 or earlier kernel may prevent the device from booting, so please be careful.
- For previous update changelogs, check the Patch Notes menu in the OTA app.

## Google Play Integrity Notice

- On this ROM, **only Basic passes**, while **Device and Strong do not pass.**
- The same result occurred on a device with intact hardware attestation, a locked bootloader, and a Vendor security patch date displayed as November 5, 2026. Testing with a changed device fingerprint and attestation model/product names did not change the outcome.
- We suspect the **difference in Android versions** is the most likely cause. This ROM runs Android 17, while the latest known official firmware for the TB371FC is Android 14. Because Google does not disclose how checks are evaluated, the exact cause cannot be confirmed.
- Workarounds that rely on leaked attestation keys or identifiers from other devices can be blocked at any time and are not included in this ROM.
- Some banking, payment, and other apps that require Device or higher may be restricted.
- We will revisit this if a newer official firmware version is released for the TB371FC.

## 🔧 System Stability Improvements

- Improved screen wake-up when pressing the power button after extended sleep.
- Made display and touch input more reliable when waking from sleep.
- Fixed an issue where unnecessary pen control requests repeated while the screen was off.
- Improved consistency between actual zRAM usage and the system's extended memory setting.
- Improved response delays in some system services and background task handling.

## 📂 Storage Sharing

- Fixed an issue where Samsung My Files could not access storage on other Galaxy devices.
- Improved connections when the tablet requests access to storage on a phone.
- Fixed an issue where requesting storage sharing from a phone to a tablet failed to connect even after approval.
- Added SMB client and server capabilities required for storage sharing to the V10 kernel.

> **Note**  
> If you use a VPN or certain network-filtering apps, storage sharing connections may be restricted. If connection fails, check the VPN settings on both devices.

## 🖼️ Gallery

- Fixed an issue where some components required for people recognition and classification were missing in Gallery.
- Improved initialization of the people recognition engine so that Gallery is less likely to skip photo analysis.
- Improved compatibility with existing photo classification models.

## 🖊️ Pen Companion

- Updated Pen Companion to the latest version, **1.48 jot2**.
- Improved reliability of pen attachment and detachment detection.
- Fixed an issue where pen battery level and connection status could fail to update properly.
- Fixed an issue where the pen status detection service closed unexpectedly depending on persistent notification settings.
- Improved pen control handling so requests made while the screen is off are deferred and applied after the screen turns on properly.
- Preserved the pen button eraser function in on-screen writing, native screen capture, and Gallery editing.

## 🔋 Charging Limit and Pause Charging in Games

- Fixed delays in status checks when the charging limit is changed repeatedly.
- Reduced the delay before charging resumes after you exit a game.
- Improved how charging status and safety limit conditions are rechecked.
- Improved stability of the charging control service.

## 👆 Knock On

- Fixed an issue where changing the Knock On setting might not take effect.
- Fixed an issue where a delayed system setting lookup prevented subsequent setting changes from being processed.
- Improved the feature to verify whether a setting was applied and retry automatically when needed.

## 🔄 OTA App

- Updated the OTA app to **version 143**.
- Fixed an issue where reinstalling an update package with the same version and filename could be misidentified as a previous file.
- Improved UI responsiveness while loading the kernel update list.
- Fixed an issue where automatic update checks and live inquiry reply checks interfered with each other.
- Fixed an issue where a delayed reply to an earlier inquiry overwrote the status of a newer inquiry.
- Improved scheduling and retry handling for update and inquiry checks.
- Fixed an issue where a patch verification list could appear properly verified even when it failed to load.
- Improved verification accuracy for individual patches and selective installation.
- Improved management of official update history and restorable versions.

## ⚙️ Kernel Updates and Switching

- Eased restrictions that only displayed the latest kernel update on specific ROM bases.
- Improved support so compatible latest kernels can be installed directly on R9.3 or later bases.
- Made it easier to switch between Nonroot and KernelSU Next kernels.
- Automatically recommends the appropriate latest kernel based on the type of kernel currently installed.
- Improved display formatting so build numbers can be distinguished even within the same kernel version.
- Restored the previous display format showing the device's actual current boot base.
- Strengthened compatibility checks before kernel installation and boot status verification afterward.
- Kept the signed kernel list stored on the device available even when the online list cannot be loaded.

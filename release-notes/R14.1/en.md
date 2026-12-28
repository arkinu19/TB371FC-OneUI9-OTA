# One UI 9.0 R14.1 · OTA App 142

## Notice

This hotfix restores features that security policies blocked after the R14 update.  
See **Patch Notes** for the R14 changes.

## Bug Fixes

- Fixed an issue where the front camera connection was blocked when registering a face.
- Fixed an issue where some interface elements were not applied when launching Galaxy Store.
- Fixed an issue where changes to the default LDAC settings of Bluetooth devices were not detected.
- Fixed permission issues that blocked speaker switching based on screen orientation and reading maximum GPU clock information during gaming.
- Fixed an issue where configured zRAM size and compression method were not applied after a reboot.
- Fixed an issue where tapping ‘Uninstall updates’ in **Device Settings → Bixby Photo Assist → Version Check & Recovery** did not open the system confirmation dialog.

## Pen Features

- Added a **Stroke Eraser** (erases entire lines) and an **Area Eraser** (erases only the rubbed area) to **Write on Screen**. Tap the eraser again to change the mode and size.
- You can also use the eraser by holding the side button on the pen and touching the tip to the screen in **Screen Capture → Edit → Draw** and **Gallery → Edit → Draw**.

## V9 Kernel · #101 / #102

- Supports **32-bit ARM apps** alongside existing 64-bit apps in R14.1.
- Fixed an issue where kernel installation stopped while checking 32-bit support.
- Depending on the existing root status, **#101** is offered for standard devices and **#102** for KernelSU Next devices.

## Vendor Security Patch Date · Google Play Integrity

- Changed the **Vendor Security Patch Date** applied early during boot by the V9 kernel from 2024-02-05 to **2026-11-05**. Only the date shown by the system changes. This update does not include the vendor security fixes for that date.
- Regarding **Google Play Integrity**, the model name and product name used for hardware attestation have been aligned with the actual Lenovo device information. The model name displayed in Settings remains the same as before.
- We have not yet verified the **Basic · Device · Strong** results for Google Play Integrity. If you check after updating, please share the result for each item along with your kernel number.

## How to Install

V9 requires a compatible R13 base. If you skipped the R14 kernel, install R14.1, then select #93 for standard devices or #94 for KernelSU Next in the kernel menu and restart before installing V9. If you already use #101 or #102, you can skip kernel installation. If the V9 prompt does not appear after restarting, check for updates in the kernel menu and select #101 for standard devices or #102 for KernelSU Next.

1. Install the R14.1 update and unlock your device once it restarts.
2. After about 2 minutes, go to **Device Settings & Updates → R14.1 · V9** and follow the instructions to agree to the kernel installation.
3. Restart your device once the installation is complete. 32-bit app support is applied after finishing the kernel installation and rebooting.

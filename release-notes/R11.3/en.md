# One UI 9.0 R11.3 Release Notes

**2026-12-20 · Official Release**

## Important Notice

- **Users already on R11.2**: Due to a kernel detection issue in R11.2, in-app OTA and Kernel OTA updates cannot proceed. Use the **R11.3 Manual EDL Delta Updater (Windows PC)** below to update directly to R11.3 **without wiping user data**. (Auto-detects R4.3–R10 / R11.1 base ROMs, 7 languages supported)
  - Manual EDL Updater Download: https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v31/TB371FC_OneUI9.0_R11.3_EDL_Delta_Updater.zip
  - Release Page: https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v31
- **Users on R11.1 or earlier**: You can update directly to R11.3 via the tablet's **Software update (OTA)** app.
- **Kernel v3 Notice**: If Kernel Update shows `Unable to verify kernel package`, please update to **R11.3 first**, then run Kernel Update.

## What's New in R11.3

- **Wake-word Manager on Latest Kernels**: Improved kernel detection so Wake-word Manager works properly on Optimized Kernel v3 and newer kernels.
- **Kernel Detection & Update Stability**: Fixed kernel recognition on R10 base ROMs and devices updated via the EDL Delta Updater (including existing #18 and v3 kernels).
- **Kernel 4-Digit Confirmation Keyboard Fix**: Fixed an issue where the on-screen keyboard did not appear when tapping the 4-digit confirmation field during kernel update.
- **Device Settings Pen Menu**: Opening the Pen menu in Device Settings now launches the latest **Pen Companion v1.45** app directly instead of the legacy summary popup.
- **7-Language Localization**: Completed 7-language localization (Korean, English, Japanese, Simplified/Traditional Chinese, Vietnamese, Russian) for new R11.3 DeX and Smart View menus.

---

*Below are the main changes carried over from R11.1.*

## Samsung DeX

- Choose between built-in DeX and external or wireless DeX in device settings. Built-in DeX is the default.
- The settings screen shows the selected mode and the mode currently in effect. It prompts you to restart after a mode change.
- Fixed an issue that caused the DeX switch to apply the opposite setting.

## Pen Companion v1.45

- Switches the display to 120 Hz when the pen is detected and keeps that rate while the pen is in use. Starting 10 seconds after the last detection, the app checks whether the pen is still near the screen. Once it moves out of range, the previous automatic, maximum, or fixed refresh rate setting is restored.
- The pen menu overlay appears while the BTP-131 is connected and in use. Attaching the pen to the back or starting to charge it hides the open menu and floating button. The overlay remains hidden in Samsung Notes and excluded apps.
- To enable automatic switching, turn on **120 Hz while using the pen** in **Display and overlay**. Enable the pen accessibility service and allow the app to modify system settings. Allow it to display over other apps to use the pen menu.

## System

- Fixed Lift to wake so that the system detects changes to the setting.

## OTA updates

- Fixed Markdown formatting on update details and improved the display of release, test, and kernel updates.
- The app checks for a newer Original kernel first. When none is available, it suggests a compatible Optimized kernel.
- Added support for kernel versions with decimal numbers, aligned how the app and installation service read kernel catalogs, and improved the update path for R10-based devices.

## Optimized Kernel v3

R11.1 keeps the installed kernel. Install v3 separately from the kernel update menu.

| Variant | Previous | v3 |
|---|---|---|
| Non-root | #21 | #27 |
| KernelSU Next | #22 | #26 |

- Restored PPS fast charging and fixed a possible reboot when connecting a pogo-pin keyboard.
- Existing 144 Hz display and pen synchronization support carry over.

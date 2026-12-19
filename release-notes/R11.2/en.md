# One UI 9.0 R11.2 release notes

**December 20, 2026 · Release**

## Notice

- The R11.2 patch fixes an issue where the wake-word app did not work on the latest kernel. Below are the R11.1 release notes.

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

> A boot loop was reported with an earlier test build of non-root #27. This official #27 is a different build.

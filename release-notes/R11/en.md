# R11 · TB371FC One UI 9.0 Update

This R11 update focuses on improving stylus pen connectivity and usability, along with adding screen refresh rate settings, system optimizations, an OTA App redesign, and various bug fixes.

---

# 📢 Notices

## 1. Stylus Pen Notice

This update fixes several issues related to stylus pens.

**The AP501U pen can now connect standalone without pairing a BTP-131 pen first.** The AP500 pen has not yet been physically verified.

Because testing is currently being conducted with a borrowed pen, **pen-related patch work is scheduled to wrap up within the next 2–3 days.**

If you own a stylus pen, please test it after updating and report any issues as soon as possible via **OTA App → Bug Report**.

Including your pen model name, the app where the issue occurred, the symptoms, and the steps to reproduce will greatly help us resolve the issue.

## 2. System Optimization & Refresh Rate Notice

We are currently reverse-engineering both ZUI ROM and One UI 9 ROM for further system optimization, and starting with the next update we will focus on system-wide optimizations.

Some optimization patches have also been included in this update, and **we have added support for selecting a 144Hz refresh rate.**

However, frame drops during scrolling and screen transitions have been observed in some apps; this will be addressed in the next update.

You can change the refresh rate in the menu below.

**OTA App → Device Settings → Screen Refresh Rate**

---

# ✅ Quick Patch Summary

| Item | Changes |
|---|---|
| Stylus Pen | Standalone AP501U connection support and pen-related bug fixes |
| Samsung Notes | Improved eraser behavior and circular toolbar |
| Air Command | Improved menu placement based on pen nib position |
| Pen Remote Control | Improved button action settings and excluded app management |
| Screen Refresh Rate | Added 120Hz·144Hz selection and fixed modes |
| System Optimization | Reduced CPU usage while idle |
| OTA App | Redesigned menu UI and unified selection popups |
| Patch Verification | Added Patch Verification to Device Settings |
| Smart View | Unified frame rate and connection timeout settings |
| Kernel Update | Separated update check and kernel switching features |
| Bootloader Unlock | Expanded kernel update support scope |
| Wake Word Manager | Added support for Optimized v2 kernel |
| Optimized v2 Kernel | Improvements for pogo keyboard and battery |

---

# 🔍 Detailed Patch Notes

## 01. Stylus Pen Connection Improvements

- Removed the requirement to register a BTP-131 pen before connecting an AP501U pen.
- Added a remote button setup guide when connecting the AP501U for the first time.
- Added a prompt for required accessibility permissions when reconnecting a pen.
- Improved pen menu visibility so it displays properly according to the pen connection state.

## 02. Samsung Notes & Air Command Improvements

- Improved pen button behavior for AP501U and BTP-131.
- Fixed an issue in Samsung Notes so the AP501U eraser accurately recognizes the writing area.
- Improved button actions to distinguish between pen nib position and writing state.
- Changed Air Command to appear to the right of the pen nib.
- Applied a transparent Air Command menu.

### Pen Button Actions

| Usage Context | Button Action |
|---|---|
| While writing in Samsung Notes | Eraser |
| Hovering near the screen in Samsung Notes | Circular Toolbar |
| Remote use in Samsung Notes | Remote Pen Menu |
| Hovering near the screen in general apps | Air Command |
| Remote use in general apps | Custom Action |

## 03. Pen Settings & Remote Control Improvements

- Updated the pen settings screen to match the OTA App design.
- Removed unnecessary S Pen settings menus.
- Improved remote button settings so single-, double-, and triple-press actions can be configured in one menu.
- Added the ability to directly search and select excluded apps for the pen menu.
- Added a filter to view only selected excluded apps.
- Improved an issue where charging status and detachment notifications failed to appear when connecting or reconnecting the pen.

## 04. Added Screen Refresh Rate Settings

You can directly change the screen refresh rate in Device Settings within the OTA App.

| Setting | Behavior |
|---|---|
| Auto | System adjusts refresh rate automatically |
| Max 120Hz | Variable refresh rate up to 120Hz |
| Max 144Hz | Variable refresh rate up to 144Hz |
| Fixed 120Hz | Locked at 120Hz |
| Fixed 144Hz | Locked at 144Hz |

- Added an advanced refresh rate settings menu.
- Improved transitions when entering and exiting 144Hz so they step through 120Hz.
- Updating does not automatically switch the display to 144Hz.

## 05. System Optimization

- Reduced unnecessary CPU tasks occurring while idle.
- Improved unnecessary repeated operations during screen rotation and touch input processing.

## 06. OTA App UI & Feature Improvements

- Redesigned the OTA App main screen and menu layout.
- Improved the notices and patch notes selection screens.
- Unified selection popup designs across refresh rate, installed version, auto-check interval, pen settings, and more.
- Improved multilingual display.
- Fixed an issue where re-downloading the latest version showed a blank screen or failed to proceed.
- Added an explanation message when reinstallation is unavailable because the published version is lower than the currently installed version.
- Added the Patch Verification feature (previously in Bug Report) to Device Settings as well.
- Updated Patch Verification items for R11.

## 07. Smart View Improvements

- Merged screen sharing frame rate and connection timeout settings into a single menu.
- Screen sharing frame rate can be selected as 30fps or 60fps.
- Improved connection timeout settings to support Auto or 6–30 seconds.

## 08. Kernel Update Feature Improvements

- Applied a dedicated repository for kernel updates.
- Separated kernel update checking from kernel switching.
- Changed update listings to show only the latest version of the same kernel type currently installed.
- Improved detection so manually installed official kernels are properly recognized.
- Enabled kernel updates on bootloader-unlocked devices as long as integrity verification requirements are met.

## 09. Wake Word Manager Improvements

- Added support for the Optimized v2 kernel.
- Improved behavior so the Wake Word Manager app is automatically installed upon reboot after installing a supported kernel.

## 10. Optimized v2 Kernel Update

We are providing the v2 kernel, an improved version of the existing Optimized kernel.

| Previous Kernel | New Kernel |
|---|---|
| OneUI9-Optimized #18 | OneUI9-Optimized v2 #21 |
| OneUI9-KSU-Optimized #17 | OneUI9-KSU-Optimized v2 #22 |

### Key Changes

- Improved initial connection recognition for the Spinel pogo keyboard and touchpad
- Restored MM8013 remaining battery charge information
- Retained existing 144Hz and pen synchronization features

**Updating to R11 alone does not automatically change your existing kernel.**

After completing the R11 update, reboot your device, unlock the screen, wait about 2 minutes, and then update via the menu below.

**OTA App → Kernel Settings → Check Kernel Updates**

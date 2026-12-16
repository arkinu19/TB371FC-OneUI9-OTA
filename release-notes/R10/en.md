# 🔴 !!! READ FIRST !!! 🔴
## Please read the notices before installing this patch.

# [R10 · TB371FC One UI 9.0 Update]

R10 adds new features and fixes issues across the system, including kernel management, system optimizations, voice wake support, stylus improvements, and a redesigned OTA app.

---

# 📢 Important Notices

## 1. Kernel Updates

Starting with R10, you can change and update the kernel directly from the OTA app.

You can keep your current kernel, but **we recommend switching to an optimized kernel to use certain new R10 features and system optimizations.**

### Supported Kernels

| Kernel Name | Description |
|---|---|
| OneUI9-Original | Stock kernel |
| **OneUI9-Optimized** | Optimized stock kernel |
| OneUI9-KSU-Original | KernelSU Next kernel |
| **OneUI9-KSU-Optimized** | Optimized KernelSU Next kernel |

- Recommended for most users — **OneUI9-Optimized**
- Recommended for rooted users — **OneUI9-KSU-Optimized**

### How to Update the Kernel

1. Restart your device after the R10 update is complete.
2. Unlock the screen and wait about 2 minutes.
3. Go to OTA app → Kernel settings → Check for kernel updates.
4. Select the optimized kernel you want and install it.
5. Restart your device when prompted after installation.

If you are using a stock kernel, a kernel change prompt appears automatically the first time you update from R9.3 to R10.

### ⚠️ Precautions When Changing Kernels

- The R10 update alone does not change your current kernel automatically.
- The kernel change becomes available **2 minutes after you first unlock the screen following a restart**.
- To switch from your current kernel to an optimized kernel, select `Check for kernel updates`.
- To switch to a different type of kernel, select `Change kernel`.
- ROM and kernel updates are managed separately.
- You no longer need to use a PC to reinstall the firmware when changing kernels.
- Do not turn off or force-restart the device during kernel installation.
- After installation, you can revert to the previous kernel until you restart the device.
- If a message says the installation could not be confirmed, do not restart the device. Follow the on-screen instructions.

## 2. Bixby and Google Voice Wake

Starting with this update, Bixby and Google voice wake are available on optimized kernels.

**Voice wake also works on the optimized stock kernel without root.**

### How to Set Up Voice Wake

OTA app → Device settings → Bixby and power button → Wake word manager

- Hi Bixby
- OK Google
- Turn off voice wake

Choose a wake word, then follow the on-screen instructions to enroll your voice.

### ⚠️ Precautions When Using Voice Wake

- To use voice wake when the screen is off, enroll your voice once in the Wake word manager app.
- Complete this enrollment separately from Samsung Bixby's own voice enrollment.
- Wake words already enrolled successfully do not need to be enrolled again.
- You can launch Bixby with the power button without enrolling a wake word.
- Bixby and Google voice wake cannot be active at the same time. Choose one.
- After restarting the device, unlock the screen once to make voice wake available.
- The optimized KernelSU Next kernel requires the Wake word manager app and a dedicated module. OTA installs both automatically. Another restart may be required depending on the installation status.

### Voice Wake During Media Playback

Voice wake is disabled during media playback by default to prevent speech in music or videos from accidentally launching the voice assistant.

You can change this option in the Wake word manager app.

If Bixby still launches during media playback, also turn off **‘Wake up when media is playing’** in Samsung Bixby settings.

Google’s Voice Match can also operate independently.

## 3. Photo Assist

If editing features such as Object Eraser stop working after a Photo Editor update, you can restore a compatible version from the OTA app.

**OTA app → Device settings → Bixby Photo Assist**

After restoring it, turn off auto updates for Photo Editor in Galaxy Store to prevent the issue from recurring.

## 4. Before You Update

This update makes extensive changes across the system.

- Back up important data before updating.
- Make sure the battery has enough charge before proceeding.
- Do not force the device to shut down while an update or kernel installation is in progress.

---

# 📝 Update Highlights

### System and Performance

- **Kernel management** — Change and update kernels from the OTA app without a PC.
- **Optimized kernels** — Supports optimized stock and KernelSU Next kernels.
- **System optimization** — Reduced unnecessary work during system and app execution.
- **Graphics optimization** — Reduced repeated calculations during screen rendering.
- **System stability** — Addressed issues caused by incompatibilities with Samsung-specific hardware.
- **Battery** — Fixed display issues affecting per-app battery usage and screen-on time.

### Voice and Lock Screen

- **Bixby** — Improved initial setup and launch reliability and added voice wake support.
- **Google Assistant** — Use Google voice wake even when the screen is off.
- **Wake word manager** — Enroll your voice and adjust recognition sensitivity.
- **Power button** — Choose what happens when you press and hold the power button.
- **Face recognition** — Improved the reliability of face enrollment and unlocking.
- **Knox Matrix** — Addressed an issue that caused the app to repeatedly stop when a password was set.

### Convenience and Multimedia

- **Stylus** — Improved writing responsiveness, eraser behavior, and remote button actions.
- **Pen charging indicator** — Fixed an issue where the fully charged indicator remained after the pen was removed.
- **Dolby Atmos** — Addressed issues with applying sound effects and switching profiles.
- **Speakers** — Improved the reliability of left and right speaker channel switching based on screen orientation.
- **Photo Assist** — Restore editing features such as Object Eraser.
- **Mobile Hotspot** — Share the tablet’s Wi-Fi connection with other devices.
- **Tethering** — Improved internet sharing over USB and Bluetooth.

### OTA App

- **Redesigned interface** — Reorganized the OTA app’s main screen and settings menus.
- **Kernel settings** — Added options to change and update kernels and install the KernelSU Next Manager.
- **Patch verification** — Check whether an update was applied successfully.
- **Bug reports** — Capture and attach more detailed diagnostic logs when an issue occurs.
- **Language support** — Improved translations in the OTA app and companion apps.

---

# 📋 Detailed Update Notes

## 01. Kernel Management

- Added a Kernel settings menu to the OTA app’s main screen.
- The 4 supported kernel types are stock, optimized stock, KernelSU Next, and optimized KernelSU Next.
- Enabled kernel changes through the OTA app without rooting the stock kernel.
- You can check which kernel you are running and whether an update is available.
- Checking for updates from an original kernel shows two compatible optimized kernels.
- If you are using an optimized kernel, you can check for the latest update for that same kernel type.
- Separated version management and updates for the ROM and kernel.
- Added checks for device compatibility and installation file integrity before installing a kernel.
- Added an option to revert to the previous kernel after installation and before restarting.
- Bundled the KernelSU Next Manager installer in the OTA app so it can be installed without a separate download.
- The main screen displays a notice when you are not using an optimized kernel.
- Features unsupported by the current kernel are disabled. Selecting one displays a notice.
- Added a separate prompt and timer to show how long the system needs to get ready for the first kernel change.

## 02. System Performance Optimization

- Optimized the system framework and core services for TB371FC hardware.
- Improved how executable code is optimized for SystemUI and the Settings app.
- Applied the speed compilation mode to SystemUI and speed-profile to the Settings app.
- The system now checks app optimization status automatically after a restart and optimizes apps only when needed.
- Improved how system framework executables are stored and arranged to reduce unnecessary processing.
- Improved some operations that caused the system to repeat the same work.

## 03. Graphics and Hardware Compatibility

- Reduced unnecessary logging when drawing screen corners.
- Reduced repeated application of identical graphics filter values.
- Removed some diagnostic logging and redundant processing that occurred on each screen redraw.
- Addressed some errors when accessing Samsung-specific display features (mDNIe).
- Reduced repeated checks for Samsung hardware features unsupported by the device.
- Improved compatibility with Samsung’s performance management service (SSRM) and hardware performance controls (HyPer).
- Addressed repeated calls to unsupported performance controls when apps close.
- Retained the existing Qualcomm-based performance controls and thermal management.

## 04. Bixby Improvements

- Addressed errors during Bixby’s initial setup.
- Addressed errors when enrolling a voice in Bixby and completing initial setup.
- Made Bixby-related menus available in Samsung Settings.
- Added access to power button press-and-hold settings from the OTA app.
- Added a way to check the current power button setting.
- Addressed an issue where waking Bixby by voice launched it in full screen.
- Bixby now opens in a small window when activated by voice.
- Addressed an issue where Bixby did not recognize the user’s question after waking.
- Voice wake and power button launch can now be configured independently.

## 05. Bixby and Google Voice Wake Support

- Supports the Hi Bixby and OK Google wake words.
- Hey Google can also be recognized depending on the enrolled voice model.
- Available on both the optimized stock kernel and the optimized KernelSU Next kernel.
- The Wake word manager app and required components are installed automatically for the supported kernel in use.
- On the optimized stock kernel, voice wake works without root or a separate KernelSU module.
- Improved how voice wake starts when the screen is off or locked.
- Voice wake returns to listening after you finish using the assistant.
- Reduced conflicts when another app is using the microphone or a recording is in progress.

## 06. Wake Word Manager Features and Improvements

- The Wake word manager app lets you choose Hi Bixby, OK Google, or turn off voice wake.
- Added voice enrollment and wake word recognition sensitivity settings.
- Improved the voice recognition score display.
- The voice recognition score dialog no longer opens automatically.
- Addressed an issue that required users to stretch out the wake word during enrollment.
- Hi Bixby enrollment now starts with 3 recordings and asks for 2 more only if needed.
- Enrollment progress and the number of completed recordings now display correctly.
- Addressed an issue where voice enrollment could fail to save after completion.
- Bixby and Google voice models are now encrypted and stored separately on the device.
- Switching wake words preserves the other enrolled voice model.
- Added an option to disable voice wake during media playback.
- Voice wake automatically returns to listening when playback stops or is paused.
- Added a shortcut to Samsung Bixby’s own voice wake settings.

## 07. Face Recognition Improvements

- Applied face recognition HAL V3.
- Improved front camera and preview handling during face enrollment.
- Addressed errors when loading enrolled face data.
- The system now distinguishes between missing face enrollment data and a failure to read existing data.
- Face recognition settings and enrollment status are checked again when the screen is turned back on.
- Addressed an issue where changes to biometric settings were not reflected correctly on the lock screen.
- The system service (services.jar) now checks biometric settings again without requiring a direct change to SystemUI.
- Retained existing face enrollment data and authentication criteria.

## 08. Battery Usage Display Improvements

- Applied battery patch V16.
- Addressed an issue where per-app battery usage did not display correctly in Device Care.
- Improved tracking of screen-on time and actual app usage time.
- Addressed an issue where battery usage did not refresh correctly.
- Improved data handling so the current day’s battery usage history is retained correctly.
- Addressed some compatibility errors when loading battery information.

## 09. Stylus Improvements

- Improved compatibility with AP501U and BTP-131 pens.
- Removed the separate pen search feature. Pair pens through the system Bluetooth settings.
- Improved recognition of AP501U pen button input.
- In Samsung Notes, you can erase handwriting while holding the pen button.
- Reduced input lag when lifting the pen slightly and continuing to write.
- Reduced the delay in rendering consecutive short strokes in Samsung Notes.
- Improved the reliability of the pen button’s remote controls.

### Pen Remote Button Actions

| Button Input | Default Action |
|---|---|
| 1 press | Open or close the pen menu |
| 2 presses | Create a new note |
| 3 presses | Open the note list |

### Pen Overlay Improvements

- Fixed an issue where the fully charged indicator remained after removing the pen from the rear wireless charging area.
- The pen now correctly shows as in use when removed after a full charge.
- Improved indicator behavior when reattaching the pen or turning off the screen.
- Improved the reliability of the pen menu and battery status display.

## 10. Dolby Atmos and Audio Improvements

- Improved compatibility between Dolby Atmos and the device’s audio system.
- Fixed some errors when enabling or disabling Dolby Atmos.
- Profile settings are now applied correctly when switching between Auto, Movie, Music, and Voice.
- Fixed errors caused by Samsung-specific audio controls unsupported by the device.
- Improved the reliability of the service that switches left and right speaker channels when the screen rotates.
- The audio system connection is automatically restored if it drops.
- Prevented multiple instances of the audio effects service from running at the same time.

## 11. Photo Assist Management

- Added Bixby Photo Assist management to Device settings in the OTA app.
- You can check the installed version of Photo Editor.
- Addressed an issue where editing features such as Object Eraser became unavailable after a Photo Editor update.
- You can restore the incompatible Photo Editor version (3.9.10.15) to the previous compatible version (3.9.10.8).
- Restoration proceeds after user consent and system verification.
- Added instructions for turning off automatic updates for Photo Editor in Galaxy Store.

## 12. Mobile Hotspot and Tethering Improvements

### Mobile Hotspot

- Made the Mobile Hotspot menu available in Samsung Settings.
- The tablet can share its Wi-Fi internet connection with other smartphones, tablets, and PCs.
- Mobile Hotspot now works while the existing Wi-Fi connection stays active.
- Supports choosing 2.4GHz or 5GHz as the preferred band.
- Improved how Samsung’s Wi-Fi service detects the TB371FC wireless network device.
- Improved stability when connecting to or turning off the hotspot.

### USB Tethering

- Fixed an issue where USB tethering turned off automatically after being enabled.
- Improved stability on the first connection and when reconnecting.
- Ending USB tethering now correctly restores the previous USB connection state.

### Bluetooth Tethering

- Improved internet sharing with other devices connected over Bluetooth.
- Improved system permissions and network handling for Bluetooth tethering.

## 13. Lock Screen and Knox Matrix Fixes

- Addressed some system service errors when setting a PIN, pattern, or password.
- Addressed an issue where Knox Matrix repeatedly stopped after a password was set.
- Restricted Samsung Fabric’s password verification data sync, which is unsupported on the TB371FC.
- Retained device lock, biometric authentication, and password management features.

## 14. OTA App Redesign

- Improved the main screen design and button layout.
- Standardized button sizes and proportions on the main screen.
- Separated Device settings and Update settings into their own menus.
- Redesigned the dedicated Device settings page.
- Added a dedicated Kernel settings menu to the main screen.
- Unified the design of the kernel update check, change, installation, verification, and wait screens.
- The first-time kernel change prompt displays the remaining wait time and related instructions.
- Addressed an issue where tapping outside the prompt dismissed it unintentionally.
- Renamed the ‘Bixby and side button’ menu to ‘Bixby and power button’.
- Improved the usability of settings for Smart View, memory, Bixby, and Photo Assist.
- Improved pop-up placement and menu alignment in landscape and portrait orientations.
- Added notices for features incompatible with the current kernel.

## 15. Patch Verification Improvements

- You can compare installed system files with the reference files for the update.
- You can check whether the patch was applied successfully.
- Missing and mismatched files are shown separately.
- Shows the current kernel type and whether it is optimized.
- You can check the installation status of the Wake word manager and pen apps.
- Verification now distinguishes between files it cannot check and files that do not match the patch.

## 16. Bug Reports and Log Collection Improvements

- Addressed an issue where some system logs were missing from diagnostics.
- Improved both the OTA app and the system log collector.
- You can choose between full logs and summary logs.
- Full logs now include previously uncategorized system logs.
- Improved collection of recurring and long log entries.
- Multiple diagnostic requests are now processed in order.
- You can check whether log collection failed or recording was interrupted.
- You can review recorded logs, delete them, or attach them to a bug report.
- Improved remote diagnostic requests and patch status checks.
- Updated the diagnostic log analyzer for the latest system configuration and kernel environment.

### How to Record Logs

OTA app → Bug report → New ticket → Device diagnostics

Start recording before the issue occurs, reproduce the issue, then stop the recording.

- Full logs can be recorded for up to 3 minutes, with a 64MiB limit on raw logs.
- The logs available for collection depend on the device permissions.
- If Android requests access to device logs, allow one-time access.
- Full logs may contain personal information. Review them before attaching them.

## 17. Language Support Improvements

- Improved language support in the OTA app.
- Added language support to the Wake word manager and pen apps.
- Added missing translations for menus and notices.
- Improved button alignment and fixed text clipping caused by differences in text length across languages.
- Improved the layout of the donation and bug report buttons in Russian.

**Supported Languages**

Korean / English / Japanese / Simplified Chinese / Traditional Chinese / Vietnamese / Russian

---

# 📌 Additional Information

If you run into an issue after updating, please report it using the Bug report feature in the OTA app.

Include what was happening when the issue occurred, how to reproduce it, and which kernel you are using. This helps us identify the cause and fix it.

Thank you to everyone who continues to provide feedback and help with testing.

# 📱 One UI 9.0 R15.1 Update

**Lenovo Xiaoxin Pad Pro 12.7 (2023) · TB371FC · Android 17 · OTA App 147**

**OneUI9-Optimized V12 · Standard #123 / KernelSU Next #124**

This R15.1 update fixes battery usage display errors and improves camera recording as well as camera compatibility in third-party apps.

It also cleans up some unused pre-installed apps and services on this Wi-Fi-only tablet and enables the aptX HD Bluetooth audio codec.

## 📦 Cleanup of Unused Pre-installed Apps and Services

The cleanup of pre-installed apps and services that was only applied to test units during R15 development has now been added to the R15.1 update.

### Pre-installed App Cleanup

| App | Primary Function |
|---|---|
| Samsung Service Mode | Samsung cellular modem service settings |
| Samsung Modem Diagnostic Tool | Cellular modem logging and diagnostics |
| SIM App Guide | SIM card-related information |
| Carrier Initial Setup | Automatic mobile carrier network setup |
| Partner Bookmarks | Provides default partner bookmarks |
| PhotoTable | Duplicate photo screensaver |
| Google Duo Stub | Pre-installed stub app for installing Google Duo |

### Background Services Disabled

| Service | Primary Function |
|---|---|
| Carrier Wi-Fi | Automatic carrier Wi-Fi configuration |
| IMS Logger | Cellular IMS diagnostic log collection |

- Removes a total of 7 pre-installed apps from the user profile and disables 2 services.
- Original system files and existing user data are preserved.
- Apps updated or manually enabled by the user are excluded from cleanup.
- Updated versions of Google Meet are not removed.
- PhotoTable is kept if you are using the screensaver.
- Apps reinstalled or re-enabled by the user will not be automatically cleaned up in future updates.

※ Even if you restore to a previous ROM version, the per-user installation state of cleaned-up apps will not be automatically restored.

## 🔋 Battery and Device Care

### Battery Protection

- Fixed an issue where the remaining charging time differed between the Battery information screen and the notification shade when Battery Protection is enabled.
- Unified remaining charging time calculations to be based on the user-configured charging limit.
- Fixed an issue where the previous estimated charging time remained displayed after charging paused.

### Battery Usage

- Fixed an issue where daily battery usage and per-app usage records were missing.
- Fixed an issue where some usage records disappeared when disconnecting and reconnecting the charger briefly.
- Fixed an issue where some battery usage records were lost during a reboot.
- Improved daily usage tracking to reflect actual battery consumption even when charging is paused by Battery Protection.
- Improved per-app battery consumption display while charging is paused, based on detectable foreground app usage time.
- Fixed an issue where Wi-Fi packets for some apps were missing from the statistics or counted twice during normal discharging.
- Improved tracking to display power consumption that cannot be clearly attributed to individual apps under **Other**.
- Refined calculation criteria to reflect the battery capacity and power characteristics of the TB371FC.

| Item | Capacity |
|---|---:|
| Typical Battery Capacity | 10,200mAh |
| Design Capacity | 10,000mAh |

Actual usage calculations prioritize the effective full-charge capacity detected on the device.

## 📷 Camera

### Video Recording

- Fixed an issue where the portrait/landscape orientation of videos recorded with the rear camera was saved incorrectly.
- Fixed an issue where the actual recording duration did not match the playback length of the saved video.
- Fixed an issue where Hyperlapse processing was incorrectly applied to standard videos.

### Third-Party App Camera Compatibility

- Fixed an issue in Gemini Live where the camera preview appeared overly red or blue.
- Fixed an issue in some third-party apps where red and blue color channels were swapped.
- Applied the color correction to other apps that use the same camera output configuration as Gemini Live.
- Fixed a color inversion issue occurring with standalone YUV output on the rear camera.

We ran 96 color checks across 32 resolutions for standalone YUV output from the rear camera.

## 🎙️ Microphone and Voice Chat

- Fixed the audio reference path for echo cancellation to address an issue where device audio output fed back into the microphone during voice chat over the speakers.

A user has confirmed that voice chat works properly in the ChatGPT app. Improvements in other voice chat apps require further verification.

## 🎧 Bluetooth Audio

Enabled the previously disabled **aptX HD high-quality codec**.

| Codec | Device Support Status |
|---|:---:|
| SBC | ✅ |
| AAC | ✅ |
| aptX | ✅ |
| **aptX HD** | ✅ Newly enabled |
| LDAC | ✅ |

**Settings → Developer options → Bluetooth → Bluetooth Audio Codec**

Available codecs depend on what your connected earbuds or headphones support.

※ aptX Adaptive is not included in this update.

## ⌨️ Keyboard and Touchpad

**Settings → General management → Touchpad → Tap to click**

- Fixed an issue where touchpad taps were still registered as clicks even when Tap to click was turned off.
- Fixed setting changes in Samsung Settings so they are properly passed to Android's touchpad input handling.
- Improved setting persistence so your changes remain applied after a reboot or after reconnecting the touchpad.
- Preserved physical button clicks, pointer movement, and two-finger scrolling even when Tap to click is disabled.

## 🔄 Device Settings and Updates

- Updated patch verification criteria to match R15.1 system files.
- Improved the UI to separately display the on-device build signature verification result and whether it is registered on the public GitHub verification list.

## ⚡ One UI 9.0 V12 Kernel

| Kernel | Build Number |
|---|---|
| OneUI9-Optimized V12 | #123 |
| OneUI9-KSU-Optimized V12 | #124 |

- Fixed an issue during boot where system files modified by an OTA were applied after the Android runtime initialized.
- Fixed the boot sequence so applying and pre-verifying updated system files completes before Android runtime cache checks.
- Confirmed that 32-bit and 64-bit Android runtime cache files are used properly in the KernelSU Next environment.

## ⚠️ Known Issues and Limitations

- Some Wi-Fi packets and partial wakelock statistics may be missing during protected charging.
- Battery usage records that were not previously collected may not be fully restored.
- Keyboards that convert touch input into mouse clicks on the hardware itself may not be affected by the touchpad setting.
- The high-quality Bluetooth codec has been verified as enabled on the tablet side, but live connection testing with actual earbuds has not been performed yet.

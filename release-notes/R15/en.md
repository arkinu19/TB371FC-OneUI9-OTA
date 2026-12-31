# Happy New Year!

## 📱 One UI 9.0 R15 Update

**Lenovo Xiaoxin Pad Pro 12.7 (2023) · TB371FC · Android 17 · OTA App 146**

Thank you for sharing logs and screenshots and helping us verify across many environments over the past year. We wish you a healthy and joyful new year.

In R15, we reduced delays when switching screens or scrolling apps, and added separate performance modes for each power state. Classic DeX, pen, camera, microphone, battery protection, and kernel updates have also been improved.

## 📢 Please read before updating

- **Install the R15 ROM first, then update to the V11 kernel.** V11 is supported on R15 and later.
- R15 includes both the standard kernel and the KernelSU Next kernel. The OTA app recommends the version matching your current boot base and root status.
- After installing the ROM, please unlock your tablet on the first boot. If the OTA app shows **One more restart is required**, restart again to apply the remaining patches.
- Wait at least 2 minutes after unlocking from the final restart, then proceed with **Finish kernel update**.
- To use 32-bit apps, restart after installing V11 and check the support status in the OTA app.

## 🛠️ If the kernel update does not complete

1. Go to **Settings → Device settings and updates → Update settings → Force reinstall** and reinstall R15.
2. Force reinstall reapplies the system files of your current ROM. Installed apps and personal files in internal storage are kept.
3. Unlock your tablet after booting. If the OTA app prompts for an additional restart, restart once more and unlock again.
4. Wait at least 2 minutes after the final unlock, then try the kernel update again in the OTA app.
5. If it still fails, attach your logs and error screenshots in **Bug report**. Including your current ROM version and kernel build number helps us investigate the cause.

## ⚡ System performance and display responsiveness

- Reduced delays in screen updates after touch input when scrolling through app lists and long screens.
- Adjusted rendering and input processing priorities when returning to the home screen or flipping pages.
- Improved how the first frame appears when expanding or collapsing the notification panel and Quick Settings.
- Improved how required services are prepared the first time you open the Bixby voice mini window.
- Tuned boost behavior so unnecessary acceleration does not continue when the screen is off or the device temperature is high.

## 🎛️ Performance modes by power state

**OTA app → Device settings → UI optimization → Enable performance optimization**

- Enabled by default. Please restart your tablet after toggling this switch.
- You can assign a different performance mode to normal use, while charging, and One UI Power saving mode.
- If Power saving mode is turned on while charging, the Power saving setting takes priority. Turning it off returns to the mode for your current power state.
- Switching modes alone does not require a restart. On our test device, switching took up to about 30 seconds.

| Usage state | Default mode |
|---|---|
| Normal use | Dynamic |
| While charging | Optimized |
| One UI Power saving mode | Balanced |

- **Dynamic** · Automatically adjusts boost duration based on touch response, screen motion, and task wait times.
- **Optimized** · Maintains fast response for app launches and screen transitions.
- **Balanced** · Keeps boost duration shorter to balance responsiveness and power consumption.
- **Maximum** · Keeps boost duration longer. CPU and GPU clocks are not locked, and thermal protection remains active.

## 📊 Test device benchmark results

The variable refresh rate cap was set to 120Hz and 144Hz, respectively. Reduction shows how much the late-frame rate decreased compared with **optimization turned off at the same refresh rate**.

**120Hz adaptive**

| Performance mode | Late frames | Delay reduction | Battery drain |
|---|---:|---:|---:|
| Off | 11.33% | Baseline | 38 mAh |
| Dynamic | 4.58% | 59.6% | 42 mAh |
| Optimized | 4.97% | 56.1% | 45 mAh |
| Balanced | 5.69% | 49.8% | 46 mAh |
| Maximum | 4.00% | 64.7% | 47 mAh |

**144Hz adaptive**

| Performance mode | Late frames | Delay reduction | Battery drain |
|---|---:|---:|---:|
| Off | 13.45% | Baseline | 48 mAh |
| Dynamic | 7.90% | 41.3% | 60 mAh |
| Optimized | 5.34% | 60.3% | 53 mAh |
| Balanced | 8.45% | 37.2% | 49 mAh |
| Maximum | 5.00% | 62.8% | 51 mAh |

- We measured home transitions, launching the Bixby voice mini window button, the notification panel, Quick Settings, the Settings list, the pen app, YouTube, and Morphe YouTube scrolling.
- Each of the 8 tasks was run 5 times per refresh rate and mode, for 400 runs in total. We tallied the percentage of frames that missed their display deadline out of all 75,606 frames.
- Battery drain was measured once for 230 seconds per condition with Power saving off and external power disconnected. Home screen idle time between tasks is included.
- With the adaptive limit set to 120Hz, Dynamic used less battery and missed fewer frame deadlines than Optimized. At 144Hz, Dynamic used more battery and missed more deadlines.
- Results may vary by app and environment. You can compare both the Off baseline and the Optimized baseline under **Device settings → UI optimization → Performance mode benchmark results**.

## 📦 Automatic core app optimization after updates

- After an OTA update boot, the compilation state of 6 core apps is checked. Speed compilation is reapplied only where needed.
- The targets are System UI, One UI Home, Pen Helper, Bixby, stock YouTube, and Android System WebView.
- Battery level, temperature, free storage, and Power saving state are checked before running. Already optimized apps are not compiled repeatedly.
- Turning off performance optimization stops automatic recovery. Apps that are already compiled keep their current state.
- Morphe YouTube was included in the scroll measurements but excluded from automatic compilation.

## 🖥️ Classic DeX and window sizing

**OTA app → Device settings → Display and photos → Use Classic DeX**

- When entering Classic DeX, the top status bar is hidden and the workspace area is adjusted so maximized apps do not overlap the bottom taskbar.
- Fixed an issue where the status bar and window title bar overlapped when returning from Classic DeX to standard DeX.
- Added **Quick Settings panel size** and **Volume panel size** alongside the existing taskbar, app icon, font, and notification panel size settings.
- You can separately resize the panel opened by tapping Wi-Fi or battery at the bottom right and the panel opened by tapping the speaker icon.
- Notification panel, Quick Settings panel, and volume panel sizes can each be adjusted from 100–200% in 5% steps. The default is 160%.
- Pressing the hardware volume keys now shows only the horizontal DeX volume panel at your chosen size. Fixed the path where the standard tablet volume panel appeared alongside it.
- The volume panel in standard tablet mode remains unchanged. Previously set sizes are kept even after toggling Classic DeX off and back on.

## 🖊️ Pen Helper and Air Command

- Added a **Show pen pointer** switch directly below **120Hz while using pen** in the pen app.
- Turning it off hides only the pointer when hovering the pen near the screen. Hover detection and writing input remain active.
- Fixed an issue where triggering Air Command right after touching the screen with the pen opened the quick menu first.
- The fallback settings screen shown when the pen app cannot open directly is now also provided in 7 languages.

## 📷 Camera and QR codes

- In the rear camera standard Photo mode, live preview frames are ordered properly to reduce stutter, ghosting, and flickering.
- Fixed an issue where red and blue were swapped in the preview, such as blue lighting appearing reddish.
- Improved returning to autofocus after zooming in or out.
- Restored the libraries and analysis files required for **Shot suggestions**. Fixed the app crashing when opening the camera with this feature enabled.
- Fixed an issue where preview frames were not passed to the QR code analyzer in the default Photo mode of Samsung Camera.

## 🔦 Flashlight and microphone

- When used with the V11 kernel, flashlight brightness can be adjusted across levels 1–5.
- Fixed an issue where dragging the slider while the flashlight was on caused it to turn off and back on at each step or interrupted dragging.
- Adjusted behavior so changing brightness while the flashlight is off does not unexpectedly turn it on.
- Improved issues where recordings sounded choppy or quiet in apps using the built-in microphone, and checked mono and stereo input.

## 🔋 Battery protection and remaining charge time

**Settings → Battery → Battery protection → Maximum**

- Added 50%, 60%, and 70% to the charging limit options. You can now choose from **50%, 60%, 70%, 80%, 85%, 90%, 95%**.
- Charging stops when the selected limit is reached and resumes when battery level drops 2%p below the limit. For example, with an 80% limit, charging resumes at 78%.
- In Maximum mode, the remaining charge time on the lock screen and notifications is calculated to the selected limit rather than 100%.
- For example, at 83% with an 85% limit, only the time needed to charge the remaining 2%p is shown. Actual time varies with charging speed and temperature.

## 🔄 OTA app and patch verification

- Added a progress bar and percentage to the **Integrity check** step during update installation. Completion is no longer shown before file verification finishes.
- Moved **Verify patches** from Device settings to directly below **View test updates** on the OTA app main screen.
- Applied files are checked against the official patch list registered on GitHub. If an installed app or loader differs from the published version, the reason is shown.
- When an additional restart is needed, patches that have not yet been applied are listed. Fixed text where the previous ROM version name remained in some languages.
- Fixed an issue in light theme where only the top bar of Device settings and Verify patches appeared dark.
- Fixed an issue where some OTA app menus appeared in English when both Korean and English were enabled. Kernel recovery and pen settings guides were also retranslated.

## Google Play Integrity notice

- Current verified results are **Basic passed, Device and Strong not passed**. Some banking and payment apps requiring higher verdicts may be restricted.
- Bootloader lock and Verified Boot status are separate from Google Play Integrity verdicts. Installing V11 does not guarantee passing Device or Strong.

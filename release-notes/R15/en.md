# Happy New Year!

## 📱 One UI 9.0 R15 Update

**TB371FC · Android 17 · R15 · OTA App 146**

## 📢 Notice

- **Please install R15 first, then update to the V11 kernel.** Unlock your device after each restart, and restart once more if the OTA app prompts for an additional restart.
- **If the kernel update does not proceed,** go to Settings → Device settings and updates → Update settings → **Force reinstall** to reinstall R15. Your user data will not be erased during this process.
- After the final restart, wait at least 2 minutes after unlocking for the first time before retrying the kernel update. If it still fails, please attach logs and a screenshot of the error in your bug report.
- Google Play Integrity currently passes **Basic** only. Apps that require Device or Strong integrity may be restricted.

## Performance and Battery

- Reduced frame delays during touch input and screen transitions. Also improved home screen transitions and the first launch of the Bixby voice mini window.
- You can turn performance optimization on or off in Device settings → UI Optimization. Please restart after changing this setting.
- You can assign Dynamic, Optimized, Balanced, or Maximum separately for normal use, when a charger is connected, and in power saving mode. The defaults are Dynamic, Optimized, and Balanced in that order, and power saving mode takes priority.
- You can check late-frame rates and battery consumption measured on a test device in 120Hz and 144Hz adaptive modes in the performance mode guide. Actual results vary depending on your usage environment.
- After an OTA update, the compilation status of 6 key apps is checked and automatically repaired when needed.
- Added 50%, 60%, and 70% options to the maximum charge limit in Battery protection. Remaining charging time on the lock screen and notifications is now displayed based on the selected charge limit.

## DeX and Pen

- Fixed an issue where the status bar and window title bar overlapped when switching from Classic DeX to standard DeX.
- In Classic DeX, you can independently scale the notification panel, quick settings panel, and volume panel from 100–200%. Even when pressing the physical volume keys, only the DeX volume panel appears at the configured size.
- Added an option to hide the pointer when hovering the pen close to the screen. Fixed an issue where the quick menu opened first when launching Air Command after tapping with the pen.

## Camera and Audio

- Improved rear camera live preview stuttering, afterimages, and swapped red and blue colors. Also improved zoom, autofocus, and QR code recognition.
- Restored the libraries required for Shot suggestions to fix an issue where the camera closed when enabling the feature.
- On the V11 kernel, you can adjust flashlight brightness across levels 1–5 with the slider without turning the flashlight off.
- Improved audio dropouts and low recording volume when recording with the built-in microphone.

## Updates and Patch Verification

- Progress is now displayed while verifying the integrity of the update file.
- Moved **Verify patches** from Device settings to directly below **View test updates** on the OTA app main screen.
- Improved verification to check the boot base and kernel fingerprint against a signed list on GitHub, and to confirm kernel installation and 32-bit app support status after restarting.

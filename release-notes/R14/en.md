# Please read before installing

- You can update directly from official R13 v36 (app 117) to R14 v37 (app 141). A full update removes existing standalone patches. The integrated changes listed below are applied by default, so do not reinstall the R13 patches.

- In Settings, “Software update” has been renamed to **Device settings and updates**. You can find it directly below “Warranty and care”.

- If you’re prompted to restart because a patch is missing, **unlock the device, restart it one more time, and unlock it again after it boots.** Check the result in “Verify patches”. If system files are missing or installation was interrupted, do not force the update.

## Display, DeX and wireless connections

- Removed the 72fps cap that applied when closing apps at 144Hz. The status bar now draws first. Actual frame rates depend on the app and the state of the device.

- Added **classic DeX** under “Device settings → Display and photos”. It’s off by default. The taskbar, app icon size, and text size can be adjusted separately.

- Fixed the “Pending restart” message that remained after setting up external or wireless DeX and restarting.

- Added a button to remove a separately installed One UI Home update if it prevents classic DeX from starting. **Removing the update manually resets your home screen layout, folders, widgets, and settings. This cannot be undone.** It may also affect the home screens of other users and Secure Folder, so back up your data first. The OTA update alone does not remove it.

- Integrated Smart View 1.1 to improve Second Screen when receiving a display from a Galaxy device or Windows PC on the tablet.

## Keyboard and pen

- Integrated pogo keyboard Fn 1.0. Adjusted the keys for toggling the touchpad, searching with Finder, and switching DeX modes.

- Some Bluetooth pens are no longer mistaken for physical keyboards. Fixed Samsung Keyboard failing to open when tapping a text field with a pen. The keyboard may still briefly disappear when reconnecting the pen. Exiting the screen saver no longer reapplies pen mode unnecessarily.

- Restored pen handwriting in Samsung Keyboard so you can write directly in supported text fields. You may need to download handwriting data for your language.

- Added “Write text with pen” to the pen app. You can copy handwritten text, switch keyboards, or open settings.

- Fixed an issue in the pen app where it incorrectly showed rear wireless charging when you used Tab Pen Plus or charged the pen via USB. Improved the status display when switching or reconnecting pens.

## Samsung Camera 1.1

- Fixed Pro mode so manual white balance (WB), ISO, and exposure compensation (EV) are reflected in the captured photos. The blue tint was reduced in a test photographing a white object.

- Fixed crashes when using touch focus or opening filters for the rear camera, and fixed saving photos at 16:9 and 1:1 aspect ratios.

- Fixed an issue that prevented panorama capture from starting and improved how multiple shots are stitched and saved as one photo.

- Adjusted frame handling at automatic and fixed Hyperlapse speeds to reduce delays when stopping a recording and visual corruption in saved videos. The change was verified with a silent FHD video recorded on the rear camera at automatic speed.

## Bixby Vision and voice

- Fixed a zoom error that occurred when the device owner opened the camera in the original Bixby Vision and integrated the 1.1 patch that uses the Galaxy Tab S7 recognition model. Improved stability when starting object recognition and live text mode. Live object analysis and Korean voice output were verified. Object recognition accuracy and text extraction results were not verified.

- If features such as color detection speak in another language, search Settings for “Text-to-speech” and download your preferred voice under “Samsung TTS settings → Install voice data”. The Korean voice pack is not included in the OTA and is also available from Galaxy Store.

## Gaming and charging

- Integrated the Vision and Hub 1.0 patch to fix error 101 on the Gaming Hub home screen. If the app is missing, install it from Galaxy Store. If a game does not appear in the list, add it manually under “My games → Library → More options → Add games”.

- Integrated game detection 1.0. On the device owner’s account, Samsung Game Manager recognizes apps that Android classifies as games. Support from Samsung servers and automatic Game Booster launch are not guaranteed.

- Added support for Game Booster’s requests to pause charging. This requires at least 25W of negotiated PD PPS power and at least 20% battery. Charging pauses through Game Booster were not verified.

- Added a **Device settings → Performance → Pause charging while gaming** switch for the device owner. It’s off by default. Pausing and resuming charging via this switch were verified.

- The separate switch requires a PD PPS charger and at least 20% battery. It pauses battery charging when a recognized game is in the foreground and the screen is on. The game’s pause request is cleared when you leave the game, unplug the charger, or after 4 hours. Battery protection remains active. Hardware power isolation has not been verified.

## USB and audio

- Reduced repeated USB disconnections during boot. If file transfer is the default USB mode but only USB debugging is active after reconnecting, the system restores file transfer once you unlock the device. It preserves any mode you selected manually.

- Integrated LDAC 1.1 and fixed issues where LDAC headphones connected using AAC or produced noise when switching codecs. Reduced unnecessary retries when speaker amplifier control fails during screen rotation.

## Samsung apps

- Adjusted Samsung app compatibility to address the missing “Receive data” option in Smart Switch. The menu and data transfers have not been verified on a device.

- Applied separate compatibility fixes for the AI features in Samsung Internet and Vietnamese speech recognition in Bixby.

- Fixed an issue in the Phone app’s landscape layout where the keypad shifted or overlapped on-screen instructions when entering or deleting digits.

- SmartThings and Drawing Assist use the region setting when country information is missing. Device control reloads the app list if a registered SmartThings entry disappears from “Manage apps”.

- If Samsung Health closes while counting steps, check the “Physical activity” permission. If the permission is missing, the device owner sees directions to App info. The permission is not granted automatically.

## Updates and patch verification

- Added official R13 to the list of versions you can restore. The existing forced reinstall option is also available in R14. The R14 installer blocks standalone patches that replace early boot files or SELinux policies.

- At boot, the system checks the policy and cache before applying **SELinux Enforcing**. If the policy cannot be applied or the boot process fails to finish, the system may start in Permissive mode during recovery. Check the current status in “Verify patches”.

- Expanded the existing 27 entries in “Verify patches” with 34 more. Checks include Game Manager, keyboard keymaps, screen reception and camera files, the Knock On service, recognition models, policies, the pen assistant, and the wake word management app. Device-specific alternatives count as one entry. The wake word module is checked only if installed, so the total can vary.

- Files for standalone patches with an installation record are also checked by patch ID and version. Unreadable files are not counted as matches. This check confirms that files were applied. Testing how each feature works is a separate task.

- If a pending patch requires a restart, the app banner and confirmation dialog show the unlock instruction in red, and the system notification also carries a red indicator. This prompt was verified on a virtual device.

## Boot and system stability

- Fixed boot issues where network services failed to start or system module permissions caused an extra restart. The video processing service (VPP) now also recovers at boot.

- The system verifies the R14 ART compilation cache before reusing it and checks files in parallel. It may recompile on the first boot. Any reduction in actual boot time has yet to be verified.

- The system works with the V8 kernel to track network usage. If the temporary performance boost on input is set to 250ms, its duration is increased to 480ms.

- Integrated maximum power saving mode 1.0 and fixed an issue that caused the system to restart when it could not read the app list. In that case, some restrictions that depend on the list are skipped.

## Touch response and variable refresh rate improvements

- Reduced brief touch interruptions when scrolling for the first time after a period of inactivity.

- The built-in display now passes through 120Hz automatically when switching from 30Hz idle to 144Hz. This applies when the maximum refresh rate is 144Hz and the minimum setting is below 120Hz. The system also prepares for this transition when idle at 60Hz.

- To synchronize touch input with the display transition, the system confirms that the display is running at 120Hz twice in a row before lifting the temporary cap. Android then selects a refresh rate up to 144Hz. Short touches may end at 120Hz.

- Long gaps between touch reports are less common during the first drag. The system applies no new cap during continuous scrolling that is already running at 144Hz.

- Retained 30Hz idle and variable refresh rates up to 144Hz. The refresh rate briefly rose while the display was idle. Power consumption was not compared.

- Retained automatic switching to 120Hz when using the pen, as well as the user’s refresh rate settings. Long-term behavior when also using a pen still needs to be verified.

- This runs within Android and requires no separate background app or continuously running monitoring script.

### Measured touch response before and after the change

| Metric | Before | After |
| --- | --- | --- |
| Refresh rate transition policy¹ | 30→144Hz | 30→120→144Hz |
| Longest touch report interval during the first scroll | 23.10ms | **8.56ms** |
| Median of the longest touch report interval per first scroll¹ | 18.77ms | **8.39ms** |
| First gestures with a gap longer than 10ms | 6 of 6 | **0 of 6** |
| Maximum display refresh rate | 144Hz | 144Hz |
| Idle display refresh rate | 30Hz | 30Hz |

### Finger scrolling measurements after the change

| Time without touching the screen | Longest touch report interval |
| --- | --- |
| 10.11 seconds | 8.39ms |
| 7.16 seconds | 8.32ms |
| 7.87 seconds | 8.42ms |
| 9.17 seconds | 8.56ms |
| 9.89 seconds | 8.37ms |
| 7.78 seconds | 8.40ms |

- **The median of the longest touch report interval per first scroll fell by about 55%.¹**

- Across 12 finger gestures recorded over 60 seconds, no touch report interval exceeded 10ms.

- All 3 separate automated scrolling tests confirmed the 30→120→144Hz transition and the return to 30Hz idle.

- In hands-on testing, the user did not notice any interruption during the first scroll.

> ¹ On the TB371FC, we recorded the longest touch report interval for each first scroll and compared the medians of 6 trials per configuration. The baseline used unreleased test kernel #97, and the idle time before the first trial is unknown. The updated configuration used R14 app 141 with #93. The kernel and gesture duration differed between the configurations, so the results cannot be used for a direct comparison with official R13 or to quantify the improvement from the kernel alone. In 2 of the 6 trials after the change, we observed the full 30→120→144Hz transition before the finger lifted. In 4 trials, the display was already at 120Hz just before the touch. In the trial with a 7.16-second idle period, 144Hz was observed just after the finger lifted. The roughly 55% change does not represent a reduction in overall touch latency. Results may vary with test conditions and usage patterns.

## Update app and diagnostics

- Added kernel release notes and previous update history to “Notices and release notes”. Web links are now clickable in notices, update history, and inquiries.

- Improved translations of the kernel installation guide. Restart prompts and update history are available in Korean, English, Japanese, Simplified and Traditional Chinese, Vietnamese, and Russian.

- Within the scope you consent to, diagnostics distinguish USB and PD power, external displays, SSD and NTFS, pen, screen, audio, power, and boot issues. The kernel and ROM logs also include more information. Diagnostics are resent in the older format when the receiver requires it.

- Error logs from the previous boot are read on a limited basis only when you request the full logs. They are excluded from automatic uploads.

## Optional installation · Kernel V7 → V8 R22

- I tested writing to NTFS drives using my USB storage device with an SSD controller and my external M.2 drive. **Writing to other external drives may result in data loss.** Back up your important data first. Before writing anything important, save a disposable test file, open it again and check that its contents are intact.

- Official V7 builds #64 without root and #65 with KernelSU Next are followed by **#93 without root** and **#94 KernelSU Next**, respectively. Both builds include the changes below. On a compatible R13 base, the “Finish R14 update” prompt recommends a kernel based on your current root status after you unlock the device. If you skip installation, your current kernel stays in place.

- Installation requires free storage and at least 35% battery, or at least 15% while charging. Entering the confirmation code triggers another device compatibility check before installation. Verify that the kernel was applied after restarting. Restoring only the ROM can leave the kernel in place, so restore the previous kernel separately if needed.

- V7 reported version 4.19.157, while its source was at the 4.19.235 level. V8 incorporates Linux 4.19.325 fixes and reports the matching version. External kernel modules installed separately may be incompatible.

- Retained the V7 fix for touch interruptions when switching to 144Hz. The intermediate 120Hz step on the first scroll is part of the R14 ROM. When you turn on the screen, it now lights up before touch input is ready. Input may briefly lag just after the screen turns on. Communication errors with the keyboard controller when entering or resuming from sleep were also reduced.

- Fixed an error when One UI queried the number of files in use on F2FS storage. Improved handling of missing Wi-Fi channel information.

- When used with R14, the kernel restores per-app GPU activity time and network traffic statistics for sent and received data. It also improves reporting for low-memory events, shared buffer (DMA-BUF) usage, and the time spent by tasks that prevent the device from entering sleep.

- Extended BPF support to reduce errors when initializing statistics collection. Allocating memory ahead of time reduces allocation warnings and increases the memory reserved by the kernel.

- Enabled FUSE BPF for shared storage while preserving each app’s folder access permissions.

- V7 capped USB speeds at 5Gbps when connected to a PC. In V8, the tablet also caps speeds at 5Gbps when acting as a USB 3 host for external storage. This reduces the repeated transfer errors and reconnections seen on 10Gbps connections.

- Improved connection handling for hubs that use USB 3 and DisplayPort together. Improved touch detection and PD power negotiation on some USB-C monitors with their own power supply. On first connection, the touch device may register again or the display signal may briefly drop.

- Added UAS support for USB storage. Some SanDisk CZ880 and RTL9210B-CG devices use BOT in certain versions for transfer compatibility. Also fixed a warning that could occur while disconnecting storage when several drives were connected.

- On a supported official R13 base, V8 R22 automatically prepares NTFS read and write access for USB drives at boot and supports UTF-8 file names. Other bases retain their previous behavior. This does not add NTFS writing to microSD cards.

- Apps need access to the selected folder. Writing may be restricted on volumes that were not cleanly unmounted or are in hibernation. Some hubs may report a capacity of 0 or interrupt transfers. Connect the SSD directly where possible and eject it safely.

- An earlier 141 test build booted with SELinux Enforcing on both kernels after the R13 → R14 update. On #93, an ordinary app wrote, reread and deleted files on a physical NTFS drive during one connection. Data retention after reconnection and the same storage test on #94 remain unverified.

## Testing status

- On-device checks are still pending for Drawing assist, restoring the SmartThings list, switching ultra power saving on and off, DeX status, removing One UI Home updates, pogo Fn keys, the Tab Pen Plus charging indicator and restoring USB file transfer. Smart View reception was tested in 1.0. The integrated 1.1 files were checked.

- Finger scrolling on the non-root #93 test device showed the 30Hz → 120Hz → 144Hz transition. The fix for Bluetooth pens being mistaken for physical keyboards was checked on a PC. Reconnecting a physical pen remains unverified.

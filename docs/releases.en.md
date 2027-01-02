[한국어](releases.md) · **[English](releases.en.md)** · [日本語](releases.ja.md) · [简体中文](releases.zh-CN.md) · [繁體中文](releases.zh-TW.md) · [Tiếng Việt](releases.vi.md) · [Русский](releases.ru.md) · [Українська](releases.uk.md)

# TB371FC · OTA release notes

[← Update guide](README.en.md)

[v36](#v36) · [v34](#v34) · [v33](#v33) · [v32](#v32) · [v29](#v29) · [v28](#v28) · [v27](#v27) · [v26](#v26) · [v25](#v25) · [v24](#v24) · [v23](#v23) · [v22](#v22) · [v21](#v21) · [v20](#v20) · [v15](#v15) · [v14](#v14) · [v12](#v12) · [v11](#v11) · [v10](#v10) · [v9](#v9) · [v8](#v8) · [v6](#v6) · [v5](#v5) · [v4](#v4)

## v36

**[R13 · v36](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v36)** · 2026-12-25

[R13 · One UI 9.0](../release-notes/R13/en.md)

## v34

**[R12.2 · v34](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v34)** · 2026-12-23

[R12.2 · One UI 9.0](../release-notes/R12.2/en.md)

## v33

**[R12.1 · v33](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v33)** · 2026-12-23

[R12.1 · One UI 9.0](../release-notes/R12.1/en.md)

## v32

**[R12 · v32](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v32)** · 2026-12-21

[R12 · One UI 9.0](../release-notes/R12/en.md)

## v29

**[R11.1 · v29](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v29)** · 2026-12-19

[R11.1 · One UI 9.0](../release-notes/R11.1/en.md)

## v28

**[R11 · v28](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v28)** · 2026-12-18

[R11 · One UI 9.0](../release-notes/R11/en.md)

## v27

**[R10 · v27](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v27)** · 2026-12-16

[🔴 R10 · One UI 9.0](../release-notes/R10/en.md)

## v26

**[R9.3 · v26](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)** · 2026-12-14

**Notes**

- This is a cumulative update including all previous fixes from R9 (v23), R9.1 (v24), and R9.2 (v25).
- zRAM size changes take effect after reboot. If you already changed it, your setting stays preserved automatically (otherwise the default 12 GB is kept).

**What’s new in R9.3**

1. **Improved Smart View (Miracast) wireless display compatibility**
   - Fixed an issue where Smart View connections failed on wireless dongles, monitors, and TVs advertising HDCP 2.x, allowing reliable standard non-HDCP Miracast connections.
   - Because wireless HDCP is not supported, DRM-protected videos (such as Netflix) cannot be played over wireless mirroring.
2. **Added Smart View 1080p 60fps support and 30fps / 60fps selector**
   - Enables 1080p 60fps streaming on compatible displays to reduce latency and improve smoothness.
   - Choose between 60fps (Smooth · Low latency) and 30fps (Stability · Battery saver) in Software update → Menu → Smart View frame rate. Changes apply on the next connection without rebooting.

---

**Included R9 – R9.2 combined updates**

1. **Restored Device Care battery usage statistics**
   - Per-app battery usage, screen-on/off duration, and historical interval records now display properly and persist across reboots.
2. **Dolby Atmos and Samsung Equalizer support**
   - Improved the audio processing path so stock Dolby Atmos and Samsung Equalizer work together without conflict.
3. **Face recognition stability improvements**
   - Added automatic recovery if the face recognition service stops, and improved enrollment persistence and camera exception handling.
4. **Samsung Notes pen button eraser support and remote button activation**
   - Press the side button of the built-in stylus for eraser and remote button actions in Samsung Notes (tested only with BTP-131).
5. **Persistent USB debugging setting and MTP/PTP fix when USB debugging is OFF**
   - Preserved USB debugging on/off selection across reboots and fixed File Transfer (MTP) / PTP failures when USB debugging is disabled.
6. **Added zRAM memory settings and fixed lockscreen/reboot reset**
   - Change zRAM size (4 / 6 (Recommended) / 8 / 12 GB) and view on-device benchmark results directly in the OTA app.
   - Improved the storage path so saved zRAM settings load before screen unlock on PIN/pattern/password-protected devices instead of resetting to 12 GB.
7. **Updated OTA app patch status verification**
   - Verifies all 23 components including Dolby Atmos, Samsung Equalizer, zRAM script, and Wireless Display module.
8. **On-demand diagnostic requests in Bug Report chat and collector improvements**
   - Added in-chat [Allow & Send] / [Decline] diagnostic requests with decline/failure reporting, fixed chat card layout, improved root collector reliability, and added kernel info & anonymous user ID metadata.

[TB371FC_OneUI9.0_R9.3_v26_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v26/TB371FC_OneUI9.0_R9.3_v26_OTA.zip)

SHA-256 `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`

## v25

**[R9.2 · v25](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v25)** · 2026-12-14

**Notes**

- This is a cumulative update including all previous fixes from R9 (v23) and R9.1 (v24).
- zRAM size changes take effect after reboot. If you already changed it, your setting stays preserved automatically (otherwise the default 12 GB is kept).

**What’s new in R9.2**

1. **Added on-demand diagnostic log requests in Bug Report chat**
   - When a developer requests targeted diagnostics in a Bug Report ticket, you can choose [Allow & Send] or [Decline] directly in chat.
   - Declined requests and failed collections are also reported back to the chat with the reason.
2. **Improved root diagnostic collector reliability**
   - Fixed a storage cache conflict that could cause consecutive diagnostic requests to fail.
   - Prevented uploading an empty ZIP when a requested file or directory does not exist, reporting the exact reason instead.
3. **Improved diagnostic request card layout in chat**
   - Fixed a chat bubble layout issue where diagnostic request messages were squeezed to the narrow width of the action button or status badge.

---

**Included R9 / R9.1 combined updates**

1. **Restored Device Care battery usage statistics**
   - Per-app battery usage, screen-on/off duration, and historical interval records now display properly and persist across reboots.
2. **Dolby Atmos and Samsung Equalizer support**
   - Improved the audio processing path so stock Dolby Atmos and Samsung Equalizer work together without conflict.
3. **Face recognition stability improvements**
   - Added automatic recovery if the face recognition service stops, and improved enrollment persistence and camera exception handling.
4. **Samsung Notes pen button eraser support and remote button activation**
   - Press the side button of the built-in stylus for eraser and remote button actions in Samsung Notes (tested only with BTP-131).
5. **Persistent USB debugging setting and MTP/PTP fix when USB debugging is OFF**
   - Preserved USB debugging on/off selection across reboots and fixed File Transfer (MTP) / PTP failures when USB debugging is disabled.
6. **Added zRAM memory settings and fixed lockscreen/reboot reset**
   - Change zRAM size (4 / 6 (Recommended) / 8 / 12 GB) and view on-device benchmark results directly in the OTA app.
   - Improved the storage path so saved zRAM settings load before screen unlock on PIN/pattern/password-protected devices instead of resetting to 12 GB.
7. **Updated OTA app patch status verification**
   - Added the R9/R9.1 patch items (Dolby Atmos, Samsung Equalizer, zRAM script, etc.) so all 23 components can be verified.
8. **Improved Bug Report metadata and diagnostic logs**
   - Displays active kernel info and an anonymous user ID, collects Dolby Atmos, Samsung Equalizer, zRAM, USB/MTP, and battery statistics logs, and speeds up collection.

[TB371FC_OneUI9.0_R9.2_v25_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v25/TB371FC_OneUI9.0_R9.2_v25_OTA.zip)

SHA-256 `357124c7f0c92fc9d5b48e060a43e315b0bef7bb606a826ab4271cccdfcb9aca`

## v24

**[R9.1 · v24](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v24)** · 2026-12-14

**Notes**

- This is a cumulative update including all previous fixes up to R9 (v23).
- If you already changed your zRAM size, your setting will stay preserved automatically after updating and rebooting.

**What’s new**

1. **Fixed zRAM settings resetting on lockscreen / reboot**
   - Fixed an issue where changing zRAM size or rebooting on devices with a PIN, pattern, or password caused it to revert to the default (12 GB).
   - Improved the storage path so the saved setting loads properly during boot before screen unlock.
2. **Fixed File Transfer (MTP) / PTP failures when USB debugging is OFF**
   - Fixed issues where USB options would not appear or file/photo transfer failed when connecting to a PC or rebooting with USB debugging disabled.
3. **Updated OTA app patch status verification**
   - Added the 7 R9/R9.1 patch items (Dolby Atmos, Samsung Equalizer, zRAM script, etc.) to the verification list so all 23 components can be checked.
4. **Enhanced Bug Report diagnostic logs**
   - Added Dolby Atmos, Samsung Equalizer, zRAM, USB/MTP, and battery statistics diagnostics to Bug Reports and improved collection speed.

---

**R9 · TB371FC One UI 9.0 update**

**Notes**

- This is a cumulative update including all previous fixes up to R8.2 (v22).
- zRAM size changes take effect after reboot. If left unchanged, the default (12 GB) is kept.

**What’s new**

1. **Restored Device Care battery usage statistics**
   - Per-app battery usage, screen-on/off duration, and historical interval records now display properly.
   - Previous battery usage history is preserved across reboots.
2. **Dolby Atmos and Samsung Equalizer support**
   - Improved the audio processing path so stock Dolby Atmos and Samsung Equalizer work together without conflict.
3. **Face recognition stability improvements**
   - Added automatic recovery if the face recognition service stops.
   - Improved enrollment data persistence and camera exception handling.
4. **Samsung Notes pen button eraser support and remote button activation**
   - Press the side button of the built-in stylus to use the eraser and remote button actions in Samsung Notes.
   - Tested only with the BTP-131 stylus.
5. **Persistent USB debugging setting**
   - Your USB debugging on/off selection now stays preserved across reboots instead of resetting.
6. **Added zRAM memory settings**
   - You can change the zRAM size (4 / 6 (Recommended) / 8 / 12 GB) and view on-device benchmark results directly in the OTA app.
7. **Improved Bug Report metadata display**
   - Both the Bug Report screen and submitted reports now display your active kernel information and an automatically assigned anonymous user ID.

[TB371FC_OneUI9.0_R9.1_v24_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v24/TB371FC_OneUI9.0_R9.1_v24_OTA.zip)

SHA-256 `7888307ad7972d6e4adf44c22d0ecf73a7600bccda69908f44e0d51d5fdcc7d0`

## v23

**[R9 · v23](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v23)** · 2026-12-14

**Notes**

- This is a cumulative update including all previous fixes up to R8.2 (v22).
- zRAM size changes take effect after reboot. If left unchanged, the default (12 GB) is kept.

**What’s new**

1. **Restored Device Care battery usage statistics**
   - Per-app battery usage, screen-on/off duration, and historical interval records now display properly.
   - Previous battery usage history is preserved across reboots.
2. **Dolby Atmos and Samsung Equalizer support**
   - Improved the audio processing path so stock Dolby Atmos and Samsung Equalizer work together without conflict.
3. **Face recognition stability improvements**
   - Added automatic recovery if the face recognition service stops.
   - Improved enrollment data persistence and camera exception handling.
4. **Samsung Notes pen button eraser support and remote button activation**
   - Press the side button of the built-in stylus to use the eraser and remote button actions in Samsung Notes.
   - Tested only with the BTP-131 stylus.
5. **Persistent USB debugging setting**
   - Your USB debugging on/off selection now stays preserved across reboots instead of resetting.
6. **Added zRAM memory settings**
   - You can change the zRAM size (4 / 6 (Recommended) / 8 / 12 GB) and view on-device benchmark results directly in the OTA app.
7. **Improved Bug Report metadata display**
   - Both the Bug Report screen and submitted reports now display your active kernel information and an automatically assigned anonymous user ID.

[TB371FC_OneUI9.0_R9_v23_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v23/TB371FC_OneUI9.0_R9_v23_OTA.zip)

SHA-256 `81939bf5508493ca4712c782ca3c76fd34f4f038339482be0038f31a48f37f66`

## v22

**[R8.2 · v22](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v22)** · 2026-12-12

**Notes**

- Device diagnostics aren’t uploaded until you tap “Send.”

**What’s new**

1. Improved device diagnostics in Bug Report. You can record diagnostic activity for up to three minutes without including sensitive information.
2. Adjusted the spacing between diagnostic buttons in the new report form. The pen diagnostics menu now opens right above its button.
3. If a reply to an existing report fails with error 403, the app suggests trying again with a new report.
4. You can check patch status in the app. Official references for comparison start with R8.2.

[TB371FC_OneUI9.0_R8.2_v22_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v22/TB371FC_OneUI9.0_R8.2_v22_OTA.zip)

SHA-256 `8c1b2fbba4cea9e4d8348020015edf572020ed61ef0d612fc07c7f98fbe3db6f`

## v21

**[R8.1 · v21](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v21)** · 2026-12-12

**Notes**

- Device diagnostics aren’t uploaded until you tap “Send.”

**What’s new**

1. Fixed an offset in the touch area used to launch Circle to Search by holding the gesture bar in landscape.
2. Improved device diagnostics in Bug Report.
3. The bug report screen and submitted report details now show the installed OTA version.

[TB371FC_OneUI9.0_R8.1_v21_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v21/TB371FC_OneUI9.0_R8.1_v21_OTA.zip)

SHA-256 `a8d83bdf62a9e999ff5b0774dafbae06c3297c7b59d21ff16b4ee7d1b43f0562`

## v20

**[R8 · v20](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v20)** · 2026-12-11

This update includes a localization patch. The app interface and release notes now use the app’s display language.

**What’s new**

1. Fixed a Smart View issue where the connection succeeded but no picture appeared. Added an option to re-pair just the selected display.
2. Fixed an issue that caused Bluetooth to restart when the audio service restarted.
3. Added Bluetooth HCI log sharing and remote pen button diagnostics to Bug report. Selected diagnostic data is not uploaded until you tap Send.
4. Fixed an issue where generative wallpapers applied in Wonderland turned black after a restart.
5. In Stylus settings, you can now choose between the existing One UI menu and the original ZUI floating menu. (In testing)
6. Added English, Japanese, Simplified Chinese, Traditional Chinese (Taiwan), Vietnamese, and Russian to Software update, Bug reports, Pen diagnostics, and Stylus settings.
7. Release notes, OTA notifications, and notifications about replies to bug reports are shown in the app’s display language. The restart notice shown just before applying an OTA is also translated.
8. Fixed an issue that prevented DeX from detecting HDMI audio output. (Verified)

**Pending device verification**

- Pen menu and “In use” status at 100% charge, plus capture and saving in Easy Jot
- Hold the pen button to erase in Samsung Notes; release it to resume writing from the next stroke

This release did not switch media processing to 64-bit. Installation, startup and the OTA app were checked on a TB371FC with the existing 64-bit test module. A separate installation with 32-bit media was not tested.

[TB371FC_OneUI9.0_R8_v20_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v20/TB371FC_OneUI9.0_R8_v20_OTA.zip)

SHA-256 `2abf2b5903ae4112c4c18da881570ad0aa3ce2a182eeefcfbbf05b1d66af77c6`

## v15

**[R7.6 · v15](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v15)** · 2026-12-11

**Notes**

- OTA installation and reboot were tested on a device running R7.5.
- If the wallpaper still turns black after updating, include the wallpaper name and say whether it affected the home screen or lock screen in your bug report.
- Hey Google voice activation and mouse/HDMI output through USB-C hubs are still unresolved.

**TB371FC One UI 9.0 R7.6 update**

1. Fixed some graphic wallpapers going black after reboot. The issue was reproduced with the basketball theme; both the home and lock screens displayed correctly after reboot with the fix.
2. Fixed audio and video stuttering roughly every three seconds. The audio service was repeatedly restarting when the Hey Google voice model failed to load.
3. Enabled “Draw with finger” in Samsung Notes. You can now turn finger drawing on or off.
4. Improved software update and bug report notifications. Firebase push now announces new OTA updates, and both OTA and bug report reply notifications use the Galaxy default sound, Spaceline. Discord replies appear in the ticket chat as soon as the push arrives. Fixed the cursor losing focus while typing the Korean characters ㅌ and ㅊ.
5. Added pen diagnostics to bug reports. It records attachment/removal, strokes, and button presses/releases for 30 seconds. With system logs attached, the ZIP includes pen-events.txt. If your BTP-131 stops writing when detached, start diagnostics, detach it, write in Samsung Notes, and submit the report with system logs.
6. Cleaned up Quick Share test changes. Removed temporary Wi-Fi Direct routing from the test build. Receiving a file on the Fold7 was verified with AdGuard off.

[TB371FC_OneUI9.0_R7.6_v15_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v15/TB371FC_OneUI9.0_R7.6_v15_OTA.zip)

SHA-256 `b73697e40163092fc690907a545c31146eb7f685ae8e113586656d9cc9b425d2`

## v14

**[R7.6 · v14](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v14)** · 2026-12-11

**Notes**

- OTA installation and reboot were tested on a device running R7.5.
- If the wallpaper still turns black after updating, include the wallpaper name and say whether it affected the home screen or lock screen in your bug report.
- Hey Google voice activation and mouse/HDMI output through USB-C hubs are still unresolved.

**TB371FC One UI 9.0 R7.6 update**

1. Fixed some graphic wallpapers going black after reboot. The issue was reproduced with the basketball theme; both the home and lock screens displayed correctly after reboot with the fix.
2. Fixed audio and video stuttering roughly every three seconds. The audio service was repeatedly restarting when the Hey Google voice model failed to load.
3. Enabled “Draw with finger” in Samsung Notes. You can now turn finger drawing on or off.
4. Improved software update and bug report notifications. Firebase push now announces new OTA updates, and both OTA and bug report reply notifications use the Galaxy default sound, Spaceline. Discord replies appear in the ticket chat as soon as the push arrives. Fixed the cursor losing focus while typing the Korean characters ㅌ and ㅊ.
5. Added pen diagnostics to bug reports. It records attachment/removal, strokes, and button presses/releases for 30 seconds. With system logs attached, the ZIP includes pen-events.txt. If your BTP-131 stops writing when detached, start diagnostics, detach it, write in Samsung Notes, and submit the report with system logs.
6. Cleaned up Quick Share test changes. Removed temporary Wi-Fi Direct routing from the test build. Receiving a file on the Fold7 was verified with AdGuard off.

[TB371FC_OneUI9.0_R7.6_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v14/TB371FC_OneUI9.0_R7.6_OTA.zip)

SHA-256 `1ec87664644a58be2d27922b210786bb59354d886a55d65203f718d1f8facd1d`

## v12

**[R7.5 · v12](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v12)** · 2026-12-09

**Notes**
- We have received many logs for wallpaper turning black after reboot, but the cause is still unknown and the issue has not been reproducible on the test device. Please include how you set your wallpaper, your lock method, and whether the home and lock wallpapers are linked. Some users report that setting wallpaper from a third-party app avoids the problem.

**R7.5 changes**
1. Fixed a critical issue when switching between pattern, PIN, and password: Gatekeeper registration error (-38) could leave even the original unlock method unusable. Switching now works for all three methods.
2. Fixed Samsung Camera freezing and closing when switching to video mode. If you previously set video quality to UHD, clear the Camera app’s data.
3. Restored audio recording for video. Stereo recording now uses the TB371FC’s two analog microphones rather than a nonexistent digital input.
4. Added a “Buy me a coffee” button to the Software update home screen. Contributions support development subscription costs. Thank you!

[TB371FC_OneUI9.0_R7.5_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v12/TB371FC_OneUI9.0_R7.5_OTA.zip)

SHA-256 `66db7fb2a51777951e8f1e40558e227e6165bacd4116de55535663e4be7c5c8d`

## v11

**[R7.4 · v11](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v11)** · 2026-12-09

**Responses to bug reports**
1. Wallpaper turns black after reboot: the test device did not reproduce it, and earlier logs did not reveal the cause. R7.4 adds wallpaper diagnostics; please report it again if it returns.
2. Storage shows 64 GB: perform a factory reset from recovery.
3. Galaxy Book Multi Control keyboard and Galaxy Buds4 Pro audio: Windows keyboard security software used by banking or government sites may block only keyboard input. Try removing the keyboard and mouse Bluetooth pairings from the tablet and connecting both to the PC only. The Buds4 Pro report involved a keyboard, mouse, and Multi Control at the same time. Disconnect accessories one at a time and test; you can also try AAC or SBC instead of SSC in Developer options, or turn off UHQ/high-quality audio in Galaxy Wearable.

**R7.4 changes**
- Bug reports and one-to-one replies (FotaAgent v1.16): reports get a ticket ID (#YYMMDD-XXXX) and appear in My reports. The Quick question option sends text without logs. Ticket details show the full conversation chronologically and allow follow-ups. Only the reporting device gets reply notifications, checked every five minutes; tapping a notification opens the ticket.
- Fixed the CTN730 reset loop that repeatedly showed detach/attach and charging banners when a fully charged pen was attached. Optimized the xgsi-display-color kernel log watcher to reduce occasional high CPU use.
- Renamed OTA rollback and its version label to “Stock R7” and fixed current_version.json remaining after rollback. Bug reports now automatically include wallpaper diagnostics (dumpsys wallpaper) and all overlay mount information.

[TB371FC_OneUI9.0_R7.4_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v11/TB371FC_OneUI9.0_R7.4_OTA.zip)

SHA-256 `15f26e8716cda0a12b7c7627724fa593a93ab1e5e27b9f63d016e7213899a21b`

## v10

**[R7.3 · v10](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v10)** · 2026-12-09

- Fixed home and lock screen wallpapers zooming in or reverting to black after reboot (wallpaper restoration in services.jar).
- Includes all R7.2 features: official/test/custom OTA sources (FotaAgent v1.12); native Lenovo keyboard trackpad and right-Alt Korean/English toggle; pen app v1.14; HD face recognition; Bluetooth pairings retained on reboot; BTP-131 recovery after detaching a fully charged pen; wallpaper, color temperature, and USB MTP.

[TB371FC_OneUI9.0_R7.3_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v10/TB371FC_OneUI9.0_R7.3_OTA.zip)

SHA-256 `028eda88f8ef296cecd6205c16cbe491381e1ca43eb4fb746b418aceeb86c021`

## v9

**[R7.2 · v9](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v9)** · 2026-12-09

- Added selection of an official, test, or custom OTA source in FotaAgent v1.12.
- Both official and test sources now query the GitHub API directly to avoid stale cached results.
- Includes all R7.1 features: native Lenovo keyboard trackpad and right-Alt Korean/English toggle, pen app v1.14, HD face recognition, persistent Bluetooth pairings, BTP-131 recovery after detaching a fully charged pen, online OTA alerts and bug reporting, wallpaper, color temperature, and USB MTP.

[TB371FC_OneUI9.0_R7.2_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v9/TB371FC_OneUI9.0_R7.2_OTA.zip)

SHA-256 `daee6e713c1328095f8cc93b368a538f86233a89d06d04eaae4638731fa06697`

## v8

**[R7.1 · v8](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v8)** · 2026-12-09

- Added native trackpad support for the official Lenovo keyboard: cursor, tap-to-click, right-click, and two- and three-finger gestures.
- Fixed the right-Alt Korean/English toggle (Vendor_17ef_Product_6175.kl).
- Includes pen app v1.14: the floating menu appears only while the pen is in use; fixed a foreground-service crash with its notification turned off.
- Includes all R6–R7 features: HD face recognition, Bluetooth pairings after reboot, BTP-131 recovery after detaching a fully charged pen, Stylus pen in Settings, online OTA alerts and bug reporting, wallpaper, color temperature, and USB MTP.

[TB371FC_OneUI9.0_R7.1_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v8/TB371FC_OneUI9.0_R7.1_OTA.zip)

SHA-256 `417718ef1abad8b2fafdb26593ff991dcbb1d700214cf0f5e72db0d4e81596f7`

## v6

**[R6-Hotfix-v6 · v6](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v6)** · 2026-12-09

- Fixed Bluetooth pairings not being retained after reboot (corrected the ISehVaultKeeper::read return length in xgsi-face-hal v11).
- Fixed the pointer on the original keyboard’s touchpad (Vendor_17ef_Product_6175.idc).
- Added automatic recovery when removing the BTP-131 from the rear charger leaves it unresponsive, including at 77% and 100% charge; integrated CTN730 charging state in xgsi-display-color.
- Added a One UI 9.0-style Stylus pen menu in two-pane Settings and redesigned the pen app (v1.13).
- Added an Air Command-style floating menu: follows bubble position, left/right alignment, native screenshots, selectable notes app, item toggles, and an option to keep its notification visible.
- Added configurable OTA checks (default: one hour; range: 10 minutes to 12 hours), alerts for new versions, and one-tap bug reports with all logs in a ZIP (FotaAgent v1.11).
- Includes all v1–v5 features: One UI 9.0 Aurora OTA, HD face recognition, USB MTP, wallpaper, Korean/English key, and USB-C pen support.

[TB371FC_R6_OTA_Hotfix_v6.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v6/TB371FC_R6_OTA_Hotfix_v6.zip)

SHA-256 `e3ad3da3384ddfeec1d41ace07db891fa599352d390c21a90388eecc3d787cfa`

## v5

**[R6-Hotfix-v5 · v5](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v5)** · 2026-12-08

- Fixed Bluetooth pairings being lost after reboot (restored VaultKeeperManager::getInstance in libvkmanager.so with ISehVaultKeeper V1 persistence).
- Fixed patch notes not appearing immediately on the OTA install screen and automatic saving of current_version.json.
- Includes all v4 features: One UI 9.0 Aurora online OTA, native HD face recognition, pen eraser fix and overlay UI v1.4, one-tap USB MTP, wallpaper, Korean/English key, and USB-C pen support.

[TB371FC_R6_OTA_Hotfix_v5.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v5/TB371FC_R6_OTA_Hotfix_v5.zip)

SHA-256 `444c0a27b6b7be30935e06cf56231f1299b500cf9152807dcd4b89568cfe40c4`

## v4

**[R6-Hotfix-v4 · v4](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v4)** · 2026-12-08

- Integrated online OTA into One UI 9.0 Settings → Software update, with the original Aurora UI, SHA-256 verification, one-tap reboot and installation, version selection, and rollback to stock.
- Native HD face recognition with real-time color preview, four-way rotation, 2× zoom, and ISP face detection.
- Retains Bluetooth pairings after reboot (restored libvkmanager.so getInstance with ISehVaultKeeper V1 persistence).
- Fixed the pen button getting stuck in eraser mode and added pen overlay UI v1.4 with floating animation and menu toggles.
- Added one-tap USB file transfer (MTP) and display of the user’s device name.
- Includes all v3 features: wallpaper, Eye comfort shield, Korean/English key, and USB-C pen support.

[TB371FC_R6_OTA_Hotfix_v4.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v4/TB371FC_R6_OTA_Hotfix_v4.zip)

SHA-256 `eaeab89ff40f7defe79d14a8e0f9e9a71aac373ef271c90c076a727960ff7666`

If a kernel issue prevents updates after R11.3, use [Flash V1.4.2](https://github.com/arkinu19/TB371FC-Flash) on a Windows PC. Choose **EDL update** and select **One UI 9.0 R12 (078) EDL Delta - R10+**. Back up your data first and keep the tablet connected.

Install from Settings → Software update. Your kernel is preserved. For Flash, use the separate EDL package. [R12 EDL · Flash](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

If the OTA app still shows an older ROM such as R10 after installing R12 via EDL, open **Notices and patch notes → Notices** for instructions on removing old OTA patches. If only the kernel is older, leave the patches in place.

# TB371FC One UI 9.0 · R11.3 → R12 · v32 · 078

## 1. Display and Quick settings

- Turn **Lift to wake** on or off in Settings → Advanced features.
- **Color optimization** adjusts white balance to ambient light. It appears only when a supported RGB sensor is detected.
- Fixed color optimization failing to start when an earlier kernel operation was on hold at boot.
- Quick settings and notifications reuse icon widths, default and enlarged sizes, and notification dot radii to avoid repeated reads on refresh.

## 2. UI frame optimization

The OTA app offers 7 independent options under Device settings → UI frame optimization.

- **Adaptive 144 Hz** adjusts the refresh rate up to 144 Hz. Turning it off restores the previous setting or automatic mode.
- **Hide Wi-Fi arrows** hides traffic arrows on the next connection state change, keeping signal strength and Wi-Fi generation visible.
- **Reduce Recents blur** halves the blur radius in parts of the recent apps screen.
- **Reduce notification panel blur** halves the blur radius in parts of the panel.
- **Corner cache** reuses paths for rounded corners of the same size.
- **Settings Fling** reuses list items to create fewer new ones during scrolling.
- **Settings Layout** keeps more recently viewed items after scrolling stops. This can increase memory use.

The last three options affect Samsung Settings → Apps. Reopen the list after changes. Avoid running LSPosed modules with the same functions.

- Added directions to **Adaptive 120 Hz** for users seeking lower display latency.
- Switches now reflect saved values when you reopen or return to settings. Selecting an unchanged value skips duplicate saves and alerts.
- Removed the experimental labels from both blur controls. Effects and saved values are unchanged.

In tests based on 077, Quick settings had fewer long frame intervals. Recents had more intervals over 25 ms. Results vary by screen.

## 3. Face recognition V4

- Each face keeps its 5 original samples and learns up to 15 more from successful, high-confidence unlocks.
- Similar samples merge. Adding a face preserves existing calibration.
- In the OTA app, open Device settings → Security → Face recognition to review the last 100 attempts, including time, result, raw and final scores, threshold and success rate by threshold.
- Clear history without losing enrolled faces, learned samples or settings.
- Set the regular unlock threshold from **0.60 to 0.90** in steps of 0.01. The default is **0.80**.
- Lower thresholds increase the risk of unlocking for another person. Lowering the threshold requires a warning and identity check. Separate face authentication requests retain a minimum of 0.80.

## 4. Memory and battery

- Set compressed memory size and algorithm separately. Choose 4, 6, 8 or 12 GB and reboot to apply the size.
- LZO remains available. **LZ4** requires a recognized non-root or KernelSU Next kernel V4 or newer with LZ4 support.
- Boot checks the kernel version and capabilities again. A version change resets compression to LZO. Select LZ4 again on compatible kernels.
- Improved battery collector compatibility. Recording can continue when conditions allow if the default collector fails to start or a kernel operation is on hold.
- App usage and discharge current statistics exclude intervals interrupted by charging or sleep transitions.

## 5. Pogo keyboard and Pen Assistant 1.46

- If the system still detects a detached pogo keyboard, the on-screen keyboard now appears. Reattaching the keyboard restores your previous setting.
- Keyboard connection changes trigger a delayed recheck with fewer redundant device scans.
- Enabling the pen overlay or quick menu with accessibility off opens an explanation and accessibility settings. The option stays off until access is granted.
- The app and widget now say **Bluetooth disconnected** instead of “Waiting for connection”. The recheck delay after pen removal and Air Command conditions are unchanged.
- Pen Assistant updates are also checked when a kernel operation is on hold at boot.
- **Using the eraser in Samsung Notes** — Press and hold the pen button while the pen is outside the screen’s detection range. Keep holding it as you touch the tip to the screen to erase from the first stroke.

## 6. Bixby and Samsung Account

- Set or reset country (ISO) and region (CSC) codes separately for Bixby and Samsung Account.
- All four dialogs now use the same list, selection indicators and confirmation flow.
- App-specific settings help resolve unsupported Bixby region warnings and Samsung apps and services errors. Your registered account country stays unchanged.
- Fixed a Samsung service crash when handling an empty address in the China region just after boot or initial setup.

## 7. USB and device compatibility

- USB checks start before the first unlock after reboot.
- Saved USB debugging preferences no longer override charging-only mode.
- Switching to file or photo transfer checks the actual USB connection and debugging readiness.
- When a single headset is connected in USB host mode, device IDs can determine eligibility for Samsung earphone notifications even without Samsung connector data.
- Reduced repeated error logs when switching to default USB mode. Mismatched Samsung and file transfer service binaries are recompiled only when needed.

## 8. Kernel management and updates

- OTA home shows the kernel as V1–V4 alongside the **boot base version**.
- Diagnostics refresh the name and status immediately. A late initial query can no longer overwrite the result.
- Diagnostics show **Verified / Unverified** instead of every candidate, plus the reason for an unknown kernel and the last online catalog check time.
- Advanced manual selection lists only families compatible with the boot base, removes duplicates and explains installation restrictions.
- On unregistered kernels, downloading a system update, installing it and replacing the kernel each require separate consent.
- Browse older public kernels with recommended versions first. Added downgrade warnings and extra confirmation for test builds. Listings account for withdrawals, minimum system versions and voice wake-up support.
- Kernel update checks show results first and distinguish an up-to-date kernel from a missing compatible package.
- Removed the separate previous-operation menu. Results offer status checks, boot confirmation or recovery when needed.
- Failed status checks show a cause, error code and **Check again** in the same dialog. A 2-minute countdown starts at first unlock after reboot.
- After EDL, completed operations no longer cause repeated recovery errors or block installs. Safeguards remain for damaged recovery data and unfinished operations.
- Fixed false “Kernel service is busy” messages when color calibration and the USB helper run together.
- Improved the kernel release notes button alignment, large-text wrapping and touch target. Updated guidance in 7 languages across kernel management, status, diagnostics and automatic logs.

## 9. OTA installation, alerts and rollback

- System updates, kernel updates and announcements trigger push notifications and menu outlines. Outlines are static when animations are off.
- Viewing test updates opens a warning. Confirm to see the list.
- The app copies one approved package separately and rechecks size, hash and version. Duplicates or substitutions after approval halt installation.
- Approval covers only the next boot within 30 minutes. Approve again if the unlock wait expires.
- Files are verified in a temporary folder before replacement. Failure preserves the previous version. After power loss during replacement, the next boot reconciles active files and version records.
- Reduced extra reboots from duplicate installation handling and cache cleanup.
- **Install a previous version** restores OTA files and the app from eligible official R11.1, R11.2 or R11.3 packages. R11.2 requires a saved official installer. R11 and earlier appear only in history.
- Rollback leaves the kernel, bootloader and personal files untouched. Full OTA removal is separate.
- **Rollback cannot go below the last EDL base.** Devices installed directly with R12 EDL cannot return to R11.3 through this menu.

## 10. Boot stability and recovery

- Before reading system modules (APEX), startup waits up to 5 seconds for OTA file mounting to finish.
- Temporary read failures allow up to 2 retries per module and 4 overall.
- Failed recovery triggers one reboot. A repeat failure logs the error and requests shutdown to limit reboot loops.
- Logs track stages, errors, retries and recovery counts for the current and previous boots. Simultaneous automatic diagnostics and boot errors are kept in chronological order.

## 11. Bug reports and Discord attachments

- New reports and chats preserve long messages. If filenames and text exceed 1,300 UTF-16 units, a preview accompanies the full text in `message.txt` inside an archive.
- Select or remove one regular chat attachment. Send it alone or with photos and logs.
- Send regular files up to **64 MiB** from the app to Discord. Files exceeding Discord’s limit arrive in numbered parts.
- Receive regular files up to **100 MiB each** from the developer via Discord. The latest 20 appear at the top of the chat. Selected files go to Downloads.
- Diagnostic logs and long-message archives each have a separate 8 MiB limit.
- Downloads show progress and remove incomplete files on failure. Public replies hide report filenames and direct download URLs.

## 12. Automatic logs and device diagnostics

- Optionally attach a summary of the previous boot failure to a report.
- With consent, diagnostics collect charging power, negotiation status, charge limits, measurements around sudden power drops and sensor status.
- Diagnostics can vary by device. Detailed log requests require separate approval.
- Automatic logs show the last upload, next scheduled upload and queue.
- Standardized button placement and scrolling for consent, disabling, detailed log requests and approval dialogs.

## 13. Optimized kernel V4

These changes apply when moving from V3 to V4. **The standard R12 OTA retains your current kernel.**

- Non-root V3 #27 → V4 **#49**
- KernelSU Next V3 #26 → V4 **#48**

- **SD cards** — Fixed card detection pin conflicts and initialization errors on wake.
- **USB-C hubs** — Adjusted initialization order and improved HDMI output and mouse detection on affected hubs.
- **Pogo keyboard** — Retries the power request if the keyboard does not respond on wake.
- **Charging** — Fixed detection of paused charging.
- **Memory compression** — Added LZ4 alongside LZO.
- **Sleep diagnostics** — Improved accuracy of suspend cancellation reasons and interrupt logs.
- **Audio** — Fixed occasional loss of initial calibration data.

## 14. [R12 (078) EDL · Flash V1.4.2](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

TB371FC · R10 / R10 Flash / R11.1 / R11.3 / R11.3 WQDB

Check the last EDL base installed. In Flash V1.4.2 for Windows, choose EDL update and select R12 (078) EDL Delta. The kernel is preserved. Do not install over R12 EDL. Back up your data first.

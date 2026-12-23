## Before you update

- **You cannot install this update from the app on R12 or R12.1.** A bug in the installer reports that the OTA request has expired. Use a PC and follow these steps.
  1. Install [R12.2 EDL](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12.2) with [Flash 1.6.1](https://github.com/arkinu19/TB371FC-Flash/releases/tag/v1.6.1).
  2. After it starts, open Software update, choose to **download the latest version again**, and install the R12.2 OTA once more. Gallery Remaster and the charge limit and knock-on fixes need this step.
- **If downloading the latest version is disabled after R12.2 EDL,** delete current_version.json from the OTA folder in internal storage and restart. If R11.3 or older is shown, do not delete it. Follow the notice “If downloading the latest version is disabled after the R12.2 EDL update” instead.
- **Choose the method that matches the last EDL you installed.** Neither one is a factory reset, and neither writes to the user data area.
  - R9.3, R10, R10 Flash, R11.1, R11.3, R12: [EDL update](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12.2). Your current kernel is kept.
  - R4.3, R5, R7: [Force update](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-force-r12.2-k60). The kernel is replaced with Nonroot v6 (#60) and root is removed.
- **Back up important data first.** The EDL packages passed the PC checks but have not been installed on a real tablet yet.
- **After installing R12.2 EDL, the app cannot go back to R12.1 or older.**
- **Two restarts are needed after the OTA.** After the first one, unlock the tablet and wait. When the ready notification appears, restart once more.
- **You must register your face again.** Face recognition has changed and cannot use earlier registrations.
- **If you are already on R12.2 but Verify patches shows Different, you must do the EDL update.** Check Device settings → Verify patches after the second restart. If anything is different, install R12.2 EDL and then the R12.2 OTA again.

## Why is an EDL update needed?

- **The installer in R12 and R12.1 has a bug.** It miscalculates the size of the update file and rejects every valid file. The fixed installer is part of the update itself, so it has to be replaced once from a PC.
- **Tablets with R11.3 installed through EDL do not keep an OTA.** They misread the version early in the boot process and delete the installed update at every start. R5 cannot apply an OTA early in the boot process at all.

### What R12.2 EDL improves

- Fixed the file size calculation. **From the next version on, you can update from the app again.**
- Fixed the installed OTA being deleted at boot.
- Fixed leftover files from an older OTA blocking new updates after an EDL installation.
- Tablets with R9.3 or R12 EDL can now also be updated without changing the kernel.

# TB371FC One UI 9.0 · R12 → R12.2 (v34)

## 1. Face recognition V5

- A face that was not in view no longer counts as a failed attempt.
- Deleting one face keeps the other faces and what they have learned.
- The same face must match twice in a row to unlock. The range is 0.78 to 0.90, and lower saved values become 0.80.
- If it is too dark or you are too far away, the tablet tells you why.

## 2. Battery and charging

- Fixed screen power being shown under One UI Home instead of the app you used.
- Fixed earlier days showing 0% in Device care. Up to 7 days are shown if the records are still kept.
- Fixed missing wake lock time and data packets in some periods.
- PPS fast charging now ramps up sooner by default. Results depend on the charger.
- Fixed the charge limit sometimes not starting properly at boot.

## 3. Gallery, pen and screen

- Added the components that Gallery Remaster needs to work.
- In Samsung Notes, ink from AP500U-type pens appears immediately, and a slightly late button signal still erases.
- Fixed knock-on not starting after boot, or not taking effect when it was turned on while the screen was off.
- Samsung Notes now recognizes the tablet as a Samsung device.
- Pen Assistant 1.47 works around a system permission limit that could stop its refresh rate setting from applying while the pen is in use.

## 4. Updates and stability

- The rest of the installation and the version display now finish even if the tablet stays locked for a long time after boot.
- Fixed the boot slot becoming unusable after repeated restarts following a full ROM installation.
- Damaged extra files are restored automatically from a verified copy.
- Stopped most of the QWES security module load attempts that repeated about once a minute.

## 5. Connections and system

- When Wi-Fi usage data is missing, the actual traffic counters are read instead. This avoids wrong connection decisions and repeated errors.
- Fixed the list of PCs approved for USB and wireless debugging sometimes not being read to the end.
- The USB connection no longer restarts needlessly when the tablet boots with only USB debugging turned on.
- Added a second path for system requests to restart into recovery mode, because the first one could fail.
- Fixed the same system error being recorded more than 700 times during boot.

## 6. Software update app

- Verify patches now uses the reference published on GitHub first, and the built-in one if that is not available.
- Raised the size limit of the kernel fingerprint and patch reference lists to 20 MB.
- A warning is shown on kernel #18, which has a charging temperature error.

## 7. Diagnostics

- Automatic logs now count real errors separately from harmless notices.
- Fixed the collection of kernel errors and crashes of apps and system programs that were being missed.
- Repeated camera errors in bug report logs are grouped so that they no longer push out other records.

---

Optimized Kernel v6 (Nonroot #60, KernelSU Next #61) is released separately. Install it from the OTA app → Kernel settings. [Kernel notes](https://github.com/arkinu19/TB371FC-OneUI9-Kernel-OTA/releases/tag/kernel-ota-14)

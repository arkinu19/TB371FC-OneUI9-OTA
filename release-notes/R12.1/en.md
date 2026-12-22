## Before you update

- Install from Settings → Software update. Your current kernel is kept.
- **Two restarts are needed.** After the first one, unlock the tablet and wait. When the ready notification appears, restart once more. Gallery Remaster and the charge limit and knock-on fixes only work after the second restart.
- **You must register your face again.** Face recognition has changed and cannot use earlier registrations.
- **If R11.3 or R5 was installed through EDL**, this OTA does not stay installed. Install [R12 EDL](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12) first. This does not affect tablets that got R11.3 only as an OTA.
- From versions older than R12, we recommend installing R12 first and then R12.1.

# TB371FC One UI 9.0 · R12 → R12.1 (v33)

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
- Fixed knock-on sometimes not starting after boot.

## 4. Updates and stability

- The rest of the installation and the version display now finish even if the tablet stays locked for a long time after boot.
- Fixed the boot slot becoming unusable after repeated restarts following a full ROM installation.
- Damaged extra files are restored automatically from a verified copy.
- Stopped most of the QWES security module load attempts that repeated about once a minute.

## 5. Diagnostics

- Automatic logs now count real errors separately from harmless notices.
- Fixed the collection of kernel errors and app crashes that were being missed.

---

Optimized Kernel v6 (Nonroot #60, KernelSU Next #61) is released separately. Install it from the OTA app → Kernel settings. [Kernel notes](https://github.com/arkinu19/TB371FC-OneUI9-Kernel-OTA/releases/tag/kernel-ota-14)

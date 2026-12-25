## Before you update

- **On R12.2 you can update directly in the app.** Open Software update → Check for updates. The tablet restarts by itself **twice** during installation. Unlock it after the first restart.
- **If the app says the OTA request has expired,** tap **Install now** once more. This happens rarely on R12.2, and you do not need to download the file again.
- **On R12.1 or older, install the R13 EDL update from a PC.** An update from the app is refused or can disappear after a restart. See the R13 notice under **Notices and patch notes** in the app.
- **The USB debugging prompt may appear again after the update.** Allow it only if it shows your own PC.

# TB371FC One UI 9.0 · R12.2 → R13 (v36)

## 1. Secure Folder and Samsung apps

- You can now create a Secure Folder. It does not have the hardware key protection of Samsung devices. Standard Android encryption and a separate lock protect it.
- Fixed the Samsung account sign-in button in the Galaxy Buds app not responding.
- Fixed the Weather app closing when you open search or manage locations.
- Added a menu in Device settings to remove Samsung Pass and install it again.
- Added compatibility handling so that Knox does not block Samsung Health.
- Fixed the Knox Matrix service crashing after a Secure Folder is created.

## 2. Software update app

- Put a signed update ZIP in the OTA folder of internal storage and restart. It installs automatically.
- From R13 on, updating from the app takes one restart. Going back to an older version and installing a copied ZIP take two.
- Interrupted downloads resume, and downloads continue after you leave the app. Progress and completion are shown in a notification.
- An installation request no longer expires if you unlock the tablet late after the restart. It simply continues.
- Added **Force reinstall**, which installs every file again when updates are stuck.
- Single patches can be installed and removed separately from full versions. Installing a full version removes them.
- Relaxed install conditions that also blocked healthy tablets. If an installation fails, the reason and an error code are shown.
- You can install while using an unknown kernel if you accept the risk notice.
- If the version record (current_version.json) is missing or wrong, it is repaired at boot. You do not need to delete it yourself.
- A damaged download is set aside and downloaded again.
- You can change the kernel with 35% battery or more, or with 15% or more while charging.
- Test updates are installed only after you request them in the app and the developer approves.
- Translated text on the support screen and elsewhere that appeared only in Korean or English.

## 3. Sound, Bluetooth and pen

- Fixed Dolby settings sometimes not applying after switching between the speaker, earphones and other outputs.
- Fixed some SBC earphones refusing to connect because of an unsupported quality range.
- Fixed the AP500U pen sometimes not appearing in the Bluetooth list. More low energy devices may appear in the list as well.
- Updated Pen Assistant to 1.48.

## 4. Battery and display

- Added battery health to Device settings. It is an estimate that compares the current capacity with the design capacity.
- You can choose the resolution and refresh rate of an external monitor in Device settings. It returns to the previous value unless you tap Keep within 15 seconds.
- Fixed the first use after a restart missing from battery usage. Records that are already missing cannot be restored.

## 5. Stability and security

- Fixed the screen rarely turning off and the system restarting during boot.
- Fixed zRAM sometimes staying off.
- This tablet has no GPS. Apps that ask only for GPS now get the fused location instead of an error.
- Disabled the debugging key of a development PC that was left in the base ROM. Every PC now needs approval on the tablet. This protection does not apply if you go back to R12.2 or older.
- Fixed screen rotation leaving a temporary folder behind at every boot.

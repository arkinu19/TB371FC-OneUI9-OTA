If a kernel issue prevents updates after R11.3, use [Flash V1.4.2](https://github.com/arkinu19/TB371FC-Flash) on a Windows PC. Choose **EDL update** and select **One UI 9.0 R12 (078) EDL Delta - R10+**. Back up your data first and keep the tablet connected.

Install from Settings → Software update. Your kernel is preserved. For Flash, use the separate EDL package. [R12 EDL · Flash](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

## One UI 9.0 · R11.3 → R12 (v32)

- **Display** — Added lift to wake and automatic white balance on supported RGB sensors. Build 078 caches icon dimensions for Quick Settings and notifications and removes the experimental labels from both blur options.
- **Seven UI controls** — Adaptive 144Hz, Wi-Fi traffic arrows, reduced blur in Recents and notifications, and three optimizations for the Settings app list. Avoid duplicate LSPosed modules.
- **Face recognition V4** — Keeps five original samples and learns up to 15 more. Review 100 recent attempts and set the threshold from 0.60 to 0.90. Lowering the default of 0.80 increases false acceptance risk.
- **Memory and battery** — Select 4, 6, 8 or 12GB of zRAM. Compatible V4 and later kernels support LZ4. Changing kernel versions restores LZO. Battery tracking handles interruptions during charging and sleep.
- **Input and region** — Fixed the missing on-screen keyboard after pogo keyboard removal. Pen Assistant 1.46 guides you to accessibility settings. Set ISO and CSC separately for Bixby and Samsung Account.
- **Kernel management** — Displays the kernel version and boot base, refreshes diagnostics immediately and filters incompatible choices. Fixed false blocks caused by previous operations and the USB helper.
- **System** — Improved charge-only mode, file transfers, boot retries and update verification. Version rollback stops at the last EDL base.
- **Reports** — Full text is attached to long messages. Send files up to 64MiB to Discord, receive up to 100MiB each and view the last 20. Attach the previous boot failure summary if needed. Detailed logs require separate consent.

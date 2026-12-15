[한국어](../README.md) · **[English](README.en.md)** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Tiếng Việt](README.vi.md) · [Русский](README.ru.md)

![One UI 9.0 · TB371FC · Android 17](../assets/banner.svg)

# TB371FC · One UI 9.0 OTA

Cumulative updates for the unofficial One UI 9.0 ROM on the Lenovo Xiaoxin Pad Pro 12.7 (2023), **TB371FC only**.

**[Latest OTA](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest)** · [Release notes by version](releases.en.md) · [ROM installation guide](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.en.md)

> [!IMPORTANT]
> An OTA ZIP cannot install this ROM on stock ZUI. Back up your files to another device before updating. R10 has not been released yet.

## Update the tablet

1. On R7 or later, open **Settings → Software update** and select the official channel. For R5 or R6, check the ROM installation guide first.
2. You can install the latest cumulative update directly. Check the version and battery level, then leave the tablet powered on until it finishes installing and restarting.
3. Confirm the installed version after startup. On R8.2 or later, the updater can compare installed patches with the [reference list for your version](../patch-catalogs).

## R9.2 · v25

The latest public OTA is [R9.2](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v25). If a newer version is already installed, do not use this package to downgrade.

## Download and verify manually

Download `TB371FC_OneUI9.0_R9.2_v25_OTA.zip` under **Assets**. GitHub’s **Source code** archives cannot be installed on the tablet. In the download folder, run this PowerShell command.

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R9.2_v25_OTA.zip -Algorithm SHA256
```

The v25 ZIP should have SHA-256 `357124c7f0c92fc9d5b48e060a43e315b0bef7bb606a826ab4271cccdfcb9aca`. If the values differ, stop the installation.

## Report a problem

Open **Settings → Software update → Bug Report**. Include your installed version, steps to reproduce the issue and connected device models. Review each diagnostic request before deciding whether to share data. Keep personal information and diagnostic files out of public posts.

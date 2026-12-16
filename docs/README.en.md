[한국어](../README.md) · **[English](README.en.md)** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Tiếng Việt](README.vi.md) · [Русский](README.ru.md)

![One UI 9.0 · TB371FC · Android 17](../assets/banner.svg)

# TB371FC · One UI 9.0 OTA

Cumulative updates for the unofficial One UI 9.0 ROM on the Lenovo Xiaoxin Pad Pro 12.7 (2023), **TB371FC only**.

**[Latest OTA](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest)** · [Release notes by version](releases.en.md) · [ROM installation guide](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.en.md)

> [!IMPORTANT]
> An OTA ZIP cannot install this ROM on stock ZUI. Back up your files to another device before updating.

## Update the tablet

1. On R7 or later, open **Settings → Software update** and select the official channel. For R5 or R6, check the ROM installation guide first.
2. You can install the latest cumulative update directly. Check the version and battery level, then leave the tablet powered on until it finishes installing and restarting.
3. Confirm the installed version after startup. On R8.2 or later, the updater can compare installed patches with the [reference list for your version](../patch-catalogs).

## R10 · v27

The latest public OTA is [R10](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v27). If a newer version is already installed, do not use this package to downgrade.

## Download and verify manually

Download `TB371FC_OneUI9.0_R10_v27_OTA.zip` under **Assets**. GitHub’s **Source code** archives cannot be installed on the tablet. In the download folder, run this PowerShell command.

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R10_v27_OTA.zip -Algorithm SHA256
```

The v27 ZIP should have SHA-256 `8b8f99f33a8b68396b2b6c4475859e0b3b7605d53bce8e4cd52a8740562a6f43`. If the values differ, stop the installation.

## Report a problem

Open **Settings → Software update → Bug Report**. Include your installed version, steps to reproduce the issue and connected device models. Review each diagnostic request before deciding whether to share data. Keep personal information and diagnostic files out of public posts.

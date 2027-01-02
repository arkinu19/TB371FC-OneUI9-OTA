[한국어](../README.md) · [English](README.en.md) · **[日本語](README.ja.md)** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Tiếng Việt](README.vi.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

![One UI 9.0 · TB371FC · Android 17](../assets/banner.svg)

# TB371FC · One UI 9.0 OTA

Lenovo Xiaoxin Pad Pro 12.7（2023）の TB371FC 専用の非公式 ROM 向け累積アップデートです。

[最新の OTA](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest) · [バージョン別の変更履歴](releases.ja.md) · [ROM インストールガイド](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.ja.md)

> [!IMPORTANT]
> 純正 ZUI からこの ROM を初めてインストールする場合、OTA ZIP は使用できません。作業前にデータをバックアップしてください。

## アップデート方法

1. R7 以降では、**設定 → ソフトウェア更新**を開き、公式リポジトリでアップデートを確認します。R5 または R6 をお使いの場合は、ROM インストールガイドを参照してください。
2. 最新の累積アップデートを直接インストールできます。インストールするバージョンを確認し、バッテリー残量が十分な状態で開始してください。再起動中は電源を切らないでください。
3. インストール後にバージョンを確認してください。R8.2 以降では、[パッチの適用状況を比較](../patch-catalogs)できます。

## R13 · v36

現在公開中の最新 OTA は [R13](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v36) です。すでに新しいバージョンを使用中の場合、このファイルでダウングレードしないでください。

## 手動ダウンロード

リリースの **Assets** から `TB371FC_OneUI9.0_R13_v36_OTA.zip` をダウンロードしてください。`Source code` のアーカイブはインストールに使用できません。

ダウンロードした ZIP があるフォルダーで、PowerShell の次のコマンドを実行します。

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R13_v36_OTA.zip -Algorithm SHA256
```

SHA-256 が `5095bf3a3c4650e0e52798bf91971855390daa0a1b9909442fae52b7f5ca086c` と一致することを確認してください。

## 問題の報告

**設定 → ソフトウェア更新 → バグレポート**から、インストール済みのバージョン、再現手順、端末情報をお知らせください。個人情報や診断ログを公開の場に投稿しないでください。端末の診断結果は、内容を確認して送信に同意した場合にのみ送信してください。

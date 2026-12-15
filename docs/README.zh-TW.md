[한국어](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · **[繁體中文](README.zh-TW.md)** · [Tiếng Việt](README.vi.md) · [Русский](README.ru.md)

![One UI 9.0 · TB371FC · Android 17](../assets/banner.svg)

# TB371FC · One UI 9.0 OTA

適用於聯想小新 Pad Pro 12.7（2023 年款）TB371FC 的非官方 One UI 9.0 ROM 累積更新。

[最新 OTA](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest) · [各版本更新記錄](releases.zh-TW.md) · [ROM 安裝指南](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.zh-TW.md)

> [!IMPORTANT]
> 從原廠 ZUI 首次安裝 One UI 時，請依照 ROM 安裝指南操作。OTA ZIP 無法用於首次安裝。更新前請備份資料。R10 尚未發布。

## 更新方式

1. 若目前使用 R7 或更新版本，請開啟 **設定 → 軟體更新 → 官方儲存庫**。若仍在使用 R5 或 R6，請參閱 ROM 安裝指南。
2. 確認目標版本後，即可直接安裝最新的累積更新。安裝前請確認電量充足，重新啟動期間請勿關機。
3. 安裝完成後，請檢查目前版本。R8.2 或更新版本也可以[比對修補狀態](../patch-catalogs)。

## R9.3 · v26

此版本包含 R9 至 R9.2 的所有更新。Smart View 可在相容的顯示裝置上以 1080p、60 fps 進行螢幕鏡像，也可在更新應用程式的選單中選擇 30 fps。受 DRM 保護的影片無法透過無線鏡像播放。 [查看版本資訊](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)

## 手動下載

請從發布頁面下載 OTA ZIP，並將計算出的 SHA-256 與發布頁面提供的雜湊值比對。請勿使用 GitHub 自動產生的 **Source code** 壓縮檔。

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R9.3_v26_OTA.zip -Algorithm SHA256
```

**v26 · SHA-256** `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`

## 回報問題

請在 **設定 → 軟體更新 → 錯誤回報** 中填寫目前版本、問題重現步驟和裝置資訊。如收到診斷資料要求，請檢視對方要求的項目，再決定是否同意傳送。請勿在公開貼文中分享個人資料或診斷資料。

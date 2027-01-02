[한국어](releases.md) · [English](releases.en.md) · [日本語](releases.ja.md) · [简体中文](releases.zh-CN.md) · **[繁體中文](releases.zh-TW.md)** · [Tiếng Việt](releases.vi.md) · [Русский](releases.ru.md) · [Українська](releases.uk.md)

# TB371FC · OTA 更新紀錄

[← 更新指南](README.zh-TW.md)

[v36](#v36) · [v34](#v34) · [v33](#v33) · [v32](#v32) · [v29](#v29) · [v28](#v28) · [v27](#v27) · [v26](#v26) · [v25](#v25) · [v24](#v24) · [v23](#v23) · [v22](#v22) · [v21](#v21) · [v20](#v20) · [v15](#v15) · [v14](#v14) · [v12](#v12) · [v11](#v11) · [v10](#v10) · [v9](#v9) · [v8](#v8) · [v6](#v6) · [v5](#v5) · [v4](#v4)

## v36

**[R13 · v36](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v36)** · 2026-12-25

[R13 · One UI 9.0](../release-notes/R13/zh-TW.md)

## v34

**[R12.2 · v34](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v34)** · 2026-12-23

[R12.2 · One UI 9.0](../release-notes/R12.2/zh-TW.md)

## v33

**[R12.1 · v33](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v33)** · 2026-12-23

[R12.1 · One UI 9.0](../release-notes/R12.1/zh-TW.md)

## v32

**[R12 · v32](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v32)** · 2026-12-21

[R12 · One UI 9.0](../release-notes/R12/zh-TW.md)

## v29

**[R11.1 · v29](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v29)** · 2026-12-19

[R11.1 · One UI 9.0](../release-notes/R11.1/zh-TW.md)

## v28

**[R11 · v28](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v28)** · 2026-12-18

[R11 · One UI 9.0](../release-notes/R11/zh-TW.md)

## v27

**[R10 · v27](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v27)** · 2026-12-16

[🔴 R10 · One UI 9.0](../release-notes/R10/zh-TW.md)

## v26

**[R9.3 · v26](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)** · 2026-12-14

**說明**

- 本次為包含 R9（v23）、R9.1（v24）與 R9.2（v25）全部修正內容的累積更新。
- zRAM 容量變更將於重新啟動後套用；若先前已調整容量，更新重啟後亦會自動保留設定（未調整則維持預設 12 GB）。

**R9.3 更新內容**

1. **改善 Smart View（Miracast）無線投影相容性**
   - 修正連線至支援 HDCP 2.x 的無線投影接收器、螢幕或電視時連線中斷的問題，改以標準非 HDCP Miracast 路徑穩定連線。
   - 由於不支援無線 HDCP，受 DRM 保護的影片（如 Netflix 等）無法透過無線投影播放。
2. **新增 Smart View 1080p 60fps 支援與 30fps / 60fps 切換功能**
   - 連線至支援 1080p 60fps 的無線顯示器時以 60fps 傳輸，降低延遲並提升流暢度。
   - 可在「軟體更新 → 選單 → Smart View 畫面更新率」切換 60fps（流暢 · 低延遲）或 30fps（穩定 · 省電），無需重啟，下次連線立即生效。

---

**R9 ～ R9.2 整合更新內容**

1. **復原裝置維護電池用量統計**
   - 各應用程式電池用量、螢幕開啟／關閉時間及歷史區段紀錄可正常顯示，並於重新啟動後保留。
2. **支援 Dolby Atmos 與三星等化器**
   - 改善音訊處理路徑，讓原廠 Dolby Atmos 與三星等化器可同時運作不衝突。
3. **提升臉部辨識穩定性**
   - 補強臉部辨識服務停止時的自動復原機制，並改善註冊資料儲存穩定性與相機例外處理。
4. **支援 Samsung Notes 觸控筆按鍵橡皮擦並啟用遙控按鍵**
   - 按下內建觸控筆側邊按鍵即可在 Samsung Notes 使用橡皮擦與遙控按鍵功能（僅於 BTP-131 觸控筆完成測試）。
5. **保留 USB 偵錯設定並修正關閉時的 MTP／PTP 連線異常**
   - 重新啟動後保留 USB 偵錯開關設定，並修正關閉 USB 偵錯連接電腦或重啟時檔案傳輸（MTP）／相片傳輸（PTP）無法運作的問題。
6. **新增 zRAM 記憶體設定並修正鎖定畫面／重啟重設問題**
   - 可在 OTA 應用程式內切換 zRAM 容量（4 / 6（建議） / 8 / 12 GB）並查看實機效能測試結果。
   - 改善儲存路徑，讓設有 PIN、圖形或密碼的裝置在解鎖前開機階段也能正常載入設定，不再還原為 12 GB。
7. **更新 OTA 應用程式修補狀態驗證功能**
   - 納入 Dolby Atmos、三星等化器、zRAM 腳本與無線投影模組，支援驗證全部 23 項元件狀態。
8. **強化回報聊天室隨選診斷請求與錯誤回報功能**
   - 新增聊天室內「允許並傳送」／「拒絕」診斷請求與失敗原因回報，修正卡片排版，提升 Root 收集器穩定性並顯示核心資訊與匿名使用者 ID。

[TB371FC_OneUI9.0_R9.3_v26_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v26/TB371FC_OneUI9.0_R9.3_v26_OTA.zip)

SHA-256 `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`

## v25

**[R9.2 · v25](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v25)** · 2026-12-14

**說明**

- 本次為包含 R9（v23）與 R9.1（v24）全部修正內容的累積更新。
- zRAM 容量變更將於重新啟動後套用；若先前已調整容量，更新重啟後亦會自動保留設定（未調整則維持預設 12 GB）。

**R9.2 更新內容**

1. **問題回報聊天室新增隨選診斷日誌請求功能**
   - 當開發者在回報聊天室請求指定診斷項目時，使用者可直接選擇「允許並傳送」或「拒絕」。
   - 拒絕請求或收集失敗時，聊天室也會自動顯示狀態與原因。
2. **提升 Root 診斷收集器穩定性**
   - 修正連續請求診斷時因儲存空間快取衝突導致收集失敗的問題。
   - 當目標檔案或資料夾不存在時不再上傳空壓縮檔，改為直接回報失敗原因。
3. **改善診斷請求卡片排版**
   - 修正診斷請求氣泡文字被底部按鈕或狀態標籤寬度過度擠壓的問題。

---

**R9 / R9.1 整合更新內容**

1. **復原裝置維護電池用量統計**
   - 各應用程式電池用量、螢幕開啟／關閉時間及歷史區段紀錄可正常顯示，並於重新啟動後保留。
2. **支援 Dolby Atmos 與三星等化器**
   - 改善音訊處理路徑，讓原廠 Dolby Atmos 與三星等化器可同時運作不衝突。
3. **提升臉部辨識穩定性**
   - 補強臉部辨識服務停止時的自動復原機制，並改善註冊資料儲存穩定性與相機例外處理。
4. **支援 Samsung Notes 觸控筆按鍵橡皮擦並啟用遙控按鍵**
   - 按下內建觸控筆側邊按鍵即可在 Samsung Notes 使用橡皮擦與遙控按鍵功能（僅於 BTP-131 觸控筆完成測試）。
5. **保留 USB 偵錯設定並修正關閉時的 MTP／PTP 連線異常**
   - 重新啟動後保留 USB 偵錯開關設定，並修正關閉 USB 偵錯連接電腦或重啟時檔案傳輸（MTP）／相片傳輸（PTP）無法運作的問題。
6. **新增 zRAM 記憶體設定並修正鎖定畫面／重啟重設問題**
   - 可在 OTA 應用程式內切換 zRAM 容量（4 / 6（建議） / 8 / 12 GB）並查看實機效能測試結果。
   - 改善儲存路徑，讓設有 PIN、圖形或密碼的裝置在解鎖前開機階段也能正常載入設定，不再還原為 12 GB。
7. **更新 OTA 應用程式修補狀態驗證功能**
   - 納入 Dolby Atmos、三星等化器、zRAM 腳本等 R9／R9.1 新增項目，支援驗證全部 23 項元件狀態。
8. **強化錯誤回報資訊顯示與診斷日誌**
   - 顯示目前使用的核心資訊與匿名使用者 ID，一併收集 Dolby Atmos、三星等化器、zRAM、USB／MTP 與電池統計診斷日誌並加快收集速度。

[TB371FC_OneUI9.0_R9.2_v25_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v25/TB371FC_OneUI9.0_R9.2_v25_OTA.zip)

SHA-256 `357124c7f0c92fc9d5b48e060a43e315b0bef7bb606a826ab4271cccdfcb9aca`

## v24

**[R9.1 · v24](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v24)** · 2026-12-14

**說明**

- 本次為包含 R9（v23）及先前所有修正項目的累積更新。
- 若您先前已調整過 zRAM 容量，更新並重新啟動後系統會自動保留原有設定。

**更新內容**

1. **修正鎖定螢幕密碼／重開機導致 zRAM 設定重設的問題**
   - 修正在設有 PIN 碼、圖形或密碼的裝置上變更 zRAM 容量或重新啟動後，會回復成預設值（12 GB）的問題。
   - 改善設定儲存路徑，讓裝置在解鎖前的開機階段也能正常載入設定。
2. **修正關閉 USB 偵錯時檔案傳輸（MTP）／相片傳輸（PTP）錯誤**
   - 修正在關閉 USB 偵錯的狀態下連接電腦或重新啟動時，USB 連線選項未出現或檔案／相片傳輸無法正常運作的問題。
3. **更新 OTA 應用程式修補狀態驗證功能**
   - 將 Dolby Atmos、三星等化器、zRAM 指令碼等 R9/R9.1 新增的 7 項修補納入驗證清單，可檢查共 23 項元件的套用狀態。
4. **強化錯誤回報診斷日誌**
   - 於錯誤回報中新增收集 Dolby Atmos 與三星等化器狀態、zRAM、USB/MTP 及電池統計診斷日誌，並提升日誌收集速度。

---

**R9 · TB371FC One UI 9.0 更新**

**說明**

- 本次為包含 R8.2（v22）及先前所有修正項目的累積更新。
- zRAM 容量變更將於重新啟動後套用；若未調整，將維持原本預設值（12 GB）。

**更新內容**

1. **復原裝置維護電池用量統計**
   - 各應用程式電池用量、螢幕開啟／關閉時間及歷史區段紀錄可正常顯示。
   - 重新啟動後仍可保留先前的電池使用紀錄。
2. **支援 Dolby Atmos 與三星等化器**
   - 改善音訊處理路徑，讓原廠 Dolby Atmos 與三星等化器可同時運作不衝突。
3. **提升臉部辨識穩定性**
   - 補強臉部辨識服務停止時的自動復原機制。
   - 改善註冊資料儲存穩定性與相機例外處理。
4. **支援 Samsung Notes 觸控筆按鍵橡皮擦並啟用遙控按鍵**
   - 按下平板內建觸控筆的側邊按鍵，即可在 Samsung Notes 中使用橡皮擦與遙控按鍵功能。
   - 僅於 BTP-131 觸控筆完成測試。
5. **保留 USB 偵錯設定**
   - USB 偵錯的開啟／關閉選擇在重新啟動後不會被重設，將維持原有設定。
6. **新增 zRAM 記憶體設定**
   - 可直接在 OTA 應用程式內切換 zRAM 容量（4 / 6（建議） / 8 / 12 GB）並查看實機效能測試結果。
7. **改善錯誤回報資訊顯示**
   - 於錯誤回報畫面與送出回報時，會一併顯示目前使用的核心資訊與自動配發的匿名使用者 ID。

[TB371FC_OneUI9.0_R9.1_v24_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v24/TB371FC_OneUI9.0_R9.1_v24_OTA.zip)

SHA-256 `7888307ad7972d6e4adf44c22d0ecf73a7600bccda69908f44e0d51d5fdcc7d0`

## v23

**[R9 · v23](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v23)** · 2026-12-14

**說明**

- 本次為包含 R8.2（v22）及先前所有修正項目的累積更新。
- zRAM 容量變更將於重新啟動後套用；若未調整，將維持原本預設值（12 GB）。

**更新內容**

1. **復原裝置維護電池用量統計**
   - 各應用程式電池用量、螢幕開啟／關閉時間及歷史區段紀錄可正常顯示。
   - 重新啟動後仍可保留先前的電池使用紀錄。
2. **支援 Dolby Atmos 與三星等化器**
   - 改善音訊處理路徑，讓原廠 Dolby Atmos 與三星等化器可同時運作不衝突。
3. **提升臉部辨識穩定性**
   - 補強臉部辨識服務停止時的自動復原機制。
   - 改善註冊資料儲存穩定性與相機例外處理。
4. **支援 Samsung Notes 觸控筆按鍵橡皮擦並啟用遙控按鍵**
   - 按下平板內建觸控筆的側邊按鍵，即可在 Samsung Notes 中使用橡皮擦與遙控按鍵功能。
   - 僅於 BTP-131 觸控筆完成測試。
5. **保留 USB 偵錯設定**
   - USB 偵錯的開啟／關閉選擇在重新啟動後不會被重設，將維持原有設定。
6. **新增 zRAM 記憶體設定**
   - 可直接在 OTA 應用程式內切換 zRAM 容量（4 / 6（建議） / 8 / 12 GB）並查看實機效能測試結果。
7. **改善錯誤回報資訊顯示**
   - 於錯誤回報畫面與送出回報時，會一併顯示目前使用的核心資訊與自動配發的匿名使用者 ID。

[TB371FC_OneUI9.0_R9_v23_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v23/TB371FC_OneUI9.0_R9_v23_OTA.zip)

SHA-256 `81939bf5508493ca4712c782ca3c76fd34f4f038339482be0038f31a48f37f66`

## v22

**[R8.2 · v22](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v22)** · 2026-12-12

**說明**

- 裝置診斷結果只有在點選「傳送」後才會上傳。

**更新內容**

1. 改善錯誤回報中的裝置診斷功能。最多可記錄 3 分鐘，且不包含敏感資訊。
2. 調整了新增回報頁面的診斷按鈕間距，觸控筆診斷選單現在會顯示在按鈕正上方。
3. 回覆現有回報時若發生 403 錯誤，應用程式會提示新增回報後再試一次。
4. 現在可在應用程式內查看修補狀態。官方比對基準自 R8.2 起提供。

[TB371FC_OneUI9.0_R8.2_v22_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v22/TB371FC_OneUI9.0_R8.2_v22_OTA.zip)

SHA-256 `8c1b2fbba4cea9e4d8348020015edf572020ed61ef0d612fc07c7f98fbe3db6f`

## v21

**[R8.1 · v21](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v21)** · 2026-12-12

**說明**

- 裝置診斷結果只有在點選「傳送」後才會上傳。

**更新內容**

1. 修正橫向模式下長按手勢導覽列啟動「畫圈搜尋」時，觸控感應範圍偏移的問題。
2. 改善錯誤回報中的裝置診斷功能。
3. 回報畫面和送出的回報現在會顯示實際安裝的 OTA 版本。

[TB371FC_OneUI9.0_R8.1_v21_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v21/TB371FC_OneUI9.0_R8.1_v21_OTA.zip)

SHA-256 `a8d83bdf62a9e999ff5b0774dafbae06c3297c7b59d21ff16b4ee7d1b43f0562`

## v20

**[R8 · v20](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v20)** · 2026-12-11

這次更新加入多語言支援。應用程式介面和更新說明現在會依應用程式的顯示語言呈現。

**更新內容**

1. 修正 Smart View 連線後沒有畫面的問題，並新增只重新配對所選裝置的選項。
2. 修正音訊服務重新啟動時藍牙跟著重新啟動的問題。
3. 錯誤回報新增藍牙 HCI 原始記錄分享與觸控筆遙控按鈕診斷。選取的診斷資料在點選「傳送」前不會上傳。
4. 修正透過 Wonderland 套用的生成式桌布在重新啟動後變黑的問題。
5. 在觸控筆設定中，可以選擇現有的 One UI 選單或原版 ZUI 浮動選單。 （測試中）
6. 軟體更新、錯誤回報、觸控筆診斷與觸控筆設定新增英文、日文、簡體中文、繁體中文（台灣）、越南文與俄文。
7. 更新說明、OTA 通知和錯誤回報的回覆通知會依應用程式語言顯示。套用 OTA 前的重新啟動提示也已翻譯。
8. 修正 DeX 無法辨識 HDMI 音訊輸出的問題。（已驗證）

**待實機驗證**

- 觸控筆充飽時仍顯示使用中並保留浮動選單，以及 Easy Jot 的擷取與儲存
- Samsung Notes 中按住筆按鈕使用橡皮擦，放開後從下一筆恢復書寫

此版本未將媒體處理切換至 64 位元。在保留原有 64 位元測試模組的 TB371FC 上確認了安裝、開機及 OTA 應用程式啟動。未在 32 位元媒體環境中另行測試安裝。

[TB371FC_OneUI9.0_R8_v20_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v20/TB371FC_OneUI9.0_R8_v20_OTA.zip)

SHA-256 `2abf2b5903ae4112c4c18da881570ad0aa3ce2a182eeefcfbbf05b1d66af77c6`

## v15

**[R7.6 · v15](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v15)** · 2026-12-11

【注意事項】

- 已在安裝 R7.5 的實機上確認 OTA 安裝及重新啟動正常。
- 如果更新後桌布仍變成黑色，請在錯誤回報中註明桌布名稱，並說明發生在主畫面或鎖定畫面。
- Hey Google 語音喚醒，以及透過 USB-C 集線器使用滑鼠和 HDMI 輸出的問題尚未解決。

【TB371FC One UI 9.0 R7.6 更新】

1. 修正重新啟動後部分圖形桌布變黑的問題。已在籃球主題重現，修正後確認主畫面與鎖定畫面重新啟動後都能正常顯示。
2. 修正播放影片或音樂時約每 3 秒中斷一次的問題。原先 Hey Google 語音模型載入失敗時，音訊服務會反覆重新啟動。
3. 啟用三星筆記的「用手指繪圖」選單，可開啟或關閉手指繪圖。
4. 改善軟體更新和錯誤回報通知。新增 Firebase 推播通知新 OTA；OTA 通知與錯誤回報回覆均採用 Galaxy 預設通知音 Spaceline。收到 Discord 回覆推播後，回覆會立即出現在錯誤回報的對話中。也修正輸入韓文字母 ㅌ、ㅊ 時游標失去焦點的問題。
5. 在錯誤回報中新增觸控筆診斷，可記錄 30 秒內的筆吸附與取下、書寫及按鈕按下與放開。附上系統紀錄時，ZIP 會包含 pen-events.txt。如果取下 BTP-131 後無法書寫，請先啟動筆診斷，再取下筆並在三星筆記中試寫，最後附上系統紀錄提交回報。
6. 整理 Quick Share 測試版變更。已移除暫時的 Wi-Fi Direct 路由，並確認 Fold7 關閉 AdGuard 後可接收檔案。

[TB371FC_OneUI9.0_R7.6_v15_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v15/TB371FC_OneUI9.0_R7.6_v15_OTA.zip)

SHA-256 `b73697e40163092fc690907a545c31146eb7f685ae8e113586656d9cc9b425d2`

## v14

**[R7.6 · v14](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v14)** · 2026-12-11

【注意事項】

- 已在安裝 R7.5 的實機上確認 OTA 安裝及重新啟動正常。
- 如果更新後桌布仍變成黑色，請在錯誤回報中註明桌布名稱，並說明發生在主畫面或鎖定畫面。
- Hey Google 語音喚醒，以及透過 USB-C 集線器使用滑鼠和 HDMI 輸出的問題尚未解決。

【TB371FC One UI 9.0 R7.6 更新】

1. 修正重新啟動後部分圖形桌布變黑的問題。已在籃球主題重現，修正後確認主畫面與鎖定畫面重新啟動後都能正常顯示。
2. 修正播放影片或音樂時約每 3 秒中斷一次的問題。原先 Hey Google 語音模型載入失敗時，音訊服務會反覆重新啟動。
3. 啟用三星筆記的「用手指繪圖」選單，可開啟或關閉手指繪圖。
4. 改善軟體更新和錯誤回報通知。新增 Firebase 推播通知新 OTA；OTA 通知與錯誤回報回覆均採用 Galaxy 預設通知音 Spaceline。收到 Discord 回覆推播後，回覆會立即出現在錯誤回報的對話中。也修正輸入韓文字母 ㅌ、ㅊ 時游標失去焦點的問題。
5. 在錯誤回報中新增觸控筆診斷，可記錄 30 秒內的筆吸附與取下、書寫及按鈕按下與放開。附上系統紀錄時，ZIP 會包含 pen-events.txt。如果取下 BTP-131 後無法書寫，請先啟動筆診斷，再取下筆並在三星筆記中試寫，最後附上系統紀錄提交回報。
6. 整理 Quick Share 測試版變更。已移除暫時的 Wi-Fi Direct 路由，並確認 Fold7 關閉 AdGuard 後可接收檔案。

[TB371FC_OneUI9.0_R7.6_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v14/TB371FC_OneUI9.0_R7.6_OTA.zip)

SHA-256 `1ec87664644a58be2d27922b210786bb59354d886a55d65203f718d1f8facd1d`

## v12

**[R7.5 · v12](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v12)** · 2026-12-09

【注意事項】
- 已收到多筆關於重新啟動後桌布變黑的紀錄，但測試機無法重現，原因尚不明。回報時請註明桌布設定方式、鎖定方式，以及桌布是否與主畫面連動。也有使用者回報，用第三方應用程式設定桌布可避免此問題。

【R7.5 更新內容】
1. 修正圖形、PIN 碼與密碼切換時，Gatekeeper 註冊失敗（-38）導致原解鎖方式也無法使用的嚴重問題。三種方式現在都可正常切換。
2. 修正三星相機切換到錄影模式時當機並關閉的問題。若先前將影片畫質設為 UHD，請清除相機應用程式資料。
3. 修正錄影時沒有聲音的問題。立體聲錄音改用 TB371FC 的兩個類比麥克風，不再使用不存在的數位輸入。
4. 在軟體更新首頁新增「請我喝杯咖啡」贊助按鈕，贊助將用於開發所需的訂閱費用。謝謝！

[TB371FC_OneUI9.0_R7.5_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v12/TB371FC_OneUI9.0_R7.5_OTA.zip)

SHA-256 `66db7fb2a51777951e8f1e40558e227e6165bacd4116de55535663e4be7c5c8d`

## v11

**[R7.4 · v11](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v11)** · 2026-12-09

【錯誤回報答覆】
1. 重新啟動後桌布變黑：測試機無法重現，舊紀錄也未找到原因。R7.4 新增桌布專用診斷紀錄，若再發生請重新回報。
2. 儲存空間顯示為 64GB：請從復原模式恢復原廠設定。
3. Galaxy Book 多重控制的鍵盤無法使用／Galaxy Buds4 Pro 音訊中斷：Windows 上銀行或政府網站用的鍵盤安全軟體可能只阻擋鍵盤輸入。請嘗試解除平板上的鍵盤與滑鼠藍牙配對，並只連線到電腦。Buds4 Pro 回報時鍵盤、滑鼠與多重控制皆已連線。請逐一中斷周邊裝置進行測試；也可在開發人員選項將藍牙音訊編解碼器從 SSC 改為 AAC 或 SBC，或到 Galaxy Wearable 關閉 UHQ／高音質音訊。

【R7.4 主要變更】
- 新增錯誤回報和一對一回覆（FotaAgent v1.16）：提交後自動發給案件編號（#YYMMDD-XXXX），可從「我的回報」查看。「簡易詢問」可不附紀錄直接傳文字。案件詳細資料按時間顯示完整對話，也可繼續追問。只有提交回報的裝置會每 5 分鐘檢查回覆通知，點選通知可直接開啟案件。
- 修正觸控筆充飽後仍反覆跳出吸附、取下與充電通知的 CTN730 重設迴圈。最佳化 xgsi-display-color 的核心紀錄監控，改善 CPU 偶發高用量。
- OTA 復原選單與版本標籤改為「原版 R7」，修正復原後仍留下 current_version.json 的問題。錯誤回報會自動附上桌布診斷（dumpsys wallpaper）及完整的覆疊掛載資訊。

[TB371FC_OneUI9.0_R7.4_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v11/TB371FC_OneUI9.0_R7.4_OTA.zip)

SHA-256 `15f26e8716cda0a12b7c7627724fa593a93ab1e5e27b9f63d016e7213899a21b`

## v10

**[R7.3 · v10](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v10)** · 2026-12-09

- 修正主畫面與鎖定畫面桌布在重新啟動後被放大或變黑的問題（services.jar 桌布還原）。
- 包含 R7.2 的所有功能：正式／測試／手動 OTA 來源（FotaAgent v1.12）、Lenovo 原廠鍵盤原生觸控板與右 Alt 韓英切換、觸控筆應用程式 v1.14、HD 臉部辨識、重新啟動後保留藍牙配對、BTP-131 充飽電後取下時的自動恢復，以及桌布、色溫與 USB MTP。

[TB371FC_OneUI9.0_R7.3_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v10/TB371FC_OneUI9.0_R7.3_OTA.zip)

SHA-256 `028eda88f8ef296cecd6205c16cbe491381e1ca43eb4fb746b418aceeb86c021`

## v9

**[R7.2 · v9](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v9)** · 2026-12-09

- FotaAgent v1.12 新增 OTA 來源選擇，可使用正式來源、測試來源或手動輸入網址。
- 正式與測試來源皆透過 GitHub API 直接查詢，避免快取造成的延遲。
- 包含 R7.1 的所有功能：Lenovo 原廠鍵盤原生觸控板與右 Alt 韓英切換、觸控筆應用程式 v1.14、HD 臉部辨識、重新啟動後保留藍牙配對、充飽電後取下 BTP-131 時的恢復、線上 OTA 自動通知和錯誤回報、桌布、色溫及 USB MTP。

[TB371FC_OneUI9.0_R7.2_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v9/TB371FC_OneUI9.0_R7.2_OTA.zip)

SHA-256 `daee6e713c1328095f8cc93b368a538f86233a89d06d04eaae4638731fa06697`

## v8

**[R7.1 · v8](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v8)** · 2026-12-09

- 為 Lenovo 原廠鍵盤加入原生觸控板支援：游標、輕觸點按、按右鍵與雙指、三指手勢。
- 修正右 Alt 鍵韓英切換（Vendor_17ef_Product_6175.kl）。
- 內含觸控筆應用程式 v1.14：僅在使用觸控筆時顯示浮動選單，並修正關閉通知後前景服務當機的問題。
- 包含 R6～R7 所有功能：HD 臉部辨識、重新啟動後保留藍牙配對、充飽電後取下 BTP-131 時的恢復、系統設定中的觸控筆選單、線上 OTA 自動通知和錯誤回報、桌布、色溫及 USB MTP。

[TB371FC_OneUI9.0_R7.1_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v8/TB371FC_OneUI9.0_R7.1_OTA.zip)

SHA-256 `417718ef1abad8b2fafdb26593ff991dcbb1d700214cf0f5e72db0d4e81596f7`

## v6

**[R6-Hotfix-v6 · v6](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v6)** · 2026-12-09

- 修正重新啟動後遺失藍牙配對的問題（修正 xgsi-face-hal v11 的 ISehVaultKeeper::read 回傳長度）。
- 修正原廠鍵盤觸控板上的滑鼠游標（Vendor_17ef_Product_6175.idc）。
- 從背面充電座取下 BTP-131 後若無反應，可自動恢復（包含電量 77% 與 100%）；xgsi-display-color 已整合 CTN730 的充電狀態。
- 在雙欄設定中加入 One UI 9.0 風格的「觸控筆」選單，並重新設計觸控筆應用程式（v1.13）。
- 新增 Air Command 風格的浮動選單：跟隨泡泡位置、靠左或靠右對齊、原生螢幕截圖、指定筆記應用程式、開關項目，以及通知欄常駐選項。
- 新增 OTA 自動檢查間隔（預設 1 小時，可設為 10 分鐘至 12 小時）、新版本通知與一鍵錯誤回報，可將完整紀錄打包成 ZIP 傳送（FotaAgent v1.11）。
- 包含 v1～v5 所有功能：One UI 9.0 Aurora OTA、HD 臉部辨識、USB MTP、桌布、韓英切換鍵和 USB-C 觸控筆支援。

[TB371FC_R6_OTA_Hotfix_v6.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v6/TB371FC_R6_OTA_Hotfix_v6.zip)

SHA-256 `e3ad3da3384ddfeec1d41ace07db891fa599352d390c21a90388eecc3d787cfa`

## v5

**[R6-Hotfix-v5 · v5](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v5)** · 2026-12-08

- 修正重新啟動後遺失藍牙配對的問題（還原 libvkmanager.so 的 VaultKeeperManager::getInstance 與 ISehVaultKeeper V1 的持久儲存）。
- 修正 OTA 安裝畫面未立即顯示更新說明，以及未自動儲存 current_version.json 的問題。
- 包含 v4 所有功能：One UI 9.0 Aurora 線上 OTA、原生 HD 臉部辨識、觸控筆橡皮擦修正與浮動介面 v1.4、一鍵 USB MTP、桌布、韓英切換鍵與 USB-C 觸控筆支援。

[TB371FC_R6_OTA_Hotfix_v5.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v5/TB371FC_R6_OTA_Hotfix_v5.zip)

SHA-256 `444c0a27b6b7be30935e06cf56231f1299b500cf9152807dcd4b89568cfe40c4`

## v4

**[R6-Hotfix-v4 · v4](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v4)** · 2026-12-08

- 在 One UI 9.0 原生設定的「軟體更新」中整合線上 OTA，包含原版 Aurora 介面、SHA-256 完整性驗證、一鍵重新啟動安裝、版本選擇及還原原版。
- 原生 HD 臉部辨識：即時彩色預覽、四向旋轉、2 倍縮放與 ISP 臉部偵測。
- 重新啟動後保留藍牙配對（還原 libvkmanager.so 的 getInstance 與 ISehVaultKeeper V1 的持久儲存）。
- 修正觸控筆按鈕卡在橡皮擦模式的問題，並加入觸控筆浮動介面 v1.4，支援浮動動畫與選單開關。
- 新增一鍵 USB 檔案傳輸（MTP）及顯示使用者裝置名稱。
- 包含 v3 所有功能：桌布、護眼模式、韓英切換鍵與 USB-C 觸控筆支援。

[TB371FC_R6_OTA_Hotfix_v4.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v4/TB371FC_R6_OTA_Hotfix_v4.zip)

SHA-256 `eaeab89ff40f7defe79d14a8e0f9e9a71aac373ef271c90c076a727960ff7666`

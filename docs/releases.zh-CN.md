[한국어](releases.md) · [English](releases.en.md) · [日本語](releases.ja.md) · **[简体中文](releases.zh-CN.md)** · [繁體中文](releases.zh-TW.md) · [Tiếng Việt](releases.vi.md) · [Русский](releases.ru.md) · [Українська](releases.uk.md)

# TB371FC · OTA 更新日志

[← 更新指南](README.zh-CN.md)

[v36](#v36) · [v34](#v34) · [v33](#v33) · [v32](#v32) · [v29](#v29) · [v28](#v28) · [v27](#v27) · [v26](#v26) · [v25](#v25) · [v24](#v24) · [v23](#v23) · [v22](#v22) · [v21](#v21) · [v20](#v20) · [v15](#v15) · [v14](#v14) · [v12](#v12) · [v11](#v11) · [v10](#v10) · [v9](#v9) · [v8](#v8) · [v6](#v6) · [v5](#v5) · [v4](#v4)

## v36

**[R13 · v36](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v36)** · 2026-12-25

[R13 · One UI 9.0](../release-notes/R13/zh-CN.md)

## v34

**[R12.2 · v34](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v34)** · 2026-12-23

[R12.2 · One UI 9.0](../release-notes/R12.2/zh-CN.md)

## v33

**[R12.1 · v33](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v33)** · 2026-12-23

[R12.1 · One UI 9.0](../release-notes/R12.1/zh-CN.md)

## v32

**[R12 · v32](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v32)** · 2026-12-21

[R12 · One UI 9.0](../release-notes/R12/zh-CN.md)

## v29

**[R11.1 · v29](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v29)** · 2026-12-19

[R11.1 · One UI 9.0](../release-notes/R11.1/zh-CN.md)

## v28

**[R11 · v28](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v28)** · 2026-12-18

[R11 · One UI 9.0](../release-notes/R11/zh-CN.md)

## v27

**[R10 · v27](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v27)** · 2026-12-16

[🔴 R10 · One UI 9.0](../release-notes/R10/zh-CN.md)

## v26

**[R9.3 · v26](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)** · 2026-12-14

**说明**

- 本次为包含 R9（v23）、R9.1（v24）与 R9.2（v25）全部修复内容的累积更新。
- zRAM 容量修改将在重启后生效；若您此前已调整容量，更新重启后也会自动保留设置（未修改则保持默认 12 GB）。

**R9.3 更新内容**

1. **改善 Smart View（Miracast）无线投屏兼容性**
   - 修复连接声明支持 HDCP 2.x 的无线投屏器、显示器或电视时连接中断的问题，改为通过标准非 HDCP Miracast 路径稳定连接。
   - 由于不支持无线 HDCP，受 DRM 保护的视频（如 Netflix 等）无法通过无线投屏播放。
2. **新增 Smart View 1080p 60fps 支持与 30fps / 60fps 切换功能**
   - 连接支持 1080p 60fps 的无线显示设备时启用 60fps 传输，降低延迟并提升流畅度。
   - 可在“软件更新 → 菜单 → Smart View 帧率”中切换 60fps（流畅 · 低延迟）或 30fps（稳定 · 省电），无需重启，下次连接立即生效。

---

**R9 ～ R9.2 合并更新内容**

1. **恢复设备维护电池用量统计**
   - 各应用电池用量、亮屏/息屏时间及历史时段记录均可正常显示，并在重启后保留。
2. **支持 Dolby Atmos 与三星均衡器**
   - 优化音频处理路径，使原厂 Dolby Atmos 与三星均衡器协同工作且互不冲突。
3. **提升人脸识别稳定性**
   - 增强人脸识别服务停止时的自动恢复机制，改进录入数据保存稳定性与相机异常处理。
4. **支持三星笔记手写笔按键橡皮擦并启用遥控按键**
   - 按下内置手写笔侧边按键即可在三星笔记中使用橡皮擦和遥控按键功能（仅在 BTP-131 手写笔上测试）。
5. **保持 USB 调试设置并修复关闭时的 MTP/PTP 传输异常**
   - 重启后保持 USB 调试开关状态，并修复关闭 USB 调试连接电脑或重启时文件传输（MTP）/照片传输（PTP）异常的问题。
6. **新增 zRAM 内存设置并修复锁屏/重启重置问题**
   - 可在 OTA 应用内调整 zRAM 容量（4 / 6（推荐） / 8 / 12 GB）并查看实机基准测试结果。
   - 改进存储路径，使设置 PIN/图案/密码的设备在解锁前启动阶段也能正常读取配置，不再恢复默认 12 GB。
7. **更新 OTA 应用补丁状态校验功能**
   - 纳入 Dolby Atmos、三星均衡器、zRAM 脚本与无线投屏模块，支持校验全部 23 项组件状态。
8. **强化反馈聊天按需诊断请求与错误报告功能**
   - 新增聊天内“允许并发送”/“拒绝”诊断请求与失败原因反馈，修复卡片排版，提升 Root 收集器稳定性并显示内核信息与匿名用户 ID。

[TB371FC_OneUI9.0_R9.3_v26_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v26/TB371FC_OneUI9.0_R9.3_v26_OTA.zip)

SHA-256 `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`

## v25

**[R9.2 · v25](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v25)** · 2026-12-14

**说明**

- 本次为包含 R9（v23）与 R9.1（v24）全部修复内容的累积更新。
- zRAM 容量修改将在重启后生效；若您此前已调整容量，更新重启后也会自动保留设置（未修改则保持默认 12 GB）。

**R9.2 更新内容**

1. **问题反馈聊天新增按需诊断日志请求功能**
   - 当开发者在反馈聊天中请求指定诊断项目时，用户可直接选择“允许并发送”或“拒绝”。
   - 拒绝请求或收集失败时，聊天窗口也会自动反馈状态与原因。
2. **提升 Root 诊断收集器稳定性**
   - 修复连续请求诊断时因存储缓存冲突导致收集失败的问题。
   - 当目标文件或目录不存在时不再上传空压缩包，而是直接提示失败原因。
3. **优化诊断请求卡片排版**
   - 修复诊断请求气泡文字被底部按钮或状态标签宽度过度挤压的问题。

---

**R9 / R9.1 合并更新内容**

1. **恢复设备维护电池用量统计**
   - 各应用电池用量、亮屏/息屏时间及历史时段记录均可正常显示，并在重启后保留。
2. **支持 Dolby Atmos 与三星均衡器**
   - 优化音频处理路径，使原厂 Dolby Atmos 与三星均衡器协同工作且互不冲突。
3. **提升人脸识别稳定性**
   - 增强人脸识别服务停止时的自动恢复机制，改进录入数据保存稳定性与相机异常处理。
4. **支持三星笔记手写笔按键橡皮擦并启用遥控按键**
   - 按下内置手写笔侧边按键即可在三星笔记中使用橡皮擦和遥控按键功能（仅在 BTP-131 手写笔上测试）。
5. **保持 USB 调试设置并修复关闭时的 MTP/PTP 传输异常**
   - 重启后保持 USB 调试开关状态，并修复关闭 USB 调试连接电脑或重启时文件传输（MTP）/照片传输（PTP）异常的问题。
6. **新增 zRAM 内存设置并修复锁屏/重启重置问题**
   - 可在 OTA 应用内调整 zRAM 容量（4 / 6（推荐） / 8 / 12 GB）并查看实机基准测试结果。
   - 改进存储路径，使设置 PIN/图案/密码的设备在解锁前启动阶段也能正常读取配置，不再恢复默认 12 GB。
7. **更新 OTA 应用补丁状态校验功能**
   - 纳入 Dolby Atmos、三星均衡器、zRAM 脚本等 R9/R9.1 新增项目，支持校验全部 23 项组件状态。
8. **强化错误报告信息显示与诊断日志**
   - 显示当前内核信息与自动分配的匿名用户 ID，同时收集 Dolby Atmos、三星均衡器、zRAM、USB/MTP 与电池统计日志并提升收集速度。

[TB371FC_OneUI9.0_R9.2_v25_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v25/TB371FC_OneUI9.0_R9.2_v25_OTA.zip)

SHA-256 `357124c7f0c92fc9d5b48e060a43e315b0bef7bb606a826ab4271cccdfcb9aca`

## v24

**[R9.1 · v24](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v24)** · 2026-12-14

**说明**

- 本次为包含 R9（v23）及此前全部修复内容的累积更新。
- 若您此前已调整过 zRAM 容量，更新并重启后系统会自动保留当前设置。

**更新内容**

1. **修复锁屏密码/重启导致 zRAM 设置重置的问题**
   - 修复在已设置 PIN、图案或密码的设备上修改 zRAM 容量或重启后，会恢复为默认值（12 GB）的问题。
   - 改进了保存路径，使设备在解锁前的启动阶段也能正常读取配置。
2. **修复关闭 USB 调试时文件传输（MTP）/照片传输（PTP）异常**
   - 修复在关闭 USB 调试的状态下连接电脑或重启后，USB 连接选项不弹出或文件/照片传输无法正常使用的问题。
3. **更新 OTA 应用补丁状态校验列表**
   - 将 Dolby Atmos、三星均衡器、zRAM 脚本等 R9/R9.1 新增的 7 项补丁纳入校验清单，现可检查全部 23 项组件的生效状态。
4. **增强错误报告诊断日志**
   - 为错误报告补充采集 Dolby Atmos 与三星均衡器状态、zRAM、USB/MTP 及电池统计诊断日志，并大幅提升采集速度。

---

**R9 · TB371FC One UI 9.0 更新**

**说明**

- 本次为包含 R8.2（v22）及此前全部修复内容的累积更新。
- zRAM 容量修改将在重启后生效；若不作修改，将保持原有默认值（12 GB）。

**更新内容**

1. **恢复设备维护电池用量统计**
   - 各应用电池用量、亮屏/息屏时间及历史时段记录均可正常显示。
   - 重启后仍可保留先前的电池使用记录。
2. **支持 Dolby Atmos 与三星均衡器**
   - 优化了音频处理路径，使原厂 Dolby Atmos 与三星均衡器能够协同工作且互不冲突。
3. **提升人脸识别稳定性**
   - 增强了人脸识别服务停止时的自动恢复机制。
   - 改进了录入数据保存稳定性与相机异常处理。
4. **支持三星笔记手写笔按键橡皮擦并启用遥控按键**
   - 按下平板内置手写笔的侧边按键，即可在三星笔记中使用橡皮擦和遥控按键功能。
   - 仅在 BTP-131 手写笔上完成测试。
5. **保持 USB 调试开关设置**
   - USB 调试的开启/关闭选择在重启后不再重置，将按用户设置保持。
6. **新增 zRAM 内存设置**
   - 可在 OTA 应用内直接调整 zRAM 容量（4 / 6（推荐） / 8 / 12 GB）并查看实机基准测试结果。
7. **优化错误报告信息显示**
   - 在错误报告页面与提交反馈时，将一并显示当前使用的内核信息及自动分配的匿名用户 ID。

[TB371FC_OneUI9.0_R9.1_v24_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v24/TB371FC_OneUI9.0_R9.1_v24_OTA.zip)

SHA-256 `7888307ad7972d6e4adf44c22d0ecf73a7600bccda69908f44e0d51d5fdcc7d0`

## v23

**[R9 · v23](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v23)** · 2026-12-14

**说明**

- 本次为包含 R8.2（v22）及此前全部修复内容的累积更新。
- zRAM 容量修改将在重启后生效；若不作修改，将保持原有默认值（12 GB）。

**更新内容**

1. **恢复设备维护电池用量统计**
   - 各应用电池用量、亮屏/息屏时间及历史时段记录均可正常显示。
   - 重启后仍可保留先前的电池使用记录。
2. **支持 Dolby Atmos 与三星均衡器**
   - 优化了音频处理路径，使原厂 Dolby Atmos 与三星均衡器能够协同工作且互不冲突。
3. **提升人脸识别稳定性**
   - 增强了人脸识别服务停止时的自动恢复机制。
   - 改进了录入数据保存稳定性与相机异常处理。
4. **支持三星笔记手写笔按键橡皮擦并启用遥控按键**
   - 按下平板内置手写笔的侧边按键，即可在三星笔记中使用橡皮擦和遥控按键功能。
   - 仅在 BTP-131 手写笔上完成测试。
5. **保持 USB 调试开关设置**
   - USB 调试的开启/关闭选择在重启后不再重置，将按用户设置保持。
6. **新增 zRAM 内存设置**
   - 可在 OTA 应用内直接调整 zRAM 容量（4 / 6（推荐） / 8 / 12 GB）并查看实机基准测试结果。
7. **优化错误报告信息显示**
   - 在错误报告页面与提交反馈时，将一并显示当前使用的内核信息及自动分配的匿名用户 ID。

[TB371FC_OneUI9.0_R9_v23_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v23/TB371FC_OneUI9.0_R9_v23_OTA.zip)

SHA-256 `81939bf5508493ca4712c782ca3c76fd34f4f038339482be0038f31a48f37f66`

## v22

**[R8.2 · v22](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v22)** · 2026-12-12

**说明**

- 设备诊断结果仅在点击“发送”后才会上传。

**更新内容**

1. 改进了错误报告中的设备诊断功能。最多可记录 3 分钟，且不包含敏感信息。
2. 调整了新建问题反馈页面中诊断按钮的间距，触控笔诊断菜单现在会显示在按钮正上方。
3. 回复已有问题反馈时，如果遇到 403 错误，应用会提示新建问题反馈后再试。
4. 现在可在应用内查看补丁状态。官方比对基准从 R8.2 开始提供。

[TB371FC_OneUI9.0_R8.2_v22_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v22/TB371FC_OneUI9.0_R8.2_v22_OTA.zip)

SHA-256 `8c1b2fbba4cea9e4d8348020015edf572020ed61ef0d612fc07c7f98fbe3db6f`

## v21

**[R8.1 · v21](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v21)** · 2026-12-12

**说明**

- 设备诊断结果仅在点击“发送”后才会上传。

**更新内容**

1. 修复了横屏时长按手势导航条启动“圈定即搜”时，触控识别区域偏移的问题。
2. 改进了错误报告中的设备诊断功能。
3. 问题反馈界面和提交的报告现在会显示实际安装的 OTA 版本。

[TB371FC_OneUI9.0_R8.1_v21_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v21/TB371FC_OneUI9.0_R8.1_v21_OTA.zip)

SHA-256 `a8d83bdf62a9e999ff5b0774dafbae06c3297c7b59d21ff16b4ee7d1b43f0562`

## v20

**[R8 · v20](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v20)** · 2026-12-11

本次更新包含多语言补丁。应用界面和更新说明现在会按应用语言显示。

**更新内容**

1. 修复了 Smart View 连接后不显示画面的问题，并添加了仅重新配对所选设备的选项。
2. 修复了音频服务重启时蓝牙随之重启的问题。
3. 问题报告新增蓝牙 HCI 原始日志分享和触控笔遥控按钮诊断。所选诊断数据在点击“发送”之前不会上传。
4. 修复了通过 Wonderland 应用的生成式壁纸在重启后变黑的问题。
5. 在触控笔设置中，可以在现有的 One UI 菜单和原版 ZUI 悬浮菜单之间切换。 （测试中）
6. 软件更新、问题报告、触控笔诊断和触控笔设置新增英语、日语、简体中文、繁体中文（台湾）、越南语和俄语。
7. 更新说明、OTA 通知和问题报告回复通知会按应用语言显示。OTA 应用前的重启提示也已翻译。
8. 修复了 DeX 无法识别 HDMI 音频输出的问题。（已验证）

**待实机验证**

- 触控笔满电时仍显示使用中并保留悬浮菜单，以及 Easy Jot 的截图与保存
- Samsung Notes 中按住笔按钮使用橡皮擦，松开后从下一笔恢复书写

此版本未将媒体处理切换至 64 位。在保留原有 64 位测试模块的 TB371FC 上验证了安装、开机及 OTA 应用启动。未在 32 位媒体环境中单独测试安装。

[TB371FC_OneUI9.0_R8_v20_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v20/TB371FC_OneUI9.0_R8_v20_OTA.zip)

SHA-256 `2abf2b5903ae4112c4c18da881570ad0aa3ce2a182eeefcfbbf05b1d66af77c6`

## v15

**[R7.6 · v15](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v15)** · 2026-12-11

【注意事项】

- 已在安装 R7.5 的实体设备上验证 OTA 安装和重启。
- 如果更新后壁纸仍变黑，请在问题报告中注明壁纸名称，并说明问题出现在主屏幕还是锁定屏幕。
- Hey Google 语音唤醒，以及通过 USB-C 集线器使用鼠标和 HDMI 输出的问题尚未解决。

【TB371FC One UI 9.0 R7.6 更新】

1. 修复重启后部分图形壁纸变黑的问题。已在篮球主题下复现，修复后确认重启时主屏幕和锁定屏幕均能正常显示。
2. 修复播放视频或音乐时约每 3 秒卡顿一次的问题。原因为 Hey Google 语音模型加载失败时，音频服务反复重启。
3. 启用三星笔记中的“用手指绘制”菜单，可开启或关闭手指绘制。
4. 改进软件更新和问题报告通知。通过 Firebase 推送通知新的 OTA；OTA 和问题报告的回复均使用 Galaxy 默认提示音 Spaceline。收到 Discord 回复推送后，回复会立即出现在问题报告聊天中。修复了输入韩文字母 ㅌ、ㅊ 时光标丢失焦点的问题。
5. 在问题报告中新增触控笔诊断，可记录 30 秒内的笔吸附与取下、书写及按钮按下与松开。附上系统日志时，ZIP 会包含 pen-events.txt。若取下 BTP-131 后无法书写，请先启动笔诊断，再取下笔并在三星笔记中书写，最后附上系统日志提交报告。
6. 整理 Quick Share 测试版改动。移除了临时的 Wi-Fi Direct 路由；已验证在关闭 AdGuard 的 Fold7 上可以接收文件。

[TB371FC_OneUI9.0_R7.6_v15_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v15/TB371FC_OneUI9.0_R7.6_v15_OTA.zip)

SHA-256 `b73697e40163092fc690907a545c31146eb7f685ae8e113586656d9cc9b425d2`

## v14

**[R7.6 · v14](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v14)** · 2026-12-11

【注意事项】

- 已在安装 R7.5 的实体设备上验证 OTA 安装和重启。
- 如果更新后壁纸仍变黑，请在问题报告中注明壁纸名称，并说明问题出现在主屏幕还是锁定屏幕。
- Hey Google 语音唤醒，以及通过 USB-C 集线器使用鼠标和 HDMI 输出的问题尚未解决。

【TB371FC One UI 9.0 R7.6 更新】

1. 修复重启后部分图形壁纸变黑的问题。已在篮球主题下复现，修复后确认重启时主屏幕和锁定屏幕均能正常显示。
2. 修复播放视频或音乐时约每 3 秒卡顿一次的问题。原因为 Hey Google 语音模型加载失败时，音频服务反复重启。
3. 启用三星笔记中的“用手指绘制”菜单，可开启或关闭手指绘制。
4. 改进软件更新和问题报告通知。通过 Firebase 推送通知新的 OTA；OTA 和问题报告的回复均使用 Galaxy 默认提示音 Spaceline。收到 Discord 回复推送后，回复会立即出现在问题报告聊天中。修复了输入韩文字母 ㅌ、ㅊ 时光标丢失焦点的问题。
5. 在问题报告中新增触控笔诊断，可记录 30 秒内的笔吸附与取下、书写及按钮按下与松开。附上系统日志时，ZIP 会包含 pen-events.txt。若取下 BTP-131 后无法书写，请先启动笔诊断，再取下笔并在三星笔记中书写，最后附上系统日志提交报告。
6. 整理 Quick Share 测试版改动。移除了临时的 Wi-Fi Direct 路由；已验证在关闭 AdGuard 的 Fold7 上可以接收文件。

[TB371FC_OneUI9.0_R7.6_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v14/TB371FC_OneUI9.0_R7.6_OTA.zip)

SHA-256 `1ec87664644a58be2d27922b210786bb59354d886a55d65203f718d1f8facd1d`

## v12

**[R7.5 · v12](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v12)** · 2026-12-09

【注意事项】
- 已收到多份关于重启后壁纸变黑的日志，但测试设备暂无法复现，原因尚不明确。反馈时请注明壁纸设置方式、锁屏方式，以及是否与主屏幕壁纸联动。部分用户反馈通过第三方应用设置壁纸后不再出现问题。

【R7.5 更新内容】
1. 修复在图案、PIN 和密码之间切换时，Gatekeeper 注册失败（-38）导致原解锁方式也失效的严重问题。三种方式之间现可正常切换。
2. 修复三星相机切换到视频模式时卡死并退出的问题。如果先前将视频画质设为 UHD，请清除相机应用数据。
3. 修复录制视频时无声的问题。立体声录音改用 TB371FC 的两个模拟麦克风，不再使用不存在的数字输入。
4. 在软件更新首页新增“请我喝杯咖啡”赞助按钮，赞助将用于开发所需的订阅费用。谢谢！

[TB371FC_OneUI9.0_R7.5_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v12/TB371FC_OneUI9.0_R7.5_OTA.zip)

SHA-256 `66db7fb2a51777951e8f1e40558e227e6165bacd4116de55535663e4be7c5c8d`

## v11

**[R7.4 · v11](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v11)** · 2026-12-09

【问题报告回复】
1. 重启后壁纸变黑：测试设备未能复现，既有日志也无法确定原因。R7.4 新增了壁纸专用诊断日志，如再次发生请重新反馈。
2. 存储容量显示为 64GB：请在恢复模式下恢复出厂设置。
3. Galaxy Book 多重控制的键盘无响应／Galaxy Buds4 Pro 音频断续：Windows 上银行或政务网站使用的键盘安全软件可能只拦截键盘输入。请尝试取消键盘和鼠标与平板的蓝牙配对，仅连接电脑。Buds4 Pro 的反馈环境中，键盘、鼠标和多重控制同时连接。请逐个断开外设并测试；也可在开发者选项中将蓝牙音频编解码器从 SSC 换成 AAC 或 SBC，或在 Galaxy Wearable 中关闭 UHQ／高音质音频。

【R7.4 主要改动】
- 新增问题报告和一对一回复（FotaAgent v1.16）：提交后自动分配工单编号（#YYMMDD-XXXX），可在“我的报告”中查看。“简单咨询”支持不附日志直接发送文字。工单详情按时间显示完整对话并支持追问。仅提交报告的设备每 5 分钟检查回复通知，点按通知可直接打开工单。
- 修复笔充满电仍反复弹出吸附、取下与充电提示的 CTN730 重置循环。优化 xgsi-display-color 的内核日志监视，缓解偶发的 CPU 占用过高。
- 将 OTA 回滚菜单和版本标签改为“原版 R7”，修复回滚后 current_version.json 残留的问题。问题报告会自动收录壁纸诊断（dumpsys wallpaper）及全部覆盖挂载信息。

[TB371FC_OneUI9.0_R7.4_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v11/TB371FC_OneUI9.0_R7.4_OTA.zip)

SHA-256 `15f26e8716cda0a12b7c7627724fa593a93ab1e5e27b9f63d016e7213899a21b`

## v10

**[R7.3 · v10](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v10)** · 2026-12-09

- 修复主屏幕和锁定屏幕的壁纸在重启后被放大或变黑的问题（services.jar 壁纸还原）。
- 包含 R7.2 的全部功能：官方／测试／手动 OTA 源（FotaAgent v1.12）、联想原装键盘原生触控板和右 Alt 韩英切换、触控笔应用 v1.14、高清人脸识别、重启保留蓝牙配对、充满电后取下 BTP-131 可自动恢复，以及壁纸、色温和 USB MTP。

[TB371FC_OneUI9.0_R7.3_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v10/TB371FC_OneUI9.0_R7.3_OTA.zip)

SHA-256 `028eda88f8ef296cecd6205c16cbe491381e1ca43eb4fb746b418aceeb86c021`

## v9

**[R7.2 · v9](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v9)** · 2026-12-09

- FotaAgent v1.12 新增 OTA 源选择，可使用官方源、测试源或手动输入地址。
- 官方和测试源均通过 GitHub API 直接查询，避免缓存造成的延迟。
- 包含 R7.1 的全部功能：联想原装键盘原生触控板与右 Alt 韩英切换、触控笔应用 v1.14、高清人脸识别、重启保留蓝牙配对、充满电后取下 BTP-131 时的恢复、在线 OTA 自动通知和问题报告、壁纸、色温及 USB MTP。

[TB371FC_OneUI9.0_R7.2_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v9/TB371FC_OneUI9.0_R7.2_OTA.zip)

SHA-256 `daee6e713c1328095f8cc93b368a538f86233a89d06d04eaae4638731fa06697`

## v8

**[R7.1 · v8](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v8)** · 2026-12-09

- 为联想原装键盘添加原生触控板支持：光标、轻触单击、右键以及双指和三指手势。
- 修复右 Alt 键韩英切换（Vendor_17ef_Product_6175.kl）。
- 包含触控笔应用 v1.14：浮动菜单仅在用笔时显示，并修复关闭通知后前台服务崩溃的问题。
- 包含 R6～R7 全部功能：高清人脸识别、重启保留蓝牙配对、充满电后取下 BTP-131 时的恢复、系统设置内的触控笔菜单、在线 OTA 自动通知和问题报告、壁纸、色温及 USB MTP。

[TB371FC_OneUI9.0_R7.1_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v8/TB371FC_OneUI9.0_R7.1_OTA.zip)

SHA-256 `417718ef1abad8b2fafdb26593ff991dcbb1d700214cf0f5e72db0d4e81596f7`

## v6

**[R6-Hotfix-v6 · v6](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v6)** · 2026-12-09

- 修复重启后蓝牙配对丢失的问题（修正 xgsi-face-hal v11 的 ISehVaultKeeper::read 返回长度）。
- 修复原装键盘触控板上的鼠标指针（Vendor_17ef_Product_6175.idc）。
- 新增从背部充电位取下 BTP-131 后触控笔无响应时的自动恢复（包括电量为 77% 和 100% 的情况），并在 xgsi-display-color 中联动 CTN730 充电状态。
- 在双栏设置中加入 One UI 9.0 风格的触控笔菜单，全面重设计触控笔应用（v1.13）。
- 新增 Air Command 风格浮动菜单：跟随气泡位置、左右对齐、原生截图、指定笔记应用、启用或停用各项目，以及通知栏常驻选项。
- 新增 OTA 自动检查间隔（默认 1 小时，可设为 10 分钟至 12 小时）、新版本通知和一键问题报告，可将全部日志打包为 ZIP 发送（FotaAgent v1.11）。
- 包含 v1～v5 的全部功能：One UI 9.0 Aurora OTA、高清人脸识别、USB MTP、壁纸、韩英切换键和 USB-C 触控笔支持。

[TB371FC_R6_OTA_Hotfix_v6.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v6/TB371FC_R6_OTA_Hotfix_v6.zip)

SHA-256 `e3ad3da3384ddfeec1d41ace07db891fa599352d390c21a90388eecc3d787cfa`

## v5

**[R6-Hotfix-v5 · v5](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v5)** · 2026-12-08

- 修复重启后蓝牙配对丢失的问题（恢复 libvkmanager.so 中的 VaultKeeperManager::getInstance 和 ISehVaultKeeper V1 持久存储）。
- 修复 OTA 安装页面未立即显示更新说明以及 current_version.json 自动保存的问题。
- 包含 v4 全部功能：One UI 9.0 Aurora 在线 OTA、原生高清人脸识别、触控笔橡皮擦修复和浮层界面 v1.4、一键 USB MTP、壁纸、韩英切换键及 USB-C 触控笔支持。

[TB371FC_R6_OTA_Hotfix_v5.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v5/TB371FC_R6_OTA_Hotfix_v5.zip)

SHA-256 `444c0a27b6b7be30935e06cf56231f1299b500cf9152807dcd4b89568cfe40c4`

## v4

**[R6-Hotfix-v4 · v4](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v4)** · 2026-12-08

- 在 One UI 9.0 原生设置的“软件更新”中集成在线 OTA，包含原版 Aurora 界面、SHA-256 完整性校验、一键重启安装、版本选择和回滚原版。
- 原生高清人脸识别：实时彩色预览、四向旋转、2 倍缩放和 ISP 人脸检测。
- 重启后保留蓝牙配对（恢复 libvkmanager.so 的 getInstance 和 ISehVaultKeeper V1 持久存储）。
- 修复触控笔按键一直处于橡皮擦状态的问题，新增浮层界面 v1.4，支持浮动动画和菜单开关。
- 新增一键 USB 文件传输（MTP）及用户设备名称显示。
- 包含 v3 全部功能：壁纸、护眼模式、韩英切换键和 USB-C 触控笔支持。

[TB371FC_R6_OTA_Hotfix_v4.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v4/TB371FC_R6_OTA_Hotfix_v4.zip)

SHA-256 `eaeab89ff40f7defe79d14a8e0f9e9a71aac373ef271c90c076a727960ff7666`

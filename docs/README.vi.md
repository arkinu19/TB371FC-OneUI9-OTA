[한국어](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **[Tiếng Việt](README.vi.md)** · [Русский](README.ru.md)

![One UI 9.0 · TB371FC · Android 17](../assets/banner.svg)

# TB371FC · One UI 9.0 OTA

Bản cập nhật tích lũy cho ROM không chính thức dành riêng cho mẫu TB371FC của Lenovo Xiaoxin Pad Pro 12.7 (2023).

[OTA mới nhất](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest) · [Nhật ký thay đổi theo phiên bản](releases.vi.md) · [Hướng dẫn cài ROM](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.vi.md)

> [!IMPORTANT]
> Không thể dùng tệp ZIP OTA để cài ROM lần đầu từ ZUI gốc. Hãy sao lưu dữ liệu trước khi thực hiện. R10 chưa được phát hành.

## Cách cập nhật

1. Từ R7 trở lên, mở **Cài đặt → Cập nhật phần mềm** và kiểm tra bản cập nhật trong kho phát hành chính thức. Nếu đang dùng R5 hoặc R6, hãy xem hướng dẫn cài ROM.
2. Bạn có thể cài trực tiếp bản cập nhật tích lũy mới nhất. Hãy kiểm tra phiên bản sẽ cài và đảm bảo thiết bị còn đủ pin. Không tắt nguồn khi thiết bị đang khởi động lại.
3. Sau khi cài đặt, hãy kiểm tra lại phiên bản. Từ R8.2 trở lên, bạn có thể [đối chiếu trạng thái bản vá](../patch-catalogs).

## R9.3 · v26

Smart View cho phép chọn 30 hoặc 60 khung hình/giây khi phản chiếu không dây ở độ phân giải 1080p. Video được bảo vệ bằng DRM không phát được qua tính năng phản chiếu không dây. Bản cập nhật cũng bao gồm các thay đổi từ R9 đến R9.2. [Bản phát hành](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)

## Tải xuống thủ công

Tải `TB371FC_OneUI9.0_R9.3_v26_OTA.zip` trong mục **Assets** của bản phát hành. Không dùng tệp nén `Source code` để cài đặt.

Trong thư mục chứa tệp ZIP vừa tải xuống, chạy lệnh sau bằng PowerShell.

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R9.3_v26_OTA.zip -Algorithm SHA256
```

Kiểm tra xem mã SHA-256 có khớp với `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457` hay không.

## Báo lỗi

Vào **Cài đặt → Cập nhật phần mềm → Báo lỗi** và cung cấp phiên bản đã cài, các bước tái hiện lỗi và thông tin thiết bị. Không đăng công khai thông tin cá nhân hoặc nhật ký chẩn đoán. Chỉ gửi kết quả chẩn đoán thiết bị sau khi đã xem nội dung và đồng ý gửi.

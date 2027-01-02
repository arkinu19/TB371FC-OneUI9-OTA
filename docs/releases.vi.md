[한국어](releases.md) · [English](releases.en.md) · [日本語](releases.ja.md) · [简体中文](releases.zh-CN.md) · [繁體中文](releases.zh-TW.md) · **[Tiếng Việt](releases.vi.md)** · [Русский](releases.ru.md) · [Українська](releases.uk.md)

# TB371FC · Ghi chú phát hành OTA

[← Hướng dẫn cập nhật](README.vi.md)

[v36](#v36) · [v34](#v34) · [v33](#v33) · [v32](#v32) · [v29](#v29) · [v28](#v28) · [v27](#v27) · [v26](#v26) · [v25](#v25) · [v24](#v24) · [v23](#v23) · [v22](#v22) · [v21](#v21) · [v20](#v20) · [v15](#v15) · [v14](#v14) · [v12](#v12) · [v11](#v11) · [v10](#v10) · [v9](#v9) · [v8](#v8) · [v6](#v6) · [v5](#v5) · [v4](#v4)

## v36

**[R13 · v36](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v36)** · 2026-12-25

[R13 · One UI 9.0](../release-notes/R13/vi.md)

## v34

**[R12.2 · v34](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v34)** · 2026-12-23

[R12.2 · One UI 9.0](../release-notes/R12.2/vi.md)

## v33

**[R12.1 · v33](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v33)** · 2026-12-23

[R12.1 · One UI 9.0](../release-notes/R12.1/vi.md)

## v32

**[R12 · v32](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v32)** · 2026-12-21

[R12 · One UI 9.0](../release-notes/R12/vi.md)

## v29

**[R11.1 · v29](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v29)** · 2026-12-19

[R11.1 · One UI 9.0](../release-notes/R11.1/vi.md)

## v28

**[R11 · v28](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v28)** · 2026-12-18

[R11 · One UI 9.0](../release-notes/R11/vi.md)

## v27

**[R10 · v27](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v27)** · 2026-12-16

[🔴 R10 · One UI 9.0](../release-notes/R10/vi.md)

## v26

**[R9.3 · v26](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)** · 2026-12-14

**Lưu ý**

- Đây là bản cập nhật tích lũy bao gồm toàn bộ các bản sửa lỗi từ R9 (v23), R9.1 (v24) và R9.2 (v25).
- Thay đổi dung lượng zRAM có hiệu lực sau khi khởi động lại; nếu bạn đã thay đổi trước đó, cài đặt vẫn được tự động giữ nguyên (mặc định là 12 GB).

**Điểm mới trên R9.3**

1. **Cải thiện khả năng tương thích Smart View (Miracast)**
   - Khắc phục sự cố gián đoạn kết nối Smart View trên các bộ thu không dây, màn hình và TV có khai báo HDCP 2.x, giúp kết nối ổn định qua Miracast tiêu chuẩn không HDCP.
   - Do không hỗ trợ HDCP không dây, các video có bảo vệ DRM (như Netflix, v.v.) sẽ không phát được qua phản chiếu không dây.
2. **Hỗ trợ Smart View 1080p 60fps và tùy chọn chuyển đổi 30fps / 60fps**
   - Bật truyền 1080p 60fps trên các màn hình hỗ trợ để giảm độ trễ và tăng độ mượt.
   - Chọn 60fps (Mượt mà · Độ trễ thấp) hoặc 30fps (Ổn định · Tiết kiệm pin) tại Cập nhật phần mềm → Menu → Tốc độ khung hình Smart View; áp dụng ngay từ lần kết nối tiếp theo không cần khởi động lại.

---

**Nội dung cập nhật tích hợp từ R9 – R9.2**

1. **Khôi phục thống kê mức sử dụng pin trong Chăm sóc thiết bị**
   - Mức sử dụng pin theo ứng dụng, thời gian bật/tắt màn hình và lịch sử các khoảng thời gian hiển thị bình thường và được giữ lại sau khi khởi động lại.
2. **Hỗ trợ Dolby Atmos và Bộ cân bằng âm thanh Samsung**
   - Cải thiện đường dẫn xử lý âm thanh để Dolby Atmos gốc và Bộ cân bằng âm thanh Samsung hoạt động cùng lúc không xung đột.
3. **Cải thiện độ ổn định nhận diện khuôn mặt**
   - Bổ sung cơ chế tự khôi phục khi dịch vụ dừng, đồng thời cải thiện lưu dữ liệu đăng ký và xử lý ngoại lệ camera.
4. **Hỗ trợ tẩy bằng nút bút trên Samsung Notes và kích hoạt nút từ xa**
   - Nhấn nút bên hông của bút đi kèm máy để dùng tính năng tẩy và nút từ xa trong Samsung Notes (chỉ thử nghiệm với bút BTP-131).
5. **Giữ nguyên cài đặt Gỡ lỗi USB và sửa lỗi MTP/PTP khi tắt Gỡ lỗi USB**
   - Giữ nguyên trạng thái bật/tắt Gỡ lỗi USB sau khi khởi động lại và khắc phục lỗi Truyền tệp (MTP)/Truyền ảnh (PTP) khi tắt Gỡ lỗi USB.
6. **Thêm cài đặt bộ nhớ zRAM và sửa lỗi đặt lại sau màn hình khóa/khởi động lại**
   - Thay đổi dung lượng zRAM (4 / 6 (Khuyên dùng) / 8 / 12 GB) và xem kết quả đo hiệu năng ngay trong ứng dụng OTA.
   - Cải thiện đường dẫn lưu trữ để thiết bị có PIN/mẫu hình/mật khẩu vẫn tải đúng cài đặt trước khi mở khóa thay vì quay về 12 GB.
7. **Cập nhật kiểm tra trạng thái bản vá trong ứng dụng OTA**
   - Hỗ trợ kiểm tra đủ 23 thành phần gồm Dolby Atmos, Bộ cân bằng Samsung, script zRAM và mô-đun chia sẻ màn hình không dây.
8. **Yêu cầu chẩn đoán theo nhu cầu trong chat và cải thiện Báo cáo lỗi**
   - Thêm tùy chọn [Cho phép & Gửi] / [Từ chối] kèm phản hồi lý do lỗi ngay trong khung chat, sửa bố cục thẻ, cải thiện độ ổn định bộ thu thập root và hiển thị thông tin nhân cùng ID ẩn danh.

[TB371FC_OneUI9.0_R9.3_v26_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v26/TB371FC_OneUI9.0_R9.3_v26_OTA.zip)

SHA-256 `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`

## v25

**[R9.2 · v25](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v25)** · 2026-12-14

**Lưu ý**

- Đây là bản cập nhật tích lũy bao gồm toàn bộ các bản sửa lỗi từ R9 (v23) và R9.1 (v24).
- Thay đổi dung lượng zRAM có hiệu lực sau khi khởi động lại; nếu bạn đã thay đổi trước đó, cài đặt vẫn được tự động giữ nguyên (mặc định là 12 GB).

**Điểm mới trên R9.2**

1. **Thêm tính năng yêu cầu nhật ký chẩn đoán theo nhu cầu trong khung chat báo lỗi**
   - Khi nhà phát triển yêu cầu mục chẩn đoán cụ thể trong khung chat, bạn có thể chọn [Cho phép & Gửi] hoặc [Từ chối] trực tiếp.
   - Các yêu cầu bị từ chối hoặc thu thập thất bại cũng sẽ được báo lại kèm lý do ngay trong khung chat.
2. **Cải thiện độ ổn định của bộ thu thập chẩn đoán root**
   - Sửa lỗi xung đột bộ đệm lưu trữ gây thất bại khi gửi yêu cầu chẩn đoán liên tiếp.
   - Không tải lên tệp ZIP rỗng khi tệp hoặc thư mục mục tiêu không tồn tại, thay vào đó thông báo rõ lý do lỗi.
3. **Cải thiện giao diện thẻ yêu cầu chẩn đoán trong chat**
   - Sửa lỗi bong bóng tin nhắn yêu cầu chẩn đoán bị co hẹp theo chiều rộng nút bấm hoặc nhãn trạng thái bên dưới.

---

**Nội dung cập nhật tích hợp từ R9 / R9.1**

1. **Khôi phục thống kê mức sử dụng pin trong Chăm sóc thiết bị**
   - Mức sử dụng pin theo ứng dụng, thời gian bật/tắt màn hình và lịch sử các khoảng thời gian hiển thị bình thường và được giữ lại sau khi khởi động lại.
2. **Hỗ trợ Dolby Atmos và Bộ cân bằng âm thanh Samsung**
   - Cải thiện đường dẫn xử lý âm thanh để Dolby Atmos gốc và Bộ cân bằng âm thanh Samsung hoạt động cùng lúc không xung đột.
3. **Cải thiện độ ổn định nhận diện khuôn mặt**
   - Bổ sung cơ chế tự khôi phục khi dịch vụ dừng, đồng thời cải thiện lưu dữ liệu đăng ký và xử lý ngoại lệ camera.
4. **Hỗ trợ tẩy bằng nút bút trên Samsung Notes và kích hoạt nút từ xa**
   - Nhấn nút bên hông của bút đi kèm máy để dùng tính năng tẩy và nút từ xa trong Samsung Notes (chỉ thử nghiệm với bút BTP-131).
5. **Giữ nguyên cài đặt Gỡ lỗi USB và sửa lỗi MTP/PTP khi tắt Gỡ lỗi USB**
   - Giữ nguyên trạng thái bật/tắt Gỡ lỗi USB sau khi khởi động lại và khắc phục lỗi Truyền tệp (MTP)/Truyền ảnh (PTP) khi tắt Gỡ lỗi USB.
6. **Thêm cài đặt bộ nhớ zRAM và sửa lỗi đặt lại sau màn hình khóa/khởi động lại**
   - Thay đổi dung lượng zRAM (4 / 6 (Khuyên dùng) / 8 / 12 GB) và xem kết quả đo hiệu năng ngay trong ứng dụng OTA.
   - Cải thiện đường dẫn lưu trữ để thiết bị có PIN/mẫu hình/mật khẩu vẫn tải đúng cài đặt trước khi mở khóa thay vì quay về 12 GB.
7. **Cập nhật kiểm tra trạng thái bản vá trong ứng dụng OTA**
   - Bổ sung các thành phần mới của R9/R9.1 (Dolby Atmos, Bộ cân bằng Samsung, script zRAM, v.v.), hỗ trợ kiểm tra đủ 23 thành phần.
8. **Cải thiện hiển thị thông tin và nhật ký chẩn đoán Báo cáo lỗi**
   - Hiển thị thông tin nhân đang dùng và ID người dùng ẩn danh, bổ sung nhật ký Dolby Atmos, Bộ cân bằng Samsung, zRAM, USB/MTP, thống kê pin và tăng tốc độ thu thập.

[TB371FC_OneUI9.0_R9.2_v25_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v25/TB371FC_OneUI9.0_R9.2_v25_OTA.zip)

SHA-256 `357124c7f0c92fc9d5b48e060a43e315b0bef7bb606a826ab4271cccdfcb9aca`

## v24

**[R9.1 · v24](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v24)** · 2026-12-14

**Lưu ý**

- Đây là bản cập nhật tích lũy bao gồm toàn bộ các bản sửa lỗi trước đó đến R9 (v23).
- Nếu bạn đã thay đổi dung lượng zRAM trước đó, giá trị đã lưu sẽ tự động được giữ nguyên sau khi cập nhật và khởi động lại.

**Nội dung cập nhật**

1. **Sửa lỗi đặt lại cài đặt zRAM khi có khóa màn hình hoặc khởi động lại**
   - Sửa lỗi trên thiết bị đặt PIN, mẫu hình hoặc mật khẩu khiến dung lượng zRAM bị quay về mặc định (12 GB) khi thay đổi hoặc khởi động lại.
   - Cải thiện đường dẫn lưu trữ để cấu hình được nạp bình thường ngay trong giai đoạn khởi động trước khi mở khóa.
2. **Sửa lỗi truyền tệp (MTP) / truyền ảnh (PTP) khi tắt Gỡ lỗi USB**
   - Sửa lỗi không hiện tùy chọn kết nối USB hoặc truyền tệp/ảnh không hoạt động khi kết nối PC hoặc khởi động lại lúc đang tắt Gỡ lỗi USB.
3. **Cập nhật tính năng kiểm tra trạng thái bản vá trong ứng dụng OTA**
   - Bổ sung 7 thành phần bản vá mới của R9/R9.1 (Dolby Atmos, Bộ cân bằng âm thanh Samsung, tập lệnh zRAM, v.v.) vào danh sách kiểm tra, hỗ trợ đối chiếu đủ 23 thành phần.
4. **Bổ sung nhật ký chẩn đoán cho Báo cáo lỗi**
   - Bổ sung thu thập trạng thái Dolby Atmos & Bộ cân bằng âm thanh Samsung, zRAM, USB/MTP và thống kê pin vào Báo cáo lỗi đồng thời tăng tốc độ thu thập.

---

**R9 · Bản cập nhật TB371FC One UI 9.0**

**Lưu ý**

- Đây là bản cập nhật tích lũy bao gồm toàn bộ các bản sửa lỗi trước đó đến R8.2 (v22).
- Thay đổi dung lượng zRAM sẽ có hiệu lực sau khi khởi động lại; nếu không thay đổi, mặc định cũ (12 GB) vẫn được giữ nguyên.

**Nội dung cập nhật**

1. **Khôi phục thống kê mức sử dụng pin trong Chăm sóc thiết bị**
   - Mức sử dụng pin theo từng ứng dụng, thời gian bật/tắt màn hình và lịch sử các khoảng thời gian trước đây được hiển thị bình thường.
   - Lịch sử sử dụng pin trước đó vẫn được giữ nguyên sau khi khởi động lại.
2. **Hỗ trợ Dolby Atmos và Bộ cân bằng âm thanh Samsung**
   - Cải thiện đường dẫn xử lý âm thanh để Dolby Atmos gốc và Bộ cân bằng âm thanh Samsung hoạt động cùng lúc mà không xung đột.
3. **Cải thiện độ ổn định nhận diện khuôn mặt**
   - Bổ sung cơ chế tự động khôi phục khi dịch vụ nhận diện khuôn mặt bị dừng.
   - Cải thiện độ ổn định lưu dữ liệu đăng ký và xử lý ngoại lệ camera.
4. **Hỗ trợ tẩy bằng nút bút trên Samsung Notes và kích hoạt nút từ xa**
   - Nhấn nút bên hông của bút đi kèm máy để sử dụng tính năng tẩy và nút điều khiển từ xa trong Samsung Notes.
   - Chỉ mới được thử nghiệm với bút BTP-131.
5. **Giữ nguyên cài đặt Gỡ lỗi USB**
   - Tùy chọn bật/tắt Gỡ lỗi USB được giữ nguyên sau khi khởi động lại thay vì bị đặt lại.
6. **Thêm cài đặt bộ nhớ zRAM**
   - Bạn có thể thay đổi trực tiếp dung lượng zRAM (4 / 6 (Khuyên dùng) / 8 / 12 GB) và xem kết quả đo hiệu năng thực tế ngay trong ứng dụng OTA.
7. **Cải thiện hiển thị thông tin Báo cáo lỗi**
   - Màn hình Báo cáo lỗi và nội dung gửi đi nay hiển thị kèm thông tin nhân đang dùng và ID người dùng ẩn danh được cấp tự động.

[TB371FC_OneUI9.0_R9.1_v24_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v24/TB371FC_OneUI9.0_R9.1_v24_OTA.zip)

SHA-256 `7888307ad7972d6e4adf44c22d0ecf73a7600bccda69908f44e0d51d5fdcc7d0`

## v23

**[R9 · v23](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v23)** · 2026-12-14

**Lưu ý**

- Đây là bản cập nhật tích lũy bao gồm toàn bộ các bản sửa lỗi trước đó đến R8.2 (v22).
- Thay đổi dung lượng zRAM sẽ có hiệu lực sau khi khởi động lại; nếu không thay đổi, mặc định cũ (12 GB) vẫn được giữ nguyên.

**Nội dung cập nhật**

1. **Khôi phục thống kê mức sử dụng pin trong Chăm sóc thiết bị**
   - Mức sử dụng pin theo từng ứng dụng, thời gian bật/tắt màn hình và lịch sử các khoảng thời gian trước đây được hiển thị bình thường.
   - Lịch sử sử dụng pin trước đó vẫn được giữ nguyên sau khi khởi động lại.
2. **Hỗ trợ Dolby Atmos và Bộ cân bằng âm thanh Samsung**
   - Cải thiện đường dẫn xử lý âm thanh để Dolby Atmos gốc và Bộ cân bằng âm thanh Samsung hoạt động cùng lúc mà không xung đột.
3. **Cải thiện độ ổn định nhận diện khuôn mặt**
   - Bổ sung cơ chế tự động khôi phục khi dịch vụ nhận diện khuôn mặt bị dừng.
   - Cải thiện độ ổn định lưu dữ liệu đăng ký và xử lý ngoại lệ camera.
4. **Hỗ trợ tẩy bằng nút bút trên Samsung Notes và kích hoạt nút từ xa**
   - Nhấn nút bên hông của bút đi kèm máy để sử dụng tính năng tẩy và nút điều khiển từ xa trong Samsung Notes.
   - Chỉ mới được thử nghiệm với bút BTP-131.
5. **Giữ nguyên cài đặt Gỡ lỗi USB**
   - Tùy chọn bật/tắt Gỡ lỗi USB được giữ nguyên sau khi khởi động lại thay vì bị đặt lại.
6. **Thêm cài đặt bộ nhớ zRAM**
   - Bạn có thể thay đổi trực tiếp dung lượng zRAM (4 / 6 (Khuyên dùng) / 8 / 12 GB) và xem kết quả đo hiệu năng thực tế ngay trong ứng dụng OTA.
7. **Cải thiện hiển thị thông tin Báo cáo lỗi**
   - Màn hình Báo cáo lỗi và nội dung gửi đi nay hiển thị kèm thông tin nhân đang dùng và ID người dùng ẩn danh được cấp tự động.

[TB371FC_OneUI9.0_R9_v23_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v23/TB371FC_OneUI9.0_R9_v23_OTA.zip)

SHA-256 `81939bf5508493ca4712c782ca3c76fd34f4f038339482be0038f31a48f37f66`

## v22

**[R8.2 · v22](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v22)** · 2026-12-12

**Lưu ý**

- Kết quả chẩn đoán thiết bị chỉ được tải lên sau khi bạn nhấn “Gửi”.

**Nội dung cập nhật**

1. Cải thiện tính năng chẩn đoán thiết bị trong mục Báo cáo lỗi. Có thể ghi tối đa 3 phút mà không lưu thông tin nhạy cảm.
2. Điều chỉnh khoảng cách giữa các nút chẩn đoán trong biểu mẫu báo cáo mới. Menu chẩn đoán bút hiện mở ngay phía trên nút.
3. Nếu việc trả lời một báo cáo hiện có gặp lỗi 403, ứng dụng sẽ đề nghị tạo báo cáo mới rồi thử lại.
4. Có thể kiểm tra trạng thái bản vá ngay trong ứng dụng. Chuẩn so sánh chính thức có từ R8.2.

[TB371FC_OneUI9.0_R8.2_v22_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v22/TB371FC_OneUI9.0_R8.2_v22_OTA.zip)

SHA-256 `8c1b2fbba4cea9e4d8348020015edf572020ed61ef0d612fc07c7f98fbe3db6f`

## v21

**[R8.1 · v21](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v21)** · 2026-12-12

**Lưu ý**

- Kết quả chẩn đoán thiết bị chỉ được tải lên sau khi bạn nhấn “Gửi”.

**Nội dung cập nhật**

1. Đã sửa lỗi lệch vùng nhận thao tác khi nhấn giữ thanh điều hướng cử chỉ để mở tính năng Khoanh tròn để tìm kiếm ở chế độ ngang.
2. Cải thiện tính năng chẩn đoán thiết bị trong mục Báo cáo lỗi.
3. Màn hình báo cáo lỗi và báo cáo đã gửi nay hiển thị phiên bản OTA đang được cài đặt.

[TB371FC_OneUI9.0_R8.1_v21_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v21/TB371FC_OneUI9.0_R8.1_v21_OTA.zip)

SHA-256 `a8d83bdf62a9e999ff5b0774dafbae06c3297c7b59d21ff16b4ee7d1b43f0562`

## v20

**[R8 · v20](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v20)** · 2026-12-11

Bản cập nhật này có bản vá đa ngôn ngữ. Giao diện và ghi chú phát hành nay hiển thị theo ngôn ngữ của ứng dụng.

**Nội dung cập nhật**

1. Sửa lỗi Smart View kết nối thành công nhưng không hiển thị hình ảnh. Thêm tùy chọn chỉ ghép nối lại màn hình đã chọn.
2. Sửa lỗi Bluetooth tự khởi động lại khi dịch vụ âm thanh khởi động lại.
3. Đã thêm tính năng chia sẻ nhật ký Bluetooth HCI gốc và chẩn đoán nút bút từ xa vào mục Báo cáo lỗi. Dữ liệu chẩn đoán đã chọn chỉ được tải lên khi bạn nhấn Gửi.
4. Đã sửa lỗi hình nền tạo bằng Wonderland bị đen sau khi khởi động lại.
5. Trong cài đặt bút, bạn có thể chọn menu One UI hiện tại hoặc menu nổi gốc của ZUI. (Đang thử nghiệm)
6. Thêm tiếng Anh, Nhật, Trung giản thể, Trung phồn thể (Đài Loan), Việt và Nga cho Cập nhật phần mềm, Báo cáo lỗi, Chẩn đoán bút và Cài đặt bút cảm ứng.
7. Ghi chú phát hành, thông báo OTA và thông báo phản hồi báo cáo lỗi hiển thị theo ngôn ngữ ứng dụng. Thông báo khởi động lại trước khi áp dụng OTA cũng đã được dịch.
8. Đã sửa lỗi DeX không nhận diện được đầu ra âm thanh HDMI. (Đã xác minh)

**Chờ xác minh trên thiết bị**

- Giữ trạng thái Đang sử dụng và menu nổi khi bút đầy 100%, cùng khả năng chụp và lưu trong Easy Jot
- Nhấn giữ nút bút để tẩy trong Samsung Notes và thả nút để viết tiếp từ nét sau

Bản này chưa chuyển hệ thống đa phương tiện sang 64 bit. Đã kiểm tra việc cài đặt, khởi động và mở ứng dụng OTA trên TB371FC vẫn giữ mô-đun thử nghiệm 64 bit. Chưa kiểm tra cài đặt riêng trên môi trường đa phương tiện 32 bit.

[TB371FC_OneUI9.0_R8_v20_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v20/TB371FC_OneUI9.0_R8_v20_OTA.zip)

SHA-256 `2abf2b5903ae4112c4c18da881570ad0aa3ce2a182eeefcfbbf05b1d66af77c6`

## v15

**[R7.6 · v15](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v15)** · 2026-12-11

**Lưu ý**

- Đã thử cài OTA và khởi động lại trên thiết bị đang chạy R7.5.
- Nếu hình nền vẫn chuyển sang màu đen sau khi cập nhật, vui lòng ghi tên hình nền và cho biết lỗi xảy ra ở màn hình chính hay màn hình khóa trong báo cáo lỗi.
- Lỗi gọi Hey Google bằng giọng nói và lỗi chuột hoặc xuất hình HDMI qua hub USB-C vẫn chưa được giải quyết.

**Bản cập nhật TB371FC One UI 9.0 R7.6**

1. Sửa lỗi một số hình nền đồ họa chuyển đen sau khi khởi động lại. Đã tái hiện lỗi với chủ đề bóng rổ và xác nhận cả màn hình chính lẫn màn hình khóa hiển thị bình thường sau khi khởi động lại với bản sửa.
2. Sửa lỗi phát video hoặc nhạc bị gián đoạn khoảng 3 giây một lần do dịch vụ âm thanh liên tục khởi động lại khi không tải được mô hình giọng nói Hey Google.
3. Bật mục “Vẽ bằng ngón tay” trong Samsung Notes. Bạn có thể bật hoặc tắt tính năng này.
4. Cải thiện thông báo cập nhật phần mềm và báo cáo lỗi. Thêm thông báo đẩy Firebase khi có OTA mới; cả thông báo OTA và thông báo phản hồi báo cáo lỗi đều dùng âm mặc định Spaceline của Galaxy. Phản hồi Discord hiện ngay trong cuộc trò chuyện của phiếu khi nhận được thông báo đẩy. Đã sửa lỗi con trỏ mất tiêu điểm khi nhập các ký tự tiếng Hàn ㅌ và ㅊ.
5. Thêm chẩn đoán bút cho báo cáo lỗi. Tính năng ghi lại thao tác gắn/tháo bút, viết, nhấn và nhả nút trong 30 giây. Nếu đính kèm nhật ký hệ thống, tệp ZIP sẽ có pen-events.txt. Nếu BTP-131 không viết được sau khi tháo, hãy bật chẩn đoán, tháo bút, thử viết trong Samsung Notes rồi gửi báo cáo kèm nhật ký hệ thống.
6. Dọn dẹp các thay đổi thử nghiệm của Quick Share. Đã gỡ định tuyến Wi-Fi Direct tạm thời và xác nhận Fold7 nhận được tệp khi tắt AdGuard.

[TB371FC_OneUI9.0_R7.6_v15_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v15/TB371FC_OneUI9.0_R7.6_v15_OTA.zip)

SHA-256 `b73697e40163092fc690907a545c31146eb7f685ae8e113586656d9cc9b425d2`

## v14

**[R7.6 · v14](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v14)** · 2026-12-11

**Lưu ý**

- Đã thử cài OTA và khởi động lại trên thiết bị đang chạy R7.5.
- Nếu hình nền vẫn chuyển sang màu đen sau khi cập nhật, vui lòng ghi tên hình nền và cho biết lỗi xảy ra ở màn hình chính hay màn hình khóa trong báo cáo lỗi.
- Lỗi gọi Hey Google bằng giọng nói và lỗi chuột hoặc xuất hình HDMI qua hub USB-C vẫn chưa được giải quyết.

**Bản cập nhật TB371FC One UI 9.0 R7.6**

1. Sửa lỗi một số hình nền đồ họa chuyển đen sau khi khởi động lại. Đã tái hiện lỗi với chủ đề bóng rổ và xác nhận cả màn hình chính lẫn màn hình khóa hiển thị bình thường sau khi khởi động lại với bản sửa.
2. Sửa lỗi phát video hoặc nhạc bị gián đoạn khoảng 3 giây một lần do dịch vụ âm thanh liên tục khởi động lại khi không tải được mô hình giọng nói Hey Google.
3. Bật mục “Vẽ bằng ngón tay” trong Samsung Notes. Bạn có thể bật hoặc tắt tính năng này.
4. Cải thiện thông báo cập nhật phần mềm và báo cáo lỗi. Thêm thông báo đẩy Firebase khi có OTA mới; cả thông báo OTA và thông báo phản hồi báo cáo lỗi đều dùng âm mặc định Spaceline của Galaxy. Phản hồi Discord hiện ngay trong cuộc trò chuyện của phiếu khi nhận được thông báo đẩy. Đã sửa lỗi con trỏ mất tiêu điểm khi nhập các ký tự tiếng Hàn ㅌ và ㅊ.
5. Thêm chẩn đoán bút cho báo cáo lỗi. Tính năng ghi lại thao tác gắn/tháo bút, viết, nhấn và nhả nút trong 30 giây. Nếu đính kèm nhật ký hệ thống, tệp ZIP sẽ có pen-events.txt. Nếu BTP-131 không viết được sau khi tháo, hãy bật chẩn đoán, tháo bút, thử viết trong Samsung Notes rồi gửi báo cáo kèm nhật ký hệ thống.
6. Dọn dẹp các thay đổi thử nghiệm của Quick Share. Đã gỡ định tuyến Wi-Fi Direct tạm thời và xác nhận Fold7 nhận được tệp khi tắt AdGuard.

[TB371FC_OneUI9.0_R7.6_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v14/TB371FC_OneUI9.0_R7.6_OTA.zip)

SHA-256 `1ec87664644a58be2d27922b210786bb59354d886a55d65203f718d1f8facd1d`

## v12

**[R7.5 · v12](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v12)** · 2026-12-09

**Lưu ý**
- Đã nhận nhiều nhật ký về lỗi hình nền chuyển đen sau khi khởi động lại, nhưng chưa tìm ra nguyên nhân vì chưa tái hiện được trên thiết bị thử nghiệm. Khi báo lỗi, vui lòng nêu cách đặt hình nền, kiểu khóa và hình nền có liên kết với màn hình chính hay không. Một số người dùng cho biết đặt hình nền bằng ứng dụng bên thứ ba tránh được lỗi.

**Thay đổi trong R7.5**
1. Sửa lỗi nghiêm trọng khi đổi giữa hình vẽ, mã PIN và mật khẩu. Lỗi đăng ký Gatekeeper (-38) khiến cả phương thức mở khóa cũ cũng không còn hoạt động. Giờ đây có thể chuyển đổi bình thường giữa cả ba.
2. Sửa lỗi Máy ảnh Samsung bị treo rồi đóng khi chuyển sang chế độ video. Nếu từng đặt chất lượng video thành UHD, hãy xóa dữ liệu ứng dụng Máy ảnh.
3. Sửa lỗi quay video không thu được tiếng. Ghi âm stereo nay dùng hai micrô analog của TB371FC thay vì đầu vào kỹ thuật số không tồn tại.
4. Thêm nút “Mời tôi cà phê” vào trang chính Cập nhật phần mềm. Khoản ủng hộ được dùng để chi trả các gói đăng ký phục vụ phát triển. Xin cảm ơn!

[TB371FC_OneUI9.0_R7.5_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v12/TB371FC_OneUI9.0_R7.5_OTA.zip)

SHA-256 `66db7fb2a51777951e8f1e40558e227e6165bacd4116de55535663e4be7c5c8d`

## v11

**[R7.4 · v11](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v11)** · 2026-12-09

**Phản hồi báo cáo lỗi**
1. Hình nền chuyển đen sau khi khởi động lại: chưa tái hiện được trên thiết bị thử nghiệm và nhật ký cũ chưa cho biết nguyên nhân. R7.4 bổ sung nhật ký chẩn đoán hình nền; vui lòng gửi lại báo cáo nếu lỗi tái diễn.
2. Bộ nhớ hiển thị 64 GB: hãy khôi phục cài đặt gốc từ chế độ Recovery.
3. Bàn phím không hoạt động với Multi Control trên Galaxy Book / âm thanh Galaxy Buds4 Pro bị ngắt: phần mềm bảo mật bàn phím của trang ngân hàng hay cơ quan nhà nước trên Windows có thể chỉ chặn thao tác gõ phím. Hãy thử hủy ghép nối Bluetooth bàn phím và chuột khỏi máy tính bảng rồi chỉ kết nối chúng với máy tính. Khi báo lỗi Buds4 Pro, bàn phím, chuột và Multi Control đều đang kết nối. Hãy ngắt từng thiết bị ngoại vi để kiểm tra. Bạn cũng có thể đổi codec Bluetooth từ SSC sang AAC hoặc SBC trong Tùy chọn nhà phát triển, hoặc tắt UHQ/âm thanh chất lượng cao trong Galaxy Wearable.

**Thay đổi chính trong R7.4**
- Thêm báo cáo lỗi và phản hồi riêng (FotaAgent v1.16). Báo cáo được cấp mã phiếu (#YYMMDD-XXXX) và xuất hiện trong danh sách của bạn. Mục “Câu hỏi nhanh” cho phép gửi văn bản không kèm nhật ký. Chi tiết phiếu hiển thị toàn bộ trao đổi theo thứ tự thời gian và cho phép hỏi thêm. Chỉ thiết bị gửi phiếu kiểm tra thông báo phản hồi mỗi 5 phút; chạm vào thông báo để mở phiếu.
- Sửa vòng lặp đặt lại CTN730 khiến thông báo gắn/tháo và sạc liên tục xuất hiện khi bút đã sạc đầy. Tối ưu theo dõi nhật ký nhân của xgsi-display-color để giảm tình trạng CPU tăng tải đột ngột.
- Đổi tên mục khôi phục OTA và nhãn phiên bản thành “R7 gốc”, đồng thời sửa lỗi còn sót current_version.json sau khi khôi phục. Báo cáo lỗi tự động đính kèm thông tin chẩn đoán hình nền (dumpsys wallpaper) và thông tin gắn kết lớp phủ.

[TB371FC_OneUI9.0_R7.4_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v11/TB371FC_OneUI9.0_R7.4_OTA.zip)

SHA-256 `15f26e8716cda0a12b7c7627724fa593a93ab1e5e27b9f63d016e7213899a21b`

## v10

**[R7.3 · v10](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v10)** · 2026-12-09

- Sửa lỗi hình nền màn hình chính và màn hình khóa bị phóng to hoặc chuyển đen sau khi khởi động lại (khôi phục hình nền trong services.jar).
- Bao gồm toàn bộ tính năng R7.2: nguồn OTA chính thức/thử nghiệm/tự nhập (FotaAgent v1.12); bàn di chuột gốc và phím Alt phải chuyển Hàn/Anh trên bàn phím Lenovo chính hãng; ứng dụng bút v1.14; nhận diện khuôn mặt HD; giữ ghép nối Bluetooth sau khi khởi động lại; khôi phục BTP-131 sau khi tháo bút đã sạc đầy; hình nền, nhiệt độ màu và USB MTP.

[TB371FC_OneUI9.0_R7.3_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v10/TB371FC_OneUI9.0_R7.3_OTA.zip)

SHA-256 `028eda88f8ef296cecd6205c16cbe491381e1ca43eb4fb746b418aceeb86c021`

## v9

**[R7.2 · v9](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v9)** · 2026-12-09

- FotaAgent v1.12 cho phép chọn nguồn OTA chính thức, thử nghiệm hoặc nhập địa chỉ thủ công.
- Cả nguồn chính thức lẫn nguồn thử nghiệm đều truy vấn trực tiếp GitHub API để tránh độ trễ do bộ nhớ đệm.
- Bao gồm toàn bộ tính năng R7.1: bàn di chuột gốc và phím Alt phải chuyển Hàn/Anh trên bàn phím Lenovo chính hãng, ứng dụng bút v1.14, nhận diện khuôn mặt HD, giữ ghép nối Bluetooth sau khởi động lại, khôi phục BTP-131 sau khi tháo bút đã sạc đầy, tự động báo có OTA và gửi báo cáo lỗi, hình nền, nhiệt độ màu và USB MTP.

[TB371FC_OneUI9.0_R7.2_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v9/TB371FC_OneUI9.0_R7.2_OTA.zip)

SHA-256 `daee6e713c1328095f8cc93b368a538f86233a89d06d04eaae4638731fa06697`

## v8

**[R7.1 · v8](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v8)** · 2026-12-09

- Thêm hỗ trợ bàn di chuột gốc cho bàn phím Lenovo chính hãng: con trỏ, chạm để nhấp, nhấp chuột phải và cử chỉ hai hoặc ba ngón tay.
- Sửa phím Alt phải chuyển giữa tiếng Hàn và tiếng Anh (Vendor_17ef_Product_6175.kl).
- Bao gồm ứng dụng bút v1.14: menu nổi chỉ xuất hiện khi dùng bút; đã sửa lỗi dịch vụ tiền cảnh bị đóng khi tắt thông báo.
- Bao gồm toàn bộ tính năng R6–R7: nhận diện khuôn mặt HD, giữ ghép nối Bluetooth sau khởi động lại, khôi phục BTP-131 sau khi tháo bút đã sạc đầy, mục Bút cảm ứng trong Cài đặt, tự động báo có OTA và gửi báo cáo lỗi, hình nền, nhiệt độ màu và USB MTP.

[TB371FC_OneUI9.0_R7.1_OTA.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v8/TB371FC_OneUI9.0_R7.1_OTA.zip)

SHA-256 `417718ef1abad8b2fafdb26593ff991dcbb1d700214cf0f5e72db0d4e81596f7`

## v6

**[R6-Hotfix-v6 · v6](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v6)** · 2026-12-09

- Sửa lỗi mất ghép nối Bluetooth sau khi khởi động lại (sửa độ dài trả về của ISehVaultKeeper::read trong xgsi-face-hal v11).
- Sửa con trỏ chuột của bàn di trên bàn phím chính hãng (Vendor_17ef_Product_6175.idc).
- Thêm cơ chế tự khôi phục khi BTP-131 không phản hồi sau khi tháo khỏi đế sạc mặt lưng, kể cả ở mức 77% và 100%; tích hợp trạng thái sạc CTN730 trong xgsi-display-color.
- Thêm mục Bút cảm ứng kiểu One UI 9.0 trong Cài đặt hai cột và thiết kế lại toàn bộ ứng dụng bút (v1.13).
- Thêm menu nổi kiểu Air Command: bám vị trí bong bóng, căn trái/phải, chụp màn hình gốc, chọn ứng dụng ghi chú, bật/tắt từng mục và tùy chọn luôn hiện thông báo.
- Thêm chu kỳ tự kiểm tra OTA (mặc định 1 giờ, tùy chọn từ 10 phút đến 12 giờ), thông báo có phiên bản mới và báo cáo lỗi một chạm kèm toàn bộ nhật ký dạng ZIP (FotaAgent v1.11).
- Bao gồm toàn bộ tính năng v1–v5: One UI 9.0 Aurora OTA, nhận diện khuôn mặt HD, USB MTP, hình nền, phím chuyển Hàn/Anh và hỗ trợ bút USB-C.

[TB371FC_R6_OTA_Hotfix_v6.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v6/TB371FC_R6_OTA_Hotfix_v6.zip)

SHA-256 `e3ad3da3384ddfeec1d41ace07db891fa599352d390c21a90388eecc3d787cfa`

## v5

**[R6-Hotfix-v5 · v5](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v5)** · 2026-12-08

- Sửa lỗi mất ghép nối Bluetooth sau khi khởi động lại (khôi phục VaultKeeperManager::getInstance trong libvkmanager.so và lưu bền vững với ISehVaultKeeper V1).
- Sửa lỗi màn hình cài OTA không hiện ngay ghi chú cập nhật và không tự lưu current_version.json.
- Bao gồm toàn bộ tính năng v4: OTA One UI 9.0 Aurora trực tuyến, nhận diện khuôn mặt HD gốc, sửa lỗi tẩy của bút và giao diện lớp phủ v1.4, USB MTP một chạm, hình nền, phím chuyển Hàn/Anh và hỗ trợ bút USB-C.

[TB371FC_R6_OTA_Hotfix_v5.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v5/TB371FC_R6_OTA_Hotfix_v5.zip)

SHA-256 `444c0a27b6b7be30935e06cf56231f1299b500cf9152807dcd4b89568cfe40c4`

## v4

**[R6-Hotfix-v4 · v4](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v4)** · 2026-12-08

- Tích hợp OTA trực tuyến trong Cài đặt → Cập nhật phần mềm của One UI 9.0: giao diện Aurora gốc, kiểm tra SHA-256, khởi động lại để cài bằng một chạm, chọn phiên bản và khôi phục bản gốc.
- Nhận diện khuôn mặt HD gốc: xem trước màu theo thời gian thực, xoay bốn hướng, thu phóng 2× và phát hiện khuôn mặt bằng ISP.
- Giữ ghép nối Bluetooth sau khi khởi động lại (khôi phục getInstance của libvkmanager.so và lưu bền vững qua ISehVaultKeeper V1).
- Sửa lỗi nút bút mắc kẹt ở chế độ tẩy và thêm giao diện lớp phủ v1.4 với hiệu ứng nổi và công tắc menu.
- Thêm kết nối truyền tệp USB (MTP) một chạm và hiển thị tên thiết bị người dùng.
- Bao gồm toàn bộ tính năng v3: hình nền, chế độ bảo vệ mắt, phím chuyển Hàn/Anh và hỗ trợ bút USB-C.

[TB371FC_R6_OTA_Hotfix_v4.zip](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v4/TB371FC_R6_OTA_Hotfix_v4.zip)

SHA-256 `eaeab89ff40f7defe79d14a8e0f9e9a71aac373ef271c90c076a727960ff7666`

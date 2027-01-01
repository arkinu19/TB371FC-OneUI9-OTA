# 📱 Bản cập nhật One UI 9.0 R15.1

**Lenovo Xiaoxin Pad Pro 12.7 (2023) · TB371FC · Android 17 · Ứng dụng OTA 147**

**OneUI9-Optimized V12 · Tiêu chuẩn #123 / KernelSU Next #124**

Bản cập nhật R15.1 này sửa lỗi hiển thị mức sử dụng pin, đồng thời cải thiện khả năng quay chụp của camera và tính tương thích camera với các ứng dụng bên thứ ba.

Ngoài ra, bản cập nhật cũng dọn dẹp một số ứng dụng mặc định và dịch vụ không dùng đến trên máy tính bảng chỉ có Wi-Fi, đồng thời kích hoạt codec âm thanh Bluetooth aptX HD.

## 📦 Dọn dẹp các ứng dụng mặc định và dịch vụ không cần thiết

Việc dọn dẹp ứng dụng mặc định và dịch vụ từng chỉ áp dụng trên máy thử nghiệm trong quá trình phát triển R15 đã được bổ sung vào bản cập nhật R15.1.

### Dọn dẹp ứng dụng mặc định

| Ứng dụng | Chức năng chính |
|---|---|
| Chế độ dịch vụ Samsung | Cài đặt dịch vụ modem di động Samsung |
| Công cụ chẩn đoán modem Samsung | Nhật ký và chẩn đoán modem di động |
| Hướng dẫn ứng dụng SIM | Hướng dẫn liên quan đến thẻ SIM |
| Cài đặt ban đầu của nhà mạng | Tự động thiết lập mạng nhà mạng di động |
| Dấu trang đối tác | Cung cấp dấu trang đối tác mặc định |
| PhotoTable | Trình bảo vệ màn hình ảnh trùng lặp |
| Google Duo Stub | Ứng dụng mặc định dùng để cài đặt Google Duo |

### Vô hiệu hóa dịch vụ chạy nền

| Dịch vụ | Chức năng chính |
|---|---|
| Carrier Wi-Fi | Tự động thiết lập Wi-Fi của nhà mạng di động |
| IMS Logger | Thu thập nhật ký chẩn đoán IMS di động |

- Gỡ tổng cộng 7 ứng dụng mặc định khỏi không gian người dùng và vô hiệu hóa 2 dịch vụ.
- Giữ nguyên các tệp gốc của hệ thống và dữ liệu người dùng hiện có.
- Các ứng dụng do người dùng đã cập nhật hoặc chủ động kích hoạt sẽ được loại trừ khỏi danh sách dọn dẹp.
- Phiên bản cập nhật của Google Meet sẽ không bị gỡ bỏ.
- PhotoTable sẽ được giữ lại nếu bạn đang sử dụng trình bảo vệ màn hình.
- Các ứng dụng do người dùng cài đặt lại hoặc kích hoạt lại sẽ không bị tự động dọn dẹp trong các bản cập nhật sau.

※ Ngay cả khi khôi phục về phiên bản ROM cũ hơn, trạng thái cài đặt theo người dùng của các ứng dụng đã dọn dẹp sẽ không được tự động khôi phục.

## 🔋 Pin và chăm sóc thiết bị

### Bảo vệ pin

- Đã sửa lỗi thời gian sạc còn lại hiển thị khác nhau giữa màn hình thông tin pin và thanh thông báo khi bật tính năng bảo vệ pin.
- Đã thống nhất cách tính thời gian sạc còn lại dựa trên giới hạn sạc do người dùng thiết lập.
- Đã sửa lỗi thời gian sạc dự kiến trước đó vẫn còn hiển thị khi quá trình sạc đã tạm dừng.

### Mức sử dụng pin

- Đã sửa lỗi thiếu dữ liệu mức sử dụng pin hằng ngày và mức sử dụng theo từng ứng dụng.
- Đã sửa lỗi mất một phần lịch sử sử dụng khi rút sạc rồi cắm lại trong thời gian ngắn.
- Đã sửa lỗi mất một phần lịch sử sử dụng pin trong quá trình khởi động lại.
- Đã cải thiện để phản ánh mức tiêu hao pin thực tế vào mức sử dụng hằng ngày ngay cả khi quá trình sạc bị tạm dừng do bảo vệ pin.
- Đã cải thiện để hiển thị mức tiêu hao pin theo từng ứng dụng dựa trên thời gian sử dụng ở tiền cảnh có thể ghi nhận được khi quá trình sạc bị tạm dừng.
- Đã sửa lỗi gói tin Wi-Fi của một số ứng dụng bị bỏ sót hoặc tính trùng trong quá trình xả pin thông thường.
- Đã cải thiện để hiển thị phần điện năng tiêu thụ khó tách biệt theo từng ứng dụng vào mục **Khác**.
- Đã hoàn thiện tiêu chuẩn tính toán để phản ánh đúng dung lượng pin và đặc tính điện năng của TB371FC.

| Mục | Dung lượng |
|---|---:|
| Dung lượng pin thông thường | 10,200mAh |
| Dung lượng thiết kế | 10,000mAh |

Việc tính toán mức sử dụng thực tế ưu tiên sử dụng dung lượng sạc đầy hiệu dụng được ghi nhận trên thiết bị.

## 📷 Camera

### Quay video

- Đã sửa lỗi video quay bằng camera sau bị lưu sai hướng ngang/dọc.
- Đã sửa lỗi thời lượng quay thực tế không khớp với thời lượng phát của video đã lưu.
- Đã sửa lỗi video thông thường bị áp dụng nhầm xử lý Hyperlapse.

### Tương thích camera với ứng dụng bên thứ ba

- Đã sửa lỗi màn hình camera trong Gemini Live bị ám đỏ hoặc xanh.
- Đã sửa lỗi màu đỏ và màu xanh dương bị đảo ngược trong một số ứng dụng bên thứ ba.
- Đã áp dụng hiệu chỉnh màu cho cả các ứng dụng khác sử dụng cùng cấu hình đầu ra camera với Gemini Live.
- Đã sửa lỗi đảo ngược màu xảy ra ở đầu ra YUV đơn lẻ của camera sau.

Đầu ra YUV đơn lẻ của camera sau đã hoàn tất tổng cộng 96 lần kiểm tra màu sắc ở 32 độ phân giải.

## 🎙️ Micrô và trò chuyện bằng giọng nói

- Đã sửa đường dẫn tham chiếu âm thanh dùng cho khử tiếng vọng để khắc phục tình trạng âm thanh phát ra từ loa của thiết bị bị thu ngược lại vào micrô khi trò chuyện bằng giọng nói.

Đã nhận được xác nhận từ người dùng rằng có thể trò chuyện bằng giọng nói bình thường trên ứng dụng ChatGPT. Hiệu quả cải thiện trên các ứng dụng trò chuyện bằng giọng nói khác cần được kiểm tra thêm.

## 🎧 Âm thanh Bluetooth

Đã kích hoạt **codec âm thanh chất lượng cao aptX HD** vốn bị vô hiệu hóa trước đây.

| Codec | Trạng thái hỗ trợ phía thiết bị |
|---|:---:|
| SBC | ✅ |
| AAC | ✅ |
| aptX | ✅ |
| **aptX HD** | ✅ Mới kích hoạt |
| LDAC | ✅ |

**Cài đặt → Tùy chọn cho nhà phát triển → Bluetooth → Codec âm thanh Bluetooth**

Các codec khả dụng sẽ khác nhau tùy theo khả năng hỗ trợ của tai nghe được kết nối.

※ aptX Adaptive không được bao gồm trong bản cập nhật này.

## ⌨️ Bàn phím và bàn di chuột

**Cài đặt → Quản lý chung → Bàn di chuột → Chạm để nhấp**

- Đã sửa lỗi thao tác chạm vào bàn di chuột vẫn bị tính là nhấp ngay cả khi đã tắt Chạm để nhấp.
- Đã sửa để giá trị thay đổi trong cài đặt Samsung được chuyển chính xác sang phần xử lý đầu vào bàn di chuột của Android.
- Đã cải thiện để các thiết lập đã thay đổi vẫn được giữ nguyên sau khi khởi động lại và kết nối lại bàn di chuột.
- Vẫn duy trì chức năng nhấp bằng nút vật lý, di chuyển con trỏ và cuộn bằng hai ngón tay ngay cả khi đã tắt Chạm để nhấp.

## 🔄 Cài đặt thiết bị và cập nhật

- Đã cập nhật tiêu chuẩn xác minh bản vá cho phù hợp với các tệp hệ thống R15.1.
- Đã cải thiện để hiển thị tách biệt giữa kết quả xác minh chữ ký của bản dựng trên thiết bị và việc có nằm trong danh sách xác minh công khai trên GitHub hay không.

## ⚡ Kernel One UI 9.0 V12

| Kernel | Số bản dựng |
|---|---|
| OneUI9-Optimized V12 | #123 |
| OneUI9-KSU-Optimized V12 | #124 |

- Đã sửa lỗi trong quá trình khởi động, các tệp hệ thống đã thay đổi qua OTA được áp dụng muộn hơn thời điểm khởi tạo môi trường thực thi Android.
- Đã sửa để việc áp dụng và xác minh trước các tệp hệ thống đã cập nhật hoàn tất trước khi kiểm tra bộ nhớ đệm thực thi Android.
- Đã xác nhận các tệp bộ nhớ đệm thực thi Android 32-bit và 64-bit hoạt động bình thường trong môi trường KernelSU Next.

## ⚠️ Vấn đề đã biết và hạn chế

- Trong quá trình sạc bảo vệ, một số thống kê gói tin Wi-Fi và wakelock một phần có thể bị thiếu.
- Toàn bộ lịch sử sử dụng pin chưa được thu thập trước đây có thể không được khôi phục đầy đủ.
- Các sản phẩm có bàn phím tự chuyển đổi thao tác chạm thành nhấp chuột có thể không chịu ảnh hưởng của cài đặt bàn di chuột.
- Đã xác nhận trạng thái kích hoạt codec âm thanh Bluetooth chất lượng cao ở phía máy tính bảng, nhưng chưa tiến hành thử nghiệm kết nối thực tế với tai nghe.

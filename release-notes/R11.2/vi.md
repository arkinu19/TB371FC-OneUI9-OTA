# Ghi chú phát hành One UI 9.0 R11.2

**20/12/2026 · Phát hành**

## Lưu ý

- Bản vá R11.2 khắc phục sự cố ứng dụng quản lý từ đánh thức không hoạt động trên nhân mới nhất. Dưới đây là ghi chú phát hành R11.1.

## Samsung DeX

- Chọn DeX tích hợp hoặc DeX trên màn hình ngoài hay qua kết nối không dây trong phần cài đặt thiết bị. Mặc định là DeX tích hợp.
- Màn hình cài đặt hiển thị chế độ đã chọn và chế độ đang áp dụng, đồng thời nhắc khởi động lại sau khi đổi chế độ.
- Sửa lỗi công tắc DeX áp dụng ngược trạng thái bật và tắt.

## Trợ lý bút v1.45

- Màn hình chuyển sang 120 Hz khi phát hiện bút và giữ tần số này trong lúc sử dụng. Sau 10 giây kể từ lần phát hiện cuối, ứng dụng kiểm tra xem bút còn ở gần màn hình hay không. Khi bút ra khỏi phạm vi phát hiện, ứng dụng khôi phục chế độ tần số quét tự động, tối đa hoặc cố định đã chọn trước đó.
- Menu bút hiển thị khi BTP-131 được kết nối và đang sử dụng. Khi gắn bút vào mặt lưng hoặc bắt đầu sạc, menu đang mở và nút nổi sẽ ẩn. Menu vẫn ẩn trong Samsung Notes và các ứng dụng đã loại trừ.
- Bật **120 Hz khi dùng bút** trong **Hiển thị và lớp phủ**. Cần bật dịch vụ hỗ trợ tiếp cận cho bút và cho phép ứng dụng sửa đổi cài đặt hệ thống. Để dùng menu bút, hãy cấp quyền hiển thị trên các ứng dụng khác.

## Hệ thống

- Sửa lỗi hệ thống không nhận thay đổi trong cài đặt **Nhấc lên để đánh thức**.

## Cập nhật OTA

- Sửa lỗi định dạng Markdown trên trang chi tiết, cải thiện cách hiển thị ghi chú cập nhật bản chính thức, bản thử nghiệm và kernel.
- Ứng dụng tìm bản Original mới hơn trước. Nếu không có bản mới, ứng dụng sẽ đề xuất kernel Optimized tương thích.
- Hỗ trợ hiển thị số phiên bản kernel có dấu thập phân, đồng nhất cách ứng dụng cập nhật và dịch vụ cài đặt xử lý danh sách kernel, đồng thời cải thiện quy trình cập nhật cho thiết bị dùng nền R10.

## Optimized Kernel v3

Cài đặt R11.1 sẽ giữ nguyên kernel hiện tại. Cài đặt v3 riêng trong menu cập nhật kernel.

| Loại | Bản trước | v3 |
|---|---|---|
| Không root | #21 | #27 |
| KernelSU Next | #22 | #26 |

- Khôi phục sạc nhanh PPS và sửa lỗi có thể gây khởi động lại khi kết nối bàn phím dùng chân tiếp xúc pogo.
- Tiếp tục hỗ trợ hiển thị 144 Hz và đồng bộ bút.

> Đã có báo cáo về vòng lặp khởi động trên bản thử nghiệm không root #27 trước đây. Bản chính thức #27 lần này là một bản dựng khác.

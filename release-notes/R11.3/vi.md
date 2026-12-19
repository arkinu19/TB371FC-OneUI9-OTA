# Ghi chú phát hành One UI 9.0 R11.3

**2026-12-20 · Bản phát hành chính thức**

## Lưu ý quan trọng

- **Người dùng đã cài R11.2**: Do lỗi nhận diện kernel trên R11.2, cập nhật OTA và Kernel OTA trong ứng dụng không thể tiếp tục. Hãy dùng **Công cụ cập nhật EDL Delta R11.3 thủ công (Windows PC)** bên dưới để nâng cấp thẳng lên R11.3 **không mất dữ liệu**. (Tự động nhận diện ROM nền R4.3–R10 / R11.1, hỗ trợ 7 ngôn ngữ)
  - Tải công cụ EDL thủ công: https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/download/v31/TB371FC_OneUI9.0_R11.3_EDL_Delta_Updater.zip
  - Trang phát hành: https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v31
- **Người dùng R11.1 trở xuống**: Có thể cập nhật trực tiếp lên R11.3 qua ứng dụng **Cập nhật phần mềm (OTA)** trên máy tính bảng.
- **Lưu ý Kernel v3**: Nếu cập nhật kernel báo không thể xác minh gói kernel, vui lòng cập nhật lên **R11.3 trước** rồi mới tiến hành cập nhật kernel.

## Điểm mới trên R11.3

- **Hỗ trợ từ khóa đánh thức trên kernel mới nhất**: Cải thiện cơ chế nhận diện để Quản lý từ khóa đánh thức hoạt động ổn định trên Optimized Kernel v3 và các kernel mới hơn.
- **Ổn định nhận diện & cập nhật kernel**: Khắc phục lỗi nhận diện kernel trên ROM nền R10 và thiết bị cập nhật qua EDL Delta Updater (gồm cả kernel #18 và v3).
- **Sửa lỗi không hiện bàn phím ở ô xác nhận 4 chữ số**: Bàn phím hiện tự động bật khi nhập mã xác nhận 4 chữ số lúc đổi kernel.
- **Cải thiện menu Bút trong Cài đặt thiết bị**: Mở trực tiếp ứng dụng **Trợ lý bút v1.45** mới nhất thay vì hộp thoại tóm tắt cũ.
- **Hoàn thiện bản địa hóa 7 ngôn ngữ**: Bổ sung bản dịch 7 ngôn ngữ cho các menu DeX và Smart View mới trên R11.3.

---

*Dưới đây là các thay đổi chính được kế thừa từ R11.1.*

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

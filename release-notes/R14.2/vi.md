# 📱 Cập nhật One UI 9.0 R14.2

**TB371FC · Android 17 · R14.2 · Ứng dụng OTA 143**

Bản cập nhật này khắc phục tình trạng màn hình không sáng sau khi ngủ sâu trong thời gian dài, đồng thời cải thiện tính năng chia sẻ bộ nhớ và khả năng tương thích khi cập nhật kernel. Các lỗi phát sinh trên những tính năng hiện có như Thư viện, Trợ lý bút và giới hạn sạc cũng đã được sửa.

## 📢 Lưu ý

- Bản cập nhật này **đã bao gồm kernel V10**.
- Sau khi cập nhật lên R14.2, vui lòng hoàn tất việc cập nhật kernel trong ứng dụng OTA.
- Một số bản vá yêu cầu khởi động lại thêm một lần nữa để áp dụng. Vui lòng làm theo hướng dẫn hiển thị trong ứng dụng OTA.
- **Bạn cần cài đặt kernel V10 để sử dụng bình thường các ứng dụng 32-bit.**
- Các kernel V7, V8 và V9 được hỗ trợ trên nền R9.3 trở lên có thể cập nhật trực tiếp lên V10 mà không cần cài qua phiên bản trung gian.
- Xin lưu ý rằng việc hạ cấp từ kernel V9 trở lên xuống kernel V8 trở xuống có thể khiến thiết bị không khởi động được.
- Vui lòng tham khảo mục Ghi chú bản vá trong ứng dụng OTA để xem nội dung cập nhật của các phiên bản trước.

## Lưu ý về Google Play Integrity

- Trên bản ROM hiện tại, thiết bị **chỉ vượt qua Basic** và **không vượt qua Device lẫn Strong.**
- Kết quả vẫn giống nhau ngay cả trên thiết bị có chứng thực phần cứng và khóa bootloader bình thường, với ngày bản vá bảo mật Vendor hiển thị là ngày 5 tháng 11 năm 2026. Các thử nghiệm thay đổi dấu vân tay thiết bị cũng như tên model và tên sản phẩm dùng cho chứng thực cũng không làm thay đổi kết quả.
- Nguyên nhân khả nghi nhất được nhận định là **sự khác biệt về phiên bản Android**. Bản ROM này sử dụng Android 17, trong khi firmware gốc mới nhất được ghi nhận cho TB371FC là Android 14. Do quy trình đánh giá của Google không được công khai nên chưa thể xác định chắc chắn nguyên nhân chính xác.
- Các phương thức lách luật sử dụng khóa chứng thực bị rò rỉ hoặc thông tin của thiết bị khác có thể bị chặn bất cứ lúc nào nên không được đưa vào ROM.
- Một số ứng dụng ngân hàng, thanh toán và các ứng dụng yêu cầu mức Device trở lên có thể bị hạn chế sử dụng.
- Chúng tôi sẽ xem xét lại khi có firmware gốc phiên bản cao hơn dành cho TB371FC.

## 🔧 Cải thiện độ ổn định hệ thống

- Cải thiện hiện tượng màn hình không bật khi nhấn nút nguồn sau thời gian dài ở chế độ ngủ.
- Cải thiện lỗi màn hình và cảm ứng không khôi phục bình thường khi thoát khỏi chế độ ngủ.
- Sửa lỗi gửi lặp lại các yêu cầu điều khiển bút không cần thiết khi màn hình đang tắt.
- Cải thiện để dung lượng zRAM thực tế đang sử dụng khớp với thiết lập bộ nhớ mở rộng của hệ thống.
- Cải thiện độ trễ phản hồi của một số dịch vụ hệ thống và cách xử lý tác vụ nền.

## 📂 Chia sẻ bộ nhớ

- Sửa lỗi không thể truy cập bộ nhớ của thiết bị Galaxy khác từ ứng dụng Samsung File của bạn.
- Cải thiện lỗi không kết nối được khi yêu cầu chia sẻ bộ nhớ từ máy tính bảng sang điện thoại.
- Sửa lỗi kết nối thất bại ngay cả khi đã chấp thuận yêu cầu chia sẻ bộ nhớ từ điện thoại sang máy tính bảng.
- Bổ sung tính năng máy khách và máy chủ SMB cần thiết cho việc chia sẻ bộ nhớ vào kernel V10.

> **Lưu ý**  
> Nếu đang sử dụng VPN hoặc một số ứng dụng lọc mạng, kết nối chia sẻ bộ nhớ có thể bị hạn chế. Nếu kết nối thất bại, vui lòng kiểm tra cài đặt VPN trên cả hai thiết bị.

## 🖼️ Thư viện

- Sửa lỗi thiếu một số thành phần cần thiết cho việc nhận diện và phân loại khuôn mặt trong Thư viện.
- Cải thiện lỗi công cụ phân loại khuôn mặt không khởi tạo bình thường khiến tác vụ phân tích ảnh bị bỏ qua.
- Cải thiện khả năng tương thích với các mô hình phân loại ảnh hiện có.

## 🖊️ Trợ lý bút

- Cập nhật Trợ lý bút lên phiên bản mới nhất **1.48 jot2**.
- Cải thiện độ ổn định khi nhận diện trạng thái gắn và tháo bút.
- Sửa lỗi pin bút và trạng thái kết nối có thể không được cập nhật bình thường.
- Sửa lỗi dịch vụ nhận diện trạng thái bút bị đóng bất thường tùy theo cài đặt thông báo thường trực.
- Cải thiện cơ chế tạm hoãn yêu cầu điều khiển bút khi màn hình tắt và áp dụng sau khi màn hình đã bật bình thường.
- Duy trì tính năng dùng nút bấm trên bút làm tẩy khi viết trên màn hình, trong công cụ chụp màn hình mặc định và chỉnh sửa trong Thư viện.

## 🔋 Giới hạn sạc và tạm dừng sạc khi chơi game

- Sửa lỗi một số tác vụ kiểm tra trạng thái bị chậm khi thay đổi liên tục cài đặt giới hạn sạc.
- Cải thiện tình trạng chậm giải phóng trạng thái tạm dừng sạc sau khi thoát game.
- Cải thiện cách kiểm tra lại trạng thái sạc và các điều kiện giới hạn an toàn.
- Cải thiện độ ổn định của dịch vụ điều khiển sạc.

## 👆 Chạm đúp màn hình (Knock On)

- Sửa lỗi thay đổi cài đặt chạm đúp màn hình có thể không được áp dụng.
- Sửa lỗi khi việc truy vấn cài đặt hệ thống bị chậm khiến các thay đổi cài đặt tiếp theo cũng không được xử lý.
- Cải thiện cơ chế kiểm tra kết quả áp dụng cài đặt và tự động thử lại nếu cần.

## 🔄 Ứng dụng OTA

- Cập nhật ứng dụng OTA lên **phiên bản 143**.
- Sửa lỗi nhận diện nhầm là tệp cũ khi cài đặt lại gói cập nhật có cùng phiên bản và tên tệp.
- Cải thiện tình trạng màn hình phản hồi chậm trong lúc tải danh sách cập nhật kernel.
- Sửa lỗi tác vụ kiểm tra cập nhật tự động và tác vụ kiểm tra phản hồi hỗ trợ trực tiếp ảnh hưởng lẫn nhau.
- Sửa lỗi phản hồi của yêu cầu hỗ trợ cũ đến muộn ghi đè lên trạng thái yêu cầu hỗ trợ mới nhất.
- Cải thiện cơ chế lên lịch và thử lại đối với tác vụ kiểm tra cập nhật và yêu cầu hỗ trợ.
- Sửa lỗi có thể hiển thị như đã xác minh thành công khi không thể tải danh sách xác minh bản vá.
- Cải thiện độ chính xác khi xác minh đối với tính năng bản vá riêng lẻ và cài đặt tùy chọn.
- Cải thiện cách quản lý lịch sử cập nhật chính thức và các phiên bản có thể khôi phục.

## ⚙️ Cập nhật và chuyển đổi kernel

- Cải thiện giới hạn trước đây chỉ hiển thị bản cập nhật kernel mới nhất trên một số nền ROM nhất định.
- Cải thiện để có thể cài đặt trực tiếp kernel mới nhất tương thích trên nền R9.3 trở lên.
- Cải thiện lỗi bị hạn chế khi chuyển đổi giữa kernel Nonroot và kernel KernelSU Next.
- Tự động đề xuất kernel mới nhất phù hợp dựa trên loại kernel hiện đang được cài đặt.
- Cải thiện cách hiển thị để phân biệt được số bản dựng ngay cả khi cùng một phiên bản kernel.
- Khôi phục cách hiển thị cũ để cho biết nền khởi động thực tế hiện tại của thiết bị.
- Tăng cường kiểm tra tương thích trước khi cài đặt kernel và xác minh trạng thái khởi động sau khi cài đặt.
- Vẫn có thể sử dụng danh sách đã ký được lưu trên thiết bị ngay cả khi không thể tải danh sách trực tuyến.

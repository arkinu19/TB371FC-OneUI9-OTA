## Đọc trước khi cập nhật

- **Từ R12.2 có thể cập nhật ngay trong ứng dụng.** Mở Cập nhật phần mềm → Kiểm tra cập nhật. Máy tự khởi động lại **hai lần** trong khi cài. Hãy mở khóa sau lần đầu.
- **Nếu ứng dụng báo yêu cầu OTA đã hết hạn,** hãy nhấn **Cài đặt ngay** thêm một lần. Lỗi này hiếm khi xảy ra trên R12.2 và không cần tải lại tệp.
- **Từ R12.1 trở xuống, hãy cài bản cập nhật EDL R13 bằng PC.** Cập nhật từ ứng dụng sẽ bị từ chối hoặc có thể mất sau khi khởi động lại. Xem thông báo R13 trong mục **Thông báo và ghi chú bản vá** của ứng dụng.
- **Hộp thoại cho phép gỡ lỗi USB có thể xuất hiện lại sau khi cập nhật.** Chỉ cho phép khi đó đúng là PC của bạn.

# TB371FC One UI 9.0 · R12.2 → R13 (v36)

## 1. Thư mục bảo mật và ứng dụng Samsung

- Đã có thể tạo Thư mục bảo mật. Thư mục này không có lớp bảo vệ bằng khóa phần cứng như máy Samsung mà dùng mã hóa mặc định của Android và khóa riêng.
- Sửa lỗi nút đăng nhập tài khoản Samsung trong ứng dụng Galaxy Buds không phản hồi.
- Sửa lỗi ứng dụng Thời tiết bị đóng khi mở tìm kiếm hoặc quản lý địa điểm.
- Thêm mục gỡ và cài lại Samsung Pass trong Cài đặt thiết bị.
- Thêm xử lý tương thích để Samsung Health không bị Knox chặn.
- Sửa lỗi dịch vụ Knox Matrix bị dừng sau khi tạo Thư mục bảo mật.

## 2. Ứng dụng Cập nhật phần mềm

- Đặt tệp ZIP cập nhật đã ký vào thư mục OTA trong bộ nhớ trong rồi khởi động lại, máy sẽ tự cài đặt.
- Từ R13, cập nhật bằng ứng dụng chỉ cần khởi động lại một lần. Khôi phục phiên bản cũ và cài từ ZIP đã sao chép cần hai lần.
- Tải bị gián đoạn sẽ được tiếp tục, và vẫn tải khi bạn rời ứng dụng. Tiến trình và kết quả hiển thị trong thông báo.
- Yêu cầu cài đặt không còn hết hạn nếu bạn mở khóa muộn sau khi khởi động lại.
- Thêm **Buộc cài lại** để cài lại toàn bộ tệp khi cập nhật bị kẹt.
- Có thể cài và gỡ từng bản vá riêng, tách khỏi phiên bản đầy đủ. Khi cài phiên bản đầy đủ, các bản vá riêng sẽ bị gỡ.
- Giảm bớt các điều kiện chặn nhầm máy bình thường, đồng thời hiển thị lý do và mã lỗi khi không cài được.
- Vẫn có thể cài khi đang dùng kernel chưa xác nhận nếu bạn đồng ý với cảnh báo rủi ro.
- Nếu tệp ghi phiên bản (current_version.json) bị thiếu hoặc sai, máy tự sửa khi khởi động. Bạn không cần tự xóa.
- Tệp tải về bị hỏng sẽ được chuyển đi nơi khác và tải lại.
- Có thể đổi kernel khi pin từ 35% trở lên, hoặc từ 15% trở lên khi đang sạc.
- Bản cập nhật thử nghiệm chỉ được cài sau khi bạn yêu cầu trong ứng dụng và nhà phát triển chấp thuận.
- Đã dịch các câu chỉ hiển thị bằng tiếng Hàn hoặc tiếng Anh ở màn hình hỗ trợ và một số nơi khác.

## 3. Âm thanh, Bluetooth và bút

- Sửa lỗi thiết lập Dolby có thể không được áp dụng sau khi đổi loa, tai nghe hoặc thiết bị phát khác.
- Sửa lỗi một số tai nghe SBC từ chối kết nối do dải chất lượng không phù hợp.
- Sửa lỗi bút AP500U có thể không xuất hiện trong danh sách Bluetooth. Danh sách cũng có thể hiển thị thêm thiết bị Bluetooth năng lượng thấp khác.
- Cập nhật Trợ lý bút lên 1.48.

## 4. Pin và màn hình

- Thêm tình trạng pin trong Cài đặt thiết bị. Đây là giá trị ước tính, so sánh dung lượng hiện tại với dung lượng thiết kế.
- Có thể chọn độ phân giải và tần số quét của màn hình ngoài trong Cài đặt thiết bị. Nếu không nhấn giữ lại trong 15 giây, máy trở về giá trị trước.
- Sửa lỗi lần sử dụng đầu tiên sau khi khởi động lại không được tính vào mức dùng pin. Dữ liệu đã thiếu không thể khôi phục.

## 5. Độ ổn định và bảo mật

- Sửa lỗi hiếm gặp khi màn hình tắt và hệ thống khởi động lại trong lúc khởi động.
- Sửa lỗi zRAM có thể vẫn ở trạng thái tắt.
- Máy không có GPS. Ứng dụng chỉ yêu cầu GPS nay sẽ nhận vị trí tổng hợp thay vì báo lỗi.
- Vô hiệu hóa khóa gỡ lỗi của PC phát triển còn sót trong ROM gốc. Từ nay mọi PC đều cần được cho phép trên máy tính bảng. Nếu quay lại R12.2 hoặc cũ hơn, lớp bảo vệ này không còn áp dụng.
- Sửa lỗi tính năng xoay màn hình để lại một thư mục tạm sau mỗi lần khởi động.

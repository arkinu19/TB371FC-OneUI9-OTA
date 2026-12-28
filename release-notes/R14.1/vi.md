# One UI 9.0 R14.1 · Ứng dụng OTA 142

## Thông báo

Đây là bản vá nóng nhằm khắc phục sự cố một số tính năng không hoạt động do chính sách bảo mật sau bản cập nhật R14.  
Vui lòng tham khảo menu **Ghi chú bản vá** để xem nội dung cập nhật của R14.

## Sửa lỗi

- Đã sửa lỗi kết nối camera trước bị chặn khi đăng ký khuôn mặt.
- Đã sửa lỗi một số thành phần giao diện không được áp dụng khi mở Galaxy Store.
- Đã sửa lỗi không phát hiện được thay đổi cài đặt LDAC mặc định trên thiết bị Bluetooth.
- Đã sửa lỗi quyền khiến việc chuyển đổi loa theo hướng màn hình và đọc thông tin xung nhịp GPU tối đa khi chơi game bị chặn.
- Đã sửa lỗi dung lượng zRAM và phương thức nén đã thiết lập không được áp dụng sau khi khởi động lại.
- Đã sửa lỗi hộp thoại xác nhận của hệ thống không mở ra khi nhấn ‘Gỡ cài đặt bản cập nhật’ trong **Cài đặt thiết bị → Bixby Photo Assist → Kiểm tra phiên bản và khôi phục**.

## Tính năng bút

- Đã thêm **Tẩy nét** (xóa toàn bộ nét vẽ) và **Tẩy vùng** (chỉ xóa phần đã chà qua) vào **Viết lên màn hình**. Nhấn lại vào biểu tượng tẩy để thay đổi chế độ và kích thước.
- Trong **Chụp màn hình → Chỉnh sửa → Vẽ** và **Bộ sưu tập → Chỉnh sửa → Vẽ**, bạn cũng có thể dùng tẩy bằng cách nhấn giữ nút bên cạnh của bút và chạm đầu bút vào màn hình.

## Kernel V9 · #101 / #102

- Hỗ trợ sử dụng **ứng dụng ARM 32-bit** cùng với các ứng dụng 64-bit hiện có trên R14.1.
- Đã sửa lỗi quá trình cài đặt kernel bị gián đoạn khi kiểm tra hỗ trợ 32-bit.
- Tùy theo trạng thái root hiện tại, thiết bị thông thường sẽ được hướng dẫn cài **#101** và thiết bị dùng KernelSU Next sẽ được hướng dẫn cài **#102**.

## Ngày bản vá bảo mật Vendor · Google Play Integrity

- Đã thay đổi **Ngày bản vá bảo mật Vendor** do kernel V9 áp dụng ở giai đoạn đầu khi khởi động từ 2024-02-05 thành **2026-11-05**. Chỉ ngày hiển thị trên hệ thống thay đổi, không bao gồm các bản sửa lỗi bảo mật của nhà sản xuất cho ngày đó.
- Liên quan đến **Google Play Integrity**, tên mẫu máy và tên sản phẩm dùng cho chứng thực phần cứng đã được điều chỉnh cho khớp với thông tin thiết bị Lenovo thực tế. Tên mẫu máy hiển thị trong Cài đặt vẫn giữ nguyên như trước.
- Kết quả **Basic · Device · Strong** của Google Play Integrity hiện vẫn chưa được xác nhận. Nếu bạn kiểm tra sau khi cập nhật, vui lòng cho biết kết quả của từng mục kèm theo số kernel.

## Cách cài đặt

V9 cần nền R13 tương thích. Nếu chưa cài kernel R14, sau khi cập nhật lên R14.1, hãy mở menu kernel, cài #93 cho thiết bị thường hoặc #94 cho thiết bị dùng KernelSU Next rồi khởi động lại trước khi cài V9. Nếu đã dùng #101 hoặc #102, bạn không cần cài lại. Nếu không thấy lời nhắc cài V9 sau khi khởi động lại, hãy kiểm tra bản cập nhật trong menu kernel và chọn #101 cho thiết bị thường hoặc #102 cho thiết bị dùng KernelSU Next.

1. Cài đặt bản cập nhật R14.1 và mở khóa thiết bị sau khi máy khởi động lại.
2. Sau khoảng 2 phút, hãy vào **Cài đặt thiết bị và cập nhật → R14.1 · V9** và làm theo hướng dẫn để đồng ý cài đặt kernel.
3. Khi cài đặt hoàn tất, vui lòng khởi động lại thiết bị. Hỗ trợ ứng dụng 32-bit sẽ được áp dụng sau khi hoàn tất cài đặt kernel và khởi động lại.

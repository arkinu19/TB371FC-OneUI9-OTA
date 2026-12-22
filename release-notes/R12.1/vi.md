## Trước khi cập nhật

- Cài đặt trong Cài đặt → Cập nhật phần mềm. Nhân hiện tại được giữ nguyên.
- **Cần khởi động lại hai lần.** Sau lần đầu, hãy mở khóa và chờ. Khi có thông báo đã sẵn sàng, hãy khởi động lại thêm một lần. Tính năng Remaster của Thư viện và các bản sửa giới hạn sạc, gõ để bật màn hình chỉ có hiệu lực sau lần thứ hai.
- **Bạn phải đăng ký lại khuôn mặt.** Cách nhận diện đã thay đổi nên không dùng được dữ liệu cũ.
- **Nếu R11.3 hoặc R5 được cài qua EDL**, bản OTA này sẽ không được giữ lại. Hãy cài [R12 EDL](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12) trước. Máy chỉ nhận R11.3 qua OTA không bị ảnh hưởng.
- Nếu đang dùng bản cũ hơn R12, nên cài R12 trước rồi mới cập nhật lên R12.1.

# TB371FC One UI 9.0 · R12 → R12.1 (v33)

## 1. Nhận diện khuôn mặt V5

- Không còn tính là thất bại khi không thấy khuôn mặt.
- Xóa một khuôn mặt vẫn giữ các khuôn mặt khác và dữ liệu đã học.
- Cùng một khuôn mặt phải khớp hai lần liên tiếp mới mở khóa. Khoảng điều chỉnh là 0,78–0,90, giá trị đã lưu thấp hơn sẽ đổi thành 0,80.
- Nếu quá tối hoặc quá xa, máy sẽ cho biết lý do.

## 2. Pin và sạc

- Sửa lỗi điện năng màn hình được tính cho Màn hình chính One UI thay vì ứng dụng đã dùng.
- Sửa lỗi các ngày trước hiển thị 0% trong Chăm sóc thiết bị. Hiển thị tối đa 7 ngày nếu còn dữ liệu.
- Sửa lỗi thiếu thời gian giữ khóa đánh thức và gói dữ liệu ở một số khoảng thời gian.
- Sạc nhanh PPS tăng công suất sớm hơn theo mặc định. Hiệu quả tùy bộ sạc.
- Sửa lỗi giới hạn sạc đôi khi không khởi động đúng khi bật máy.

## 3. Thư viện, bút và màn hình

- Bổ sung các thành phần cần cho tính năng Remaster của Thư viện.
- Trong Samsung Notes, nét bút loại AP500U hiện ngay, và tín hiệu nút đến hơi trễ vẫn được xử lý là tẩy.
- Sửa lỗi gõ để bật màn hình đôi khi không chạy sau khi khởi động.

## 4. Cập nhật và độ ổn định

- Phần cài đặt còn lại và hiển thị phiên bản vẫn hoàn tất dù máy bị khóa lâu sau khi khởi động.
- Sửa lỗi khe khởi động không dùng được sau nhiều lần khởi động lại khi đã cài ROM đầy đủ.
- Tệp bổ sung bị hỏng được tự động khôi phục từ bản sao đã xác minh.
- Giảm các lần thử tải mô-đun bảo mật QWES lặp lại khoảng mỗi phút.

## 5. Chẩn đoán

- Nhật ký tự động đếm riêng lỗi thật và thông báo thông thường.
- Sửa lỗi bỏ sót lỗi nhân và sự cố ứng dụng.

---

Nhân tối ưu v6 (Nonroot #60, KernelSU Next #61) được phát hành riêng. Cài trong ứng dụng OTA → Cài đặt nhân. [Ghi chú nhân](https://github.com/arkinu19/TB371FC-OneUI9-Kernel-OTA/releases/tag/kernel-ota-14)

## Trước khi cập nhật

- **Không thể cài bản cập nhật này từ ứng dụng trên R12 và R12.1.** Do lỗi của trình cài đặt, máy báo yêu cầu OTA đã hết hạn. Hãy dùng PC và làm theo các bước sau.
  1. Cài [R12.2 EDL](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12.2) bằng [Flash 1.6.1](https://github.com/arkinu19/TB371FC-Flash/releases/tag/v1.6.1).
  2. Sau khi máy khởi động, mở Cập nhật phần mềm, chọn **tải lại phiên bản mới nhất** và cài R12.2 OTA thêm một lần. Tính năng Remaster của Thư viện và các bản sửa giới hạn sạc, gõ để bật màn hình cần bước này.
- **Nếu không tải được phiên bản mới nhất sau khi cài R12.2 EDL,** hãy xóa current_version.json trong thư mục OTA ở bộ nhớ trong rồi khởi động lại. Nếu hiển thị R11.3 trở về trước, đừng xóa mà hãy làm theo thông báo “Khi không tải được phiên bản mới nhất sau khi cài R12.2 EDL”.
- **Chọn cách phù hợp với bản EDL bạn cài gần nhất.** Cả hai cách đều không khôi phục cài đặt gốc và không ghi vào vùng dữ liệu người dùng.
  - R9.3, R10, R10 Flash, R11.1, R11.3, R12: [Cập nhật EDL](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12.2). Nhân hiện tại được giữ nguyên.
  - R4.3, R5, R7: [Ép cập nhật](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-force-r12.2-k60). Nhân được thay bằng Nonroot v6 (#60) và root bị gỡ.
- **Hãy sao lưu dữ liệu quan trọng trước.** Các gói EDL đã qua kiểm tra trên PC nhưng chưa được cài thử trên máy thật.
- **Sau khi cài R12.2 EDL, ứng dụng không thể quay lại R12.1 hoặc cũ hơn.**
- **Cần khởi động lại hai lần sau khi cài OTA.** Sau lần đầu, hãy mở khóa và chờ. Khi có thông báo đã sẵn sàng, hãy khởi động lại thêm một lần.
- **Bạn phải đăng ký lại khuôn mặt.** Cách nhận diện đã thay đổi nên không dùng được dữ liệu cũ.
- **Nếu máy đã lên R12.2 nhưng Kiểm tra bản vá báo Không khớp, bạn phải cập nhật EDL.** Sau lần khởi động lại thứ hai, hãy xem Cài đặt thiết bị → Kiểm tra bản vá. Nếu có mục không khớp, hãy cài R12.2 EDL rồi cài lại R12.2 OTA.

## Vì sao cần cập nhật EDL?

- **Trình cài đặt của R12 và R12.1 có lỗi.** Nó tính sai kích thước tệp cập nhật và từ chối mọi tệp hợp lệ. Trình cài đặt đã sửa cũng nằm trong bản cập nhật, nên cần thay một lần từ PC.
- **Máy cài R11.3 qua EDL không giữ được OTA.** Máy đọc sai phiên bản ở đầu quá trình khởi động và xóa bản cập nhật đã cài mỗi lần khởi động. R5 không có chức năng áp dụng OTA ở giai đoạn này.

### Cải thiện trong R12.2 EDL

- Sửa cách tính kích thước tệp. **Từ phiên bản sau, bạn có thể cập nhật lại từ ứng dụng.**
- Sửa lỗi OTA đã cài bị xóa khi khởi động.
- Sửa lỗi tệp OTA cũ còn sót sau khi cài EDL và chặn bản cập nhật mới.
- Máy dùng R9.3 hoặc R12 EDL giờ cũng có thể cập nhật mà vẫn giữ nhân.

# TB371FC One UI 9.0 · R12 → R12.2 (v34)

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
- Sửa lỗi gõ để bật màn hình không chạy sau khi khởi động, hoặc không có hiệu lực khi bật lúc màn hình tắt.
- Samsung Notes giờ nhận máy tính bảng là thiết bị Samsung.
- Trợ lý bút 1.47 khắc phục trường hợp cài đặt tần số quét khi dùng bút không được áp dụng do quyền hệ thống.

## 4. Cập nhật và độ ổn định

- Phần cài đặt còn lại và hiển thị phiên bản vẫn hoàn tất dù máy bị khóa lâu sau khi khởi động.
- Sửa lỗi khe khởi động không dùng được sau nhiều lần khởi động lại khi đã cài ROM đầy đủ.
- Tệp bổ sung bị hỏng được tự động khôi phục từ bản sao đã xác minh.
- Giảm các lần thử tải mô-đun bảo mật QWES lặp lại khoảng mỗi phút.

## 5. Kết nối và hệ thống

- Khi thiếu thông tin sử dụng Wi-Fi, máy đọc lưu lượng thực tế thay thế để tránh đánh giá sai kết nối và lặp lại lỗi.
- Sửa lỗi danh sách PC được phép gỡ lỗi USB và không dây đôi khi không được đọc hết.
- Kết nối USB không còn khởi động lại không cần thiết khi máy khởi động với chỉ gỡ lỗi USB được bật.
- Thêm một đường khác cho yêu cầu khởi động lại vào chế độ khôi phục từ hệ thống vì đường cũ có thể thất bại.
- Sửa lỗi cùng một lỗi hệ thống bị ghi hơn 700 lần khi khởi động.

## 6. Ứng dụng cập nhật phần mềm

- Kiểm tra bản vá dùng dữ liệu tham chiếu trên GitHub trước, nếu không có thì dùng dữ liệu có sẵn trong máy.
- Tăng giới hạn kích thước danh sách dấu vân tay nhân và kiểm tra bản vá lên 20 MB.
- Hiển thị cảnh báo khi dùng nhân #18 có lỗi nhiệt độ sạc.

## 7. Chẩn đoán

- Nhật ký tự động đếm riêng lỗi thật và thông báo thông thường.
- Sửa lỗi bỏ sót lỗi nhân và sự cố của ứng dụng, chương trình hệ thống.
- Gộp các lỗi máy ảnh lặp lại trong nhật ký báo lỗi để không đẩy mất các bản ghi khác.

---

Nhân tối ưu v6 (Nonroot #60, KernelSU Next #61) được phát hành riêng. Cài trong ứng dụng OTA → Cài đặt nhân. [Ghi chú nhân](https://github.com/arkinu19/TB371FC-OneUI9-Kernel-OTA/releases/tag/kernel-ota-14)

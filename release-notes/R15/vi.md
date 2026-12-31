# Chúc mừng năm mới!

## 📱 Cập nhật One UI 9.0 R15

**TB371FC · Android 17 · R15 · Ứng dụng OTA 146**

## 📢 Lưu ý

- **Vui lòng cài đặt R15 trước, sau đó cập nhật lên kernel V11.** Mở khóa thiết bị sau mỗi lần khởi động lại, và khởi động lại thêm một lần nữa nếu ứng dụng OTA yêu cầu.
- **Nếu cập nhật kernel không thành công,** hãy vào Cài đặt → Cài đặt thiết bị và cập nhật → Cài đặt cập nhật → **Buộc cài lại** để cài lại R15. Dữ liệu người dùng sẽ không bị xóa trong quá trình này.
- Sau lần khởi động lại cuối cùng, hãy chờ ít nhất 2 phút sau khi mở khóa lần đầu rồi mới thử cập nhật kernel lại. Nếu vẫn thất bại, vui lòng đính kèm nhật ký và ảnh chụp màn hình lỗi trong báo cáo lỗi.
- Google Play Integrity hiện chỉ vượt qua **Basic**. Các ứng dụng yêu cầu Device hoặc Strong có thể bị hạn chế sử dụng.

## Hiệu năng và pin

- Giảm độ trễ khung hình khi chạm và chuyển màn hình. Đồng thời cải thiện chuyển đổi màn hình chính và lần khởi chạy đầu tiên của cửa sổ mini giọng nói Bixby.
- Bạn có thể bật hoặc tắt tối ưu hóa hiệu năng trong Cài đặt thiết bị → Tối ưu hóa UI. Vui lòng khởi động lại sau khi thay đổi.
- Bạn có thể chọn riêng các chế độ Linh hoạt, Tối ưu hóa, Cân bằng hoặc Hiệu năng tối đa cho sử dụng thông thường, khi kết nối bộ sạc và chế độ tiết kiệm pin. Giá trị mặc định lần lượt là Linh hoạt, Tối ưu hóa, Cân bằng và chế độ tiết kiệm pin được ưu tiên.
- Bạn có thể xem tỷ lệ trễ khung hình và mức tiêu thụ pin đo trên thiết bị thử nghiệm ở chế độ 120Hz và 144Hz thích ứng trong phần hướng dẫn chế độ hiệu năng. Kết quả thực tế tùy thuộc vào môi trường sử dụng.
- Sau khi cập nhật OTA, hệ thống sẽ kiểm tra trạng thái biên dịch của 6 ứng dụng chính và tự động khắc phục khi cần thiết.
- Đã thêm các mức 50%, 60% và 70% vào giới hạn sạc tối đa trong Bảo vệ pin. Thời gian sạc còn lại trên màn hình khóa và thông báo được hiển thị theo giới hạn sạc đã chọn.

## DeX và bút

- Đã khắc phục lỗi thanh trạng thái và thanh tiêu đề cửa sổ chồng lên nhau khi chuyển từ DeX cổ điển sang DeX tiêu chuẩn.
- Trong DeX cổ điển, bạn có thể chỉnh kích thước riêng cho bảng thông báo, bảng cài đặt nhanh và bảng âm lượng từ 100~200%. Ngay cả khi nhấn phím âm lượng vật lý, chỉ bảng âm lượng DeX với kích thước đã đặt mới hiển thị.
- Đã thêm tùy chọn ẩn con trỏ khi đưa bút lại gần màn hình. Đã khắc phục lỗi menu nhanh mở trước khi chạy Lệnh không chạm sau khi chạm bằng bút.

## Camera và âm thanh

- Đã cải thiện tình trạng giật lag, lưu ảnh bóng mờ và đảo ngược màu đỏ xanh trên bản xem trước trực tiếp của camera sau. Cũng đã cải thiện thu phóng, lấy nét tự động và nhận diện mã QR.
- Đã khôi phục thư viện cần thiết cho tính năng gợi ý bố cục chụp để khắc phục lỗi camera bị đóng khi bật tính năng này.
- Trên kernel V11, bạn có thể kéo thanh trượt để chỉnh độ sáng đèn pin theo 1~5 mức mà không cần tắt đèn pin.
- Đã cải thiện tình trạng âm thanh bị ngắt quãng hoặc nhỏ khi ghi âm bằng micrô tích hợp.

## Cập nhật và xác minh bản vá

- Hiển thị tiến trình phần trăm trong khi kiểm tra tính toàn vẹn của tệp cập nhật.
- Đã chuyển **Kiểm tra bản vá** từ Cài đặt thiết bị xuống ngay bên dưới mục **Xem bản cập nhật thử nghiệm** trên màn hình chính của ứng dụng OTA.
- Cải thiện quy trình kiểm tra nền tảng khởi động và dấu vân tay kernel bằng danh sách đã ký trên GitHub, đồng thời xác nhận trạng thái cài đặt kernel và hỗ trợ ứng dụng 32-bit sau khi khởi động lại.

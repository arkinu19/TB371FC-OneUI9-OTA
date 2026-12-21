Nếu không thể cập nhật do lỗi nhân hệ thống sau khi lên R11.3, hãy dùng [Flash V1.4.2](https://github.com/arkinu19/TB371FC-Flash) trên PC để cập nhật.

Cài đặt từ Cài đặt → Cập nhật phần mềm. Giữ nguyên nhân hiện tại. Với Flash, hãy dùng gói EDL riêng. [R12 EDL · Flash](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

Nếu ứng dụng OTA vẫn hiển thị ROM cũ như R10 sau khi cài R12 qua EDL, hãy mở **Thông báo và ghi chú bản vá → Thông báo** để xem cách gỡ bản vá OTA cũ. Nếu chỉ có nhân hệ thống là phiên bản cũ, bạn không cần gỡ bản vá.

# TB371FC One UI 9.0 · R11.3 → R12 · v32 · 078

## 1. Màn hình và bảng cài đặt nhanh

- Thêm Nhấc máy để bật màn hình trong Cài đặt → Tính năng nâng cao.
- Tối ưu màu sắc tự cân bằng trắng theo ánh sáng xung quanh. Tùy chọn chỉ hiện khi phát hiện cảm biến RGB tương thích.
- Sửa lỗi tối ưu màu không khởi động khi thao tác nhân trước đó còn chờ xử lý.
- Bảng cài đặt nhanh và danh sách thông báo dùng lại chiều rộng, kích thước thường và phóng to của biểu tượng cùng bán kính chấm thông báo, giảm số lần đọc khi làm mới.

## 2. Tối ưu khung hình giao diện

Vào ứng dụng OTA → Cài đặt thiết bị → Tối ưu khung hình giao diện để chỉnh riêng 7 tùy chọn.

| Tùy chọn | Tác dụng |
|---|---|
| Tần số quét thích ứng 144Hz | Điều chỉnh theo màn hình đến 144Hz. Khi tắt, máy trở về thiết lập trước hoặc chế độ tự động. |
| Ẩn mũi tên Wi-Fi | Chỉ ẩn mũi tên gửi và nhận khi trạng thái kết nối thay đổi, giữ cường độ sóng và thế hệ Wi-Fi. |
| Giảm mờ ứng dụng gần đây | Giảm một nửa bán kính làm mờ ở một số vùng trên màn hình ứng dụng gần đây. |
| Giảm mờ bảng thông báo | Giảm một nửa bán kính làm mờ ở một số vùng trên bảng thông báo. |
| Bộ nhớ đệm góc bo | Dùng lại đường vẽ góc bo cùng kích thước. |
| Settings Fling | Dùng lại các mục khi cuộn để giảm số mục phải tạo mới. |
| Settings Layout | Giữ thêm các mục vừa xem sau khi ngừng cuộn. Có thể dùng nhiều bộ nhớ hơn. |

- 3 tùy chọn cuối áp dụng cho Cài đặt Samsung → Danh sách ứng dụng. Mở lại danh sách sau khi chỉnh. Tránh dùng đồng thời mô-đun LSPosed cùng chức năng.
- Thêm hướng dẫn chuyển sang tần số quét thích ứng 120Hz để giảm độ trễ hiển thị.
- Sửa lỗi công tắc hiển thị khác giá trị đã lưu khi mở lại hoặc quay lại màn hình cài đặt. Chọn lại cùng giá trị sẽ không lưu hay thông báo lần nữa.
- Bỏ nhãn thử nghiệm ở 2 tùy chọn giảm mờ, giữ nguyên hiệu ứng và thiết lập.

Trong thử nghiệm dựa trên bản 077, khoảng cách dài giữa các khung hình giảm ở bảng cài đặt nhanh nhưng khoảng cách trên 25 mili giây lại xuất hiện nhiều hơn ở màn hình ứng dụng gần đây. Hiệu quả tùy màn hình.

## 3. Nhận diện khuôn mặt V4

- Giữ 5 mẫu gốc cho mỗi khuôn mặt và học tối đa 15 mẫu hiệu chỉnh từ các lần mở khóa thành công có độ tin cậy cao.
- Gộp mẫu tương tự và giữ thông số hiệu chỉnh cũ khi đăng ký thêm khuôn mặt.
- Vào ứng dụng OTA → Cài đặt thiết bị → Bảo mật → Nhận diện khuôn mặt để xem thời điểm, kết quả, điểm gốc và cuối, ngưỡng lúc xác thực và tỷ lệ thành công theo ngưỡng của 100 lần gần nhất.
- Có thể chỉ xóa lịch sử, giữ khuôn mặt, mẫu đã học và thiết lập.
- Ngưỡng mở khóa thông thường điều chỉnh từ **0.60 đến 0.90** theo bước 0.01, mặc định **0.80**.
- Hạ ngưỡng làm tăng nguy cơ người khác mở khóa bằng khuôn mặt của họ. Máy sẽ cảnh báo và yêu cầu xác minh chủ máy. Yêu cầu xác thực khuôn mặt riêng vẫn có ngưỡng tối thiểu 0.80.

## 4. Bộ nhớ và pin

- Chọn riêng dung lượng bộ nhớ nén và thuật toán nén. Các mức 4, 6, 8 hoặc 12GB có hiệu lực sau khi khởi động lại.
- Giữ LZO và thêm **LZ4** khi ứng dụng nhận diện nhân không root hoặc KernelSU Next từ V4 trở lên có hỗ trợ LZ4.
- Kiểm tra lại phiên bản nhân và khả năng hỗ trợ khi khởi động. Nếu phiên bản khác lúc chọn, máy trở về LZO. Có thể chọn lại LZ4 trên nhân tương thích.
- Cải thiện khả năng tương thích với bộ thu thập dữ liệu pin. Tiếp tục ghi khi đủ điều kiện ngay cả khi bộ mặc định không khởi động hoặc thao tác nhân đang chờ.
- Loại các khoảng đo bị gián đoạn do thay đổi trạng thái sạc hoặc ngủ khi tính thời gian sử dụng từng ứng dụng và dòng xả.

## 5. Bàn phím pogo và Trợ lý bút 1.46

- Chỉ khôi phục bàn phím màn hình khi đã tháo bàn phím pogo mà hệ thống vẫn nhận bàn phím vật lý. Khi gắn lại, máy khôi phục thiết lập cũ.
- Kiểm tra lại sau một lúc khi trạng thái kết nối thay đổi, giảm truy vấn danh sách thiết bị không cần thiết.
- Khi bật lớp phủ bút hoặc menu nhanh mà Trợ năng đang tắt, ứng dụng hướng dẫn rồi mở cài đặt Trợ năng. Nếu không cấp quyền, tùy chọn vẫn tắt.
- Đổi “Đang chờ kết nối” thành “Chưa kết nối Bluetooth” trong ứng dụng và tiện ích. Giữ thời gian kiểm tra lại sau khi tháo bút và điều kiện hoạt động của Air Command.
- Kiểm tra cập nhật Trợ lý bút cả khi khởi động với thao tác nhân đang chờ.
- **Cách dùng tẩy trong Samsung Notes** — Nhấn giữ nút trên bút khi bút còn ở ngoài phạm vi nhận diện của màn hình. Tiếp tục giữ nút khi chạm đầu bút vào màn hình để tẩy ngay từ nét đầu tiên.

## 6. Bixby và Samsung Account

- Đặt hoặc đặt lại mã quốc gia (ISO) và mã khu vực (CSC) riêng cho từng ứng dụng.
- Thống nhất danh sách, dấu chọn và cách xác nhận trong 4 hộp chọn.
- Tách cài đặt để xử lý cảnh báo vùng không hỗ trợ Bixby và lỗi “Ứng dụng và dịch vụ Samsung”. Quốc gia đăng ký tài khoản giữ nguyên.
- Sửa lỗi dịch vụ Samsung bị đóng khi xử lý địa chỉ trống ngay sau khi khởi động hoặc hoàn tất thiết lập ban đầu ở vùng Trung Quốc.

## 7. USB và khả năng tương thích thiết bị

- Theo dõi kết nối USB từ trước lần mở khóa đầu tiên sau khi khởi động lại.
- Sửa lỗi cài đặt gỡ lỗi USB đã lưu ghi đè lựa chọn Chỉ sạc.
- Kiểm tra kết nối thực tế và mức sẵn sàng của chức năng gỡ lỗi khi chuyển sang truyền tệp hoặc ảnh.
- Khi chỉ có 1 tai nghe nối với máy chủ USB, dùng thông tin định danh để xét điều kiện thông báo tai nghe Samsung ngay cả trên máy thiếu thông tin cổng riêng của Samsung.
- Giảm lỗi ghi lặp khi chuyển về chế độ USB mặc định. Chỉ biên dịch lại khi cần nếu tệp thực thi của dịch vụ Samsung và dịch vụ truyền tệp không khớp.

## 8. Quản lý và cập nhật nhân

- Trang chủ OTA hiện tên nhân dạng V1–V4 kèm **phiên bản nền khởi động**.
- Tự cập nhật tên và trạng thái sau chẩn đoán. Sửa lỗi truy vấn ban đầu hoàn tất muộn ghi đè kết quả.
- Hiển thị **Đã xác minh / Chưa xác minh**, lý do không nhận diện và thời điểm kiểm tra danh sách trực tuyến gần nhất.
- Lựa chọn thủ công nâng cao chỉ hiện dòng tương thích với nền khởi động hiện tại, bỏ mục trùng và giải thích lý do không thể cài.
- Với nhân chưa đăng ký, yêu cầu đồng ý riêng khi tải, cài cập nhật hệ thống hoặc thay nhân.
- Cho xem bản cũ đã công bố, ưu tiên bản khuyến nghị, cảnh báo hạ cấp và xác nhận thêm cho bản thử nghiệm. Xét cả tình trạng thu hồi, phiên bản hệ thống tối thiểu và hỗ trợ kích hoạt bằng giọng nói.
- Khi chọn cập nhật nhân, hiện kết quả trước và phân biệt đã dùng bản mới nhất với không có gói tương thích.
- Bỏ mục kiểm tra thao tác nhân trước đó. Chỉ khi cần mới chuyển từ cửa sổ kết quả sang kiểm tra trạng thái, xác nhận khởi động hoặc khôi phục.
- Nếu kiểm tra thất bại, hiện nguyên nhân, mã lỗi và nút kiểm tra lại ngay tại đó. Hiện đếm ngược 2 phút từ lần mở khóa đầu sau khi khởi động lại.
- Sửa lỗi lịch sử thao tác đã hoàn tất gây lỗi xác minh khôi phục lặp lại hoặc hoãn cài đặt sau EDL. Vẫn bảo vệ khi dữ liệu khôi phục hỏng hoặc thao tác chưa xong.
- Sửa cảnh báo sai dịch vụ nhân đang bận khi hiệu chỉnh màu và hỗ trợ USB cùng chạy.
- Cải thiện căn chỉnh, ngắt dòng chữ lớn và vùng chạm nút ghi chú nhân. Bổ sung hướng dẫn bằng 7 ngôn ngữ ở màn hình quản lý, trạng thái, chẩn đoán và nhật ký tự động.

## 9. Cài OTA, thông báo và khôi phục phiên bản

- Báo cập nhật hệ thống, nhân và tin mới qua thông báo đẩy cùng viền menu. Dùng viền tĩnh khi tắt hiệu ứng.
- Chỉ hiện danh sách cập nhật thử nghiệm sau khi xác nhận cảnh báo bật lên.
- Sao chép riêng 1 tệp đã được ứng dụng duyệt, kiểm tra lại kích thước, mã băm và phiên bản. Dừng nếu có tệp trùng hoặc tệp bị thay sau khi duyệt.
- Phê duyệt chỉ có hiệu lực cho 1 lần khởi động kế tiếp trong 30 phút. Cần duyệt lại nếu quá hạn chờ mở khóa.
- Xác minh trong thư mục tạm trước khi thay, giữ bản cũ nếu thất bại. Nếu mất điện giữa chừng, lần khởi động sau sẽ đồng bộ tệp áp dụng với bản ghi phiên bản.
- Giảm lần khởi động lại phát sinh do xử lý cài trùng và dọn bộ nhớ đệm.
- **Chọn cài phiên bản trước** khôi phục ứng dụng và tệp OTA bằng gói chính thức R11.1, R11.2 hoặc R11.3 đủ điều kiện. R11.2 cần tệp chính thức đã lưu. R11 trở về trước chỉ hiện lịch sử.
- Không khôi phục nhân, bộ nạp khởi động hay tệp cá nhân. Gỡ toàn bộ OTA là chức năng riêng.
- **Không thể hạ thấp hơn nền EDL cài gần nhất.** Nếu đã cài trực tiếp R12 EDL, không thể về R11.3 qua menu này.

## 10. Ổn định khởi động và phục hồi lỗi

- Chờ tối đa 5 giây để hoàn tất liên kết tệp OTA trước khi đọc mô-đun hệ thống (APEX).
- Khi gặp lỗi đọc tạm thời, thử lại tối đa 2 lần mỗi mô-đun và 4 lần tổng cộng.
- Nếu phục hồi thất bại, khởi động lại 1 lần. Nếu lỗi tái diễn, ghi lỗi và yêu cầu tắt máy để hạn chế vòng lặp.
- Ghi giai đoạn, mã lỗi, số lần thử lại và phục hồi của lần khởi động hiện tại và trước đó. Lưu theo thứ tự thời gian cả khi chẩn đoán tự động trùng với lỗi khởi động.

## 11. Báo lỗi và truyền tệp Discord

- Giữ toàn bộ tin dài trong báo lỗi mới và trò chuyện. Nếu tên tệp và nội dung vượt giới hạn hiển thị 1.300 đơn vị UTF-16, gửi bản xem trước kèm toàn văn trong `message.txt` thuộc tệp nén.
- Chọn hoặc bỏ 1 tệp thông thường trong trò chuyện. Có thể gửi riêng hoặc kèm ảnh và nhật ký.
- Tệp thông thường từ ứng dụng tới Discord tối đa **64MiB**. Nếu vượt giới hạn Discord, tệp sẽ được chia thành các phần đánh số.
- Nhận tệp thông thường từ nhà phát triển qua Discord tối đa **100MiB mỗi tệp**. Hiện 20 tệp gần nhất phía trên cuộc trò chuyện và lưu tệp đã chọn vào thư mục Tải xuống.
- Nhật ký chẩn đoán và tệp nén chứa tin dài có giới hạn riêng 8MiB mỗi loại.
- Hiện tiến độ tải và dọn tệp chưa hoàn chỉnh khi thất bại. Không để lộ tên tệp hoặc liên kết tải trực tiếp trong trả lời công khai.

## 12. Nhật ký tự động và chẩn đoán thiết bị

- Có thể đính kèm tóm tắt lỗi khởi động trước vào báo lỗi.
- Khi được đồng ý, thu thập công suất và trạng thái thương lượng sạc, giới hạn sạc, số đo trước và sau khi công suất giảm đột ngột cùng tình trạng cảm biến.
- Hỗ trợ mục chẩn đoán riêng từng thiết bị. Nhật ký chi tiết cần duyệt riêng.
- Màn hình gửi nhật ký tự động hiển thị lần gửi cuối, lần gửi tiếp theo và hàng đợi.
- Thống nhất vị trí nút và cách cuộn ở cửa sổ đồng ý gửi, vô hiệu hóa, yêu cầu và duyệt nhật ký chi tiết.

## 13. Thay đổi của nhân tối ưu V4

Áp dụng khi chuyển từ V3 sang V4. **OTA R12 thông thường giữ nguyên nhân hiện tại.**

| Loại | V3 | V4 |
|---|---:|---:|
| Không root | #27 | **#49** |
| KernelSU Next | #26 | **#48** |

- **Thẻ SD** — Sửa xung đột chân phát hiện thẻ và lỗi khởi tạo khi đánh thức máy.
- **Hub USB-C** — Cải thiện thứ tự khởi tạo, khắc phục tình trạng không nhận đầu ra HDMI và chuột trên một số hub.
- **Bàn phím pogo** — Thử yêu cầu cấp nguồn lại nếu không phản hồi khi máy thức dậy.
- **Trạng thái sạc** — Sửa cách đọc trạng thái ngừng sạc.
- **Nén bộ nhớ** — Giữ LZO và thêm LZ4.
- **Chẩn đoán chế độ ngủ** — Ghi chính xác hơn nguyên nhân hủy chế độ ngủ và ngắt.
- **Âm thanh** — Sửa lỗi có thể bỏ sót dữ liệu hiệu chỉnh ban đầu.

## 14. [R12 (078) EDL · Flash V1.4.2](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

TB371FC · R10 / R10 Flash / R11.1 / R11.3 / R11.3 WQDB

Kiểm tra nền EDL đã cài gần nhất. Trong Flash V1.4.2 trên Windows, chọn cập nhật EDL rồi chọn R12 (078) EDL Delta. Giữ nguyên nhân hiện tại. Không cài đè lên R12 EDL. Hãy sao lưu dữ liệu trước.

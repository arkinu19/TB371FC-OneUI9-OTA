# R11 · Bản cập nhật One UI 9.0 cho TB371FC

Bản cập nhật R11 lần này tập trung cải thiện khả năng kết nối và sự tiện lợi khi sử dụng bút cảm ứng, đồng thời bổ sung cài đặt tần số quét màn hình, tối ưu hóa hệ thống, thiết kế lại Ứng dụng OTA và sửa nhiều lỗi khác nhau.

---

# 📢 Thông báo

## 1. Thông báo về bút cảm ứng

Bản cập nhật này đã khắc phục nhiều sự cố liên quan đến bút cảm ứng.

Hiện tại, **bút AP501U đã có thể kết nối độc lập mà không cần kết nối bút BTP-131 trước.** Bút AP500 hiện vẫn chưa được kiểm tra trực tiếp trên thiết bị thực tế.

Do hiện đang mượn bút để thử nghiệm, **công việc vá lỗi liên quan đến bút dự kiến sẽ hoàn tất trong vòng 2~3 ngày tới.**

Những bạn đang sở hữu bút vui lòng dùng thử sau khi cập nhật và nếu gặp sự cố, hãy báo cáo sớm nhất có thể qua **Ứng dụng OTA → Báo lỗi**.

Khi gửi báo cáo, vui lòng ghi rõ tên mẫu bút đang dùng, ứng dụng xảy ra lỗi, hiện tượng gặp phải và cách tái hiện để giúp chúng tôi khắc phục nhanh chóng hơn.

## 2. Thông báo về tối ưu hóa hệ thống và tần số quét

Hiện chúng tôi đang phân tích ngược ZUI ROM và One UI 9 ROM để tối ưu hóa hệ thống sâu hơn nữa, và từ bản cập nhật tiếp theo sẽ tập trung vào việc tối ưu hóa toàn diện hệ thống.

Bản cập nhật lần này cũng đã áp dụng một số bản vá tối ưu hóa và **cải thiện để bạn có thể chọn tần số quét 144Hz.**

Tuy nhiên, đã ghi nhận tình trạng tụt khung hình khi cuộn trang và chuyển màn hình ở một số ứng dụng; vấn đề này sẽ được khắc phục trong bản cập nhật tiếp theo.

Bạn có thể thay đổi tần số quét trong menu dưới đây.

**Ứng dụng OTA → Cài đặt thiết bị → Tần số quét màn hình**

---

# ✅ Tóm tắt bản vá

| Hạng mục | Thay đổi |
|---|---|
| Bút cảm ứng | Hỗ trợ kết nối độc lập AP501U và sửa các lỗi liên quan đến bút |
| Samsung Notes | Cải thiện hoạt động của tẩy và thanh công cụ tròn |
| Air Command | Cải thiện vị trí hiển thị menu theo vị trí ngòi bút |
| Điều khiển bút từ xa | Cải thiện cài đặt thao tác nút bấm và quản lý ứng dụng ngoại lệ |
| Tần số quét màn hình | Bổ sung tùy chọn 120Hz·144Hz và chế độ cố định |
| Tối ưu hóa hệ thống | Giảm mức sử dụng CPU ở trạng thái chờ |
| Ứng dụng OTA | Cải thiện giao diện menu và thống nhất cửa sổ chọn |
| Xác minh bản vá | Thêm mục Xác minh bản vá vào Cài đặt thiết bị |
| Smart View | Hợp nhất cài đặt tốc độ khung hình và thời gian chờ kết nối |
| Cập nhật kernel | Tách biệt chức năng kiểm tra cập nhật và đổi kernel |
| Mở khóa Bootloader | Mở rộng phạm vi hỗ trợ cập nhật kernel |
| Quản lý từ khóa đánh thức | Hỗ trợ kernel Optimized v2 |
| Kernel Optimized v2 | Cải thiện liên quan đến bàn phím pogo và pin |

---

# 🔍 Chi tiết bản vá

## 01. Cải thiện kết nối bút cảm ứng

- Cải thiện điều kiện kết nối của AP501U, không còn yêu cầu phải đăng ký bút BTP-131 trước.
- Bổ sung hướng dẫn thiết lập nút điều khiển từ xa khi kết nối AP501U lần đầu.
- Bổ sung thông báo hướng dẫn cấp quyền trợ năng cần thiết khi kết nối lại bút.
- Cải thiện để menu bút hiển thị chính xác theo trạng thái kết nối của bút.

## 02. Cải thiện Samsung Notes và Air Command

- Cải thiện hoạt động nút bấm của bút AP501U và BTP-131.
- Sửa lỗi trong Samsung Notes để tẩy của AP501U nhận diện chính xác vùng viết.
- Cải thiện để phân biệt thao tác nút bấm theo vị trí ngòi bút và trạng thái đang viết.
- Thay đổi để Air Command hiển thị ở bên phải ngòi bút.
- Áp dụng menu Air Command trong suốt.

### Thao tác nút bấm của bút

| Ngữ cảnh sử dụng | Thao tác nút bấm |
|---|---|
| Khi đang viết trong Samsung Notes | Tẩy |
| Khi đưa ngòi bút gần màn hình trong Samsung Notes | Thanh công cụ tròn |
| Khi dùng từ xa trong Samsung Notes | Menu bút từ xa |
| Khi đưa ngòi bút gần màn hình ở ứng dụng thông thường | Air Command |
| Khi dùng từ xa ở ứng dụng thông thường | Thao tác tùy chỉnh |

## 03. Cải thiện cài đặt bút và điều khiển từ xa

- Thay đổi giao diện màn hình cài đặt bút đồng bộ với thiết kế của Ứng dụng OTA.
- Loại bỏ các menu cài đặt S Pen không cần thiết.
- Cải thiện để có thể thiết lập thao tác bấm 1 lần·2 lần·3 lần của nút từ xa trong cùng một menu.
- Cải thiện cho phép tìm kiếm và chọn trực tiếp các ứng dụng ngoại lệ cho menu bút.
- Bổ sung tính năng chỉ hiển thị danh sách các ứng dụng ngoại lệ đã chọn.
- Khắc phục sự cố không hiển thị trạng thái sạc và thông báo ngắt kết nối khi kết nối hoặc kết nối lại bút.

## 04. Bổ sung cài đặt tần số quét màn hình

Bạn có thể thay đổi trực tiếp tần số quét màn hình trong mục Cài đặt thiết bị của Ứng dụng OTA.

| Cài đặt | Hoạt động |
|---|---|
| Tự động | Hệ thống tự động điều chỉnh tần số quét |
| Tối đa 120Hz | Thay đổi linh hoạt tối đa đến 120Hz |
| Tối đa 144Hz | Thay đổi linh hoạt tối đa đến 144Hz |
| Cố định 120Hz | Cố định ở 120Hz |
| Cố định 144Hz | Cố định ở 144Hz |

- Bổ sung menu cài đặt tần số quét nâng cao.
- Cải thiện quá trình chuyển đổi khi vào và thoát 144Hz sao cho đi qua mức 120Hz.
- Sau khi cập nhật, thiết bị sẽ không tự động chuyển sang 144Hz.

## 05. Tối ưu hóa hệ thống

- Giảm các tác vụ CPU phát sinh không cần thiết ở trạng thái chờ.
- Cải thiện các thao tác lặp lại không cần thiết trong quá trình xoay màn hình và xử lý chạm cảm ứng.

## 06. Cải thiện giao diện và tính năng Ứng dụng OTA

- Thiết kế lại màn hình chính và bố cục menu của Ứng dụng OTA.
- Cải thiện màn hình chọn thông báo và ghi chú bản vá.
- Thống nhất thiết kế cửa sổ chọn cho các mục như tần số quét, phiên bản đã cài đặt, chu kỳ tự động kiểm tra, cài đặt bút, v.v.
- Cải thiện hiển thị đa ngôn ngữ.
- Sửa lỗi hiển thị màn hình trắng hoặc không thể tiếp tục khi tải lại phiên bản mới nhất.
- Thay đổi để hiển thị lý do không thể cài đặt lại nếu phiên bản công khai thấp hơn phiên bản đang cài trên máy.
- Bổ sung tính năng Xác minh bản vá (trước đây chỉ có trong Báo lỗi) vào cả mục Cài đặt thiết bị.
- Cập nhật các hạng mục Xác minh bản vá cho phù hợp với R11.

## 07. Cải thiện Smart View

- Hợp nhất cài đặt tốc độ khung hình chia sẻ màn hình và thời gian chờ kết nối vào một menu duy nhất.
- Có thể chọn tốc độ khung hình chia sẻ màn hình là 30fps hoặc 60fps.
- Cải thiện cài đặt thời gian chờ kết nối sang chế độ Tự động hoặc 6~30 giây.

## 08. Cải thiện tính năng cập nhật kernel

- Áp dụng kho lưu trữ riêng cho việc cập nhật kernel.
- Tách biệt chức năng kiểm tra cập nhật kernel và đổi kernel.
- Thay đổi để mục cập nhật chỉ hiển thị phiên bản mới nhất của đúng loại kernel hiện đang sử dụng.
- Cải thiện để nhận diện bình thường ngay cả khi người dùng cài đặt thủ công kernel chính thức.
- Thay đổi cho phép cập nhật kernel trên cả thiết bị đã mở khóa bootloader nếu đáp ứng đủ điều kiện xác minh tính toàn vẹn.

## 09. Cải thiện Quản lý từ khóa đánh thức

- Thay đổi để hỗ trợ kernel Optimized v2.
- Cải thiện để ứng dụng Quản lý từ khóa đánh thức tự động được cài đặt sau khi cài kernel được hỗ trợ và khởi động lại.

## 10. Cập nhật kernel Optimized v2

Cung cấp kernel v2 được cải tiến từ kernel Optimized hiện có.

| Kernel cũ | Kernel mới |
|---|---|
| OneUI9-Optimized #18 | OneUI9-Optimized v2 #21 |
| OneUI9-KSU-Optimized #17 | OneUI9-KSU-Optimized v2 #22 |

### Các thay đổi chính

- Cải thiện khả năng nhận diện kết nối ban đầu của bàn phím pogo và bàn di chuột Spinel
- Khôi phục thông tin dung lượng điện tích còn lại của pin MM8013
- Duy trì các tính năng 144Hz và đồng bộ bút hiện có

**Chỉ cập nhật R11 sẽ không tự động thay đổi kernel hiện tại.**

Sau khi hoàn tất cập nhật R11, vui lòng khởi động lại thiết bị, mở khóa màn hình, đợi khoảng 2 phút rồi cập nhật trong menu dưới đây.

**Ứng dụng OTA → Cài đặt kernel → Kiểm tra cập nhật kernel**

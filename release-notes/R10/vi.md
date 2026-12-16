# 🔴 !!! VUI LÒNG ĐỌC KỸ !!! 🔴
## Hãy đọc kỹ các lưu ý trước khi cài đặt bản vá này.

# [R10 · Bản cập nhật One UI 9.0 cho TB371FC]

Bản cập nhật R10 bổ sung tính năng quản lý nhân hệ thống và đánh thức bằng giọng nói, tối ưu hóa hệ thống, cải thiện bút cảm ứng, làm mới ứng dụng OTA và khắc phục nhiều lỗi trên toàn hệ thống.

---

# 📢 Thông tin cần biết

## 1. Cập nhật nhân hệ thống

Từ bản cập nhật R10, bạn có thể đổi và cập nhật nhân trực tiếp trong ứng dụng OTA.

Bạn có thể tiếp tục dùng nhân hiện tại, nhưng **nên chuyển sang nhân tối ưu hóa để một số tính năng mới và các cải tiến tối ưu hóa hệ thống trong R10 hoạt động đúng cách.**

### Các loại nhân được hỗ trợ

| Tên nhân | Mô tả |
|---|---|
| OneUI9-Original | Nhân gốc |
| **OneUI9-Optimized** | Nhân gốc tối ưu hóa |
| OneUI9-KSU-Original | Nhân KernelSU Next |
| **OneUI9-KSU-Optimized** | Nhân KernelSU Next tối ưu hóa |

- Khuyên dùng cho thiết bị chưa root — **OneUI9-Optimized**
- Khuyên dùng cho thiết bị đã root — **OneUI9-KSU-Optimized**

### Cách cập nhật nhân

1. Khởi động lại thiết bị sau khi cập nhật R10 xong.
2. Mở khóa màn hình và chờ khoảng 2 phút.
3. Vào Ứng dụng OTA → Cài đặt nhân → Kiểm tra bản cập nhật nhân.
4. Chọn và cài đặt nhân tối ưu hóa mà bạn muốn dùng.
5. Khởi động lại thiết bị theo thông báo hoàn tất cài đặt.

Nếu đang dùng nhân gốc, bạn sẽ thấy thông báo hướng dẫn đổi nhân tự động hiện lên khi cập nhật lần đầu từ R9.3 lên R10.

### ⚠️ Lưu ý khi đổi nhân

- Bản cập nhật R10 không tự động thay đổi nhân hiện tại.
- Thời gian chờ để đổi nhân là **2 phút tính từ lần mở khóa màn hình đầu tiên sau khi khởi động lại**.
- Để chuyển từ nhân hiện tại sang nhân tối ưu hóa, hãy chọn `Kiểm tra bản cập nhật nhân`.
- Để chuyển sang loại nhân khác, hãy chọn `Đổi nhân`.
- Bản cập nhật ROM và bản cập nhật nhân được quản lý riêng.
- Bạn có thể đổi nhân mà không cần cài lại firmware bằng PC như trước.
- Không tắt nguồn hoặc buộc thiết bị khởi động lại trong khi cài đặt nhân.
- Sau khi cài đặt xong, bạn có thể quay lại nhân trước đó cho đến khi khởi động lại thiết bị.
- Nếu có thông báo không thể xác nhận cài đặt đã hoàn tất, đừng khởi động lại. Hãy làm theo hướng dẫn trên màn hình.

## 2. Đánh thức Bixby và Google bằng giọng nói

Từ bản cập nhật này, bạn có thể đánh thức Bixby và Google bằng giọng nói trên nhân tối ưu hóa.

**Tính năng này cũng dùng được trên nhân gốc tối ưu hóa mà không cần root.**

### Cách cài đặt đánh thức bằng giọng nói

Ứng dụng OTA → Cài đặt thiết bị → Bixby và phím nguồn → Quản lý từ đánh thức

- Hi Bixby
- OK Google
- Tắt đánh thức bằng giọng nói

Chọn từ đánh thức bạn muốn dùng, rồi làm theo hướng dẫn trên màn hình để đăng ký giọng nói.

### ⚠️ Lưu ý khi dùng tính năng đánh thức bằng giọng nói

- Để sử dụng tính năng này khi màn hình tắt, bạn cần đăng ký giọng nói một lần trong ứng dụng Quản lý từ đánh thức.
- Thao tác này tách biệt với việc đăng ký giọng nói trong Samsung Bixby.
- Bạn không cần đăng ký lại những từ đánh thức đã được đăng ký và đang hoạt động bình thường.
- Bạn có thể mở Bixby bằng phím nguồn mà không cần đăng ký từ đánh thức.
- Bạn chỉ có thể chọn đánh thức Bixby hoặc Google bằng giọng nói tại một thời điểm.
- Sau khi khởi động lại, hãy mở khóa màn hình một lần để tính năng đánh thức bằng giọng nói sẵn sàng hoạt động.
- Nhân KernelSU Next tối ưu hóa cần ứng dụng Quản lý từ đánh thức và mô-đun chuyên dụng. Các thành phần này được cài đặt tự động qua OTA. Tùy vào trạng thái cài đặt, bạn có thể cần khởi động lại thêm một lần.

### Đánh thức bằng giọng nói khi phát nội dung đa phương tiện

Theo mặc định, tính năng đánh thức bằng giọng nói sẽ tạm tắt khi đang phát nội dung đa phương tiện để tránh việc giọng nói trong nhạc hoặc video vô tình mở trợ lý.

Bạn có thể thay đổi tùy chọn này trong ứng dụng Quản lý từ đánh thức.

Nếu Bixby vẫn khởi chạy khi đang phát nội dung đa phương tiện, hãy tắt cả mục **“Đánh thức khi phát nội dung đa phương tiện”** trong cài đặt Samsung Bixby.

Tính năng Voice Match của Google cũng có thể hoạt động độc lập.

## 3. Trợ lý ảnh

Nếu một số tính năng chỉnh sửa như Xóa bằng AI không hoạt động sau khi cập nhật Trình chỉnh sửa ảnh, bạn có thể khôi phục phiên bản tương thích trong ứng dụng OTA.

**Ứng dụng OTA → Cài đặt thiết bị → Trợ lý ảnh Bixby**

Sau khi khôi phục, hãy tắt tính năng tự động cập nhật Trình chỉnh sửa ảnh trong Galaxy Store để tránh gặp lại vấn đề.

## 4. Lưu ý trước khi cập nhật

Bản cập nhật này có nhiều thay đổi trên toàn hệ thống.

- Sao lưu trước các dữ liệu quan trọng.
- Sạc đủ pin trước khi tiến hành.
- Không buộc thiết bị tắt nguồn trong khi cập nhật hoặc cài đặt nhân.

---

# 📝 Tóm tắt bản cập nhật

### Hệ thống và hiệu năng

- **Quản lý nhân** — đổi và cập nhật nhân trong ứng dụng OTA mà không cần PC.
- **Nhân tối ưu hóa** — hỗ trợ nhân tối ưu hóa dựa trên nhân gốc và KernelSU Next.
- **Tối ưu hóa hệ thống** — giảm các thao tác không cần thiết khi hệ thống và ứng dụng hoạt động.
- **Tối ưu hóa đồ họa** — giảm các phép tính lặp lại khi hiển thị nội dung trên màn hình.
- **Độ ổn định của hệ thống** — khắc phục một số lỗi tương thích với phần cứng riêng của Samsung.
- **Pin** — khắc phục lỗi hiển thị mức sử dụng pin theo ứng dụng và thời gian sử dụng màn hình.

### Giọng nói và màn hình khóa

- **Bixby** — khắc phục lỗi thiết lập ban đầu và lỗi khởi chạy, đồng thời hỗ trợ đánh thức bằng giọng nói.
- **Trợ lý Google** — có thể đánh thức Google bằng giọng nói ngay cả khi màn hình tắt.
- **Quản lý từ đánh thức** — có thể đăng ký giọng nói và điều chỉnh độ nhạy nhận dạng.
- **Phím nguồn** — có thể chọn thao tác khi nhấn giữ phím nguồn.
- **Nhận dạng khuôn mặt** — cải thiện độ ổn định khi đăng ký khuôn mặt và mở khóa.
- **Knox Matrix** — khắc phục tình trạng ứng dụng liên tục dừng khi thiết lập mật khẩu.

### Tính năng tiện ích và đa phương tiện

- **Bút cảm ứng** — cải thiện độ phản hồi khi viết, thao tác tẩy và điều khiển từ xa bằng nút bút.
- **Chỉ báo sạc bút** — sửa lỗi chỉ báo sạc đầy vẫn hiện sau khi tháo bút.
- **Dolby Atmos** — khắc phục lỗi áp dụng hiệu ứng âm thanh và chuyển cấu hình.
- **Loa** — cải thiện độ ổn định khi chuyển kênh loa trái và phải theo hướng màn hình.
- **Trợ lý ảnh** — có thể khôi phục một số tính năng chỉnh sửa như Xóa bằng AI.
- **Điểm phát sóng di động** — có thể chia sẻ mạng Wi-Fi mà máy tính bảng đang kết nối với thiết bị khác.
- **Chia sẻ kết nối** — cải thiện tính năng chia sẻ Internet qua USB và Bluetooth.

### Ứng dụng OTA

- **Giao diện mới** — thiết kế lại màn hình chính và menu cài đặt của ứng dụng OTA.
- **Cài đặt nhân** — thêm chức năng đổi nhân, cập nhật nhân và cài đặt trình quản lý KernelSU Next.
- **Xác minh bản vá** — có thể tự kiểm tra xem bản cập nhật đã được áp dụng đúng cách hay chưa.
- **Báo cáo lỗi** — khi gặp sự cố, bạn có thể ghi và đính kèm nhật ký chẩn đoán chi tiết hơn.
- **Hỗ trợ đa ngôn ngữ** — cải thiện bản dịch của ứng dụng OTA và các ứng dụng bổ trợ.

---

# 📋 Chi tiết bản cập nhật

## 01. Bổ sung tính năng quản lý nhân

- Thêm menu Cài đặt nhân vào màn hình chính của ứng dụng OTA.
- Hỗ trợ tổng cộng 4 loại nhân gồm nhân gốc, nhân gốc tối ưu hóa, nhân KernelSU Next và nhân KernelSU Next tối ưu hóa.
- Có thể đổi nhân qua ứng dụng OTA ngay cả khi đang dùng nhân gốc chưa root.
- Có thể kiểm tra loại nhân đang dùng và xem có bản cập nhật hay không.
- Khi kiểm tra cập nhật trên nhân cũ, ứng dụng sẽ hiển thị hai loại nhân tối ưu hóa tương thích.
- Khi đang dùng nhân tối ưu hóa, bạn có thể kiểm tra bản cập nhật mới nhất của cùng loại nhân.
- Tách riêng việc quản lý phiên bản và cập nhật ROM với nhân.
- Thêm bước kiểm tra khả năng tương thích với thiết bị và tính toàn vẹn của tệp cài đặt trước khi cài nhân.
- Thêm tùy chọn quay lại nhân trước đó sau khi cài đặt xong và trước khi khởi động lại.
- Tích hợp tệp cài đặt trình quản lý KernelSU Next vào ứng dụng OTA để có thể cài đặt mà không cần tải riêng.
- Khi không dùng nhân tối ưu hóa, màn hình chính sẽ hiển thị thông báo hướng dẫn.
- Các tính năng mà nhân hiện tại không hỗ trợ sẽ bị vô hiệu hóa. Khi chọn, bạn sẽ thấy thông báo giải thích.
- Thêm hộp thoại hướng dẫn và bộ đếm thời gian để bạn biết khi nào hệ thống sẵn sàng cho lần đổi nhân đầu tiên.

## 02. Tối ưu hóa hiệu năng hệ thống

- Tối ưu hóa khung hệ thống và các dịch vụ chính cho phần cứng TB371FC.
- Cải thiện cách tối ưu hóa mã thực thi của SystemUI và ứng dụng Cài đặt.
- Áp dụng chế độ biên dịch speed cho SystemUI và speed-profile cho ứng dụng Cài đặt.
- Sau khi khởi động lại, hệ thống tự kiểm tra trạng thái tối ưu hóa của ứng dụng và chỉ thực hiện tối ưu hóa khi cần.
- Cải thiện cách lưu trữ và sắp xếp các tệp thực thi của khung hệ thống để giảm các bước xử lý không cần thiết.
- Tối ưu hóa một số thao tác mà hệ thống thường xử lý lặp lại.

## 03. Cải thiện đồ họa và khả năng tương thích phần cứng

- Giảm các mục nhật ký không cần thiết khi vẽ các góc màn hình.
- Khắc phục tình trạng áp dụng lặp lại cùng một giá trị bộ lọc đồ họa.
- Loại bỏ một số mục nhật ký chẩn đoán và bước xử lý trùng lặp phát sinh mỗi lần vẽ lại màn hình.
- Khắc phục một số lỗi khi truy cập tính năng màn hình riêng của Samsung (mDNIe).
- Giảm các truy vấn lặp lại đến những tính năng phần cứng Samsung mà thiết bị không hỗ trợ.
- Cải thiện khả năng tương thích giữa dịch vụ quản lý hiệu năng Samsung (SSRM) và chức năng điều khiển hiệu năng phần cứng (HyPer).
- Khắc phục tình trạng gọi lặp lại các chức năng điều khiển hiệu năng không được hỗ trợ khi đóng ứng dụng.
- Giữ nguyên các chức năng điều khiển hiệu năng và quản lý nhiệt độ dựa trên Qualcomm.

## 04. Cải thiện Bixby

- Khắc phục các lỗi xảy ra trong quá trình thiết lập Bixby lần đầu.
- Khắc phục lỗi khi đăng ký giọng nói và hoàn tất thiết lập Bixby lần đầu.
- Cho phép sử dụng các menu liên quan đến Bixby trong Cài đặt Samsung.
- Có thể mở phần cài đặt thao tác nhấn giữ phím nguồn từ ứng dụng OTA.
- Thêm chức năng xem thao tác đang được gán cho phím nguồn.
- Khắc phục tình trạng Bixby mở ở chế độ toàn màn hình khi được đánh thức bằng giọng nói.
- Bixby mở trong một cửa sổ nhỏ khi được đánh thức bằng giọng nói.
- Khắc phục lỗi Bixby không nhận dạng đúng câu hỏi của người dùng sau khi được đánh thức.
- Có thể quản lý riêng cài đặt đánh thức bằng giọng nói và cài đặt mở bằng phím nguồn.

## 05. Hỗ trợ đánh thức Bixby và Google bằng giọng nói

- Hỗ trợ các từ đánh thức Hi Bixby và OK Google.
- Tùy vào mô hình giọng nói đã đăng ký, thiết bị cũng có thể nhận dạng Hey Google.
- Tính năng dùng được trên cả nhân gốc tối ưu hóa và nhân KernelSU Next tối ưu hóa.
- Ứng dụng Quản lý từ đánh thức và các thành phần cần thiết được cài đặt tự động tùy theo loại nhân được hỗ trợ.
- Trên nhân gốc tối ưu hóa, tính năng hoạt động mà không cần root hoặc mô-đun KernelSU.
- Cải thiện quá trình đánh thức bằng giọng nói khi màn hình tắt hoặc đang khóa.
- Sau khi dùng xong trợ lý giọng nói, thiết bị sẽ trở lại trạng thái chờ từ đánh thức.
- Giảm xung đột khi ứng dụng khác đang dùng micrô hoặc đang ghi âm.

## 06. Bổ sung và cải thiện tính năng quản lý từ đánh thức

- Trong ứng dụng Quản lý từ đánh thức, bạn có thể chọn Hi Bixby, OK Google hoặc tắt tính năng đánh thức bằng giọng nói.
- Thêm chức năng đăng ký giọng nói và điều chỉnh độ nhạy nhận dạng từ đánh thức.
- Cải thiện chức năng xem điểm nhận dạng giọng nói.
- Cửa sổ xem điểm nhận dạng giọng nói sẽ không tự động mở.
- Khi đăng ký từ đánh thức, bạn không còn phải kéo dài cách phát âm.
- Khi đăng ký Hi Bixby, ứng dụng ghi âm 3 lần trước và chỉ yêu cầu ghi thêm 2 lần nếu cần.
- Sửa lỗi hiển thị tiến độ đăng ký giọng nói và số lượt ghi âm đã hoàn tất.
- Khắc phục lỗi lưu dữ liệu sau khi đăng ký giọng nói xong.
- Mô hình giọng nói của Bixby và Google được mã hóa và lưu riêng trên thiết bị.
- Khi đổi từ đánh thức, mô hình giọng nói đã đăng ký cho từ còn lại vẫn được lưu.
- Thêm tùy chọn tắt đánh thức bằng giọng nói khi đang phát nội dung đa phương tiện.
- Khi nội dung phát xong hoặc được tạm dừng, thiết bị tự động trở lại trạng thái chờ từ đánh thức.
- Thêm lối tắt đến phần cài đặt đánh thức bằng giọng nói của Samsung Bixby.

## 07. Cải thiện nhận dạng khuôn mặt

- Áp dụng HAL V3 cho tính năng nhận dạng khuôn mặt.
- Cải thiện cách xử lý camera trước và màn hình xem trước khi đăng ký khuôn mặt.
- Khắc phục lỗi khi tải dữ liệu khuôn mặt đã đăng ký.
- Hệ thống phân biệt được trường hợp chưa đăng ký khuôn mặt với trường hợp không đọc được dữ liệu đăng ký.
- Khi bật lại màn hình, hệ thống kiểm tra lại cài đặt nhận dạng khuôn mặt và trạng thái đăng ký.
- Khắc phục lỗi thay đổi trong cài đặt sinh trắc học không được áp dụng đúng trên màn hình khóa.
- Cài đặt sinh trắc học được kiểm tra lại qua dịch vụ hệ thống (services.jar) mà không cần sửa trực tiếp SystemUI.
- Giữ nguyên dữ liệu khuôn mặt đã đăng ký và các tiêu chí xác thực hiện có.

## 08. Cải thiện hiển thị mức sử dụng pin

- Áp dụng bản vá pin V16.
- Khắc phục lỗi hiển thị mức sử dụng pin theo ứng dụng trong Chăm sóc thiết bị.
- Cải thiện cách ghi lại thời gian bật màn hình và thời gian thực tế sử dụng ứng dụng.
- Khắc phục lỗi mức sử dụng pin không được cập nhật đúng.
- Cải thiện cách xử lý dữ liệu để giữ đúng lịch sử sử dụng pin trong ngày.
- Khắc phục một số lỗi tương thích khi tải thông tin liên quan đến pin.

## 09. Cải thiện tính năng bút cảm ứng

- Cải thiện khả năng tương thích với bút AP501U và BTP-131.
- Bỏ chức năng tìm bút riêng và chuyển thao tác kết nối sang cài đặt Bluetooth của hệ thống.
- Khắc phục lỗi nhận thao tác nhấn nút trên bút AP501U.
- Có thể nhấn giữ nút bút để xóa nội dung viết tay trong Samsung Notes.
- Giảm độ trễ đầu vào khi nhấc nhẹ bút khỏi màn hình rồi tiếp tục viết.
- Giảm tình trạng nét viết xuất hiện chậm khi vẽ liên tiếp các nét ngắn trong Samsung Notes.
- Cải thiện độ ổn định của tính năng điều khiển từ xa bằng nút bút.

### Điều khiển từ xa bằng nút bút

| Thao tác với nút | Hành động mặc định |
|---|---|
| Nhấn 1 lần | Mở hoặc đóng menu bút |
| Nhấn 2 lần | Tạo ghi chú mới |
| Nhấn 3 lần | Mở danh sách ghi chú |

### Cải thiện lớp hiển thị của bút

- Sửa lỗi chỉ báo sạc đầy vẫn hiện sau khi tháo bút khỏi vùng sạc không dây ở mặt lưng.
- Sau khi tháo bút đã sạc đầy, trạng thái đang sử dụng được hiển thị chính xác.
- Cải thiện cách hiển thị trạng thái khi gắn lại bút hoặc tắt màn hình.
- Cải thiện độ ổn định của menu bút và chỉ báo trạng thái pin.

## 10. Cải thiện Dolby Atmos và âm thanh

- Cải thiện khả năng tương thích giữa Dolby Atmos và hệ thống âm thanh của thiết bị.
- Sửa một số lỗi xảy ra khi bật hoặc tắt Dolby Atmos.
- Khắc phục lỗi truyền giá trị cài đặt khi chuyển giữa các cấu hình Tự động, Video, Nhạc và Giọng nói.
- Sửa lỗi do các lệnh điều khiển âm thanh riêng của Samsung mà thiết bị không hỗ trợ.
- Cải thiện độ ổn định của dịch vụ chuyển kênh loa trái và phải khi xoay màn hình.
- Tự động kết nối lại khi mất kết nối với hệ thống âm thanh.
- Ngăn dịch vụ quản lý hiệu ứng âm thanh chạy trùng lặp.

## 11. Bổ sung tính năng quản lý Trợ lý ảnh

- Thêm menu quản lý Trợ lý ảnh vào phần Cài đặt thiết bị của ứng dụng OTA.
- Có thể kiểm tra phiên bản Trình chỉnh sửa ảnh đang cài đặt.
- Bổ sung cách xử lý khi một số tính năng chỉnh sửa như Xóa bằng AI không dùng được sau khi cập nhật Trình chỉnh sửa ảnh.
- Có thể khôi phục phiên bản Trình chỉnh sửa ảnh không tương thích (3.9.10.15) về phiên bản tương thích trước đó (3.9.10.8).
- Việc khôi phục bắt đầu sau khi người dùng đồng ý và hệ thống hoàn tất kiểm tra.
- Thêm hướng dẫn tắt tính năng tự động cập nhật Trình chỉnh sửa ảnh trong Galaxy Store.

## 12. Cải thiện điểm phát sóng di động và chia sẻ kết nối

### Điểm phát sóng di động

- Có thể sử dụng menu Điểm phát sóng di động trong Cài đặt Samsung.
- Có thể chia sẻ Internet từ mạng Wi-Fi mà máy tính bảng đang kết nối với điện thoại, máy tính bảng và PC khác.
- Có thể dùng điểm phát sóng di động mà vẫn giữ kết nối Wi-Fi hiện tại.
- Hỗ trợ chọn băng tần ưu tiên 2.4GHz hoặc 5GHz.
- Dịch vụ Wi-Fi của Samsung nhận dạng đúng thiết bị mạng không dây của TB371FC.
- Cải thiện độ ổn định khi kết nối và tắt điểm phát sóng.

### Chia sẻ kết nối qua USB

- Sửa lỗi chia sẻ kết nối qua USB tự tắt ngay sau khi bật.
- Cải thiện độ ổn định khi kết nối lần đầu và khi kết nối lại nhiều lần.
- Sau khi tắt chia sẻ kết nối qua USB, thiết bị trở lại trạng thái kết nối USB trước đó.

### Chia sẻ kết nối qua Bluetooth

- Cải thiện khả năng chia sẻ Internet với các thiết bị khác kết nối qua Bluetooth.
- Cải thiện cách xử lý quyền hệ thống và kết nối mạng cần thiết để chia sẻ kết nối qua Bluetooth.

## 13. Khắc phục lỗi màn hình khóa và Knox Matrix

- Khắc phục một số lỗi dịch vụ hệ thống khi thiết lập mã PIN, hình mở khóa hoặc mật khẩu.
- Khắc phục tình trạng Knox Matrix liên tục dừng sau khi thiết lập mật khẩu.
- Hạn chế tính năng đồng bộ dữ liệu xác minh mật khẩu của Samsung Fabric mà TB371FC không hỗ trợ.
- Giữ nguyên các chức năng khóa thiết bị, xác thực sinh trắc học và quản lý mật khẩu hiện có.

## 14. Thiết kế lại ứng dụng OTA

- Cải thiện giao diện và cách bố trí nút trên màn hình chính.
- Thống nhất kích thước và tỷ lệ các nút trên màn hình chính.
- Tách Cài đặt thiết bị và Cài đặt cập nhật thành hai menu riêng.
- Thiết kế lại trang Cài đặt thiết bị.
- Thêm menu Cài đặt nhân riêng trên màn hình chính.
- Thống nhất thiết kế các màn hình kiểm tra bản cập nhật nhân, đổi nhân, cài đặt, xác thực và chờ.
- Hộp thoại trong lần đổi nhân đầu tiên hiển thị cả thời gian chờ còn lại và hướng dẫn liên quan.
- Khắc phục lỗi hộp thoại vô tình đóng khi chạm bên ngoài.
- Đổi tên menu “Bixby và phím cạnh” thành “Bixby và phím nguồn”.
- Cải thiện khả năng sử dụng các menu cài đặt Smart View, bộ nhớ, Bixby và Trợ lý ảnh.
- Cải thiện vị trí cửa sổ bật lên và cách căn chỉnh menu ở chế độ màn hình ngang và dọc.
- Thêm thông báo cho các tính năng không tương thích với nhân hiện tại.

## 15. Cải thiện tính năng xác minh bản vá

- Có thể so sánh các tệp hệ thống đã cài đặt với các tệp chuẩn của bản cập nhật.
- Có thể kiểm tra xem bản vá đã được áp dụng đúng cách hay chưa.
- Hiển thị riêng các tệp bị thiếu và các tệp không khớp.
- Hiển thị loại nhân đang dùng và cho biết đó có phải nhân tối ưu hóa hay không.
- Có thể kiểm tra trạng thái cài đặt của ứng dụng Quản lý từ đánh thức và ứng dụng bút.
- Phân biệt trường hợp không kiểm tra được tệp với trường hợp tệp thực tế không khớp với bản vá.

## 16. Cải thiện báo cáo lỗi và thu thập nhật ký

- Khắc phục tình trạng thiếu một số nhật ký hệ thống trong khi chẩn đoán.
- Cải thiện cả ứng dụng OTA và trình thu thập nhật ký hệ thống.
- Có thể chọn ghi nhật ký đầy đủ hoặc ghi nhật ký tóm tắt.
- Nhật ký đầy đủ hiện bao gồm cả những mục nhật ký hệ thống trước đây chưa được phân loại.
- Cải thiện cách thu thập các mục nhật ký lặp lại và các mục có nội dung dài.
- Khi có nhiều yêu cầu chẩn đoán, hệ thống xử lý lần lượt.
- Có thể kiểm tra xem quá trình thu thập nhật ký có gặp lỗi hoặc bị gián đoạn hay không.
- Có thể xem lại, xóa hoặc đính kèm nhật ký đã ghi vào báo cáo lỗi.
- Cải thiện tính năng yêu cầu chẩn đoán từ xa và kiểm tra trạng thái bản vá.
- Cập nhật trình phân tích nhật ký chẩn đoán để phù hợp với cấu hình hệ thống và môi trường nhân mới nhất.

### Cách ghi nhật ký

Ứng dụng OTA → Báo cáo lỗi → Yêu cầu mới → Chẩn đoán thiết bị

Hãy bắt đầu ghi nhật ký trước khi sự cố xảy ra, sau đó tái hiện sự cố rồi dừng ghi.

- Có thể ghi nhật ký đầy đủ trong tối đa 3 phút, với tối đa 64MiB dữ liệu gốc.
- Phạm vi nhật ký có thể thu thập tùy thuộc vào quyền trên thiết bị.
- Nếu Android yêu cầu quyền truy cập nhật ký thiết bị, hãy cấp quyền truy cập một lần.
- Nhật ký đầy đủ có thể chứa thông tin cá nhân, vì vậy hãy kiểm tra nội dung trước khi đính kèm.

## 17. Cải thiện hỗ trợ đa ngôn ngữ

- Cải thiện hỗ trợ đa ngôn ngữ trong ứng dụng OTA.
- Bổ sung hỗ trợ đa ngôn ngữ cho ứng dụng Quản lý từ đánh thức và ứng dụng bút.
- Bổ sung bản dịch còn thiếu cho các menu và thông báo hướng dẫn.
- Cải thiện việc căn chỉnh nút và khắc phục tình trạng cắt chữ do độ dài văn bản khác nhau giữa các ngôn ngữ.
- Cải thiện vị trí nút ủng hộ và nút báo cáo lỗi trong giao diện tiếng Nga.

**Ngôn ngữ được hỗ trợ**

Tiếng Hàn / Tiếng Anh / Tiếng Nhật / Tiếng Trung giản thể / Tiếng Trung phồn thể / Tiếng Việt / Tiếng Nga

---

# 📌 Thông tin khác

Nếu gặp sự cố sau khi cập nhật, hãy dùng tính năng Báo cáo lỗi trong ứng dụng OTA để gửi phản hồi.

Hãy mô tả tình huống xảy ra sự cố, cách tái hiện và loại nhân đang dùng để chúng tôi dễ xác định nguyên nhân và khắc phục.

Cảm ơn tất cả mọi người đã luôn gửi phản hồi và tham gia thử nghiệm.

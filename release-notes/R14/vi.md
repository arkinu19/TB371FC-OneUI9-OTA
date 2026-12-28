# Vui lòng đọc kỹ trước khi cài đặt

- Bạn có thể cập nhật trực tiếp từ R13 v36 chính thức (ứng dụng 117) lên R14 v37 (ứng dụng 141). Khi cập nhật toàn bộ, các bản vá riêng lẻ đã cài sẽ bị gỡ bỏ. Các mục tích hợp dưới đây được áp dụng mặc định, vì vậy đừng cài lại bản vá dành cho R13.

- Mục ‘Cập nhật phần mềm’ trong Cài đặt đã đổi tên thành **Cài đặt thiết bị và cập nhật**. Bạn có thể tìm thấy mục này ngay dưới mục ‘Bảo hành và chăm sóc’.

- Nếu có thông báo yêu cầu khởi động lại do thiếu bản vá, **hãy mở khóa thiết bị trước khi khởi động lại thêm một lần, rồi mở khóa lại sau khi thiết bị khởi động xong.** Xem kết quả trong mục ‘Kiểm tra bản vá’. Đừng ép áp dụng bản vá nếu thiếu tệp hệ thống hoặc quá trình cài đặt bị gián đoạn.

### Lời nhắn gửi người dùng Việt Nam

Thiết bị này vẫn còn dùng tốt. Tôi đã bổ sung hỗ trợ nhiều ngôn ngữ, trong đó có tiếng Việt, vì mong muốn mọi người đều có thể sử dụng thiết bị một cách thuận tiện.

Hầu hết các bản ROM port One UI 9 dành cho thiết bị Lenovo, trong đó có bản ROM của tôi, đều do cộng đồng Hàn Quốc phát triển.

Trong một số cộng đồng, tôi đã thấy các bài viết giới thiệu dịch vụ cài đặt bản ROM của tôi có thu phí. Tôi không phản đối việc thu phí cài đặt. Tuy nhiên, tôi thấy tiếc vì các bài viết đó không kèm theo bất kỳ liên kết nào đến GitHub của tôi.

Bất kỳ ai cũng có thể tự cài đặt bản ROM của tôi chỉ với vài cú nhấp chuột. Khi giới thiệu bản ROM của tôi, mong các bạn vui lòng đính kèm cả hai liên kết GitHub dưới đây trong bài viết.

[Hướng dẫn cài đặt One UI 9 cho TB371FC](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/docs/README.vi.md)

[Hướng dẫn sử dụng công cụ TB371FC Flash](https://github.com/arkinu19/TB371FC-Flash/blob/main/docs/README.vi.md)

**Nếu đề nghị này không được thực hiện, tôi sẽ cân nhắc việc ngừng hỗ trợ tiếng Việt trong các bản cập nhật sau.**

## Màn hình, DeX và kết nối không dây

- Gỡ giới hạn 72fps áp dụng khi đóng ứng dụng ở 144Hz và điều chỉnh để hiển thị thanh trạng thái trước. Tốc độ khung hình thực tế tùy thuộc vào ứng dụng và trạng thái thiết bị.

- Thêm **DeX cổ điển** vào ‘Cài đặt thiết bị → Màn hình và ảnh’. Tính năng mặc định tắt và cho phép điều chỉnh riêng kích thước thanh tác vụ, biểu tượng ứng dụng và chữ.

- Sửa lỗi vẫn hiển thị “Đang chờ khởi động lại” sau khi thiết lập DeX trên màn hình ngoài hoặc DeX không dây rồi khởi động lại.

- Thêm nút gỡ bản cập nhật One UI Home trong trường hợp bản cập nhật cài riêng khiến DeX cổ điển không bật được. **Nếu tự gỡ, bố cục màn hình chính, thư mục, tiện ích và cài đặt sẽ bị đặt lại và không thể hoàn tác.** Việc này cũng có thể ảnh hưởng đến màn hình chính của người dùng khác và của Thư mục bảo mật, vì vậy hãy sao lưu trước. Bản cập nhật OTA không tự gỡ bản cập nhật One UI Home.

- Tích hợp Smart View 1.1 để cải thiện tính năng Màn hình thứ hai, cho phép máy tính bảng nhận hình ảnh từ thiết bị Galaxy và Windows PC.

## Bàn phím và bút

- Tích hợp Fn 1.0 cho bàn phím pogo. Điều chỉnh hoạt động của các phím bật hoặc tắt bàn di chuột, tìm kiếm bằng Finder và chuyển sang DeX.

- Ngăn một số bút Bluetooth bị nhận nhầm là bàn phím vật lý. Đã sửa lỗi Bàn phím Samsung không mở khi chạm bút vào ô nhập liệu. Bàn phím vẫn có thể biến mất trong giây lát khi kết nối lại bút. Khi thoát trình bảo vệ màn hình, hệ thống không còn áp dụng lại chế độ bút một cách không cần thiết.

- Khôi phục tính năng viết tay để bạn có thể dùng bút viết trực tiếp vào các ô nhập liệu được Bàn phím Samsung hỗ trợ. Bạn có thể cần tải thêm dữ liệu viết tay cho từng ngôn ngữ.

- Thêm mục ‘Nhập văn bản bằng bút’ vào ứng dụng bút. Bạn có thể sao chép văn bản viết tay, đổi bàn phím hoặc mở cài đặt.

- Sửa lỗi ứng dụng bút hiển thị nhầm là đang sạc không dây ở mặt lưng khi dùng Tab Pen Plus hoặc khi sạc qua USB. Đồng thời cải thiện hiển thị trạng thái khi đổi bút hoặc kết nối lại.

## Máy ảnh Samsung 1.1

- Sửa chế độ Chuyên nghiệp để ảnh chụp phản ánh các thiết lập cân bằng trắng thủ công (WB), ISO và bù phơi sáng (EV). Trong thử nghiệm chụp vật thể màu trắng, sắc xanh lam đã giảm.

- Sửa lỗi ứng dụng tự đóng khi chạm để lấy nét hoặc mở bộ lọc của máy ảnh sau, đồng thời sửa lỗi lưu ảnh theo tỷ lệ 16:9 và 1:1.

- Sửa lỗi không thể bắt đầu chụp ảnh toàn cảnh và cải thiện quá trình ghép nhiều khung hình thành một ảnh để lưu.

- Điều chỉnh cách xử lý khung hình ở tốc độ tự động và cố định để giảm độ trễ khi dừng quay Hyperlapse và hạn chế lỗi hình ảnh trong video đã lưu. Đã kiểm tra bằng video FHD không âm thanh quay bằng máy ảnh sau ở tốc độ tự động.

## Bixby Vision và giọng nói

- Sửa lỗi liên quan đến thu phóng khi chủ sở hữu thiết bị mở máy ảnh trong Bixby Vision gốc, đồng thời tích hợp bản vá 1.1 dùng mô hình nhận dạng của Galaxy Tab S7. Cải thiện tình trạng ứng dụng tự đóng khi khởi động tính năng nhận dạng vật thể hoặc chế độ văn bản theo thời gian thực. Đã xác minh tính năng phân tích vật thể theo thời gian thực và phát giọng nói tiếng Hàn. Độ chính xác khi nhận dạng vật thể và kết quả trích xuất văn bản chưa được xác minh.

- Nếu ứng dụng đọc bằng ngôn ngữ khác khi nhận diện màu hoặc khi dùng các tính năng tương tự, hãy tìm ‘Văn bản sang giọng nói’ trong Cài đặt, rồi tải giọng đọc mong muốn từ ‘Cài đặt Samsung TTS → Cài đặt dữ liệu giọng nói’. Gói giọng đọc tiếng Hàn không có trong bản cập nhật OTA và cũng có thể tải từ Galaxy Store.

## Trò chơi và sạc

- Tích hợp bản vá Vision và Hub 1.0 để sửa lỗi 101 trên màn hình đầu tiên của Gaming Hub. Nếu chưa có ứng dụng, hãy cài đặt từ Galaxy Store. Nếu trò chơi không xuất hiện trong danh sách, bạn có thể thêm thủ công qua ‘Trò chơi của tôi → Thư viện → Tùy chọn khác → Thêm trò chơi’.

- Tích hợp tính năng nhận diện trò chơi 1.0. Trình quản lý trò chơi Samsung nhận diện các ứng dụng được Android phân loại là trò chơi trên tài khoản của chủ sở hữu thiết bị. Khả năng hỗ trợ của máy chủ Samsung và việc Game Booster tự khởi chạy không được bảo đảm.

- Hệ thống có thể xử lý yêu cầu tạm dừng sạc từ Game Booster. Cách này yêu cầu công suất PD PPS đã thương lượng đạt ít nhất 25W và mức pin từ 20% trở lên. Chưa xác minh được quá trình sạc thực sự dừng khi dùng Game Booster.

- Thêm công tắc **Cài đặt thiết bị → Hiệu năng → Tạm dừng sạc khi chơi game** dành cho chủ sở hữu thiết bị. Công tắc mặc định tắt. Đã xác minh có thể dừng và tiếp tục sạc bằng công tắc này.

- Công tắc này yêu cầu bộ sạc PD PPS và mức pin từ 20% trở lên. Khi màn hình bật và một trò chơi đã được nhận diện đang hiển thị ở tiền cảnh, hệ thống sẽ dừng sạc pin. Khi rời trò chơi, ngắt nguồn hoặc sau 4 giờ, hệ thống sẽ hủy yêu cầu tạm dừng sạc của trò chơi. Tính năng bảo vệ pin vẫn hoạt động. Chưa xác minh được nguồn điện có bị ngắt ở cấp phần cứng hay không.

## USB và âm thanh

- Cải thiện tình trạng USB liên tục mất kết nối trong quá trình khởi động. Nếu chế độ USB mặc định là truyền tệp nhưng khi kết nối lại chỉ có tính năng gỡ lỗi USB được bật, hệ thống sẽ khôi phục chế độ truyền tệp sau khi mở khóa. Chế độ đã chọn thủ công được giữ nguyên.

- Tích hợp LDAC 1.1 và sửa lỗi tai nghe LDAC kết nối qua AAC hoặc phát tiếng nhiễu khi chuyển codec. Giảm số lần gửi lại yêu cầu không cần thiết nếu điều khiển bộ khuếch đại loa thất bại khi xoay màn hình.

## Ứng dụng Samsung

- Điều chỉnh khả năng tương thích của ứng dụng Samsung để xử lý vấn đề thiếu mục “Nhận dữ liệu” trong Smart Switch. Chưa xác minh việc hiển thị mục này và chuyển dữ liệu trên thiết bị thực.

- Áp dụng các bản sửa lỗi tương thích riêng cho tính năng AI của Samsung Internet và tính năng nhận dạng giọng nói tiếng Việt của Bixby.

- Sửa lỗi vị trí bàn phím quay số thay đổi hoặc phần hướng dẫn bị chồng lên nhau khi nhập hay xóa chữ số trong ứng dụng Điện thoại ở chế độ ngang.

- SmartThings và Trợ lý vẽ sử dụng cài đặt khu vực khi chưa có thông tin quốc gia. Nếu SmartThings đã đăng ký biến mất khỏi mục ‘Quản lý ứng dụng’ trong phần điều khiển thiết bị, danh sách sẽ được tải lại.

- Nếu Samsung Health tự đóng trong khi đếm bước chân, hãy kiểm tra quyền ‘Hoạt động thể chất’. Khi thiếu quyền, ứng dụng sẽ hướng dẫn chủ sở hữu thiết bị mở trang thông tin ứng dụng. Quyền này không được cấp tự động.

## Cập nhật và kiểm tra bản vá

- Thêm bản R13 chính thức vào danh sách các phiên bản có thể khôi phục. Tính năng buộc cài đặt lại hiện có cũng dùng được trên R14. Trình cài đặt R14 chặn các bản vá riêng lẻ thay thế tệp dùng ở giai đoạn đầu của quá trình khởi động hoặc chính sách SELinux.

- Khi khởi động, hệ thống kiểm tra chính sách và bộ nhớ đệm rồi áp dụng **SELinux Enforcing**. Nếu chính sách không áp dụng được hoặc quá trình khởi động không hoàn tất, thiết bị có thể khởi động ở chế độ Permissive trong quá trình khôi phục. Xem trạng thái hiện tại trong mục ‘Kiểm tra bản vá’.

- Danh sách kiểm tra bản vá trước đây có 27 mục và nay được bổ sung 34 mục. Các mục kiểm tra bao gồm trình quản lý trò chơi, sơ đồ phím, tệp liên quan đến tính năng nhận màn hình và máy ảnh, dịch vụ chạm để bật màn hình, mô hình nhận dạng, chính sách, trợ lý bút và ứng dụng quản lý từ đánh thức. Các giá trị thay thế theo từng thiết bị không được tính trùng. Mô-đun từ đánh thức chỉ được kiểm tra nếu đã cài đặt, nên tổng số mục thực tế có thể khác nhau.

- Với các bản vá riêng lẻ có nhật ký cài đặt, hệ thống cũng kiểm tra tệp theo ID và phiên bản. Tệp không đọc được sẽ không được tính là khớp. Bước này xác định tệp đã được áp dụng hay chưa. Việc thử nghiệm hoạt động của từng tính năng là bước riêng.

- Khi có bản vá đang chờ áp dụng và cần khởi động lại, biểu ngữ trong ứng dụng và hộp thoại xác nhận sẽ hiển thị hướng dẫn mở khóa bằng màu đỏ. Thông báo hệ thống cũng có dấu hiệu màu đỏ. Hướng dẫn này đã được kiểm tra trên thiết bị ảo.

## Khởi động và độ ổn định của hệ thống

- Sửa lỗi dịch vụ mạng không khởi chạy trong quá trình khởi động và lỗi quyền của mô-đun hệ thống gây khởi động lại thêm một lần không cần thiết. Dịch vụ xử lý video (VPP) cũng được khôi phục khi khởi động.

- Bộ nhớ đệm biên dịch ART dành cho R14 được xác minh trước khi sử dụng lại. Các tệp được kiểm tra song song. Hệ thống có thể biên dịch lại ở lần khởi động đầu tiên. Chưa xác minh được thời gian khởi động thực tế có giảm hay không.

- Hệ thống phối hợp với nhân V8 để thống kê lưu lượng mạng. Nếu thời gian tăng hiệu năng tạm thời khi nhập liệu được đặt ở 250ms, hệ thống sẽ điều chỉnh lên 480ms.

- Tích hợp chế độ siêu tiết kiệm pin 1.0, sửa lỗi hệ thống khởi động lại khi không đọc được danh sách ứng dụng. Trong trường hợp này, hệ thống bỏ qua một số giới hạn ứng dụng cần dùng đến danh sách.

## Cải thiện phản hồi cảm ứng và chuyển đổi tần số quét biến thiên

- Giảm tình trạng cảm ứng chập chờn trong chốc lát ở lần cuộn đầu tiên sau khi không thao tác trên màn hình một thời gian.

- Khi màn hình tích hợp chuyển từ chế độ chờ 30Hz lên 144Hz, hệ thống tự động chuyển qua 120Hz. Cơ chế này áp dụng khi tần số quét tối đa là 144Hz và mức tối thiểu được đặt dưới 120Hz. Hệ thống cũng chuẩn bị cho bước chuyển này khi màn hình chờ ở 60Hz.

- Để đồng bộ thao tác cảm ứng với quá trình chuyển đổi tần số quét, hệ thống xác nhận hai lần liên tiếp rằng màn hình thực sự đang ở 120Hz rồi mới gỡ giới hạn tạm thời. Sau đó, Android chọn tần số quét tối đa tới 144Hz. Thao tác chạm ngắn có thể kết thúc ở 120Hz.

- Giảm tình trạng khoảng thời gian giữa các lần báo cáo dữ liệu cảm ứng bị kéo dài ở thao tác kéo đầu tiên. Hệ thống không áp dụng giới hạn mới khi thao tác cuộn liên tục đã diễn ra ở 144Hz.

- Duy trì chế độ chờ ở 30Hz và tần số quét biến thiên tối đa 144Hz. Đã ghi nhận tần số quét tăng tạm thời khi màn hình đang chờ. Mức tiêu thụ điện chưa được so sánh.

- Duy trì cơ chế tự động chuyển sang 120Hz khi dùng bút và các cài đặt tần số quét do người dùng chọn. Cần kiểm tra thêm khả năng hoạt động lâu dài khi dùng kết hợp với bút.

- Android xử lý trực tiếp trong hệ thống nên không cần ứng dụng chạy ngầm riêng hay tập lệnh giám sát liên tục.

### Kết quả đo phản hồi cảm ứng trước và sau cải thiện

| Hạng mục đo | Trước cải thiện | Sau cải thiện |
| --- | --- | --- |
| Chính sách chuyển đổi tần số quét¹ | 30→144Hz | 30→120→144Hz |
| Khoảng cách lớn nhất giữa các lần báo cáo dữ liệu trong lần cuộn đầu tiên | 23.10ms | **8.56ms** |
| Trung vị của khoảng cách báo cáo lớn nhất ở mỗi lần cuộn đầu tiên¹ | 18.77ms | **8.39ms** |
| Số lần có khoảng ngắt trên 10ms trong thao tác đầu tiên | 6 trên 6 lần | **0 trên 6 lần** |
| Tần số quét màn hình tối đa | 144Hz | 144Hz |
| Tần số quét màn hình khi chờ | 30Hz | 30Hz |

### Kết quả đo khi cuộn bằng ngón tay sau cải thiện

| Thời gian không thao tác trên màn hình | Khoảng cách lớn nhất giữa các lần báo cáo dữ liệu cảm ứng |
| --- | --- |
| 10.11 giây | 8.39ms |
| 7.16 giây | 8.32ms |
| 7.87 giây | 8.42ms |
| 9.17 giây | 8.56ms |
| 9.89 giây | 8.37ms |
| 7.78 giây | 8.40ms |

- **Trung vị của khoảng cách báo cáo lớn nhất ở lần cuộn đầu tiên giảm khoảng 55%.¹**

- Trong 60 giây đo 12 thao tác cảm ứng bằng ngón tay, không có khoảng cách nào giữa các lần báo cáo vượt quá 10ms.

- Cả 3 lần thử cuộn tự động riêng đều xác nhận quá trình chuyển 30→120→144Hz và quay về chế độ chờ 30Hz.

- Trong thử nghiệm thực tế, người dùng không cảm thấy gián đoạn ở lần cuộn đầu tiên.

> ¹ Trên TB371FC, khoảng thời gian dài nhất giữa hai lần báo cáo dữ liệu cảm ứng được ghi lại ở mỗi lần cuộn đầu tiên, rồi so sánh trung vị của 6 lượt đo trước và sau cải thiện. Trước cải thiện, phép thử dùng nhân thử nghiệm chưa phát hành #97 và chưa rõ thời gian chờ của lượt đầu tiên. Sau cải thiện, phép thử dùng ứng dụng R14 bản 141 cùng nhân #93. Do nhân và thời lượng thao tác khác nhau, kết quả không thể dùng để so sánh trực tiếp với R13 chính thức hoặc đánh giá mức cải thiện riêng của nhân. Trong 6 lượt sau cải thiện, có 2 lượt ghi nhận đầy đủ quá trình 30→120→144Hz trước khi nhấc ngón tay. Ở 4 lượt còn lại, màn hình đã ở 120Hz ngay trước khi chạm. Ở lượt chờ 7.16 giây, tần số quét 144Hz được ghi nhận ngay sau khi nhấc ngón tay. Mức khoảng 55% không phải là tỷ lệ giảm của toàn bộ độ trễ cảm ứng. Kết quả có thể thay đổi theo môi trường đo và cách sử dụng.

## Ứng dụng cập nhật và chẩn đoán

- Thêm ghi chú bản vá nhân và lịch sử trước đó vào mục ‘Thông báo và ghi chú bản vá’. Bạn có thể mở liên kết web trong thông báo, lịch sử cập nhật và mục liên hệ.

- Cải thiện bản dịch hướng dẫn cài đặt nhân. Hướng dẫn khởi động lại và lịch sử cập nhật có bằng tiếng Hàn, tiếng Anh, tiếng Nhật, tiếng Trung giản thể và phồn thể, tiếng Việt và tiếng Nga.

- Trong phạm vi chẩn đoán đã được đồng ý, hệ thống phân biệt các lỗi liên quan đến USB và nguồn PD, màn hình ngoài, SSD và NTFS, bút, màn hình, âm thanh, nguồn điện và quá trình khởi động. Nhật ký nhân và ROM được bổ sung. Nếu hệ thống tiếp nhận sử dụng phiên bản cũ, dữ liệu sẽ được gửi lại theo định dạng cũ.

- Nhật ký lỗi của lần khởi động trước chỉ được đọc ở mức hạn chế khi người dùng yêu cầu nhật ký đầy đủ và không được gửi tự động.

## Cài đặt tùy chọn · Nhân V7 → V8 R22

- Tôi đã thử ghi dữ liệu lên phân vùng NTFS bằng thiết bị lưu trữ USB dùng bộ điều khiển SSD và ổ M.2 gắn ngoài mà tôi đang sử dụng. **Khi ghi dữ liệu lên các ổ đĩa gắn ngoài khác, bạn có thể bị mất dữ liệu.** Hãy sao lưu dữ liệu quan trọng trước. Hãy thử lưu một tệp không quan trọng, sau đó mở lại để kiểm tra. Chỉ sử dụng chức năng ghi khi đã xác nhận nội dung tệp vẫn nguyên vẹn.

- Bản V7 chính thức không root #64 được nối tiếp bằng **#93 không root**, còn bản KernelSU Next #65 được nối tiếp bằng **#94 KernelSU Next**. Cả hai bản đều có các thay đổi dưới đây. Trên nền R13 tương thích, thông báo ‘Hoàn tất cập nhật R14’ xuất hiện sau khi mở khóa sẽ đề xuất nhân phù hợp với trạng thái root hiện tại. Nếu bỏ qua cài đặt, thiết bị sẽ giữ nhân hiện tại.

- Để cài đặt, thiết bị phải có mức pin từ 35% trở lên (từ 15% khi đang sạc) và đủ dung lượng trống. Khi bạn nhập mã xác nhận, hệ thống sẽ kiểm tra lại khả năng tương thích của thiết bị trước khi cài đặt. Hãy kiểm tra xem nhân đã được áp dụng hay chưa sau khi khởi động lại. Nhân có thể vẫn còn sau khi chỉ khôi phục ROM, vì vậy hãy khôi phục riêng nhân trước đó nếu cần.

- V7 hiển thị phiên bản 4.19.157, nhưng mã nguồn tương đương 4.19.235. V8 đã tích hợp các bản sửa lỗi của Linux 4.19.325 và cập nhật số phiên bản hiển thị cho khớp. Các mô-đun nhân bên ngoài được bổ sung riêng có thể không tương thích.

- Giữ lại bản sửa lỗi trên V7 đối với tình trạng cảm ứng bị gián đoạn khi chuyển sang 144Hz. Bước chuyển qua 120Hz khi cuộn lần đầu nằm trong ROM R14. Khi bật màn hình, thiết bị hiển thị hình ảnh ngay mà không đợi cảm ứng sẵn sàng. Thao tác có thể phản hồi chậm trong chốc lát ngay sau khi màn hình bật. Đồng thời giảm lỗi giao tiếp của bộ điều khiển bàn phím khi thiết bị vào và thoát chế độ ngủ.

- Sửa lỗi khi One UI truy vấn số tệp đang sử dụng trên bộ nhớ F2FS. Cải thiện cách xử lý khi thiếu thông tin kênh Wi-Fi.

- Khi dùng cùng R14, thống kê thời gian xử lý GPU và lưu lượng mạng gửi, nhận theo từng ứng dụng được khôi phục. Đồng thời cải thiện thống kê sự kiện thiếu bộ nhớ, mức sử dụng bộ đệm chia sẻ (DMA-BUF) và thời gian của các tác vụ ngăn thiết bị chuyển sang chế độ ngủ.

- Mở rộng hỗ trợ BPF để giảm lỗi khởi tạo thu thập thống kê. Việc cấp phát trước giúp giảm cảnh báo cấp phát bộ nhớ nhưng làm tăng lượng bộ nhớ mà nhân dành riêng.

- Áp dụng FUSE BPF cho bộ nhớ dùng chung và giữ nguyên phạm vi truy cập thư mục của từng ứng dụng.

- V7 giới hạn tốc độ USB ở 5Gbps khi kết nối với PC. V8 cũng giới hạn tốc độ ở mức tối đa 5Gbps khi máy tính bảng làm máy chủ USB 3 để kết nối với thiết bị lưu trữ ngoài, qua đó giảm lỗi truyền dữ liệu và tình trạng kết nối lại nhiều lần từng xảy ra ở tốc độ 10Gbps.

- Cải thiện cách xử lý kết nối với bộ chia dùng đồng thời USB 3 và DisplayPort. Cải thiện nhận diện cảm ứng và quá trình thương lượng cấp nguồn PD trên một số màn hình USB-C dùng nguồn riêng. Ở lần kết nối đầu tiên, thiết bị cảm ứng có thể được đăng ký lại hoặc tín hiệu hình ảnh có thể gián đoạn trong chốc lát.

- Hỗ trợ UAS cho thiết bị lưu trữ USB. Một số thiết bị SanDisk CZ880 và RTL9210B-CG sử dụng chế độ BOT ở một số phiên bản để bảo đảm khả năng tương thích khi truyền dữ liệu. Đồng thời sửa lỗi cảnh báo xuất hiện khi tháo một thiết bị trong lúc có nhiều thiết bị lưu trữ đang kết nối.

- Trên nền R13 chính thức được hỗ trợ, V8 R22 tự chuẩn bị chức năng đọc và ghi NTFS cho ổ USB khi khởi động và hỗ trợ tên tệp UTF-8. Các nền khác giữ nguyên cách hoạt động. Không bổ sung khả năng ghi NTFS cho thẻ microSD.

- Ứng dụng cần quyền truy cập thư mục. Ổ đĩa chưa được ngắt kết nối đúng cách hoặc đang ở chế độ ngủ đông có thể bị hạn chế ghi. Một số hub có thể báo dung lượng bằng 0 hoặc làm gián đoạn truyền dữ liệu. Nên kết nối trực tiếp SSD và tháo an toàn.

- Trên bản thử nghiệm 141 trước đó, cả hai nhân đều đã khởi động ở chế độ SELinux Enforcing sau khi cập nhật R13 → R14. Với #93, một ứng dụng thông thường đã ghi, đọc lại và xóa tệp trên ổ NTFS thực trong cùng một lần kết nối. Chưa xác minh việc giữ dữ liệu sau khi kết nối lại và chưa thử tương tự trên #94.

## Phạm vi kiểm tra

- Chưa kiểm tra trên thiết bị thực các mục sau đây gồm Hỗ trợ vẽ, khôi phục danh sách SmartThings, chuyển chế độ siêu tiết kiệm pin, hiển thị trạng thái DeX, gỡ bản cập nhật One UI Home, phím Fn trên bàn phím pogo, chỉ báo sạc Tab Pen Plus và khôi phục truyền tệp USB. Đã thử nhận màn hình qua Smart View ở bản 1.0 và đối chiếu tệp tích hợp ở bản 1.1.

- Trên thiết bị thử nghiệm không root #93, đã quan sát thấy quá trình chuyển 30Hz → 120Hz → 144Hz khi cuộn bằng ngón tay. Bản sửa lỗi nhận nhầm bút Bluetooth là bàn phím vật lý đã được kiểm tra trên PC. Chưa xác minh khi kết nối lại bút thật.

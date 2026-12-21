Nếu không thể cập nhật do lỗi nhân hệ thống sau khi lên R11.3, hãy dùng [Flash V1.4.2](https://github.com/arkinu19/TB371FC-Flash) trên PC để cập nhật.

Cài đặt từ Cài đặt → Cập nhật phần mềm. Giữ nguyên nhân hiện tại. Với Flash, hãy dùng gói EDL riêng. [R12 EDL · Flash](https://github.com/arkinu19/TB371FC-OneUI9/releases/tag/oneui9-edl-r12)

## One UI 9.0 · R11.3 → R12 (v32)

- Bản 078 dùng lại kích thước biểu tượng trong Cài đặt nhanh và thông báo, bỏ nhãn thử nghiệm ở hai tùy chọn giảm mờ. Có 7 tùy chọn riêng, gồm tần số quét thích ứng tới 144Hz, ẩn mũi tên Wi-Fi và tối ưu danh sách ứng dụng. Tránh dùng đồng thời mô-đun LSPosed có cùng chức năng.
- Thêm tính năng nhấc máy để bật màn hình và tự chỉnh màu nếu có cảm biến RGB phù hợp. Sửa lỗi bàn phím ảo không hiện sau khi tháo bàn phím pogo. Trợ lý bút 1.46 hướng dẫn bật Trợ năng khi cần.
- Nhận diện khuôn mặt V4 giữ 5 mẫu gốc, học thêm tối đa 15 mẫu và hiển thị 100 lần xác thực gần nhất. Ngưỡng mở khóa từ 0,60 đến 0,90, mặc định 0,80. Hạ ngưỡng làm tăng nguy cơ nhận nhầm người.
- Chọn zRAM 4, 6, 8 hoặc 12GB và thuật toán nén, rồi khởi động lại. LZ4 cần nhân tương thích từ V4 và sẽ trở về LZO khi đổi phiên bản nhân. Cải thiện thống kê pin WQDB.
- OTA hiển thị phiên bản nhân và nền khởi động, cập nhật kết quả chẩn đoán ngay và chỉ cho chọn dòng tương thích. Sửa cảnh báo bận do USB và lỗi do lịch sử cũ sau EDL. Không thể khôi phục qua OTA về bản thấp hơn nền EDL gần nhất.
- Báo lỗi đính kèm toàn văn tin dài. Có thể gửi tệp thường tối đa 64MiB tới Discord, nhận tối đa 100MiB mỗi tệp và xem 20 tệp mới nhất. Có thể đính kèm tóm tắt lỗi khởi động trước. Nhật ký chi tiết cần duyệt riêng.

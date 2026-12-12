# AItalk — Quy định và nhật ký AI

## Quy định

Mọi AI hỗ trợ trong repo đọc tệp này trước khi làm việc. Sau mỗi thao tác đọc, tìm kiếm, chạy lệnh, sửa tệp hoặc làm việc với dịch vụ ngoài, ghi tóm tắt việc đã làm, kết quả thực tế, tệp liên quan và lỗi / việc còn lại vào nhật ký bên dưới. Nếu một lượt công cụ gồm nhiều thao tác, tóm tắt đủ các thao tác trong lượt đó. Cập nhật ngay trước thao tác kế tiếp và trước khi trả lời cuối cùng.

Việc tự cập nhật nhật ký không tạo thêm một mục mới. Không ghi mật khẩu, token hoặc dữ liệu nhạy cảm. Không bịa kết quả, số liệu hay trạng thái hoàn thành. Nếu không ghi được tệp, báo rõ cho người dùng.

## Xoay vòng

Giữ tối đa 10 mục mới nhất, mới nhất ở trên. Mỗi mục tối đa 5 dòng ngắn. Khi vượt 10 mục, gộp thông tin còn hữu ích của mục cũ nhất vào phần tóm lược tích lũy rồi xóa mục đó; không tạo tệp lưu trữ phụ. Tóm lược tích lũy tối đa 10 dòng, gộp nội dung trùng và bỏ chi tiết hết giá trị.

Mẫu mục: ngày giờ (GMT+7), AI; thao tác và mục tiêu; tệp liên quan; kết quả; việc còn lại / lỗi.

## Tóm lược tích lũy

- Chưa có mục xoay vòng.

## Nhật ký gần nhất

### 2026-12-12 | Codex | Xác minh API
- Task 62 có 25 frame 3D, đủ 5 lớp; job 77–81 đúng khúc, cùng người được giao.
- Cả năm job chưa có annotations; chunk dữ liệu job cuối tải thành công.
- Đã cập nhật Task/Job ID và link vào TEAM.md, báo cáo chung và năm báo cáo cá nhân.
- Kiểm tra git diff --check đạt, không có lỗi khoảng trắng.

### 2026-12-12 | Codex | Cấu hình job
- Dùng ORM CVAT trong transaction để cấu hình task mới 62: năm khúc theo TEAM.md, cùng tài khoản.
- Không thay đổi task Day25 hoặc tạo nhãn; chờ xác minh Job ID qua API.

### 2026-12-12 | Codex | Task đã tạo
- Restore hoàn tất, task mới ID 62 thuộc tài khoản được yêu cầu.
- Kiểm tra model Job trước khi cấu hình năm segment không đều; chưa thêm nhãn.

### 2026-12-12 | Codex | Theo dõi restore
- API đã nhận yêu cầu restore (202); kiểm tra trạng thái xử lý và cấu trúc Segment/Job.
- Đang chuẩn bị chia đúng 5 khoảng frame của TEAM.md.

### 2026-12-12 | Codex | Restore task
- Gửi backup gốc qua API restore bằng tài khoản được cung cấp; đang chờ kết quả.
- Không dùng mô hình tự gán nhãn; dữ liệu backup gốc giữ nguyên.

### 2026-12-12 | Codex | Kiểm tra cách chia job
- Importer mặc định suy ra segment_size cố định, không đáp ứng các khúc không đều trong đề.
- Đọc API restore để tạo task trước, sau đó cấu hình segment local đúng khoảng frame.

### 2026-12-12 | Codex | Đọc mã CVAT
- Tìm thấy importer tại /opt/cvat/cvat/apps/engine/backup.py; đọc logic job và khoảng frame.
- Không thay đổi task hiện có.

### 2026-12-12 | Codex | Đăng nhập
- Đăng nhập thành công; tài khoản có task Day25 số 61, không có Day26.
- Schema trả 200 nhưng không phải JSON; chưa tạo task.

### 2026-12-12 | Codex | Tìm importer
- Đã cập nhật nhật ký bằng UTF-8; đường dẫn engine/backup.py không tồn tại trong container.
- Tiếp tục tìm mã importer và đăng nhập API.

### 2026-12-12 | Codex | API hoạt động
- API xác nhận CVAT 2.74.1; đọc schema thất bại vì phản hồi không phải JSON.
- Lệnh cập nhật nhật ký trước bị lỗi mã hóa, đã sửa cách truyền UTF-8.

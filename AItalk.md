# AItalk — Quy định và nhật ký AI

## Quy định

Mọi AI hỗ trợ trong repo đọc tệp này trước khi làm việc. Sau mỗi thao tác đọc, tìm kiếm, chạy lệnh, sửa tệp hoặc làm việc với dịch vụ ngoài, ghi tóm tắt việc đã làm, kết quả thực tế, tệp liên quan và lỗi / việc còn lại vào nhật ký bên dưới. Nếu một lượt công cụ gồm nhiều thao tác, tóm tắt đủ các thao tác trong lượt đó. Cập nhật ngay trước thao tác kế tiếp và trước khi trả lời cuối cùng.

Việc tự cập nhật nhật ký không tạo thêm một mục mới. Không ghi mật khẩu, token hoặc dữ liệu nhạy cảm. Không bịa kết quả, số liệu hay trạng thái hoàn thành. Nếu không ghi được tệp, báo rõ cho người dùng.

Sau mỗi job / đầu việc AI hoàn tất, tự kiểm tra, commit và push thay đổi liên quan lên origin ở nhánh hiện tại theo ủy quyền của người dùng. Nếu lỗi thì ghi rõ và thông báo; không force-push. Các lệnh chỉ dùng để đồng bộ chính nhật ký không sinh mục nhật ký mới, tránh vòng lặp commit/push.

## Xoay vòng

Giữ tối đa 10 mục mới nhất, mới nhất ở trên. Mỗi mục tối đa 5 dòng ngắn. Khi vượt 10 mục, gộp thông tin còn hữu ích của mục cũ nhất vào phần tóm lược tích lũy rồi xóa mục đó; không tạo tệp lưu trữ phụ. Tóm lược tích lũy tối đa 10 dòng, gộp nội dung trùng và bỏ chi tiết hết giá trị.

Mẫu mục: ngày giờ (GMT+7), AI; thao tác và mục tiêu; tệp liên quan; kết quả; việc còn lại / lỗi.

## Tóm lược tích lũy

- Đã tạo mẫu báo cáo, phân công và task CVAT 62 với job 77–81.
- Đã sao lưu và sửa 72 byte lỗi cuối AOF Redis để khôi phục CVAT.

## Nhật ký gần nhất

### 2026-12-12 | Codex | Tự động push sau đầu việc
- Đã đọc quy định và kiểm tra Git: origin là repo nhóm, nhánh main.
- Thêm ủy quyền tự commit/push sau mỗi đầu việc vào AGENTS.md và AItalk.md.
- git diff --check đạt; thay đổi gồm quy định và nhật ký, đang commit/push origin/main.

### 2026-12-12 | Codex | Kiểm tra số frame LiDAR
- API Job 77 xác nhận 4 frame 0–3, bốn tệp PCD khác tên, mỗi frame có một ảnh liên quan.
- Task 62 đủ 25 frame, không có deleted_frames; đối chiếu phím chuyển frame trong HUONG_DAN.md.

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

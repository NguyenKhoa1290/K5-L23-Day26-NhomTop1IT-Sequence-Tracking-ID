# AItalk — Quy định và nhật ký AI

## Quy định

Mọi AI hỗ trợ trong repo đọc tệp này trước khi làm việc. Sau mỗi thao tác đọc, tìm kiếm, chạy lệnh, sửa tệp hoặc làm việc với dịch vụ ngoài, ghi tóm tắt việc đã làm, kết quả thực tế, tệp liên quan và lỗi / việc còn lại vào nhật ký bên dưới. Nếu một lượt công cụ gồm nhiều thao tác, tóm tắt đủ các thao tác trong lượt đó. Cập nhật ngay trước thao tác kế tiếp và trước khi trả lời cuối cùng.

Việc tự cập nhật nhật ký không tạo thêm một mục mới. Không ghi mật khẩu, token hoặc dữ liệu nhạy cảm. Không bịa kết quả, số liệu hay trạng thái hoàn thành. Nếu không ghi được tệp, báo rõ cho người dùng.

Sau mỗi job / đầu việc AI hoàn tất, tự kiểm tra, commit và push thay đổi liên quan lên origin ở nhánh hiện tại theo ủy quyền của người dùng. Nếu lỗi thì ghi rõ và thông báo; không force-push. Các lệnh chỉ dùng để đồng bộ chính nhật ký không sinh mục nhật ký mới, tránh vòng lặp commit/push.

## Xoay vòng

Giữ tối đa 10 mục mới nhất, mới nhất ở trên. Mỗi mục tối đa 5 dòng ngắn. Khi vượt 10 mục, gộp thông tin còn hữu ích của mục cũ nhất vào phần tóm lược tích lũy rồi xóa mục đó; không tạo tệp lưu trữ phụ. Tóm lược tích lũy tối đa 10 dòng, gộp nội dung trùng và bỏ chi tiết hết giá trị.

Mẫu mục: ngày giờ (GMT+7), AI; thao tác và mục tiêu; tệp liên quan; kết quả; việc còn lại / lỗi.

## Tóm lược tích lũy

- Theo nhật ký origin: đã tạo mẫu báo cáo, phân công và task CVAT 62 với job 77–81.
- Task 62: 25 frame 3D, 5 lớp; job 77–81 chia đúng khúc TEAM.md (qua ORM), cùng tài khoản; đã xác minh API.
- Theo nhật ký origin: đã sao lưu và sửa 72 byte lỗi cuối AOF Redis để khôi phục CVAT.
- Theo nhật ký origin: đã kiểm tra importer, chia segment, đăng nhập và gửi restore (202); không dùng mô hình gán nhãn.
- CVAT local chạy 2.74.1 (không phải 2.81.0 như đề); API schema không trả JSON.
- AGENTS.md/AItalk.md có ủy quyền AI tự commit/push sau đầu việc (c1d7245); người dùng có thể yêu cầu tự làm.
- Phase 1 dùng Cuboid Shape, gid để trống; Phase 2 gộp Track, vật một frame giữ Shape và điền gid.
- Đã đọc đề, guideline, quy trình và công cụ; Bùi Văn Thắng phụ trách frame 11–16, QC phần Toàn.

## Nhật ký gần nhất

### 2026-12-12 10:51 (GMT+7) | Codex | Xác minh tiến độ trên CVAT qua trình duyệt
- Mở địa chỉ người dùng cung cấp bằng skill computer-use; chỉ đọc giao diện, không tạo/sửa/xóa hoặc xuất nhãn.
- Job 80: Overview xác nhận frame 11–16, 6 frame, tổng Cuboids 0; frame 11 hiển thị Items 0.
- Job 81: frame 16 hiển thị Items 53 và CUBOID SHAPE; không quy toàn bộ số này cho Thắng hoặc xác nhận chất lượng.
- Đã giữ mở Job 80; cập nhật TEAM.md bằng kết quả quan sát, tiếp theo kiểm tra diff và đồng bộ nhật ký/tài liệu.

### 2026-12-12 10:50 (GMT+7) | Codex | Tiếp nhận địa chỉ CVAT từ người dùng
- Đã cập nhật TEAM.md theo JSON và lời tự báo gán nhầm Job 81/frame 16; rà diff TEAM.md/AItalk.md đạt.
- Người dùng cung cấp URL devtunnels của Task 62/Job 80, bổ sung cách truy cập thay cho localhost.
- Chưa commit phần tiến độ vì đang tiếp tục xác minh bằng địa chỉ mới; không đổi dữ liệu nhãn.
- Việc còn lại: đọc skill computer-use và kiểm tra Job 80 qua trình duyệt.

### 2026-12-12 10:49 (GMT+7) | Codex | Ghi nhận tiến độ người dùng tự báo
- Người dùng xác nhận vừa gán nhầm frame 16 trong Job 81; Job được phân công cho Thắng là 80 (frame 11–16).
- Đã thêm bảng tiến độ theo JSON và sửa câu trạng thái CVAT cũ trong TEAM.md; diff kiểm tra đạt.
- Cập nhật thêm thông tin tự báo, phân biệt với hiện vật đã xuất; chưa xác minh nhãn đã lưu trên CVAT.
- Không di chuyển, xóa hoặc sửa nhãn Job 81; khuyến nghị phối hợp Toàn và tiếp tục đúng Job 80.

### 2026-12-12 10:49 (GMT+7) | Codex | Xác minh hiện vật và giới hạn truy cập
- Đếm JSON P1 của Hùng: 63 Shape, 0 Track, frame 3–7; SHA256 bản làm việc và goc/ trùng nhau; commit 3778a4e.
- Đọc ba sổ: chỉ có tiêu đề, chưa có dòng ghi nhận; chưa có JSON của Thắng hoặc sản phẩm P2.
- Docker daemon không kết nối được; localhost:8080 từ chối kết nối, chưa xác minh tiến độ CVAT hiện tại.
- Đã hỏi người dùng tiến độ Job 80; cập nhật TEAM.md chỉ theo hiện vật repo, không tự viết kết quả báo cáo cá nhân.

### 2026-12-12 10:48 (GMT+7) | Codex | Kiểm tra tiến độ hiện tại
- Đọc quy định, TEAM.md, báo cáo Thắng/nhóm; kiểm tra Git và liệt kê hiện vật nộp bài.
- Kết quả: main sạch; đã có P1 2.json và goc/2.json của Hùng, ba sổ đã có ở gốc; chưa có JSON của Thắng.
- Nhật ký và TEAM.md chứa trạng thái CVAT cũ; cần xác minh trước khi cập nhật, không coi tệp đã xuất là đã kiểm chéo.
- Việc còn lại: thống kê JSON, kiểm tra khả năng truy cập CVAT và cập nhật trạng thái có minh chứng.

### 2026-12-12 10:08 (GMT+7) | Codex | Tra cứu hướng trục cuboid
- Đọc AItalk.md, AGENTS.md, GUIDELINE.md, data/NOTICE.md và kiểm tra trạng thái Git sạch.
- Tra cứu tài liệu chính thức CVAT: X đỏ/dài, Y xanh lá/rộng, Z xanh dương/cao; có tùy chọn hiển thị hướng cuboid.
- NOTICE xác nhận dữ liệu đã chuyển sang hệ cố định; không suy ra hướng trục cảnh chỉ từ quy ước KITTI thô.
- Chỉ hướng dẫn thao tác xem trục và quy tắc hướng khối, không quyết định hoặc sửa nhãn; tiếp theo đồng bộ chính nhật ký.

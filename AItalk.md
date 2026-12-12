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

### 2026-12-12 | Claude | Gộp xung đột AItalk khi rebase
- Rebase commit P1 của Hùng lên origin/main bị xung đột AItalk.md; gộp hai phía, giữ 10 mục mới nhất.
- Mục cũ (Codex: tự push, kiểm tra frame, xác minh API, cấu hình job, restore, chẩn đoán pull) gộp vào tóm lược.
- Không sửa nop_bai; Hùng tự chạy git add / rebase --continue / push.

### 2026-12-12 | Claude | Cung cấp lệnh git
- Đưa lệnh add/commit/push cho nop_bai/p1/2.json, goc/2.json và AItalk.md; Hùng tự chạy, AI không commit.

### 2026-12-12 | Claude | Đặt bài P1 của Hùng
- Backup D:/p1_hung là danh sách 5 job; ghep.py/kiem_tra.py chỉ đọc phần tử đầu (job 77).
- Trích nguyên phần job 78 (63 khối, frame 3–7) vào nop_bai/p1/2.json và goc/2.json, hai bản giống hệt.
- kiem_tra phase 1: không lỗi với 2.json; còn thiếu QUYET_DINH.md, 1/3/4/5.json, nhom.json. Chưa commit.
- Cần báo nhóm: mỗi người phải trích đúng job của mình; ped ở (20.5,-9.2) thiếu frame 4 và 7.

### 2026-12-12 | Claude | Lỗi tải backup qua devtunnel
- Hùng đã export backup task 62 (Finished) nhưng không tải được qua devtunnel; chưa rõ thông báo lỗi.
- Đề xuất: kiểm tra link tải, nhờ máy chạy CVAT tải qua localhost; lỗi import job 45 là việc cũ, không liên quan.

### 2026-12-12 | Claude | Hướng dẫn xuất bài P1
- Hùng báo đã gán xong job 78; đọc tools/ghep.py: lọc khối theo khúc frame nên backup task chung dùng được.
- Hướng dẫn: backup task 62, lấy annotations.json vào nop_bai/p1/2.json + goc/2.json, rồi kiểm chéo job 79.
- Chưa xác minh trên CVAT; chưa có tệp JSON trong repo.

### 2026-12-12 | Claude | Giải thích guideline gán nhãn
- Đọc GUIDELINE.md, PHOI_HOP.md; tóm tắt quy tắc gán nhãn cho Hùng (job 78, frame 3–7).
- Ghi nhận CVAT nhóm truy cập qua devtunnel, tài khoản nguyenkhoa; không sửa tệp nào khác.

### 2026-12-12 | Claude | Tư vấn bước tiếp theo
- Đọc AItalk, RULES, HUONG_DAN, CHECKPOINTS, TEAM, báo cáo cá nhân Hùng; không sửa tệp khác.
- Hiện trạng: task 62 / job 78 (frame 3–7) còn trống; chưa chép 3 sổ từ mau/ ra gốc; nop_bai trống.
- Việc còn lại: hiệu chỉnh frame 0/12, gán cuboid job 78, xuất 2.json + goc/2.json.

### 2026-12-12 10:08 (GMT+7) | Codex | Tra cứu hướng trục cuboid
- Đọc AItalk.md, AGENTS.md, GUIDELINE.md, data/NOTICE.md và kiểm tra trạng thái Git sạch.
- Tra cứu tài liệu chính thức CVAT: X đỏ/dài, Y xanh lá/rộng, Z xanh dương/cao; có tùy chọn hiển thị hướng cuboid.
- NOTICE xác nhận dữ liệu đã chuyển sang hệ cố định; không suy ra hướng trục cảnh chỉ từ quy ước KITTI thô.
- Chỉ hướng dẫn thao tác xem trục và quy tắc hướng khối, không quyết định hoặc sửa nhãn; tiếp theo đồng bộ chính nhật ký.

### 2026-12-12 10:04 (GMT+7) | Codex | Đồng bộ Git và gộp nhật ký
- Pull --rebase --autostash đã fast-forward main từ 86440ef lên f425879; khôi phục autostash xung đột riêng AItalk.md.
- Đọc AGENTS.md mới: yêu cầu tự commit/push sau đầu việc; kiểm tra index, stash và hai phiên bản nhật ký.
- Gộp nội dung hai phía, giữ 10 mục gần nhất và tóm lược mục cũ; stash vẫn giữ bản đầy đủ để dự phòng.
- Đã rà staged diff và git diff --cached --check đạt; chỉ AItalk.md thay đổi, không còn xung đột; tiếp theo đồng bộ chính nhật ký theo ngoại lệ tránh vòng lặp.

### 2026-12-12 10:03 (GMT+7) | Codex | Chuẩn bị đồng bộ Git
- Đọc skill git-workflow để áp dụng quy tắc rà diff, stage đúng phạm vi và commit tiếng Anh.
- Phạm vi đã xác minh chỉ là AItalk.md; sẽ dùng autostash khi pull để bảo toàn thay đổi.
- Dự kiến lưu nhật ký bằng commit cục bộ, không push lên remote.
- Việc còn lại: thực hiện pull và kiểm tra kết quả trước khi chốt nhật ký.

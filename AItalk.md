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
- Theo nhật ký origin: đã sao lưu và sửa 72 byte lỗi cuối AOF Redis để khôi phục CVAT.
- Theo nhật ký origin: đã kiểm tra importer, chia segment, đăng nhập và gửi restore (202); không dùng mô hình gán nhãn.
- Rà soát cục bộ trước pull: nop_bai/ chỉ có .gitkeep, báo cáo chưa điền kết quả, ba sổ mới có trong mau/; chưa kiểm tra CVAT/LMS.
- Đã đọc đề, guideline, quy trình và công cụ; xác định Bùi Văn Thắng phụ trách frame 11–16, QC phần Toàn, phối hợp Lượng/Toàn.
- Các mẫu tài liệu đã tạo từ lượt trước; thông tin chuẩn bị và rà soát cũ được gộp để giữ tối đa 10 mục.

## Nhật ký gần nhất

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

### 2026-12-12 10:03 (GMT+7) | Codex | Chẩn đoán lỗi git pull
- Đọc lại hướng dẫn; kiểm tra working tree, index, stash, cấu hình pull và remote.
- Kết quả: chỉ AItalk.md có thay đổi staged và unstaged; pull.rebase=true; không có stash.
- Nguyên nhân: nhật ký AI chưa được lưu vào commit khiến Git từ chối pull với rebase.
- Việc còn lại: bảo toàn nhật ký và đồng bộ nhánh, không đụng dữ liệu gán nhãn.

### 2026-12-12 10:01 (GMT+7) | Codex | Tra cứu Shape/Track và lộ trình cá nhân
- Đọc lại quy tắc AI, hướng dẫn CVAT, phân công, quy trình phối hợp và mẫu báo cáo Bùi Văn Thắng.
- Xác nhận Phase 1 dùng Cuboid Shape, gid để trống; Phase 2 gộp thành Track, vật một frame giữ Shape và điền gid.
- Tổng hợp lộ trình dự kiến cho frame 11–16, QC phần Toàn, nhận bàn giao từ Lượng và bàn giao cho Toàn.
- Đây là hướng dẫn thao tác và kế hoạch, chưa phải kết quả; chỉ cập nhật AItalk.md, không sửa nhãn hoặc báo cáo.

### 2026-12-12 | Codex | Tự động push sau đầu việc
- Đã đọc quy định và kiểm tra Git: origin là repo nhóm, nhánh main.
- Thêm ủy quyền tự commit/push sau mỗi đầu việc vào AGENTS.md và AItalk.md.
- git diff --check đạt; commit c1d7245 đã push thành công lên origin/main.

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

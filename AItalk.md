# AItalk — Quy định và nhật ký AI

## Quy định

Mọi AI hỗ trợ trong repo đọc tệp này trước khi làm việc. Sau mỗi thao tác đọc, tìm kiếm, chạy lệnh, sửa tệp hoặc làm việc với dịch vụ ngoài, ghi tóm tắt việc đã làm, kết quả thực tế, tệp liên quan và lỗi / việc còn lại vào nhật ký bên dưới. Nếu một lượt công cụ gồm nhiều thao tác, tóm tắt đủ các thao tác trong lượt đó. Cập nhật ngay trước thao tác kế tiếp và trước khi trả lời cuối cùng.

Việc tự cập nhật nhật ký không tạo thêm một mục mới. Không ghi mật khẩu, token hoặc dữ liệu nhạy cảm. Không bịa kết quả, số liệu hay trạng thái hoàn thành. Nếu không ghi được tệp, báo rõ cho người dùng.

Sau mỗi job / đầu việc AI hoàn tất, tự kiểm tra, commit và push thay đổi liên quan lên origin ở nhánh hiện tại theo ủy quyền của người dùng. Nếu lỗi thì ghi rõ và thông báo; không force-push. Các lệnh chỉ dùng để đồng bộ chính nhật ký không sinh mục nhật ký mới, tránh vòng lặp commit/push.

## Xoay vòng

Giữ tối đa 10 mục mới nhất, mới nhất ở trên. Mỗi mục tối đa 5 dòng ngắn. Khi vượt 10 mục, gộp thông tin còn hữu ích của mục cũ nhất vào phần tóm lược tích lũy rồi xóa mục đó; không tạo tệp lưu trữ phụ. Tóm lược tích lũy tối đa 10 dòng, gộp nội dung trùng và bỏ chi tiết hết giá trị.

Mẫu mục: ngày giờ (GMT+7), AI; thao tác và mục tiêu; tệp liên quan; kết quả; việc còn lại / lỗi.

## Tóm lược tích lũy

- Theo nhật ký origin: đã tạo mẫu báo cáo, phân công và Task 62 (25 frame 3D, 5 lớp; job 77–81 chia đúng khúc TEAM.md, đã xác minh API).
- Theo nhật ký origin: đã sao lưu và sửa 72 byte lỗi cuối AOF Redis để khôi phục CVAT.
- Theo nhật ký origin: đã kiểm tra importer, chia segment, đăng nhập và gửi restore (202); không dùng mô hình gán nhãn.
- CVAT local chạy 2.74.1 (không phải 2.81.0 như đề); API schema không trả JSON.
- AGENTS.md/AItalk.md có ủy quyền AI tự commit/push sau đầu việc (c1d7245); người dùng có thể yêu cầu tự làm.
- Phase 1 dùng Cuboid Shape, gid để trống; Phase 2 gộp Track, vật một frame giữ Shape và điền gid.
- Đã đọc đề, guideline, quy trình và công cụ; Bùi Văn Thắng phụ trách frame 11–16, QC phần Toàn; backup gốc gồm 25 PCD binary (trục X trước/Y trái/Z lên).
- Job 78 của Hùng đã xuất `nop_bai/p1/goc/2.json` (63 Shape, `3778a4e`) và `nop_bai/p1/2.json` (69 Shape, `bb1b32d`); backup task chung gồm 5 job nên cần tách từng job thành list 1 phần tử cho `ghep.py`.
- Job 80 hiện đã xuất 50 Shape vào 4.json/goc/4.json (trùng hash); Job 77 xuất 56 Shape vào 1.json/goc/1.json (15cd7f0); chưa chốt Phase 1 nhóm.
- PCD `d26_nhom_backup.zip` dùng tọa độ thế giới (`x_ego` tiến từ `-3,1 m` f0 lên `+16,9 m` f24), khoảng cách 40 m phải tính từ `(x_ego, y_ego)`.

## Nhật ký gần nhất

### 2026-12-12 12:16 (GMT+7) | Antigravity | Kiểm tra tiến độ toàn nhóm trên Git và CVAT
- Fetch `origin/main` (`7ebfa96`), đếm Shape/Track thực tế trong `nop_bai/p1/`, chạy `tools/kiem_tra.py --phase 1 --so-nguoi 5` và đọc chỉ đọc API CVAT 5 job (`77–81`) cùng danh sách Task.
- Tệp liên quan: `nop_bai/p1/{1,2,4}.json`, `nop_bai/p1/goc/{1,2,4}.json`, `KIEM_CHEO.md`, `QUYET_DINH.md`, `SO_ID.csv`, `AItalk.md`.
- Kết quả: Repo có `1/2/4.json` + bản gốc (thiếu `3/5.json`, gốc tương ứng và `nhom.json`, 5 lỗi); CVAT mới có Task 62 (chưa có P2): Job 77 `56`, Job 78 `84`, Job 79 `63` (`12:09`), Job 80 `50`, Job 81 vừa cập nhật `12:14` còn `77` Shape (`8/10/11/8/8/9/8/8/7`).
- Việc còn lại: Chờ Lượng và Toàn xuất `3.json`, `5.json` + bản gốc, Lượng kiểm chéo phần Thắng, xử lý các điểm lệch frame gối và chốt Phase 1 trước khi sang P2.

### 2026-12-12 12:12 (GMT+7) | Antigravity | Kiểm chéo chính thức Job 81 (`12:03`) và đối chiếu frame gối 11, 16 (Thắng - QC)
- Đồng bộ `main` qua rebase lên `d9f7a1c`; đọc chỉ đọc CVAT trực tiếp Job 81 (`12:03`, 80 Shape/0 Track) và Job 79 (`11:55`, 63 Shape/0 Track), đối chiếu PCD gốc + ảnh camera f11, f16–24 và `QUYET_DINH.md #3/#4`.
- Tệp liên quan: `KIEM_CHEO.md`, `AItalk.md`, `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json` (giữ nguyên SHA256, không sửa nhãn hay bản gốc).
- Kết quả: Ghi 5 dòng lỗi thực tế Job 81 (13 khối ngoài ảnh, trùng f17, xe buýt & Opel Corsa ngược `180°`, VW T4 sai lớp `Car→Van`, thiếu SLK f21/Corsa f19, Ped f20 lơ lửng `+0,96 m`, hướng 3 Ped phải loạn, thiếu `truncated`) và 2 dòng đối chiếu frame gối 16, 11 vào `KIEM_CHEO.md`.
- Việc còn lại: Push lên `origin/main`; chờ Toàn/Lượng sửa và nộp `3.json`, `5.json` cùng bản gốc; chờ Thắng chốt có sửa các điểm frame gối của `4.json` (giữ nguyên `goc/4.json`) trước khi ghép Phase 1.

### 2026-12-12 | Codex | Ghi nhận kiểm chéo phần Hùng
- Đọc quy định, biên bản và báo cáo Khoa; fetch origin, nhánh main đã đồng bộ.
- Ghi đúng nhận xét của Khoa “Hùng tốt” vào KIEM_CHEO.md và báo cáo Khoa.
- Giữ nguyên các lỗi frame gối; không sửa nhãn, hiện vật hoặc bản gốc.
- git diff --check đạt; commit d9f7a1c đã push thành công lên origin/main.

### 2026-12-12 12:11 (GMT+7) | Codex | Sửa bàn giao theo yêu cầu người dùng
- Người dùng yêu cầu chỉ gửi prompt trong chat, xóa HANDOFF_ANTIGRAVITY.md và sửa commit vừa tạo.
- Kiểm tra HEAD là commit bàn giao chưa push, working tree sạch; đã xóa tệp prompt khỏi Git và thư mục làm việc.
- Khôi phục nhật ký trước commit bàn giao rồi ghi nhận sửa sai; amend commit chỉ giữ nhật ký, không đưa prompt vào repo.
- Commit sửa 1768991 đã bỏ tệp prompt; origin/main cũng không có tệp này. Push bị từ chối do cập nhật đồng thời; giữ sửa cục bộ, không force-push hoặc sửa thay đổi của thành viên khác.

### 2026-12-12 12:03 (GMT+7) | Antigravity | Kiểm tra Job 81 mới chỉnh (`11:47`), đối chiếu ảnh camera và `1/2/4.json`
- Dùng browser subagent kiểm chỉ đọc Task 62 và tải `D:\task62_backup_check.zip` (`11:47`); đồng bộ `main` lên `a21079b`; chạy script tính quỹ đạo `x_ego` trên 25 PCD, xem đủ 9 ảnh camera `16–24` và đối chiếu `1.json`, `2.json`, `4.json`, Job 79/81.
- Tệp liên quan: `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `AItalk.md`, `nop_bai/p1/{1,2,4}.json`, `D:\task62_backup_check.zip`.
- Kết quả: Job 81 còn 89 Shape (hết `x<0` và `<10` điểm, xe buýt đổi `Van` và thực tế `<40m`), nhưng còn vật thừa ngoài ảnh camera, trùng lặp f16/f17, xe buýt ngược hướng `180°`, hướng 3 Ped phải nhảy loạn, Ped `#55` f20 lơ lửng; đã cập nhật biên bản kiểm chéo `1.json` và 4 frame gối.
- Việc còn lại: Commit & push cập nhật tài liệu; chờ Toàn sửa nốt các điểm cụ thể trên CVAT (hoặc xác nhận xuất) trước khi chốt `nop_bai/p1/goc/5.json` và `5.json`.

### 2026-12-12 | Codex | Xuất Phase 1 Job 77
- API ghi nhận 56 Shape, 14 khối mỗi frame 0–3; không có Track, gid trống.
- Xuất 1.json và goc/1.json giống nhau; ánh xạ label/spec ID thành tên, giữ nguyên hình học và giá trị thuộc tính.
- Kiểm finite/kích thước dương/phạm vi frame đạt; cập nhật báo cáo cá nhân bằng dữ liệu thực tế.
- git diff --check đạt; origin/main có thêm 2 commit, sẽ rebase trước khi push; chưa chốt Phase 1 toàn nhóm.

### 2026-12-12 | Codex | Tiếp nhận Phase 1 của Khoa
- Người dùng báo hoàn tất Phase 1; đọc quy định và kiểm tra hiện vật: mới có 2.json, 4.json và bản gốc.
- Chuẩn bị kiểm tra Job 77 và xuất kết quả, không sửa nhãn hay ghi đè bản gốc đã tồn tại.

### 2026-12-12 | Codex | Đồng bộ repo
- Đã commit hiện vật Job 77, rebase lên origin/main có xung đột riêng AItalk.md.
- Giải quyết bằng giữ nhật ký mới từ remote, bổ sung mục Job 77 và xoay vòng còn 10 mục.
- Rebase thành công; hiện vật Job 77 đã push origin/main ở commit 15cd7f0.

### 2026-12-12 11:57 (GMT+7) | Codex | Hoàn tất lưu hiện vật cá nhân và kiểm tra cổng Phase 1
- Đã xuất bản Shape hiện tại của người dùng, lưu 4.json/goc/4.json 50 cuboid; hash hai bản trùng, frame 11–16 và gid trống.
- Phát hiện rebase đang diễn ra khi lưu hiện vật; giữ nhánh dự phòng, gộp nhật ký hai phía, bỏ marker xung đột và hoàn tất rebase; push tới 995c4c5 thành công, không force-push.
- Lệnh kiem_tra ban đầu lỗi mã hóa cp1252; chạy lại với PYTHONIOENCODING=utf-8: Phase 1 chưa đạt 7 lỗi do thiếu 1.json/3.json/5.json cùng goc và nhom.json.
- Chưa tạo P2 hoặc sửa nhãn; cần kiểm chéo, đủ hiện vật ba thành viên còn lại và chốt Phase 1 nhóm trước tracking.

### 2026-12-12 11:55 (GMT+7) | Codex | Xuất và bảo quản Shape đã hoàn tất
- Người dùng báo đã hoàn tất Shape; xuất Job 80 qua Datumaro 3D, Save images tắt, tải đúng miền tunnel.
- Bản xuất thực tế có 50 cuboid: frame 11–16 là 9/10/10/9/7/5; lớp 8 Car, 11 Van, 28 Pedestrian, 3 Cyclist.
- Chuyển nguyên hình học/thuộc tính sang định dạng annotations.json của lab, source=file; kiểm finite/kích thước dương/gid trống và lưu 4.json cùng goc/4.json trùng SHA256.
- Chưa đánh giá đạt chất lượng hoặc kiểm chéo; chưa có bản ghép Phase 1 để chuyển tracking. Không sửa nhãn CVAT hoặc Job 81.

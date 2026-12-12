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

### 2026-12-12 11:54 (GMT+7) | Codex | Chuẩn bị chốt Shape người dùng đã hoàn tất
- Người dùng báo đã tự hoàn tất Shape và yêu cầu làm bước tiếp theo; đọc lại quy định, checkpoints, TEAM.md và trạng thái Git.
- Repo mới có P1 của Hùng; chưa có 4.json/goc/4.json hoặc bản ghép. Main có 2 commit cục bộ và thiếu 2 commit origin theo thông tin đã fetch.
- Không sửa thêm nhãn Shape; cần xuất bản hiện tại, giữ gốc trước kiểm chéo, rồi mới chuẩn bị Phase 2.
- Việc còn lại: xác minh CVAT, xuất hiện vật và đồng bộ Git an toàn.

### 2026-12-12 11:53 (GMT+7) | Codex | Xác minh lỗi và dừng bản sao chưa đặt
- Giao diện báo lỗi tus HEAD tới localhost:8080 khi upload qua tunnel; người dùng chọn bỏ import, chỉnh trực tiếp.
- Overview thực tế là 50 Shape; chưa có bản 68 khối trên CVAT. Client ID sau tải lại không giữ thứ tự cũ, không tiếp tục dựa vào ánh xạ cũ.
- Mở Make a copy để kiểm tra thao tác, phát hiện thẻ nguồn là Van; đã nhấn Escape hủy, chưa đặt/lưu khối mới.
- Cần người dùng chỉ/zoom vật thiếu cụ thể trước khi căn ba hình chiếu; không đánh dấu hoàn tất. Git checkpoint trước chưa push được do origin cập nhật; giữ cục bộ.

### 2026-12-12 11:50 (GMT+7) | Codex | Chuyển sang chỉnh trực tiếp
- Sau khi người dùng báo nhập xong, Overview Job 80 thực tế có 50 Shape: 8 Car, 11 Van, 28 Pedestrian, 3 Cyclist; không phải 68.
- Frame 11 vẫn có 9 khối; giữ nguyên nhãn hiện tại, không ghi đè bằng file hoặc tạo goc/.
- Người dùng xác nhận bỏ import và chỉnh trực tiếp trên CVAT; tiếp tục bổ sung vật thấy trong camera.
- Việc còn lại: tạo và chỉnh cuboid qua UI, kiểm ba hình chiếu, lưu theo từng phần.

### 2026-12-12 11:46 (GMT+7) | Codex | Lọc và lưu cuboid trực tiếp trên CVAT
- Theo yêu cầu chỉ gán vật thấy trong camera: đã loại 72 khối khỏi bản 119, lưu từng frame 11–16; giữ 9/10/9/8/7/4 khối (tổng 47).
- Sửa 11 xe sang Van theo hình ảnh/quy ước xe buýt; sửa 2 xe bị gán Cyclist sang Car; không sửa Job 81.
- Bản 68 khối còn bổ sung 21 khối; thử upload và hộp chọn Windows vẫn không nhập được vì quyền đọc tệp của công cụ Chrome, chưa mở rộng quyền.
- Giữ hộp nhập Datumaro 3D/Replace để người dùng chọn job80_reviewed.zip; chưa có 4.json/goc, chưa đánh dấu hoàn tất.

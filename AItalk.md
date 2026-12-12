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
- Job 80 hiện đã xuất 50 Shape vào 4.json/goc/4.json (trùng hash); người dùng báo hoàn tất Shape; chưa kiểm chéo hoặc chốt Phase 1 nhóm.

## Nhật ký gần nhất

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

### 2026-12-12 11:46 (GMT+7) | Codex | Lọc và lưu cuboid trực tiếp trên CVAT
- Theo yêu cầu chỉ gán vật thấy trong camera: đã loại 72 khối khỏi bản 119, lưu từng frame 11–16; giữ 9/10/9/8/7/4 khối (tổng 47).
- Sửa 11 xe sang Van theo hình ảnh/quy ước xe buýt; sửa 2 xe bị gán Cyclist sang Car; không sửa Job 81.
- Bản 68 khối còn bổ sung 21 khối; thử upload và hộp chọn Windows vẫn không nhập được vì quyền đọc tệp của công cụ Chrome, chưa mở rộng quyền.
- Giữ hộp nhập Datumaro 3D/Replace để người dùng chọn job80_reviewed.zip; chưa có 4.json/goc, chưa đánh dấu hoàn tất.

### 2026-12-12 11:32 (GMT+7) | Codex | Tiếp tục kiểm tra Job 80
- Đọc lại AGENTS.md, AItalk.md, RULES.md, GUIDELINE.md; Git sạch và hai hiện vật reviewed còn ở D:/Downloads.
- Người dùng yêu cầu tiếp tục sau bước bàn giao chọn tệp; chưa suy đoán bản 68 khối đã import thành công.
- Giữ phạm vi Phase 1, frame 11–16, không sửa Job 81 hoặc bản goc/ đã có.
- Việc còn lại: đọc trạng thái CVAT trực tiếp, rà ba hình chiếu và bổ sung vật đủ điều kiện còn thiếu.

### 2026-12-12 11:32 (GMT+7) | Antigravity | Ghi biên bản kiểm chéo phần Khoa, rà hướng/KT frame gối và cập nhật tiến độ
- Đồng bộ `main` lên `5c982c8`; ghi 7 dòng kiểm chéo phần Khoa (Job 77), rà hướng/kích thước 4 frame gối (`3, 7, 11, 16`) và tự rà Job 81 vào `KIEM_CHEO.md`, cập nhật `TEAM.md` và `report/team/2A202603121_TrinhXuanToan.md`.
- Tệp liên quan: `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `AItalk.md`.
- Kết quả: Hoàn thành vòng 1 kiểm chéo phần Khoa và rà hướng/kích thước theo vai trò STT 5; tạm chưa ghi `nop_bai/p1/goc/5.json` và `5.json` do bản `11:08` còn lỗi chồng lặp và sai hướng nặng.
- Việc còn lại: Kiểm tra `git status`/diff và `tools/kiem_tra.py`, commit/push thay đổi tài liệu; chờ Toàn xác nhận dọn Job 81 trên CVAT hay xuất nguyên bản `11:08`.

### 2026-12-12 11:31 (GMT+7) | Antigravity | Tìm và phân tích backup Task 62 (11:08), PCD gốc và 4 frame gối
- Người dùng hủy subagent trình duyệt và báo đã tải tệp; tìm thấy `D:\task_d26-nhomtop1it-p1_backup_2026_12_12_04_06_19.zip` (`11:08`, ngoài repo) và chạy 2 script chỉ đọc đối chiếu với PCD gốc và `nop_bai/p1/2.json`.
- Tệp liên quan: `D:\task_d26-nhomtop1it-p1_backup_2026_12_12_04_06_19.zip`, `cvat/d26_nhom_backup.zip`, `nop_bai/p1/2.json`, `tools/ghep.py`.
- Kết quả: Xác nhận mặt đất PCD tăng từ `-0,57 m` (f16) lên `+0,54 m` (f24); Job 81 có 236 khối (`152 manual/74 auto/10 semi-auto`) nhưng chồng lặp 2–3 lớp (f16: 54 khối), 53 khối `x<0`, 15 `>40m`, 4 `<10` điểm, Cyclist ngược `180°`; Job 77 có 85 khối (`43 x<0`, `10 >40m`, 36 điểm lệch frame gối 3).
- Việc còn lại: Ghi biên bản kiểm chéo và cập nhật tiến độ, báo cáo cá nhân trung thực theo hiện vật đã kiểm tra.

### 2026-12-12 11:30 (GMT+7) | Codex | Đối chiếu phản hồi thiếu nhãn
- Người dùng phản ánh thiếu vật; đọc trực tiếp frame 15 trên CVAT: Items 14, vẫn là bản dự đoán ban đầu.
- Bản đã rà 68 khối có bổ sung người trong nhóm bên phải, người phía trái và xe bị che; chưa được áp dụng vào CVAT.
- Mở lại Import annotation to job 80, chọn Datumaro 3D 1.0 và giữ Replace; chờ người dùng chọn job80_reviewed.zip.
- Chưa khẳng định hoàn thành hoặc sửa thêm nhãn; bàn giao bước chọn tệp do quyền đọc file của công cụ Chrome còn thiếu.

### 2026-12-12 11:26 (GMT+7) | Codex | Đồng bộ checkpoint và chỉ rõ tệp nhập
- Commit checkpoint b60056e ban đầu push bị từ chối vì origin có commit mới; git pull --rebase đã thành công, không force-push.
- Chỉ rõ cho người dùng: nhập job80_reviewed.zip (68 khối), định dạng Datumaro 3D 1.0, chế độ Replace; không dùng bản dự đoán 119 khối.
- Đọc lại Overview Job 80: vẫn 119 Shape (17 Car/90 Pedestrian/12 Cyclist); frame 15 có 14 khối. Chưa xác minh bản 68 khối được import hoặc tạo goc/ bài nộp.
- Tiếp theo đồng bộ chính nhật ký và bàn giao hộp nhập tệp; các lệnh này không sinh thêm mục để tránh vòng lặp.

### 2026-12-12 11:25 (GMT+7) | Codex | Lưu hiện vật chờ nhập và cập nhật tiến độ
- Lưu D:/Downloads/job80_reviewed.zip và job80_reviewed_annotations.json; tools/ghep.py đọc được 68 cuboid, frame 11–16, không Track, gid trống.
- Thống kê: 38 Pedestrian, 15 Car, 12 Van, 3 Cyclist; chưa ghi nop_bai/ hoặc goc/ vì chưa import/xác minh trên CVAT.
- Cập nhật TEAM.md đúng trạng thái 119 khối mô hình/68 khối chờ nhập; ghi quy ước xe buýt Van do người dùng xác nhận vào QUYET_DINH.md.
- Rà diff đạt; đồng bộ tài liệu và phần RULES.md người dùng đã sửa trong phạm vi đầu việc, rồi bàn giao chọn tệp thủ công.

### 2026-12-12 11:25 (GMT+7) | Codex | Chuẩn bị bàn giao bước nhập tệp
- Chọn Upload annotations, Datumaro 3D 1.0, Replace cho Job 80; fileChooser.setFiles bị chặn do thiếu Allow access to file URLs.
- Đọc hướng dẫn upload/troubleshooting, thử hộp chọn Windows nhưng chưa nhập được; không thay quyền bảo mật trình duyệt.
- Giữ hộp nhập mở; CVAT vẫn chứa bản mô hình 119 khối, bản đã rà 68 khối chưa được import hoặc xác minh ba hình chiếu trong CVAT.
- Việc còn lại: lưu hiện vật kiểm tra được, cập nhật tiến độ và nhờ người dùng chọn tệp trong hộp nhập.

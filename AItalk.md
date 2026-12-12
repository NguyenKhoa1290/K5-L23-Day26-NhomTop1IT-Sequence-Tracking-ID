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

## Nhật ký gần nhất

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

### 2026-12-12 11:21 (GMT+7) | Codex | Rà và chuẩn bị bản cuboid đã chỉnh
- Xem ảnh camera/BEV cả 6 frame, kiểm các cụm điểm; loại dự đoán phía sau/ngoài ảnh và xe đạp không người, sửa lớp/hướng và bổ sung khối thiếu.
- Người dùng xác nhận nhóm xếp xe buýt lớn vào Van; áp dụng quy ước này, để uncertain cho kích thước suy từ phần bị che.
- Bản chuẩn bị có 68 Shape theo frame 11–16: 13/13/12/10/10/10; từng khối có ít nhất 28 điểm PCD trong phép đếm hình học.
- Chưa import bản chỉnh vào CVAT hoặc ghi goc/; bản 119 khối ban đầu vẫn giữ ở file người dùng tải.

### 2026-12-12 11:14 (GMT+7) | Codex | Đọc bản xuất và đếm điểm trong khối
- Đọc job80_draft.zip người dùng đã tải: 6 item frame 11–16, tổng 119 cuboid, thuộc tính gid trống.
- Dùng PCD gốc đếm điểm trong từng cuboid xoay và tạo ảnh rà ngoài repo; có nhãn phía sau camera và xe đạp cần loại/đổi lớp.
- Phát hiện Vehicle ánh xạ Car gồm khối cao/rộng dạng van và khối xe buýt; cần đối chiếu guideline, chưa chốt nhãn.
- Chưa thay dữ liệu CVAT sau lượt dự thảo; tiếp theo xem từng ảnh nguồn và bản đồ khối.

### 2026-12-12 11:12 (GMT+7) | Codex | Tải được nhãn dự thảo để kiểm tra
- Xác định nút Download mở localhost:8080 nên thất bại; giữ nguyên đường dẫn xuất, dùng miền tunnel người dùng đã cấp trong phiên cùng origin.
- Browser download trả đường dẫn D:/Downloads/job80_draft.zip; Save images tắt, không tải ảnh/PCD trong lượt xuất này.
- Giải thích cho người dùng mục đích tải nhãn; bản CVAT vẫn là dự thảo, chưa chốt guideline hoặc xuất 4.json.
- Việc còn lại: đọc hiện vật đã tải, rà từng frame và cập nhật nhãn có căn cứ.

### 2026-12-12 11:07 (GMT+7) | Codex | Tạo cuboid dự thảo Job 80
- Dùng PV-RCNN++ ONCE, confidence 0.35, giới hạn 40 m, X trước/Y trái/Z lên; Vehicle ánh xạ Car, cần rà lại Van/Truck.
- Giao diện xác nhận đã thêm 23 cuboid ở frame 11 và 96 ở frame 12–16; đây là nhãn dự thảo, chưa kiểm đủ guideline.
- Xuất Datumaro 3D tên job80_draft đã Finished; lấy đường dẫn download bị timeout, trình duyệt chặn trang nội bộ downloads.
- Đã đọc hướng dẫn khôi phục, giữ Job 80; tiếp theo chỉ kiểm tra hiện vật task cụ thể trên đĩa, không truy cập nội bộ trình duyệt.

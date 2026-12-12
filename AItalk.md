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
- Đã hoàn tất Phase 1 (`00aeab5`, `ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`): đủ `1..5.json`, `goc/1..5.json` và `nhom.json` (282 Shape, 51 bất đồng ghi trong `khac_biet_p1.csv`); không sửa `nop_bai/p1/` nữa.
- PCD `d26_nhom_backup.zip` dùng tọa độ thế giới (`x_ego` tiến từ `-3,1 m` f0 lên `+16,9 m` f24), khoảng cách 40 m phải tính từ `(x_ego, y_ego)`.

## Nhật ký gần nhất

### 2026-12-12 12:36 (GMT+7) | Antigravity | Chuẩn bị Phase 2 cho Thắng (`nhom_p1_thang.zip` và sơ đồ Track f11–16)
- Pull `origin/main` (`4fe6e00`), xác nhận `tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt `0 lỗi, 0 cảnh báo`, kiểm CVAT thấy thêm Task 63 (`P2-Hung`, 282 Shape); `SO_ID.csv` còn trống (chưa có `gid` từ Khoa/Hùng/Lượng).
- Tệp liên quan: `nop_bai/p1/nhom.json`, `SO_ID.csv`, `TEAM.md`, `AItalk.md`, `D:\Downloads\nhom_p1_thang.zip` (ngoài repo, không sửa `nop_bai/p1/`).
- Kết quả: Tạo `D:\Downloads\nhom_p1_thang.zip` (`282` Shape, khớp tuyệt đối `nop_bai/p1/nhom.json`) và lập sơ đồ toàn bộ vật khúc f11–16 (`53` khối, lưu ý trùng đúp f11 `(22,5;-9,0)`, 3 Track đứt f16 vẫn có ở f17, `Car` f12–13 nối tiếp f10 và `Car` f14 nối SLK f21–24); cập nhật `TEAM.md`.
- Việc còn lại: Commit/push `TEAM.md` & `AItalk.md`; nhờ Thắng tạo task `P2-Thang` từ `D:\Downloads\nhom_p1_thang.zip` trên CVAT và chờ `SO_ID.csv` từ người 1→2→3 để điền `gid`.

### 2026-12-12 12:32 (GMT+7) | Antigravity | Rà chi tiết 51 dòng `khac_biet_p1.csv` theo vai trò hướng/kích thước của Toàn
- Kiểm tra `origin/main` (`e755a37` → rebase lên `74d2288`), chạy `tools/ghep.py` ngoài repo và `scratch/audit_51_diffs.py` đối chiếu điểm PCD trên 4 frame gối (`3, 7, 11, 16`); xác nhận `tools/kiem_tra.py --phase 1 --so-nguoi 5` báo `ĐẠT Phase 1: 0 lỗi, 0 cảnh báo`.
- Tệp liên quan: `KIEM_CHEO.md`, `report/team/2A202603121_TrinhXuanToan.md`, `AItalk.md`, `nop_bai/p1/{1..5,nhom}.json`, `khac_biet_p1.csv`.
- Kết quả: Chốt phân rã 51 dòng bất đồng (`0` khác lớp, `8` lệch hướng `>15°`, `27` lệch KT `>15%`, `16` thiếu/thừa), cập nhật 3 dòng gối `3/7/11` trong `KIEM_CHEO.md` kèm chuẩn KT/hướng và cập nhật báo cáo Toàn.
- Việc còn lại: Push cập nhật tài liệu; không sửa `nop_bai/p1/` sau commit `Phase 1` (`00aeab5`); sẵn sàng sang Phase 2 (tracking & nhận/cấp `gid` vào `SO_ID.csv` khi người 1–4 bàn giao).

### 2026-12-12 | Codex | Ghép Phase 1 đủ 5 người
- Đọc quy định, fetch origin và xác nhận đủ 1–5.json cùng goc/1–5.json.
- Ghép 282 Shape/25 frame vào nhom.json; backup ZIP ở thư mục tạm ngoài repo; bản gốc 5 người giữ nguyên.
- kiem_tra đạt 0 lỗi/0 cảnh báo; còn 51 bất đồng (f3/7/11/16: 17/11/13/10), ghi CSV và báo cáo nhóm.
- Đã push commit Phase 1 (00aeab5); CSV bị gitignore nên bổ sung riêng vào Git để minh chứng 51 bất đồng, không khẳng định đạt QC.

### 2026-12-12 12:27 (GMT+7) | Antigravity | Hậu kiểm `5.json`, chạy thử `ghep.py` 5/5 tệp và cập nhật tiến độ/báo cáo Thắng
- Kiểm trạng thái sau khi pull `0de2dd5` (đủ `1..5.json` + bản gốc; `kiem_tra.py` chỉ còn 1 lỗi thiếu `nhom.json`); hậu kiểm độc lập `nop_bai/p1/5.json` (77 Shape) với PCD/ảnh và chạy thử `tools/ghep.py` ngoài repo trên cả 5 tệp.
- Tệp liên quan: `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603150_BuiVanThang.md`, `AItalk.md`, `nop_bai/p1/{1..5}.json` (không sửa nhãn hay bản gốc).
- Kết quả: Xác nhận `5.json` đạt 5/5 mục QC (`0` lỗi ngoài ảnh/`<10` điểm/`>40 m`/hướng/lớp; lưu ý nhỏ VW f22 `bot-gz=-0,55 m`); ghép thử ra `282` khối, `0` lỗi khác lớp, `51` dòng bất đồng (f3: `17`, f7: `11`, f11: `13`, f16: `10`); đã cập nhật `KIEM_CHEO.md`, `TEAM.md` và báo cáo Thắng.
- Việc còn lại: Commit/push cập nhật; chờ Thắng quyết định chỉnh frame gối `11/16` trên `4.json` (giữ `goc/4.json`) cùng các thành viên xử lý `51` dòng bất đồng trước khi trưởng nhóm ghép và chốt `nop_bai/p1/nhom.json`.

### 2026-12-12 12:22 (GMT+7) | Antigravity | Xuất Phase 1 Job 79 của Lượng (`3.json`, `goc/3.json`) và đồng bộ `origin/main`
- Xuất chỉ đọc Backup Task 62 qua browser subagent (`task62_p1_clean81.zip`, 12:17 GMT+7), tách nguyên `ann[2]` (Job 79, frame 7–11) không sửa nhãn/hình học; rebase lên `c632c2f` (gộp nhật ký `AItalk.md`).
- Tệp liên quan: `nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`, `report/team/2A202603137_LeDucLuong.md`, `AItalk.md`.
- Kết quả: 63 Shape (`f7:14, f8:13, f9:12, f10:12, f11:12`; 39 Ped, 10 Van, 9 Car, 5 Cyclist), 0 Track, `gid` trống, 0 `x<0`, đạt kiểm cấu trúc; hai bản trùng SHA256 `5eaccd3d...`.
- Việc còn lại: Push hiện vật `3.json`; còn 12 sai lệch gối f7 (`2-3`) và 13 sai lệch gối f11 (`3-4`) cần rà theo `KIEM_CHEO.md` trước khi trưởng nhóm ghép `nop_bai/p1/nhom.json`.

### 2026-12-12 12:20 (GMT+7) | Antigravity | Cập nhật Job 81 (77 khối chuẩn), xuất `5.json`/`goc/5.json` và cập nhật biên bản
- Đo PCD + ảnh crop f17/f24, cập nhật trực tiếp CVAT Job 81 thành 77 Shape `manual`, tải `D:\task62_p1_clean81.zip` (`testzip=None`), đồng bộ `main`, xuất `nop_bai/p1/5.json` & `goc/5.json` (trùng SHA256 `a3f5132f...`) và cập nhật `KIEM_CHEO.md`, `TEAM.md`, báo cáo Toàn.
- Tệp liên quan: `nop_bai/p1/5.json`, `nop_bai/p1/goc/5.json`, `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `AItalk.md`, `D:\task62_p1_clean81.zip`.
- Kết quả: 77 khối (`8/10/11/8/8/9/8/8/7`, `16 Van`/`15 Car`/`46 Pedestrian`, `0` Track, `gid` trống) xử lý đủ 5 mục QC của Thắng; `tools/kiem_tra.py --phase 1 --so-nguoi 5` còn 3 lỗi (thiếu `3.json`, `goc/3.json`, `nhom.json`), `0` cảnh báo.
- Việc còn lại: Commit & push hiện vật Phase 1 của Toàn lên `origin/main`; chờ Lượng nộp `3.json` và nhóm xử lý lệch frame gối trước khi ghép `nhom.json`.

### 2026-12-12 | Codex | Chuẩn bị ghép Phase 1
- Người dùng yêu cầu Lượng/Toàn nộp 3/5 cùng goc; xuất lại 1.json giữ lớp Van, đủ tệp thì ghép và push Phase 1.
- Đã xuất lại 1.json từ Job 77: 56 Shape, 8 Van/8 Car/36 Pedestrian/4 Cyclist; giữ nguyên goc/1.json.
- Còn thiếu 3.json, goc/3.json, 5.json, goc/5.json; chưa ghép hoặc chốt commit Phase 1.
- kiem_tra báo 5 lỗi thiếu tệp; diff --check đạt; bản xuất mới đã push origin/main (0e90ee8), chưa chốt Phase 1.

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

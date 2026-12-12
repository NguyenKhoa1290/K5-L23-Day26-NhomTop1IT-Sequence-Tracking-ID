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

### 2026-12-12 | Codex | Kiểm định P2 và chuẩn bị bàn giao
- kiem_tra đạt 0 lỗi/0 cảnh báo; 20/20 gid đúng lớp/phạm vi SO_ID, không trùng gid/frame, đủ f0–24.
- Kiểm byte ban đầu lệch CRLF/LF; đối chiếu JSON xác nhận P1 và P2 thành viên 2–5 nguyên vẹn, goc/1 trùng 1.json.
- CVAT từ chối kết nối WinError10061, chưa tạo task; ZIP Khoa/nhóm đã chép Downloads ngoài repo.
- Đã cập nhật TEAM, báo cáo Khoa/nhóm bằng số liệu kiểm định và nguồn AI hỗ trợ; chưa thay thế kiểm chéo độc lập của Toàn.
- git diff --check đạt, không có thay đổi P1; chuẩn bị push hiện vật và báo cáo Phase 2.

### 2026-12-12 | Codex | Hoàn thiện Track Khoa và ghép nhóm
- Theo ủy quyền tạo 14 Track f0–3, gid1–14; ghép tối ưu từng frame theo lớp/tọa độ, không thay đổi P1.
- Chuẩn KT theo f3, nội suy góc ngắn từ f0 tới f3; gid3/14 f2 có 0/3 điểm: nội suy tâm và đặt occluded; outside f4.
- Xuất p2/1.json và goc trùng hash, SO_ID frame_dau 0; ghép 5 phần được 20 Track, CSV 0 bất đồng; ZIP ngoài repo.
- Chưa gọi là kiểm chéo độc lập của Toàn; chuẩn bị kiểm định và đồng bộ CVAT/Git.

### 2026-12-12 | Codex | Nhận làm Track Khoa
- Người dùng xác nhận chưa làm và yêu cầu ghép thay; đọc quy định, fetch origin, giữ nguyên Phase 1.
- Chuẩn bị liên kết 56 Shape f0–3 với gid1–14 của Hùng, kiểm ánh xạ từng bước trước khi xuất.
- Đã đối chiếu theo lớp và ghép tối ưu từng cặp frame lùi từ f3, đủ 14/14 ở mỗi frame; kiểm PCD f2 để nhận diện che khuất.

### 2026-12-12 | Codex | Xác minh bốn phần Phase 2 và điểm chặn
- Đối chiếu P1 Khoa f3 với P2 Hùng: 14 vật khớp, nhưng chưa có Track Khoa f0–3 trên local hoặc tệp p2/1.json.
- Ghép kiểm thử 2/3/4/5.json theo khúc f3–24: 20 Track, 0 dòng bất đồng; không ghi đè hiện vật.
- Đã hỏi người dùng Task/Job ID phần Khoa; không tự tạo tệp nộp giả từ Shape khi chưa xác nhận Track.
- kiem_tra còn 3 lỗi thiếu 1.json/goc/1.json/nhom.json; nhật ký đã push e56af27, chưa đạt Phase 2 toàn nhóm.

### 2026-12-12 | Codex | Xác minh CVAT và quy định hiện tại
- API local chỉ có Task 62 P1 và Task 63 P2-Hung; không có P2-Khoa hoặc Track f0–2.
- RULES.md hiện không còn mục cấm AI gán nhãn; thư mục scratch được nhắc trong nhật ký không có trên máy này.
- Đối chiếu trực tiếp 1.json P1 và 2.json P2 để chuẩn bị phần còn thiếu, không sửa P1.

### 2026-12-12 | Codex | Kiểm tra phần còn thiếu Phase 2
- Người dùng báo chỉ còn p2/1.json của Khoa; đọc quy định/sổ ID, fetch và xác nhận repo có 2–5 cùng bản gốc.
- Kiểm tra CVAT để tìm Track đã làm của Khoa trước khi xuất; không tự đánh dấu hoàn tất.

### 2026-12-12 19:35 (GMT+7) | Antigravity | Kiểm ổn định `p2/3.json` (Lượng), kiểm 3 gối `7/11/16` & ghi nhận QC đạt `0` lỗi cho Toàn (`1dfea45`)
- Đồng bộ `origin/main` (`6b76fae` Lượng + `1dfea45` Thắng QC xác nhận `p2/5.json` đạt `0` lỗi), chạy `scratch/audit_p2_2345.py` kiểm `nop_bai/p2/3.json`, `SO_ID.csv` và ghép `--track` chuỗi `2/3/4/5.json` (`f3–24`).
- Tệp liên quan: `KIEM_CHEO.md`, `report/team/2A202603121_TrinhXuanToan.md`, `report/team/group_report.md`, `AItalk.md`, `nop_bai/p2/{2,3,4,5}.json`, `SO_ID.csv`.
- Kết quả: `p2/3.json` (`14` Track + `3` Shape, `goc/3.json` trùng 100%) có `0` lỗi hướng `> 15°` (`max_dyaw ≤ 12,7°`); ghép `2/3/4/5.json` tạo liền mạch `20` Track (`gid 1–20`) với **`0` lỗi tại cả 3 frame gối `7, 11, 16`**; `SO_ID.csv` khớp 100% 4 tệp; cập nhật xác nhận QC `1dfea45` vào báo cáo Toàn & `group_report.md`; `kiem_tra.py --phase 2` còn `3` lỗi (`1.json`, `goc/1.json`, `nhom.json`).
- Việc còn lại: Commit/push cập nhật; chỉ còn chờ Khoa nộp `p2/1.json` để Toàn kiểm chéo P2 phần Khoa, rà nốt gối `f3` trong `khac_biet_p2.csv`, trưởng nhóm ghép `nhom.json` và Toàn tự nộp LMS.

### 2026-12-12 19:33 (GMT+7) | Antigravity | Kiểm chéo chính thức Phase 2 phần Toàn (`nop_bai/p2/5.json`) và cập nhật tiến độ
- Pull `origin/main` (`6b76fae`, đủ `2/3/4/5.json` + bản gốc; Lượng đã xác nhận `p2/4.json` đạt `0` lỗi); chạy `scratch/audit_p2_toan.py` kiểm định lượng `nop_bai/p2/5.json` (`12` Track + `2` Shape f16) và chạy `ghep.ghep(..., track=True)` trên 4 tệp `2/3/4/5.json`.
- Tệp liên quan: `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603150_BuiVanThang.md`, `report/team/group_report.md`, `AItalk.md` (không sửa `nop_bai/p1/` hay tệp nhãn thành viên khác).
- Kết quả: Xác nhận `p2/5.json` ĐẠT kiểm chéo Phase 2 (`0` lỗi cứng, trùng SHA256 `goc/5.json` `2e4ebc75...`, đủ `74/74` khối f16–24 + `2` `occluded` f19/22 mượt `0°`, khớp `14/14` `gid` trong `SO_ID.csv`, ghép `--track` 4 tệp ra `20` Track với **`0` lỗi** qua 3 frame gối `7/11/16`).
- Việc còn lại: Commit/push biên bản để Toàn chốt bản cá nhân; chờ Khoa nộp `nop_bai/p2/1.json` + `goc/1.json`, ghép `nop_bai/p2/nhom.json` đạt `0` lỗi và tự nộp LMS trước 23h59.

### 2026-12-12 19:15 (GMT+7) | Antigravity | Hoàn tất Phase 2 khúc Lượng (`3.json`, `goc/3.json`), kiểm chéo `p2/4.json` & đối soát `SO_ID.csv`
- Pull `origin/main` (`e7c7547`), dựng `nop_bai/p2/3.json` & `goc/3.json` từ `nop_bai/p1/nhom.json` (`14` Track + `3` Shape 1-frame `f7–11`, `17` `gid 1–17`, `occluded` f8–9 cho `gid=11`, xóa trùng f11, kèm `P2-Luong_backup.zip` ngoài repo), kiểm chéo `p2/4.json` và rà toàn bộ `SO_ID.csv`.
- Tệp liên quan: `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`, `SO_ID.csv`, `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603137_LeDucLuong.md`, `report/team/group_report.md`, `AItalk.md`.
- Kết quả: Trùng SHA256 `46875e3e...`; ghép `--track` chuỗi `2/3/4/5.json` (`f3–24`) ra `20` Track, **`0` lỗi** ở cả 3 frame gối `7/11/16`; `SO_ID.csv` sửa `gid=4` `frame_cuoi` `7→8` và khớp 100% `20/20` dòng; ghi kiểm chéo P2 `Lượng → Thắng` vào `KIEM_CHEO.md`; `kiem_tra.py --phase 2 --so-nguoi 5` giảm còn `3` lỗi (`p2/1.json`, `goc/1.json`, `p2/nhom.json`).
- Việc còn lại: Commit & push hiện vật Phase 2 của Lượng lên `origin/main`; chờ Khoa nộp `p2/1.json`, trưởng nhóm ghép `p2/nhom.json` đạt `0` lỗi rồi Lượng tự nộp LMS.

### 2026-12-12 18:45 (GMT+7) | Antigravity | Hoàn tất và nộp Phase 2 khúc Toàn (`nop_bai/p2/5.json`, `goc/5.json`, `gid 18–20`)
- Pull `origin/main` (`4c285c5` của Thắng), xác nhận `5/5` vật f16 (`gid 3/5/6/9/11`), chạy `scratch/finalize_p2_toan.py --f16-gid 6 --apply` và `scratch/verify_p2_5_and_handoff.py` kiểm khớp với `4.json` & `SO_ID.csv`.
- Tệp liên quan: `nop_bai/p2/5.json`, `nop_bai/p2/goc/5.json`, `SO_ID.csv`, `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `report/team/group_report.md`, `AItalk.md`, `D:\P2-Toan_final.zip` (ngoài repo).
- Kết quả: Xuất `5.json`/`goc/5.json` (SHA256 `2e4ebc75...`, `12` Track + `2` Shape 1-frame f16, `14` `gid` gồm `11` kế thừa + cấp mới `18–20`, `occluded` f19/22, `outside` f19/20/23/24); kiểm `ghep.so_sanh --track` gối f16 `4.json–5.json` đạt **`0` lỗi**, ghép `f11–24` tạo `18` Track (`0` lỗi); `SO_ID.csv` đủ `20` dòng khớp `2/4/5.json`; `kiem_tra.py --phase 2` giảm còn `5` lỗi (`1/3/nhom.json`).
- Việc còn lại: Commit/push hiện vật Phase 2 của Toàn; chờ Thắng kiểm chéo P2 phần Toàn, chờ Khoa (`1.json`) & Lượng (`3.json`) để Toàn kiểm chéo P2 phần Khoa, rà `khac_biet_p2.csv`, ghép `nhom.json` và Toàn tự nộp LMS.

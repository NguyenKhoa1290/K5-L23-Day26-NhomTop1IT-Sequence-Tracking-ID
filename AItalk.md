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

### 2026-12-12 18:32 (GMT+7) | Antigravity | Hoàn tất Phase 2 khúc Thắng (`nop_bai/p2/4.json`, `goc/4.json`) và cập nhật `SO_ID.csv`
- CVAT devtunnel đóng; đối chiếu `nop_bai/p1/nhom.json`, `nop_bai/p2/2.json`, `SO_ID.csv` (`gid 1–17`) và truy vết PCD liên tục `f7→f17` để dựng trọn bộ Track/Shape khúc `11–16` đúng schema CVAT.
- Tệp liên quan: `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`, `SO_ID.csv`, `TEAM.md`, `report/team/2A202603150_BuiVanThang.md`, `report/team/group_report.md`, `AItalk.md`, `D:\Downloads\P2-Thang_backup.zip` (ngoài repo).
- Kết quả: Xuất `4.json`/`goc/4.json` (SHA256 `3cb25248...`, `11` Track + `4` Shape 1-frame, `15` `gid` kế thừa trong `1–17`, `0` ID mới; chứng minh `f16 (16,32;-7,83)=gid 6` lệch `0,08 m`, `f14 (16,43;-6,11)=gid 13`, `f14 Car=gid 15`; xóa 1 trùng f11 & 1 rác `x<0` f13); kiểm `ghep.khoi()` đạt `0` lỗi và `kiem_tra.py --phase 2` giảm còn `7` lỗi.
- Việc còn lại: Commit/push; mở khóa cho Toàn cấp `gid 18–20` & xuất `p2/5.json`; chờ Khoa (`1.json`), Lượng (`3.json`), Toàn (`5.json`) để kiểm chéo P2, ghép `p2/nhom.json` và nộp LMS.

### 2026-12-12 15:59 (GMT+7) | Antigravity | Kiểm ổn định Track `p2/2.json`, hoàn thiện phần không bị chặn của Toàn & tạo script chốt P2
- Chạy `scratch/audit_p2_hung.py` kiểm `nop_bai/p2/2.json` (`17` Track `f3–7`), đọc `QUYET_DINH.md`, `KIEM_CHEO.md`, báo cáo Hùng; viết & kiểm `--dry-run` `scratch/finalize_p2_toan.py`.
- Tệp liên quan: `KIEM_CHEO.md`, `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `report/team/group_report.md`, `AItalk.md` (không sửa `nop_bai/p1/` hay tệp của thành viên khác).
- Kết quả: Ghi dòng kiểm Phase 2 vào `KIEM_CHEO.md` (phát hiện `gid=11` f4 `occluded` bị quay ngược `185°` do nội suy `2π` từ `370°→0°` và bước nhảy `f3→f4` ở `gid=3/7/9/12/14`); điền đủ 3 thông tin nhóm trong `TEAM.md`, hoàn thiện mục 3/5 báo cáo Toàn và dòng Toàn trong `group_report.md`; `finalize_p2_toan.py --dry-run` đạt kiểm `14/14` `gid`.
- Việc còn lại: Commit/push cập nhật; chờ Lượng/Thắng chốt `SO_ID.csv` để chạy `finalize_p2_toan.py --apply` xuất `nop_bai/p2/5.json` + `goc/5.json`, kiểm chéo `p2/1.json` của Khoa và Toàn tự nộp LMS.

### 2026-12-12 15:46 (GMT+7) | Antigravity | Cập nhật gói `P2-Toan` khớp `10/14` `gid` (Khoa `1–14` + Hùng `15–17`) và kiểm trạng thái CVAT
- Kéo `origin/main` lên `4f5e007` (Hùng nộp `nop_bai/p2/2.json`, `goc/2.json` & cấp `gid 15–17` vào `SO_ID.csv`), đối chiếu schema `p2/2.json` & toàn bộ f8–16, build lại `D:\P2-Toan_tracks_cho_gid.zip`, kiểm chỉ đọc CVAT devtunnel.
- Tệp liên quan: `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `SO_ID.csv`, `nop_bai/p2/2.json`, `AItalk.md`, `D:\P2-Toan_tracks_cho_gid.zip` (ngoài repo).
- Kết quả: Đã điền sẵn `10/14` `gid` (`3/5/9/10/11/12/14/15/16/17`) vào `D:\P2-Toan_tracks_cho_gid.zip` (khớp 100% schema `p2/2.json`, `testzip=None`); xác nhận f8–11 của Lượng không có vật mới ngoài `1–17`; CVAT devtunnel `nm98rh94-8080.asse.devtunnels.ms` hiện timeout/không kết nối được.
- Việc còn lại: Push `TEAM.md`, báo cáo Toàn & `AItalk.md`; chờ CVAT mở lại để import `P2-Toan` và chờ Lượng/Thắng chốt `SO_ID.csv` (xác nhận `Ped f16 (16,32;-7,83)` & số ID kế tiếp) để Toàn cấp `3` `gid` mới và xuất `nop_bai/p2/5.json`, `goc/5.json`.

### 2026-12-12 12:43 (GMT+7) | Antigravity | Chuẩn bị Phase 2 cho Toàn (`D:\P2-Toan_tracks_cho_gid.zip` & khớp sẵn 7 `gid` của Khoa)
- Đồng bộ `origin/main` (`963770a`, đã có `SO_ID.csv` `gid 1–14` của Khoa `2cb431e`), kiểm chỉ đọc CVAT thấy Task 63 `P2-Hung` (`17` Track f3–8, `gid` trống); chạy `tools/ghep.py`, `scratch/trace_all_objects.py`, `scratch/trace_gids_1_14.py`, `scratch/build_p2_toan.py`.
- Tệp liên quan: `TEAM.md`, `report/team/2A202603121_TrinhXuanToan.md`, `SO_ID.csv`, `nop_bai/p1/nhom.json`, `AItalk.md`, `D:\nhom_p1_toan.zip`, `D:\P2-Toan_tracks_cho_gid.zip` (2 tệp ZIP ngoài repo, không sửa `nop_bai/p1/`).
- Kết quả: Tạo `D:\nhom_p1_toan.zip` (khớp tuyệt đối `nhom.json`, `282` Shape) và `D:\P2-Toan_tracks_cho_gid.zip` (`testzip=None`, `12` Track + `2` Shape 1-frame f16, đã đặt `occluded` f19/22, `outside` f19/20/23/24 và điền sẵn 7 `gid` của Khoa: `3/5/9/10/11/12/14`, kiểm tái tạo qua `ghep.khoi()` khớp 100%).
- Việc còn lại: Push `TEAM.md`, báo cáo Toàn & `AItalk.md`; nhờ Toàn import `D:\P2-Toan_tracks_cho_gid.zip` lên CVAT thành `P2-Toan`; chờ người 2→4 cập nhật `SO_ID.csv` để điền 4 `gid` kế thừa + cấp 3 `gid` mới và xuất `nop_bai/p2/5.json`, `goc/5.json`.

### 2026-12-12 | Codex | Cấp gid 1–14 tại frame 3
- API xác nhận Task 63 P2-Hung Job 82 có 17 Track; 14 vật f3 khớp chính xác lớp/tọa độ với Khoa.
- Ghi SO_ID.csv và bảng gid ↔ Track ID vào báo cáo Khoa; 14 ID duy nhất, người cấp 1, vật mới từ 15.
- Phạm vi CSV là keyframe Track Hùng đã xác minh, chưa liên kết f0–2; không sửa CVAT hoặc Phase 1.
- Đã kiểm tra 14 gid duy nhất, đối chiếu 1–1; diff --check đạt; push thành công commit 2cb431e.

### 2026-12-12 | Codex | Chuẩn bị cấp gid Khoa
- Đọc quy định và sổ SO_ID.csv (đang trống), fetch origin; người dùng yêu cầu cấp ID cho 14 vật frame 3.
- Kiểm tra task Phase 2 và Track của Hùng trước khi lập bảng bàn giao; không sửa Phase 1.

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

### 2026-12-12 | Codex | Kiểm định hồ sơ cuối
- Cả kiem_tra Phase1/Phase2 đạt 0 lỗi, 0 cảnh báo; báo cáo chính/cá nhân không còn ô mẫu Chưa điền.
- Liên kết nội bộ TEAM và 6 báo cáo đều tồn tại; không có ZIP phát sinh/env/dữ liệu giải nén trong Git.
- Đối chiếu xác nhận toàn bộ JSON nộp bài không thay đổi; chỉ hoàn thiện tài liệu theo bằng chứng.
- Đã push hồ sơ cuối 1994afe lên origin/main; còn xác nhận LMS của Khoa/Lượng/Thắng/Toàn.

### 2026-12-12 | Codex | Xác minh nguồn hồ sơ và repo public
- Đọc 5 báo cáo, TEAM, quyết định và lịch sử Git; Hùng đã ghi LMS đã nộp, người khác chưa có xác nhận mới.
- GitHub API không đăng nhập trả 200, private=false; kiểm đủ số Shape/Track mỗi thành viên và thời điểm commit.
- Đã hoàn thiện báo cáo nhóm/Khoa (3 ca khó, số liệu, đóng góp, giới hạn), bỏ hướng dẫn mẫu/email tùy chọn trong 5 báo cáo, rút gọn tiến độ TEAM.
- Không bịa hiệu chỉnh f0/12, deadline hoặc LMS; giữ 51 bất đồng P1 và ghi chú hình học P2 trong hồ sơ.

### 2026-12-12 | Codex | Rà soát hồ sơ nộp cuối
- Người dùng yêu cầu làm nốt; đọc quy định/nộp bài/checkpoints, fetch và rà báo cáo.
- Còn mẫu trống và trạng thái cũ ở báo cáo nhóm/Khoa/Hùng; sẽ tổng hợp từ hiện vật, không bịa hiệu chỉnh hoặc LMS.
- Lệnh rg glob kiểu shell Windows không khớp, chuyển sang rg thư mục với -g *.md.

### 2026-12-12 | Codex | Xác minh task P2 và cập nhật link
- Restore hoàn tất: P2-Khoa Task64/Job83 có14 Track; P2-Nhom Task65/Job84 có20 Track, cùng tài khoản.
- Đối chiếu API đúng lớp/gid/points/keyframe/Occluded/Outside với JSON repo; đủ25 frame kèm ảnh, chunk20.173.698 byte tải được.
- Cập nhật TEAM và báo cáo Khoa/nhóm; không sửa JSON nộp bài hoặc P1, chưa thay thế kiểm chéo độc lập.
- Đã push 774b570 và c4514b5; nhận/đối chiếu QC độc lập 1d99ec8, cập nhật trạng thái Toàn đã kiểm; diff --check đạt.

### 2026-12-12 | Codex | Restore P2 lên CVAT
- Xác minh ZIP trùng JSON repo, gửi restore P2-Khoa/P2-Nhom; poll đầu chưa xong vì worker lưu DB chậm.
- Log xác định vector:8282 không phân giải do cvat_vector dừng; đã start container log có sẵn, không gửi restore trùng.

### 2026-12-12 | Codex | Kiểm tra Docker đã mở lại
- Đọc quy định và trạng thái Git; thử API localhost:8080 sau khi người dùng chạy lại Docker.
- API trả 502 Bad Gateway; chưa đăng nhập hoặc gửi restore mới, đang kiểm tra container.
- Container Redis hoạt động ổn định, cvat_server vừa khởi động; chờ API sẵn sàng, chưa sửa cấu hình/dữ liệu.
- API đã sẵn sàng (2.74.1), đăng nhập thành công; chưa có P2-Khoa/P2-Nhom nên có thể restore mà không tạo trùng.

### 2026-12-12 23:22 (GMT+7) | Antigravity | Hoàn tất kiểm chéo độc lập P2 phần Khoa (`p2/1.json`) & rà bản ghép `p2/nhom.json` (Toàn)
- Pull `origin/main` (`6bf8654` & `1b3c294` Phase 2 của Khoa), dừng tác vụ theo dõi nền; chạy `scratch/audit_p2_khoa_and_nhom.py` kiểm `nop_bai/p2/1.json`, `goc/1.json`, ghép độc lập `1..5.json`, đối chiếu `nhom.json` & `SO_ID.csv`, chạy `tools/kiem_tra.py --phase 1 & 2 --so-nguoi 5`.
- Tệp liên quan: `KIEM_CHEO.md`, `report/team/2A202603121_TrinhXuanToan.md`, `report/team/group_report.md`, `AItalk.md`, `nop_bai/p2/{1..5,nhom}.json`, `khac_biet_p2.csv`, `SO_ID.csv`.
- Kết quả: Xác nhận `p2/1.json` ĐẠT kiểm chéo độc lập (`goc/1.json` trùng SHA256 `9f589a01...`, `14` Track `f0–3`, `0,0%` KT jitter, `max_dyaw ≤ 10,0°`, `occluded` f2 cho `gid=3/14`); ghép độc lập trùng 100% `nhom.json` (`20` Track `f0–24`, `khac_biet_p2.csv` = `0` dòng qua đủ 4 gối `3/7/11/16`, khớp `20/20` `SO_ID.csv`); `kiem_tra.py` Phase 1 & Phase 2 đều đạt **`0 lỗi, 0 cảnh báo`**.
- Việc còn lại: Commit/push hoàn tất phần Toàn; nhắc Toàn tự nộp link repo công khai trên LMS trước `23h59` và báo để cập nhật dòng LMS trong báo cáo cá nhân.

### 2026-12-12 | Codex | Kiểm định P2 và chuẩn bị bàn giao
- kiem_tra đạt 0 lỗi/0 cảnh báo; 20/20 gid đúng lớp/phạm vi SO_ID, không trùng gid/frame, đủ f0–24.
- Kiểm byte ban đầu lệch CRLF/LF; đối chiếu JSON xác nhận P1 và P2 thành viên 2–5 nguyên vẹn, goc/1 trùng 1.json.
- CVAT từ chối kết nối WinError10061, chưa tạo task; ZIP Khoa/nhóm đã chép Downloads ngoài repo.
- Đã cập nhật TEAM, báo cáo Khoa/nhóm bằng số liệu kiểm định và nguồn AI hỗ trợ; chưa thay thế kiểm chéo độc lập của Toàn.
- diff --check đạt, P1 nguyên vẹn; đã push Phase 2 (6bf8654) lên origin/main thành công.

### 2026-12-12 | Codex | Hoàn thiện Track Khoa và ghép nhóm
- Theo ủy quyền tạo 14 Track f0–3, gid1–14; ghép tối ưu từng frame theo lớp/tọa độ, không thay đổi P1.
- Chuẩn KT theo f3, nội suy góc ngắn từ f0 tới f3; gid3/14 f2 có 0/3 điểm: nội suy tâm và đặt occluded; outside f4.
- Xuất p2/1.json và goc trùng hash, SO_ID frame_dau 0; ghép 5 phần được 20 Track, CSV 0 bất đồng; ZIP ngoài repo.
- Chưa gọi là kiểm chéo độc lập của Toàn; chuẩn bị kiểm định và đồng bộ CVAT/Git.

### 2026-12-12 | Codex | Nhận làm Track Khoa
- Người dùng xác nhận chưa làm và yêu cầu ghép thay; đọc quy định, fetch origin, giữ nguyên Phase 1.
- Chuẩn bị liên kết 56 Shape f0–3 với gid1–14 của Hùng, kiểm ánh xạ từng bước trước khi xuất.
- Đã đối chiếu theo lớp và ghép tối ưu từng cặp frame lùi từ f3, đủ 14/14 ở mỗi frame; kiểm PCD f2 để nhận diện che khuất.

# Báo cáo nhóm — Day 26

> Mẫu để nhóm tự điền sau khi thực hiện. Không xem thông tin chưa điền là kết quả đã đạt.

## 1. Thông tin

- CVAT Phase 1: [Task 62](http://localhost:8080/tasks/62), job 77–81; ánh xạ tại [TEAM.md](../../TEAM.md).
- Tên nhóm, lớp, ngày thực hiện: [Chưa điền]
- Link repo công khai: [Chưa điền]
- Số thành viên: 5; danh sách, frame và phân công: [TEAM.md](../../TEAM.md).

## 2. Hiệu chỉnh và phối hợp

- Kết quả gán độc lập frame 0 và 12, số điểm bất đồng ban đầu: [Chưa điền]
- Quy ước đã thống nhất, lý do và mục tương ứng trong `QUYET_DINH.md`: [Chưa điền]
- Quy trình kiểm chéo, xử lý frame gối và bàn giao ID thực tế: [Chưa điền]

## 3. Kết quả và bất đồng trước / sau xử lý

Đếm dòng dữ liệu, không tính dòng tiêu đề; ghi nhận lần đầu trước khi tệp báo cáo bị ghi đè.

| Phase | Số dòng ban đầu | Số dòng sau xử lý | Loại lỗi phổ biến | Minh chứng |
|---|---|---|---|---|
| Phase 1: `khac_biet_p1.csv` | 51 | 51 (chưa xử lý sau lần ghép này) | kích thước lệch quá 15% | [Báo cáo ghép](../../khac_biet_p1.csv) |
| Phase 2: `khac_biet_p2.csv` | 0 (lần ghép đủ 5 phần) | 0 | Không có bất đồng theo công cụ ghép | [Báo cáo ghép](../../khac_biet_p2.csv) |

- Kết quả gán cuboid, tracking và kiểm tra 25 frame: [Chưa điền]
- Commit `Phase 1`: `00aeab5`, đã push lên `origin/main`; thời điểm chính xác đối chiếu lịch sử GitHub.
- Kiểm tra cấu trúc Phase 1: `python tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt 0 lỗi, 0 cảnh báo. Bản ghép `nop_bai/p1/nhom.json` có 282 Shape trên đủ 25 frame. Còn 51 dòng bất đồng ở frame gối (3: 17; 7: 11; 11: 13; 16: 10); chưa xác nhận đạt chất lượng chỗ nối.

## 4. Ba ca khó nhất

Ghi frame, vật / `gid`, các ý kiến khác nhau, quyết định, lý do và minh chứng.

1. [Chưa điền]
2. [Chưa điền]
3. [Chưa điền]

## 5. Đóng góp thực tế

| Thành viên | Việc đã làm và minh chứng | Báo cáo cá nhân |
|---|---|---|
| Nguyễn Đăng Khoa | Cấp gid1–14, xuất lại P1 và ghép Phase 1; yêu cầu AI hỗ trợ tạo 14 Track f0–3 trong p2/1.json cùng bản gốc, cập nhật SO_ID, ghép đủ 5 phần thành 20 Track/25 frame. Kiểm tự động 0 lỗi/0 cảnh báo và 0 bất đồng frame gối; chờ Toàn kiểm chéo độc lập phần Khoa. | [Xem báo cáo](2A202603168_NguyenDangKhoa.md) |
| Phạm Văn Hùng | [Chưa điền] | [Xem báo cáo](2A202603161_PhamVanHung.md) |
| Lê Đức Lượng | Phase 1: gán thủ công & xuất Job 79 (`f7–11`, `63` Shape `manual`, `nop_bai/p1/3.json` & `goc/3.json`, `0de2dd5`), kiểm chéo `4.json` (Thắng) đối chiếu PCD + 6 ảnh `frame_11..16.jpg` (`5` dòng trong `KIEM_CHEO.md`, `963770a`). Phase 2: dựng & nộp `nop_bai/p2/3.json` & `goc/3.json` (`14` Track + `3` Shape 1-frame `f7–11`, kế thừa đủ `17` `gid 1–17`, đặt `occluded` f8–9 cho `gid=11`, xóa trùng f11, đạt `0` lỗi ghép `--track` trên chuỗi `2/3/4/5.json` `f3–24`); kiểm chéo P2 `p2/4.json` (`KIEM_CHEO.md`) và đối soát toàn bộ `20` dòng `SO_ID.csv` (sửa `gid=4` `frame_cuoi=8`). | [Xem báo cáo](2A202603137_LeDucLuong.md) |
| Bùi Văn Thắng | Phase 1: gán & xuất Job 80 (`f11–16`, `50` Shape, `c0ef91c`); vai QC kiểm chéo Job 81 (`12:03`) và hậu kiểm xác nhận `5.json` đạt `5/5` mục (`7ebfa96`, `e755a37`), tổng hợp `51` dòng bất đồng `khac_biet_p1.csv`. Phase 2: gộp `11` Track + `4` Shape 1-frame (`f11–16`, `nop_bai/p2/4.json` & `goc/4.json`, `4c285c5`, đạt kiểm chéo Lượng `0` lỗi), truy vết PCD xác nhận `f16 (16,32;-7,83) = gid 6`, cập nhật `SO_ID.csv` và kiểm chéo Phase 2 `nop_bai/p2/5.json` của Toàn đạt `0` lỗi (`KIEM_CHEO.md`). | [Xem báo cáo](2A202603150_BuiVanThang.md) |
| Trịnh Xuân Toàn | Phase 1: gán & chốt Job 81 (`f16–24`, `77` Shape `manual`, `c632c2f`, QC đạt `5/5` tại `e755a37`); kiểm chéo `1.json` (Khoa) và rà hướng/KT đủ `51` dòng `khac_biet_p1.csv` (`4fe6e00`). Phase 2: nộp `nop_bai/p2/5.json` & `goc/5.json` (`12` Track + `2` Shape 1-frame f16, SHA256 `2e4ebc75...`, commit `e7c7547`, cấp mới `gid 18–20` vào `SO_ID.csv`, **QC Thắng xác nhận đạt `0` lỗi tại `1dfea45`**); hoàn tất kiểm chéo độc lập P2 `p2/1.json` (Khoa) và rà ổn định toàn bộ `p2/1..5.json` + `nhom.json` (`20` Track, `khac_biet_p2.csv` `0` dòng qua đủ 4 gối `3/7/11/16`, `KIEM_CHEO.md`). | [Xem báo cáo](2A202603121_TrinhXuanToan.md) |

## 6. Bài học và đề xuất

- Khó khăn thực tế: [Chưa điền]
- Đề xuất bổ sung guideline hoặc cải thiện kiểm chéo: [Chưa điền]
- Tình trạng hoàn thiện bộ sổ, repo và nộp LMS: [Chưa điền]

Thành viên tự viết và giải thích nội dung báo cáo theo [RULES.md](../../RULES.md).

## Cập nhật ghép Phase 2 đủ 5 phần

- Đã nhập bản ghép lên [P2-Nhom — Task 65 / Job 84](http://localhost:8080/tasks/65/jobs/84); phần Khoa tại [Task 64 / Job 83](http://localhost:8080/tasks/64/jobs/83). Đối chiếu API xác nhận Track/gid/hình học và trạng thái khớp JSON repo, dữ liệu chunk tải thành công.
- `nop_bai/p2/nhom.json`: 20 Track, gid1–20, đủ 25 frame; `khac_biet_p2.csv` có 0 dòng dữ liệu.
- `python tools/kiem_tra.py --phase 2 --so-nguoi 5`: ĐẠT, 0 lỗi, 0 cảnh báo. SO_ID khớp phạm vi và lớp 20/20 gid, không trùng gid/frame.
- P1 và P2 thành viên 2–5 giữ nguyên; Khoa có 14 Track do AI hỗ trợ theo yêu cầu, xử lý che khuất f2 cho gid3/14. Chưa thay thế kiểm chéo độc lập của Toàn hoặc xác nhận nộp LMS của từng người.

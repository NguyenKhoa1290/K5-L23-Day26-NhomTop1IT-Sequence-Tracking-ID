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
| Phase 2: `khac_biet_p2.csv` | [Chưa điền] | [Chưa điền] | [Chưa điền] | [Chưa điền] |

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
| Nguyễn Đăng Khoa | [Chưa điền] | [Xem báo cáo](2A202603168_NguyenDangKhoa.md) |
| Phạm Văn Hùng | [Chưa điền] | [Xem báo cáo](2A202603161_PhamVanHung.md) |
| Lê Đức Lượng | [Chưa điền] | [Xem báo cáo](2A202603137_LeDucLuong.md) |
| Bùi Văn Thắng | [Chưa điền] | [Xem báo cáo](2A202603150_BuiVanThang.md) |
| Trịnh Xuân Toàn | [Chưa điền] | [Xem báo cáo](2A202603121_TrinhXuanToan.md) |

## 6. Bài học và đề xuất

- Khó khăn thực tế: [Chưa điền]
- Đề xuất bổ sung guideline hoặc cải thiện kiểm chéo: [Chưa điền]
- Tình trạng hoàn thiện bộ sổ, repo và nộp LMS: [Chưa điền]

Thành viên tự viết và giải thích nội dung báo cáo theo [RULES.md](../../RULES.md).

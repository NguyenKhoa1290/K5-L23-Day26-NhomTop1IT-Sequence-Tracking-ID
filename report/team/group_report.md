# Báo cáo nhóm — Day 26

> Báo cáo tổng hợp từ hiện vật đã nộp, sổ quyết định, biên bản kiểm chéo và lịch sử Git; phân biệt kết quả kiểm tra tự động với xác nhận nộp LMS.

## 1. Thông tin

- CVAT Phase 1: [Task 62](http://localhost:8080/tasks/62), job 77–81; ánh xạ tại [TEAM.md](../../TEAM.md).
- Tên nhóm: NhomTop1IT; lớp theo TEAM.md: K5-L23; ngày thực hiện ghi nhận trong hồ sơ: 12/12/2026.
- Repo công khai: [K5-L23-Day26-NhomTop1IT-Sequence-Tracking-ID](https://github.com/NguyenKhoa1290/K5-L23-Day26-NhomTop1IT-Sequence-Tracking-ID). Đã xác minh GitHub API không đăng nhập: HTTP 200, private=false, fork=true.
- Số thành viên: 5; danh sách, frame và phân công: [TEAM.md](../../TEAM.md).

## 2. Hiệu chỉnh và phối hợp

- Hiệu chỉnh frame 0 và 12: chưa có bảng kết quả độc lập của cả 5 người hoặc số bất đồng ban đầu trong hồ sơ. Báo cáo Hùng ghi nhóm chia khúc ngay từ đầu và thống nhất qua frame gối; không coi 51 dòng báo cáo ghép là số bất đồng của buổi hiệu chỉnh.
- Quy ước theo [QUYET_DINH.md](../../QUYET_DINH.md): #1 xếp xe buýt vào Van theo xác nhận nhóm; #2 chỉ gán vật thấy trong ảnh camera; #3 xe tối màu ngược chiều xếp Van; #4 người đi bộ vẽ ôm sát đám điểm.
- Kiểm chéo theo vòng Khoa → Hùng → Lượng → Thắng → Toàn → Khoa, ghi tại [KIEM_CHEO.md](../../KIEM_CHEO.md). Khúc gối tại 3/7/11/16. Cấp gid tuần tự: Khoa 1–14, Hùng 15–17, Toàn 18–20; Lượng và Thắng kế thừa, đối soát sổ theo từng khúc.

## 3. Kết quả và bất đồng trước / sau xử lý

Đếm dòng dữ liệu, không tính dòng tiêu đề; ghi nhận lần đầu trước khi tệp báo cáo bị ghi đè.

| Phase | Số dòng ban đầu | Số dòng sau xử lý | Loại lỗi phổ biến | Minh chứng |
|---|---|---|---|---|
| Phase 1: `khac_biet_p1.csv` | 51 | 51 (chưa xử lý sau lần ghép này) | kích thước lệch quá 15% | [Báo cáo ghép](../../khac_biet_p1.csv) |
| Phase 2: `khac_biet_p2.csv` | 0 (lần ghép đủ 5 phần) | 0 | Không có bất đồng theo công cụ ghép | [Báo cáo ghép](../../khac_biet_p2.csv) |

- Phase 1: 282 Shape/25 frame, commit 00aeab5 lúc 12:30:51 GMT+7. Phase 2: 20 Track/25 frame, commit 6bf8654 lúc 23:18:54 GMT+7. Đây là thời gian commit theo Git, không phải bằng chứng thời điểm push hoặc việc đạt mốc phút 130 vì chưa có giờ bắt đầu buổi lab.
- Commit `Phase 1`: `00aeab5`, đã push lên `origin/main`; thời điểm chính xác đối chiếu lịch sử GitHub.
- Kiểm tra cấu trúc Phase 1: `python tools/kiem_tra.py --phase 1 --so-nguoi 5` đạt 0 lỗi, 0 cảnh báo. Bản ghép `nop_bai/p1/nhom.json` có 282 Shape trên đủ 25 frame. Còn 51 dòng bất đồng ở frame gối (3: 17; 7: 11; 11: 13; 16: 10); chưa xác nhận đạt chất lượng chỗ nối.

## 4. Ba ca khó nhất

Ghi frame, vật / `gid`, các ý kiến khác nhau, quyết định, lý do và minh chứng.

1. **Phân lớp xe lớn/xe ngược chiều:** xe buýt và xe tối màu có cách gán khác nhau giữa các khúc. Nhóm chốt Van tại QUYET_DINH #1/#3; Khoa xuất lại 1.json từ 4 Van lên 8 Van (0e90ee8). Phase 1 vẫn có sai lệch hình học ở chỗ nối, được ghi nguyên trạng trong CSV và biên bản.
2. **Người đi bộ mất điểm ở f2 của Khoa:** hai khối thuộc gid3/14 chỉ có 0/3 điểm LiDAR trong khối P1. Theo yêu cầu Khoa, AI tạo Track chung, nội suy tâm f1→f3 và bật Occluded ở f2; dùng gid cũ. Toàn kiểm chéo độc lập tại 1d99ec8, bản Khoa có 14 Track và không lỗi ghép gối f3.
3. **Tái xuất hiện và bàn giao ID qua nhiều khúc:** gid11 bị che ở f4 (Hùng), f8–9 (Lượng); xe Car gid15 xuất hiện lại ở khúc Thắng/Toàn. Hồ sơ cá nhân và SO_ID ghi nhận giữ ID, đánh dấu Occluded/Outside theo trạng thái; Toàn kiểm ghép độc lập 5 tệp tạo đúng 20 Track, không đổi lớp hoặc trùng gid cùng frame. Các biến thiên hình học kế thừa P1 vẫn được ghi trong KIEM_CHEO.

## 5. Đóng góp thực tế

| Thành viên | Việc đã làm và minh chứng | Báo cáo cá nhân |
|---|---|---|
| Nguyễn Đăng Khoa | Cấp gid1–14, xuất lại P1 và ghép Phase 1; yêu cầu AI hỗ trợ tạo 14 Track f0–3 trong p2/1.json cùng bản gốc, cập nhật SO_ID, ghép đủ 5 phần thành 20 Track/25 frame. Kiểm tự động 0 lỗi/0 cảnh báo và 0 bất đồng frame gối; Toàn đã kiểm chéo độc lập tại 1d99ec8. | [Xem báo cáo](2A202603168_NguyenDangKhoa.md) |
| Phạm Văn Hùng | P1: 84 Shape f3–7, gốc 63 Shape; bổ sung vật thiếu và chốt QUYET_DINH #2–#4. P2: 17 Track f3–7, nhận gid1–14 và cấp 15–17, xử lý Occluded gid11 f4; nộp p2/2.json cùng bản gốc (f2afee1). Kiểm chéo phần Lượng, ghi các lỗi vào KIEM_CHEO. | [Xem báo cáo](2A202603161_PhamVanHung.md) |
| Lê Đức Lượng | Phase 1: gán thủ công & xuất Job 79 (`f7–11`, `63` Shape `manual`, `nop_bai/p1/3.json` & `goc/3.json`, `0de2dd5`), kiểm chéo `4.json` (Thắng) đối chiếu PCD + 6 ảnh `frame_11..16.jpg` (`5` dòng trong `KIEM_CHEO.md`, `963770a`). Phase 2: dựng & nộp `nop_bai/p2/3.json` & `goc/3.json` (`14` Track + `3` Shape 1-frame `f7–11`, kế thừa đủ `17` `gid 1–17`, đặt `occluded` f8–9 cho `gid=11`, xóa trùng f11, đạt `0` lỗi ghép `--track` trên chuỗi `2/3/4/5.json` `f3–24`); kiểm chéo P2 `p2/4.json` (`KIEM_CHEO.md`) và đối soát toàn bộ `20` dòng `SO_ID.csv` (sửa `gid=4` `frame_cuoi=8`). | [Xem báo cáo](2A202603137_LeDucLuong.md) |
| Bùi Văn Thắng | Phase 1: gán & xuất Job 80 (`f11–16`, `50` Shape, `c0ef91c`); vai QC kiểm chéo Job 81 (`12:03`) và hậu kiểm xác nhận `5.json` đạt `5/5` mục (`7ebfa96`, `e755a37`), tổng hợp `51` dòng bất đồng `khac_biet_p1.csv`. Phase 2: gộp `11` Track + `4` Shape 1-frame (`f11–16`, `nop_bai/p2/4.json` & `goc/4.json`, `4c285c5`, đạt kiểm chéo Lượng `0` lỗi), truy vết PCD xác nhận `f16 (16,32;-7,83) = gid 6`, cập nhật `SO_ID.csv` và kiểm chéo Phase 2 `nop_bai/p2/5.json` của Toàn đạt `0` lỗi (`KIEM_CHEO.md`). | [Xem báo cáo](2A202603150_BuiVanThang.md) |
| Trịnh Xuân Toàn | Phase 1: gán & chốt Job 81 (`f16–24`, `77` Shape `manual`, `c632c2f`, QC đạt `5/5` tại `e755a37`); kiểm chéo `1.json` (Khoa) và rà hướng/KT đủ `51` dòng `khac_biet_p1.csv` (`4fe6e00`). Phase 2: nộp `nop_bai/p2/5.json` & `goc/5.json` (`12` Track + `2` Shape 1-frame f16, SHA256 `2e4ebc75...`, commit `e7c7547`, cấp mới `gid 18–20` vào `SO_ID.csv`, **QC Thắng xác nhận đạt `0` lỗi tại `1dfea45`**); hoàn tất kiểm chéo độc lập P2 `p2/1.json` (Khoa) và rà ổn định toàn bộ `p2/1..5.json` + `nhom.json` (`20` Track, `khac_biet_p2.csv` `0` dòng qua đủ 4 gối `3/7/11/16`, `KIEM_CHEO.md`). | [Xem báo cáo](2A202603121_TrinhXuanToan.md) |

## 6. Bài học và đề xuất

- Khó khăn ghi trong hồ sơ: backup chung chứa nhiều job cần tách đúng phần; point cloud dùng tọa độ thế giới; lệch hướng/kích thước giữa các khúc; lỗi nội suy góc qua 360°; Docker/Redis/vector và tunnel làm gián đoạn xuất nhập. Giải pháp, mốc khắc phục xem báo cáo cá nhân và AItalk.md.
- Đề xuất: thực hiện và lưu đủ hiệu chỉnh frame 0/12 trước chia khúc; thống nhất hệ tọa độ, lớp và kích thước tham chiếu; kiểm frame gối trước chốt Phase 1; chuẩn hóa góc nội suy; lưu bản gốc trước sửa; cập nhật SO_ID tuần tự và tách đúng job khi xuất backup.
- Hiện vật: đủ 22 JSON P1/P2 (mỗi phase 5 bản cá nhân, 5 bản gốc, 1 bản nhóm), 3 sổ, 5 báo cáo cá nhân và báo cáo nhóm. LMS: báo cáo Hùng ghi đã nộp; Khoa chưa xác nhận; Lượng/Thắng/Toàn đang ghi chưa nộp. Mỗi người tự nộp link repo công khai bằng tài khoản riêng theo SUBMISSION.md; chưa có bằng chứng cả nhóm đã nộp.

Thành viên tự viết và giải thích nội dung báo cáo theo [RULES.md](../../RULES.md).

## Cập nhật ghép Phase 2 đủ 5 phần

- Đã nhập bản ghép lên [P2-Nhom — Task 65 / Job 84](http://localhost:8080/tasks/65/jobs/84); phần Khoa tại [Task 64 / Job 83](http://localhost:8080/tasks/64/jobs/83). Đối chiếu API xác nhận Track/gid/hình học và trạng thái khớp JSON repo, dữ liệu chunk tải thành công.
- `nop_bai/p2/nhom.json`: 20 Track, gid1–20, đủ 25 frame; `khac_biet_p2.csv` có 0 dòng dữ liệu.
- `python tools/kiem_tra.py --phase 2 --so-nguoi 5`: ĐẠT, 0 lỗi, 0 cảnh báo. SO_ID khớp phạm vi và lớp 20/20 gid, không trùng gid/frame.
- P1 và P2 thành viên 2–5 giữ nguyên; Khoa có 14 Track do AI hỗ trợ theo yêu cầu, xử lý che khuất f2 cho gid3/14. Toàn đã kiểm chéo độc lập tại 1d99ec8; xác nhận LMS vẫn theo từng thành viên.

## Giới hạn của kết quả kiểm định

Số 0 lỗi của tools/kiem_tra.py xác nhận cấu trúc hồ sơ; 0 bất đồng của tools/ghep.py xác nhận các cặp tại frame gối theo ngưỡng công cụ. Hai kết quả này không bảo đảm mọi khối/Track đều khít hoặc hướng và kích thước ổn định toàn chuỗi. Phase 1 còn 51 dòng bất đồng tại mốc chốt; các biến thiên nội bộ và bước chuyển f3→f4 kế thừa P1 được giữ nguyên ghi chú trong KIEM_CHEO.md. Không sửa P1 sau commit chốt, không tự sửa hồ sơ gốc hoặc ghi các lỗi đó đã biến mất.

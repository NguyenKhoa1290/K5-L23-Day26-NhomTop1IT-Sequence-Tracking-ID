# Báo cáo cá nhân — Trịnh Xuân Toàn — 2A202603121

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 81](http://localhost:8080/tasks/62/jobs/81); tài khoản dùng chung theo phân công.
- Họ tên: Trịnh Xuân Toàn
- MSSV: 2A202603121
- Email: [Tự điền nếu cần]
- STT / tệp JSON: 5 / `5.json`
- Frame phụ trách: 16–24 (tính cả frame gối)
- Vai trò: Kiểm tra hướng và kích thước, đặc biệt tại frame gối
- Kiểm chéo phần của: Nguyễn Đăng Khoa

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: [Chưa điền]
- Phase 1:
  - Gán cuboid trên Job 81 (Task 62, frame `16–24`), tự rà 2 vòng qua backup `11:08` (`236` khối) và backup `11:47` (`89` Cuboid Shape: `17/19/8/6/7/9/8/7/8`; `48 manual`, `37 auto`, `4 semi-auto`; `0` Track; `gid` trống).
  - Đã xóa sạch `53` khối `x < 0`, bỏ khối `0` điểm lơ lửng ở frame 19 và đổi xe buýt sang `Van`; xác minh lại theo quỹ đạo xe ghi hình thực (`x_ego ≈ +9,9 → +16,9 m` ở frame `16–24`) và 9 ảnh camera `frame 16–24` cho thấy xe buýt (`28,6–30,3 m`), xe đỗ xa `(39,6; 6,7)` (`23,4–26,6 m`) và 2 người đi bộ xa (`31–39 m`) đều nằm trong phạm vi `≤ 40 m`.
  - Đang chờ xử lý nốt các lỗi phát hiện ở vòng kiểm `11:47` trước khi xuất `nop_bai/p1/goc/5.json` và `nop_bai/p1/5.json`: xóa vật thừa đã ra khỏi ảnh camera (f16–17, f20–24) và 2 cặp trùng (f16 `#14/#15`, f17 `#29/#34`), xoay lại hướng xe buýt `178° → ~0°`, ổn định hướng 3 người đi bộ bên phải quanh `±180°`, hạ cao độ Pedestrian `#55` f20 (`zbot = +1,27 m`), đặt `truncated = có` ở mép ảnh và thống nhất lớp `Van` cho xe VW T4 xanh.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Kiểm chéo 2 vòng phần Nguyễn Đăng Khoa (Job 77 `11:08` 85 khối → `nop_bai/p1/1.json` `15cd7f0` 56 khối): xác nhận Khoa đã xóa hết `43` khối `x < 0`, bổ sung xe buýt `Van` (`0–3`) và cụm Pedestrian ở frame 3; còn tồn xe `(41,0→39,6; 3,2–3,4)` vượt `40 m` thực ở f0–2 (`44,2/43,2/41,2 m`), 2 Pedestrian lơ lửng `< 10` điểm ở f2 (`3` và `0` điểm), thiếu 3 vật ở f3 so với `2.json`, cùng lệch hướng (`4` Pedestrian) và lệch kích thước `> 15%` (`9` khối, gồm xe buýt `9,69` vs `7,60 m` `[27%]` và Cyclist `20%/30%`) tại frame gối 3. Đã cập nhật trạng thái vào `KIEM_CHEO.md`.
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác:
  - Rà hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`) trên bộ tệp mới nhất (`1.json`, `2.json`, `4.json` và Job 79/81 `11:47`): frame 3 (`4` lệch hướng, `9` lệch kích thước), frame 7 (`0` lệch hướng, `10` lệch kích thước tới `108%`), frame 11 (xe buýt lệch L `26%`, H `24%`; xe `(31,2; 3,6)` lệch W `15%`), frame 16 (đối chiếu với `4.json` 5 khối, cần khớp lại sau khi cả hai dọn vật ngoài ảnh). Đã xác minh trên ảnh camera `16–22` xe ngược chiều `(26,4→20,3; 4,0)` là minibus Volkswagen T4 (`Van`) phục vụ chốt `QUYET_DINH.md #3`.

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/5.json` [Chưa xuất — chờ hoàn tất chỉnh sửa vòng cuối Job 81], `nop_bai/p2/goc/5.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/5.json` [Chưa xuất], `nop_bai/p2/5.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 7 dòng kiểm chéo và rà hướng/kích thước Phase 1 trong `KIEM_CHEO.md` (cập nhật 12/12/2026 trên `1.json`, `2.json`, `4.json` và backup `11:47`); `QUYET_DINH.md` và `SO_ID.csv` [Chưa có mục cá nhân].
- Minh chứng khác: Rà soát bằng PCD gốc (`cvat/d26_nhom_backup.zip`), ảnh camera `frame 16–24` và 2 bản backup Task 62 (`11:08`, `11:47`, lưu ngoài repo).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]

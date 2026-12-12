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
  - Gán cuboid trên Job 81 (Task 62, frame `16–24`), đã xuất tệp backup Task 62 lúc `11:08` ngày 12/12/2026 (lưu ngoài repo): Job 81 có `236` Cuboid Shape (`152 manual`, `74 auto`, `10 semi-auto`), `0` Track, `gid` trống; số khối theo frame `16–24` là `54/33/34/21/19/21/17/18/19`.
  - Đối chiếu hình học với PCD gốc (`cvat/d26_nhom_backup.zip`, cao độ mặt đường tăng từ `-0,57 m` ở frame 16 lên `+0,54 m` ở frame 24) phát hiện các lỗi cần dọn trước khi chốt bản gốc: trùng lặp 2–3 lớp tại frame `16–18` (frame 16 bị trộn với phần gán nhầm và `auto`), `53` khối `x < 0`, `15` khối `> 40 m`, `4` khối `< 10` điểm (frame 19 Cyclist `(12,8; 2,3)` 0 điểm), Cyclist `(12,8→4,2; 4,1)` sai hướng `yaw = 0°` (ngược `180°`), Car `(15,1; 6,7)` đảo chiều `180°` từ frame 20, xe buýt còn gán `Car` (frame 16 có thêm 1 khối Van `L 1,94 < W 2,65 m`). Hiện chưa xuất `nop_bai/p1/goc/5.json` và `nop_bai/p1/5.json`.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Kiểm chéo phần Nguyễn Đăng Khoa (Job 77, frame `0–3`, `85` Shape trong backup `11:08`, gồm `34 manual`, `42 auto`, `9 semi-auto`) và đối chiếu frame gối `3` với `nop_bai/p1/2.json` của Phạm Văn Hùng: phát hiện `43` khối `x < 0`, `10` khối `> 40 m`, `2` khối `< 10` điểm, xe buýt `(28,5; 0,3)` gán `Car` thay vì `Van`, thiếu `4` Pedestrian và `1` Car ở frame 3 so với `2.json`, cùng `36` chỗ lệch tại frame gối `3` (`4` Pedestrian lệch hướng `161,5°–172,5°`, `6` khối lệch kích thước `> 15%`, khác lớp `Car/Van` tại `(38,2; 3,4)`). Đã ghi đầy đủ vào `KIEM_CHEO.md` (trạng thái `Chưa sửa`).
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác:
  - Rà soát hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`) trên backup `11:08` kết hợp `nop_bai/p1/2.json`: frame `3` (`4` lệch hướng, `6` lệch kích thước), frame `7` (`0` lệch hướng, `9` lệch kích thước tới `108%` và `1` khác lớp `Van/Car`), frame `11` (chưa đối chiếu được do Job 79 trống frame 11 và Job 80 đang là dự thảo 119 khối `auto`), frame `16` (`9` lệch hướng, `6` lệch kích thước trên `11` cặp khớp, cộng `43` khối chỉ Job 81 có do trùng lặp và Job 80 chưa nhập bản chỉnh). Đã ghi biên bản vào `KIEM_CHEO.md`.

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/5.json` [Chưa xuất — chờ xử lý lỗi Job 81 hoặc xác nhận xuất], `nop_bai/p2/goc/5.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/5.json` [Chưa xuất], `nop_bai/p2/5.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 7 dòng kiểm chéo và rà hướng/kích thước Phase 1 trong `KIEM_CHEO.md` (12/12/2026); `QUYET_DINH.md` và `SO_ID.csv` [Chưa có mục cá nhân].
- Minh chứng khác: Rà soát trực tiếp trên tệp backup Task 62 (`11:08`, lưu ngoài repo, không commit ZIP) và `nop_bai/p1/2.json`.

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]

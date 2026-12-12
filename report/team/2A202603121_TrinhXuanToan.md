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
  - Gán cuboid trên Job 81 (Task 62, frame `16–24`), qua các vòng rà soát đối chiếu trực tiếp với PCD gốc (`cvat/d26_nhom_backup.zip`, quỹ đạo `x_ego ≈ +9,9 → +16,9 m`) và toàn bộ 9 ảnh camera `frame 16–24`: từ `236` khối (`11:08`) → `89` khối (`11:47`) → `80` khối (`12:03`) → bản chốt **`77` Cuboid Shape** (`8/10/11/8/8/9/8/8/7`; `16 Van`, `15 Car`, `46 Pedestrian`; `77/77 manual`; `0` Track; `gid` trống).
  - Đã xuất đúng riêng phần Job 81 từ bản Backup Task `task62_p1_clean81.zip` (`12:18`, ngoài repo) vào `nop_bai/p1/5.json` và bản gốc y hệt `nop_bai/p1/goc/5.json` (trùng SHA256 `a3f5132f7998f92384a317367a90cfe1a39c0bdf803f6e121d7f599d087d91d7`), đạt `0` khối `< 10` điểm LiDAR (tối thiểu 16 điểm), `0` khối `> 40 m` thực, đáy chạm mặt đường, đúng đủ 4 quy ước trong `QUYET_DINH.md` và xử lý xong toàn bộ 5 nhóm lỗi QC của Bùi Văn Thắng.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Kiểm chéo 2 vòng phần Nguyễn Đăng Khoa (Job 77 `11:08` 85 khối → `nop_bai/p1/1.json` `15cd7f0` 56 khối): xác nhận Khoa đã xóa hết `43` khối `x < 0`, bổ sung xe buýt `Van` (`0–3`) và cụm Pedestrian ở frame 3; còn tồn xe `(41,0→39,6; 3,2–3,4)` vượt `40 m` thực ở f0–2 (`44,2/43,2/41,2 m`), 2 Pedestrian lơ lửng `< 10` điểm ở f2 (`3` và `0` điểm), thiếu 3 vật ở f3 so với `2.json`, cùng lệch hướng (`4` Pedestrian) và lệch kích thước `> 15%` (`9` khối, gồm xe buýt `9,69` vs `7,60 m` `[27%]` và Cyclist `20%/30%`) tại frame gối 3. Đã ghi đầy đủ vào `KIEM_CHEO.md`.
  - Tiếp nhận 5 mục QC của Bùi Văn Thắng trên Job 81 (`12:03`) và đã xử lý toàn bộ trong bản `77` khối (`12:14` → xuất `5.json`/`goc/5.json` lúc `12:20`): xóa sạch 13 khối ngoài ảnh camera + cặp trùng f17, xoay hướng xe buýt về `0°` (`7,60×2,60×2,65 m`) và Opel Corsa về `0°` (`3,76×1,68×1,44 m` đủ f18–24), bổ sung SLK f21 và ôm gọn `4,08×1,78×1,36 m`, đổi VW T4 sang `Van`, đặt đủ `truncated = có`, hạ Ped f20 chạm mặt đường và đồng bộ hướng 3 Ped phải về `180°`.
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác:
  - Rà hướng và kích thước tại 4 frame gối (`3, 7, 11, 16`) trên bộ tệp mới nhất (`1.json`, `2.json`, `4.json`, `5.json` và Job 79): frame 3 (`4` lệch hướng, `9` lệch kích thước), frame 7 (`0` lệch hướng, `10` lệch kích thước), frame 11 (xe buýt lệch L `26%`, H `24%`; VW lệch W `15%`), frame 16 (sau khi xuất `5.json`, VW T4 khớp `Van/Van` `1,5°`/`dims OK`, còn chờ đồng bộ 2 Ped thừa và 5 khối thiếu ở `4.json`). Xác minh bằng ảnh camera `16–22` xe ngược chiều là Volkswagen T4 (`Van`) khớp `QUYET_DINH.md #3`.

## 4. Minh chứng

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/5.json` (`77` Shape, SHA256 `a3f5132f7998f92384a317367a90cfe1a39c0bdf803f6e121d7f599d087d91d7`, xuất 12/12/2026), `nop_bai/p2/goc/5.json` [Chưa có].
- Bản sau kiểm chéo: `nop_bai/p1/5.json` (`77` Shape, trùng SHA256 bản gốc tại mốc xuất đầu), `nop_bai/p2/5.json` [Chưa có].
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: 7 dòng kiểm chéo/rà frame gối do Toàn lập và 6 dòng QC của Thắng đã cập nhật trạng thái trong `KIEM_CHEO.md` (12/12/2026); `QUYET_DINH.md` đã áp dụng đủ 4 mục; `SO_ID.csv` [Chờ Phase 2].
- Minh chứng khác: Đối chiếu trực tiếp trên PCD gốc (`cvat/d26_nhom_backup.zip`), 9 ảnh camera `frame 16–24`, bản backup `task62_p1_clean81.zip` (lưu ngoài repo) và kết quả `tools/kiem_tra.py --phase 1 --so-nguoi 5` (`0` cảnh báo, `5.json` & `goc/5.json` hợp lệ).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]

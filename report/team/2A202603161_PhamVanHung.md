# Báo cáo cá nhân — Phạm Văn Hùng — 2A202603161

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 78](http://localhost:8080/tasks/62/jobs/78); tài khoản dùng chung theo phân công.
- Họ tên: Phạm Văn Hùng
- MSSV: 2A202603161
- Email: [không công khai]
- STT / tệp JSON: 2 / `2.json`
- Frame phụ trách: 3–7 (tính cả frame gối)
- Vai trò: Giữ guideline và sổ quyết định
- Kiểm chéo phần của: Lê Đức Lượng

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: không gán độc lập frame 0 và 12 vì nhóm chia job theo khúc ngay từ đầu (job 78 chỉ gồm frame 3–7). Thay vào đó, các quy ước chung được chốt trong lúc đối chiếu frame gối và ghi vào `QUYET_DINH.md` #2–#4.
- Phase 1:
  - Gán cuboid chế độ Shape cho frame 3–7 trên job 78 (task 62); bản gốc có 63 khối, đủ thuộc tính `occlusion`, `truncated`, `uncertain`, để trống `gid`.
  - Sửa sau rà soát và kiểm chéo: chỉnh kích thước Car/Van/Cyclist ôm sát đám điểm; bổ sung 1 người đi bộ, 2 người đi bộ trên vỉa hè bên trái (thấy trong ảnh camera, 62–93 điểm LiDAR) và xe buýt (lớp Van theo `QUYET_DINH.md` #1, 544–570 điểm mỗi frame); chỉnh lại 54 khối người đi bộ ôm sát điểm theo #4. Bản cuối có 84 khối (16–17 khối mỗi frame).
  - Phát hiện tệp backup task chung chứa 5 job, trong khi `tools/ghep.py` chỉ đọc phần tử đầu; tách đúng phần job 78 và báo nhóm để mỗi người tách đúng job của mình.
- Kiểm chéo, lỗi phát hiện và sửa:
  - Frame gối 3 (với Khoa) và 7 (với Lượng): đối chiếu nhiều lượt; các lỗi chính là gán vật nằm sau xe ghi hình (không có trong ảnh camera), thiếu Car đỗ tại (29; 6,5), khác lớp Car / Van ở xe tối màu và lệch kích thước người đi bộ.
  - Kiểm chéo toàn bộ job 79 (Lượng, frame 7–11): ghi 12 dòng trong `KIEM_CHEO.md`, gồm 6 người đi bộ sau xe (đã xóa), khối trùng ở frame 11, vật mất giữa chừng, kích thước Cyclist / Car / xe buýt đổi theo frame và lớp xe tối màu.
  - Khoa kiểm chéo phần của tôi và xác nhận không có lỗi bổ sung.
- Phase 2, bàn giao `gid` và xử lý ca khó:
  - Tạo task `P2-Hung` từ `nhom_p1.zip`, gộp frame 3–7 thành 17 Track; mỗi Track đặt Outside ở frame 8.
  - Nhận `gid` 1–14 do Khoa cấp cho các vật có ở frame 3; cấp mới 15 (Car đỗ tại (29; 6,5)), 16 và 17 (2 người đi bộ bên trái) và ghi vào `SO_ID.csv`; bàn giao 17 `gid` ở frame 7 cho Lượng.
  - Ca khó: người đi bộ `gid` 11 tại (20,4 → 21,4; −9,2) không có khối ở frame 4; giữ một Track và đánh dấu Occluded ở frame 4 thay vì cấp `gid` mới.
- Vai trò bổ sung / đóng góp khác (giữ guideline và sổ quyết định):
  - Đưa 3 sổ `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ `mau/` ra thư mục gốc.
  - Ghi các ca khó vào `QUYET_DINH.md`: không gán vật không thấy trong ảnh camera (#2), xe tối màu chốt Van (#3), người đi bộ vẽ ôm sát điểm (#4).

## 4. Minh chứng

- Phase 1: bản gốc `nop_bai/p1/goc/2.json` (commit `3778a4e`); bản cuối `nop_bai/p1/2.json` (các commit `bb1b32d`, `c4441d2`, `a6b13d0`, `87cea60`); bản ghép nhóm trong commit `Phase 1` (`00aeab5`).
- Phase 2: `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json` (commit `f2afee1`, task CVAT 63).
- Sổ: `QUYET_DINH.md` #2–#4; `SO_ID.csv` dòng `gid` 15–17; `KIEM_CHEO.md` các dòng "Hùng → Lượng" (commit `e448b85` và các commit kiểm chéo trước đó).
- Minh chứng khác: task CVAT 62 / job 78 (Phase 1) và task 63 `P2-Hung` (Phase 2).

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý:
  - Hoàn thành khúc frame 3–7 ở cả hai phase: Phase 1 có 84 khối, đạt `tools/kiem_tra.py`; Phase 2 có 17 Track, đủ `gid` và bàn giao đúng cho người kế tiếp.
  - Bản gốc Phase 1 còn thiếu vật (2 người đi bộ bên trái, xe buýt) và khối người đi bộ chưa ôm sát điểm; các lỗi này được phát hiện khi đối chiếu frame gối và đã sửa ở bản cuối.
  - Nhóm dùng chung một task và một tài khoản CVAT nên file backup gộp cả 5 job, sổ chung dễ bị conflict khi nhiều người cùng sửa; xử lý bằng cách tách đúng job của từng người và gộp conflict giữ nội dung của cả hai phía.
- Bài học và đề xuất cải thiện:
  - Nên làm đủ bước hiệu chỉnh frame 0 và 12 trước khi chia khúc để chốt sớm phạm vi gán (chỉ vật thấy trong ảnh camera), lớp của xe buýt và quy ước kích thước người đi bộ.
  - Mở ảnh camera đối chiếu trước khi gán vật ở xa hoặc phía sau xe ghi hình; giữ kích thước một vật không đổi qua các frame.
- Tình trạng tự nộp LMS: [Chưa điền]

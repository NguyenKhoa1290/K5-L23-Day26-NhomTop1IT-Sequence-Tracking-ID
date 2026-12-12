# Báo cáo cá nhân — Nguyễn Đăng Khoa — 2A202603168

> Khuôn báo cáo; thành viên tự điền kết quả thực tế, không xem phần phân công là việc đã hoàn thành.

## 1. Thông tin

- CVAT Phase 1: [Task 62 / Job 77](http://localhost:8080/tasks/62/jobs/77); tài khoản dùng chung theo phân công.
- Họ tên: Nguyễn Đăng Khoa
- MSSV: 2A202603168
- Email: [Tự điền nếu cần]
- STT / tệp JSON: 1 / `1.json`
- Frame phụ trách: 0–3 (tính cả frame gối)
- Vai trò: Trưởng nhóm; quản lý repo, ghép bài và tổng hợp báo cáo
- Kiểm chéo phần của: Phạm Văn Hùng

## 2. Công việc được giao

- Gán độc lập frame 0 và 12 cùng nhóm để hiệu chỉnh.
- Phase 1: gán cuboid trên khúc phụ trách; lưu bản gốc trước kiểm chéo.
- Kiểm chéo theo phân công, tự sửa phần của mình; đối chiếu với người liền kề tại frame gối.
- Phase 2: nối Track, nhận / bàn giao `gid`, lưu bản gốc trước kiểm chéo.
- Thực hiện vai trò bổ sung nêu trên và tự nộp link repo trên LMS.

## 3. Công việc thực tế

- Hiệu chỉnh frame 0 và 12, đóng góp vào quyết định chung: [Chưa điền]
- Phase 1: người dùng xác nhận hoàn tất Job 77; API ghi nhận 56 Cuboid Shape, mỗi frame 0–3 có 14 khối. Đã xuất `nop_bai/p1/1.json` và lưu bản gốc tại `nop_bai/p1/goc/1.json` trước đợt kiểm chéo tiếp theo. Kiểm tra cấu trúc đạt; chưa kết luận chất lượng hình học hoặc hoàn tất Phase 1 toàn nhóm.
- Kiểm chéo: đã nhận xét phần Phase 1 của Phạm Văn Hùng (Job 78, frame 3–7) là tốt; ghi nhận tại `KIEM_CHEO.md`. Nhận xét này không thay thế việc xử lý các bất đồng frame gối đang ghi trong biên bản.
- Phase 2, bàn giao `gid` và xử lý ca khó: [Chưa điền]
- Vai trò bổ sung / đóng góp khác: [Chưa điền]

## 4. Minh chứng

Xuất lại Job 77 theo yêu cầu cập nhật lớp: bản làm việc `nop_bai/p1/1.json` có 56 Shape (8 Van, 8 Car, 36 Pedestrian, 4 Cyclist); bản gốc `goc/1.json` giữ nguyên. Chờ Lượng và Toàn nộp `3.json`, `5.json` cùng bản gốc trước khi ghép nhóm.

Điền thời điểm, commit, dòng sổ hoặc kết quả liên quan sau khi có dữ liệu.

- Bản gốc: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`.
- Bản sau kiểm chéo: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`.
- Mục liên quan trong `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`: [Chưa điền].
- Minh chứng khác: [Chưa điền].

## 5. Tự đánh giá và bài học

- Kết quả, khó khăn, cách xử lý: [Chưa điền]
- Bài học và đề xuất cải thiện: [Chưa điền]
- Tình trạng tự nộp LMS: [Chưa điền]

## Bàn giao gid tại frame 3

Cấp gid 1–14 theo 14 Shape của Khoa ở frame 3; đối chiếu đúng lớp và tọa độ với Track đã gộp của Hùng, không suy đoán từ khoảng cách gần nhất. Sổ chính: `SO_ID.csv`; người cấp STT 1.

| gid | Track ID trong Task 63 / Job 82 | Lớp | Tọa độ x/y/z frame 3 (m) |
|---|---|---|---|
| 1 | 184 | Pedestrian | 12.912/-5.026/-0.796 |
| 2 | 185 | Car | 15.523/6.069/-1.022 |
| 3 | 186 | Pedestrian | 34.920/-3.797/-0.602 |
| 4 | 187 | Pedestrian | 12.912/-6.803/-0.730 |
| 5 | 188 | Van | 38.441/3.363/-0.842 |
| 6 | 189 | Pedestrian | 12.299/-8.243/-0.792 |
| 7 | 190 | Cyclist | 26.692/4.178/-0.919 |
| 8 | 191 | Pedestrian | 12.853/-7.501/-0.745 |
| 9 | 192 | Pedestrian | 35.126/-5.309/-0.781 |
| 10 | 193 | Car | 23.731/6.153/-0.874 |
| 11 | 194 | Pedestrian | 20.429/-9.213/-0.698 |
| 12 | 195 | Van | 29.723/0.312/-0.303 |
| 13 | 196 | Pedestrian | 12.733/-6.050/-0.768 |
| 14 | 197 | Pedestrian | 35.126/-4.693/-0.831 |

Hùng điền gid tương ứng cho các Track trên; Track ID nội bộ CVAT không phải gid. Vật mới sau bàn giao cấp từ 15, ghi sổ để người tiếp theo nhận. frame_dau/frame_cuoi hiện ghi phạm vi keyframe nhìn thấy đã xác minh trên Track của Hùng (bắt đầu frame 3); chưa xác nhận liên kết frame 0–2 của Khoa hoặc sau frame 7. Chưa thay đổi nhãn/Track trên CVAT.
